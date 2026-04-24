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

    subgraph VIC[Ecossistema de Integrações Vicunha - Escopo Assessment]
        SGT[SGT<br/>Sistema operacional central]
        TOTVS[TOTVS Datasul / EMS2 / EMS5<br/>ERP administrativo / fiscal]
        SF[Salesforce<br/>CRM]
    end

    subgraph REL[Sistemas Relacionados / Contexto Corporativo]
        VICROM[VICROM<br/>Romaneio / montagem de carga]
        VICSALDO[VICSaldo<br/>Saldo / disponibilidade]
        VICTRA[VICTRA<br/>Transporte / expedição]
        VICOTIMAP[VICOTimap<br/>Critérios de atendimento]
        MOVIC[MOVIC<br/>Movimentação produtiva]
        SIM[SIM / SIM Mobile<br/>Operação móvel]
        BI[BI<br/>Indicadores / relatórios]
        HCM[HCM<br/>TOTVS RH]
    end

    UO -->|Opera processos operacionais| SGT
    UO -->|Opera faturamento / fiscal| TOTVS
    UC -->|Opera RI| SF

    TI -->|Suporte / monitoramento| SGT
    TI -->|Suporte / monitoramento| TOTVS
    TI -->|Suporte / monitoramento| SF

    SGT -->|MFT-001-502<br/>Romaneio| TOTVS
    TOTVS -->|MFT-001-510<br/>Eliminação de Embarque/Romaneio| SGT
    TOTVS -->|MFT-001-513<br/>Atualização NF-e| SGT
    TOTVS -->|MFT-001-507<br/>Cancelamento NF-e| SGT

    SF -->|MRE-002-001<br/>Criação RI| SGT
    SGT -->|MRE-002-002<br/>Atualização RI| SF

    VICROM -.->|Apoia romaneio / carga| SGT
    VICSALDO -.->|Saldo de produto| SGT
    VICTRA -.->|Transporte / expedição| SGT
    VICOTIMAP -.->|Critérios de atendimento| VICROM
    MOVIC -.->|Movimentação produtiva| SGT
    SIM -.->|Operação móvel| SGT
    BI -.->|Consumo analítico| TOTVS
    HCM -.->|Contexto corporativo RH| TOTVS
```

---

## 4. C4 Model — Nível Container (Faturamento / Expedição)

```mermaid
flowchart LR
    %% =====================================================
    %% C4 CONTAINER AS-IS - FATURAMENTO / EXPEDIÇÃO
    %% =====================================================

    UO[Usuário Operacional]
    TI[Time de TI / Integrações]

    subgraph EXT[Ecossistema Corporativo Relacionado]
        VICROM[VICROM<br/>Romaneio / Montagem de Carga]
        VICSALDO[VICSaldo<br/>Saldo / Disponibilidade]
        VICTRA[VICTRA<br/>Transporte / Expedição]
        VICOTIMAP[VICOTimap<br/>Critérios de Atendimento]
        MOVIC[MOVIC<br/>Movimentação produtiva]
        EIPS[EIPs<br/>Integrações satélites]
        SIM[SIM / SIM Mobile<br/>Operação móvel]
        BI[BI<br/>Relatórios / Indicadores]
    end

    subgraph VIC[Ecossistema de Integrações Vicunha - Faturamento / Expedição]
        SGT[SGT<br/>Aplicação core operacional]
        AG[Vic Agendador<br/>Delphi / Scheduler]
        FSGT[(Fila de Integração SGT<br/>Oracle / tabela-fila)]
        EAI[EAI-Fila / Framework de Integração<br/>Transformação + regras + transporte]
        FTOTVS[(Fila de Integração TOTVS<br/>Tabela-fila)]
        EXTOTVS[Extractor TOTVS<br/>Componente legado]
        MP[TOTVS Multiplanta<br/>Módulo legado de integração]
        RPW[RPW TOTVS<br/>Processamento batch / agendamento]
        TAPI[APIs / Programas de Negócio TOTVS]
        OBS[Monitoramento / Observabilidade Legada]
        TOTVS[TOTVS Datasul / EMS2 / EMS5<br/>ERP Administrativo / Fiscal]
    end

    UO -->|Opera romaneio / expedição / faturamento| SGT
    UO -->|Opera faturamento / fiscal| TOTVS
    TI -->|Monitora / diagnostica / reprocessa| OBS

    VICROM -->|Romaneios / cargas / fases de atendimento| SGT
    VICSALDO -->|Saldo de produto / disponibilidade| SGT
    VICTRA -->|Informações de transporte / expedição| SGT
    VICOTIMAP -->|Critérios de atendimento| VICROM
    MOVIC -->|Ordens / movimentação produtiva| SGT
    SIM -->|Apoio operacional móvel| SGT
    EIPS -->|Integrações auxiliares| SGT
    BI -->|Consumo analítico / indicadores| TOTVS

    SGT -->|Registros elegíveis por status/unidade| AG
    AG -->|Grava XML / mensagem| FSGT
    FSGT -->|Polling / leitura| EAI
    EAI -->|Entrega mensagem transformada| FTOTVS
    FTOTVS -->|Polling| EXTOTVS
    EXTOTVS -->|Injeta no módulo legado| MP
    MP -->|Disponibiliza para processamento| RPW
    RPW -->|Executa integração de negócio| TAPI
    TAPI -->|Cria / atualiza dados fiscais e operacionais| TOTVS

    TOTVS -->|Retornos fiscais / operacionais| TAPI
    TAPI -->|Gera mensagens de retorno| FTOTVS
    FTOTVS -->|Retorno para SGT| EAI
    EAI -->|Entrega retorno| FSGT
    FSGT -->|Atualiza dados no SGT| SGT

    OBS -->|Consulta status / repost| FSGT
    OBS -->|Consulta status / repost| FTOTVS

    SGT -->|MFT-001-502<br/>Romaneio| TOTVS
    TOTVS -->|MFT-001-510<br/>Eliminação de Embarque/Romaneio| SGT
    TOTVS -->|MFT-001-513<br/>Atualização de NF-e| SGT
    TOTVS -->|MFT-001-507<br/>Cancelamento de NF-e| SGT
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
    %% C4 CONTAINER AS-IS - VERSÃO UNIFICADA
    %% INTEGRAÇÕES PRIORITÁRIAS VICUNHA
    %% =====================================================

    USER[Usuários de Negócio<br/>Operação / Faturamento / Expedição / CRM]
    TI[Time de TI / Integrações]

    subgraph ECO[Ecossistema Corporativo Relacionado]
        VICROM[VICROM<br/>Romaneio / Montagem de Carga]
        VICSALDO[VICSaldo<br/>Saldo / Disponibilidade]
        VICTRA[VICTRA<br/>Transporte / Expedição]
        VICOTIMAP[VICOTimap<br/>Critérios de Atendimento]
        MOVIC[MOVIC<br/>Movimentação produtiva]
        SIM[SIM / SIM Mobile<br/>Operação móvel]
        BI[BI<br/>Relatórios / Indicadores]
        EIPS[EIPs<br/>Integrações satélites]
        HCM[HCM<br/>TOTVS RH]
    end

    subgraph VIC[Ecossistema de Integrações Vicunha - AS-IS]
        SGT[SGT<br/>Sistema operacional central]

        LEG[Backbone de Integração Legado<br/>Vic Agendador + EAI-Fila + filas em banco]

        TOTVSIN[Camada de Entrada TOTVS<br/>Extractor + Multiplanta + RPW + APIs]

        TOTVS[TOTVS Datasul / EMS2 / EMS5<br/>ERP Administrativo / Fiscal]

        RI[Serviço de Integração RI<br/>Camada lógica de integração]

        SF[Salesforce<br/>CRM]

        OBS[Observabilidade Legada<br/>Consulta de filas / status / repost]
    end

    USER -->|Opera processos de negócio| SGT
    USER -->|Opera faturamento / fiscal| TOTVS
    USER -->|Opera CRM / RI| SF

    TI -->|Monitora / diagnostica / reprocessa| OBS

    VICROM -->|Romaneios / cargas / atendimento| SGT
    VICSALDO -->|Saldo de produto / disponibilidade| SGT
    VICTRA -->|Transporte / expedição| SGT
    VICOTIMAP -->|Critérios de atendimento| VICROM
    MOVIC -->|Ordens / movimentação produtiva| SGT
    SIM -->|Apoio operacional móvel| SGT
    EIPS -->|Integrações auxiliares| SGT
    BI -->|Consumo analítico / indicadores| TOTVS
    HCM -.->|Contexto corporativo / RH| VIC

    SGT -->|MFT-001-502<br/>Romaneio| LEG
    LEG -->|Transformação / transporte / controle por status| TOTVSIN
    TOTVSIN -->|Efetiva dados operacionais e fiscais| TOTVS

    TOTVS -->|MFT-001-510<br/>Eliminação de Embarque/Romaneio| TOTVSIN
    TOTVS -->|MFT-001-513<br/>Atualização de NF-e| TOTVSIN
    TOTVS -->|MFT-001-507<br/>Cancelamento de NF-e| TOTVSIN

    TOTVSIN -->|Mensagens de retorno| LEG
    LEG -->|Atualização operacional / fiscal| SGT

    SF -->|MRE-002-001<br/>Criação de RI| RI
    RI -->|Cria RI| SGT

    SGT -->|MRE-002-002<br/>Atualização de RI| RI
    RI -->|Atualiza RI| SF

    OBS -->|Consulta status / filas / erros| LEG
    OBS -->|Consulta status / filas / erros| TOTVSIN
    OBS -.->|Acompanhamento operacional| SGT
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
