# Arquitetura de Integrações – AS-IS (Vicunha)

## 1. Visão Geral

O cenário atual de integrações da Vicunha é caracterizado por um modelo legado e descentralizado, baseado principalmente em:

- Processamentos batch (agendadores)
- Filas implementadas em banco relacional
- Framework de integração customizado (EAI-Fila)
- Forte acoplamento entre sistemas
- Baixa padronização arquitetural

Os principais sistemas envolvidos no escopo são:

- SGT (Sistema operacional central)
- TOTVS Datasul (ERP administrativo/fiscal)
- Salesforce (CRM – processos de RI)

---

## 2. Integrações Prioritárias

### Faturamento / Expedição (SGT ↔ TOTVS)

1. MFT-001-502 — Romaneio
2. MFT-001-510 — Eliminação de Embarque/Romaneio
3. MFT-001-513 — Atualização de NF-e
4. MFT-001-507 — Cancelamento de NF-e

### CRM / Qualidade (Salesforce ↔ SGT)

5. MRE-002-001 — Criação de RI
6. MRE-002-002 — Atualização de RI

---

## 3. C4 Model — Nível Contexto

```mermaid
flowchart LR
    UO[Usuário Operacional<br/>Faturamento / Expedição]
    UC[Usuário CRM / Qualidade<br/>Gestão de RI]
    TI[Time de TI / Integrações]

    subgraph VIC[Ecossistema de Integrações Vicunha]
        SGT[SGT<br/>Sistema operacional central]
        TOTVS[TOTVS Datasul<br/>ERP]
        SF[Salesforce<br/>CRM]
    end

    UO -->|Opera processos operacionais| SGT
    UO -->|Opera faturamento| TOTVS
    UC -->|Opera RI| SF

    TI -->|Suporte / monitoramento| SGT
    TI -->|Suporte / monitoramento| TOTVS
    TI -->|Suporte / monitoramento| SF

    SGT -->|MFT-001-502<br/>Romaneio| TOTVS
    TOTVS -->|MFT-001-510<br/>Eliminação| SGT
    TOTVS -->|MFT-001-513<br/>Atualização NF-e| SGT
    TOTVS -->|MFT-001-507<br/>Cancelamento NF-e| SGT

    SF -->|MRE-002-001<br/>Criação RI| SGT
    SGT -->|MRE-002-002<br/>Atualização RI| SF
```

---

## 4. C4 Model — Nível Container (Faturamento / Expedição)

```mermaid
flowchart LR
    UO[Usuário Operacional]
    TI[Time de TI]

    subgraph VIC[Integrações SGT ↔ TOTVS - AS-IS]

        SGT[SGT<br/>Core operacional]

        AG[Vic Agendador<br/>Delphi Scheduler]

        FSGT[(Fila SGT<br/>Tabela relacional)]

        EAI[EAI-Fila<br/>Transformação + regras + transporte]

        FTOTVS[(Fila TOTVS<br/>Tabela relacional)]

        EXT[Extractor TOTVS]

        MP[Multiplanta<br/>Módulo legado]

        RPW[RPW<br/>Batch TOTVS]

        API[APIs / Programas TOTVS]

        TOTVS[TOTVS Datasul]

        OBS[Monitoramento<br/>Ferramenta interna]
    end

    UO --> SGT
    UO --> TOTVS

    TI --> OBS

    SGT --> AG
    AG --> FSGT
    FSGT --> EAI
    EAI --> FTOTVS
    FTOTVS --> EXT
    EXT --> MP
    MP --> RPW
    RPW --> API
    API --> TOTVS

    TOTVS --> API
    API --> FTOTVS
    FTOTVS --> EAI
    EAI --> FSGT
    FSGT --> SGT

    OBS --> FSGT
    OBS --> FTOTVS
```

---

## 5. C4 Model — Nível Container (RI)

```mermaid
flowchart LR
    UC[Usuário CRM]
    TI[Time de TI]

    subgraph RI[Integração RI - AS-IS / Em evolução]

        SF[Salesforce<br/>CRM]

        RIAPI[Serviço de Integração RI]

        SGT[SGT]
    end

    UC --> SF
    TI --> RIAPI

    SF -->|Criação de RI| RIAPI
    RIAPI --> SGT

    SGT -->|Atualização de RI| RIAPI
    RIAPI --> SF
```


## 6. C4 Container AS-IS — Versão unificada das 6 integrações

```mermaid
flowchart LR
    %% =====================================================
    %% VISÃO UNIFICADA - INTEGRAÇÕES PRIORITÁRIAS
    %% =====================================================

    USER[Usuários de Negócio]
    TI[Time de TI / Integrações]

    subgraph VIC[Ecossistema de Integrações Vicunha]
        SGT[SGT]
        LEG[Backbone de Integração Legado\nAgendador Delphi + EAI-Fila + filas em banco]
        TOTVSIN[Camada de Entrada TOTVS\nExtractor + Multiplanta + RPW + APIs]
        TOTVS[TOTVS Datasul]
        RI[Serviço de Integração RI]
        SF[Salesforce]
        OBS[Observabilidade Legada]
    end

    USER --> SGT
    USER --> TOTVS
    USER --> SF
    TI --> OBS

    SGT -->|MFT-001-502\nRomaneio| LEG
    LEG --> TOTVSIN
    TOTVSIN --> TOTVS

    TOTVS -->|MFT-001-510\nEliminação de Embarque/Romaneio| TOTVSIN
    TOTVS -->|MFT-001-513\nAtualização de NF-e| TOTVSIN
    TOTVS -->|MFT-001-507\nCancelamento de NF-e| TOTVSIN
    TOTVSIN --> LEG
    LEG --> SGT

    SF -->|MRE-002-001\nCriação de RI| RI
    RI --> SGT
    SGT -->|MRE-002-002\nAtualização de RI| RI
    RI --> SF

    OBS --> LEG
    OBS --> TOTVSIN
```
## 7. Problemas Arquiteturais Identificados

- Alto acoplamento
- Latência elevada
- Complexidade operacional
- Observabilidade limitada
- Tecnologia legada

## 8. Diagnóstico Arquitetural

O cenário atual evidencia:

Dimensão | Situação
-- | --
Arquitetura | Fragmentada
Integração | Ponto a ponto
Governança | Baixa
Observabilidade | Limitada
Escalabilidade | Restrita
Acoplamento | Alto
