# C4 CONTEXTO AS-IS - VICUNHA

O contexto arquitetural das integrações críticas da Vicunha, no escopo deste assessment, é composto principalmente pelos sistemas SGT, TOTVS Datasul e Salesforce. O SGT atua como hub operacional central, o TOTVS Datasul sustenta processos administrativos e fiscais do domínio de faturamento/expedição, e o Salesforce suporta o domínio de relacionamento e RI. As seis integrações priorizadas se distribuem entre esses três sistemas, sendo quatro focadas em faturamento/expedição entre SGT e TOTVS e duas voltadas ao domínio de RI entre Salesforce e SGT.

```mermaid
flowchart LR
    %% =====================================================
    %% C4 CONTEXTO AS-IS - VICUNHA
    %% =====================================================

    UO[Usuário Operacional\nFaturamento / Expedição / Operação]
    UC[Usuário Atendimento / Qualidade\nCRM / RI]
    TI[Time de TI / Integrações]

    subgraph VIC[Ecossistema de Integrações Vicunha - Escopo Assessment]
        SGT[SGT\nSistema operacional central]
        TOTVS[TOTVS Datasul\nERP / Sistema administrativo]
        SF[Salesforce\nCRM]
    end

    UO -->|Opera romaneios, faturamento e expedição| SGT
    UO -->|Opera processos administrativos e fiscais| TOTVS
    UC -->|Opera processos de RI| SF

    TI -->|Suporta e monitora| SGT
    TI -->|Suporta e monitora| TOTVS
    TI -->|Suporta e monitora| SF

    SGT -->|MFT-001-502\nRomaneio| TOTVS
    TOTVS -->|MFT-001-510\nEliminação de Embarque/Romaneio| SGT
    TOTVS -->|MFT-001-513\nAtualização de NF-e| SGT
    TOTVS -->|MFT-001-507\nCancelamento de NF-e| SGT

    SF -->|MRE-002-001\nCriação de RI| SGT
    SGT -->|MRE-002-002\nAtualização de RI| SF

```

# C4 – Nível Container (AS-IS)

No nível de containers, o cenário atual não se caracteriza por uma camada moderna unificada de integração, mas por um arranjo legado composto por agendador em Delphi, filas implementadas em banco relacional, framework EAI-Fila com transformações e regras de negócio, além de componentes legados do lado TOTVS, como Extractor, Multiplanta e RPW. Esse modelo sustenta o tráfego das integrações críticas, porém apresenta forte acoplamento, reprocessamento operacional, risco de duplicidade, baixa observabilidade ponta a ponta e dependência de conhecimento especializado. Para o domínio de RI, o fluxo entre Salesforce e SGT encontra-se em fase de implementação e deve ser representado como uma integração lógica específica do domínio, separada do backbone legado de faturamento.

## C4 Container AS-IS — Faturamento / Expedição

```mermaid
flowchart LR
    %% =====================================================
    %% C4 CONTAINER AS-IS - FATURAMENTO / EXPEDIÇÃO
    %% =====================================================

    UO[Usuário Operacional]
    TI[Time de TI / Integrações]

    subgraph VIC[Ecossistema de Integrações Vicunha - Faturamento / Expedição]
        SGT[SGT\nAplicação core]
        AG[Vic Agendador\nDelphi / Scheduler]
        FSGT[(Fila de Integração SGT\nOracle / tabela-fila)]
        EAI[EAI-Fila / Framework de Integração\nTransformação + regras + transporte]
        FTOTVS[(Fila de Integração TOTVS\nTabela-fila)]
        EXT[Extractor TOTVS\nComponente legado]
        MP[TOTVS Multiplanta\nMódulo legado de integração]
        RPW[RPW TOTVS\nProcessamento batch / agendamento]
        TAPI[APIs / Programas de Negócio TOTVS]
        OBS[Monitoramento / Observabilidade Legada]
        TOTVS[TOTVS Datasul\nERP]
    end

    UO -->|Opera romaneio / expedição / faturamento| SGT
    UO -->|Opera faturamento / fiscal| TOTVS

    TI -->|Monitora / diagnostica / reprocessa| OBS

    SGT -->|Registros elegíveis por status/unidade| AG
    AG -->|Grava XML / mensagem| FSGT
    FSGT -->|Polling / leitura| EAI
    EAI -->|Entrega mensagem transformada| FTOTVS
    FTOTVS -->|Polling| EXT
    EXT -->|Injeta no módulo legado| MP
    MP -->|Disponibiliza para processamento| RPW
    RPW -->|Executa integração de negócio| TAPI
    TAPI -->|Cria / atualiza dados| TOTVS

    TOTVS -->|Retornos fiscais / operacionais| TAPI
    TAPI -->|Gera mensagens de retorno| FTOTVS
    FTOTVS -->|Retorno para SGT| EAI
    EAI -->|Entrega retorno| FSGT
    FSGT -->|Atualiza dados no SGT| SGT

    OBS -->|Consulta status / repost| FSGT
    OBS -->|Consulta status / repost| FTOTVS
```

## C4 Container AS-IS — RI

```mermaid
flowchart LR
    %% =====================================================
    %% C4 CONTAINER AS-IS - RI
    %% =====================================================

    UC[Usuário Atendimento / Qualidade]
    TI[Time de TI / Integrações]

    subgraph RI[Ecossistema de Integrações Vicunha - RI]
        SF[Salesforce\nCRM]
        RISVC[Serviço de Integração RI\nCamada lógica de integração]
        SGT[SGT\nAplicação core]
    end

    UC -->|Opera processos de RI| SF
    TI -->|Suporta e monitora| RISVC

    SF -->|MRE-002-001\nCriação de RI| RISVC
    RISVC -->|Cria RI| SGT

    SGT -->|MRE-002-002\nAtualização de RI| RISVC
    RISVC -->|Atualiza RI| SF
```

## C4 Container AS-IS — Versão unificada das 6 integrações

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
