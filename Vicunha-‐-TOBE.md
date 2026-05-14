# Arquitetura TO-BE — Integrações Críticas Vicunha
_Plano de Modernização para os fluxos MFT-001-502, MFT-001-510, MFT-001-513, MFT-001-507, MRE-002-001 e MRE-002-002_
**Versão:** v1.1  |  **Data:** 13/05/2026
> Documento elaborado pela equipe de Arquitetura — Sensedia em parceria com a Vicunha

## Controle de Versões
| Versão | Data | Autor(es) | Descrição |
|---|---|---|---|
| 1.0 | 13/05/2026 | Equipe de Arquitetura Sensedia | Versão final — TO-BE das 6 integrações críticas |

## 1. Sumário Executivo
Este documento consolida o desenho da arquitetura **TO-BE** para as seis integrações críticas do ecossistema Vicunha, identificadas a partir das entrevistas e do levantamento AS-IS conduzidos entre março e abril de 2026.

- **Faturamento e Expedição:** MFT-001-502 (Romaneio), MFT-001-510 (Eliminação de Embarque/Romaneio), MFT-001-513 (Atualização de NF-e) e MFT-001-507 (Cancelamento de NF-e).
- **Reclamação e Insatisfação (RI):** MRE-002-001 (Criação de RI) e MRE-002-002 (Atualização de RI).

Resultados esperados: redução do tempo de processamento médio (de 5–20 min para alvo p95 < 90s nas operações transacionais), eliminação de regras de negócio no middleware, rastreabilidade ponta a ponta, recuperação automática de falhas (retry/circuit breaker/DLQ) e capacidade de evolução independente entre domínios.

### Quadro-resumo das integrações
| ID | Nome | Origem → Destino | Volumetria | Criticidade | Padrão TO-BE |
|---|---|---|---|---|---|
| MFT-001-502 | Romaneio | SGT → TOTVS | ~14.000/mês | Alta | Event-driven + Idempotência |
| MFT-001-510 | Eliminação Embarque/Romaneio | TOTVS → SGT | ~800/mês | Alta | Saga de compensação |
| MFT-001-513 | Atualização de NF-e | TOTVS → SGT | ~12.000/mês | Alta | Idempotente + CQRS |
| MFT-001-507 | Cancelamento de NF-e | TOTVS → SGT | ~80/mês | Crítica | FIFO + Saga + Audit |
| MRE-002-001 | Criação de RI | Salesforce → SGT | Em implantação | Média | Webhook + HMAC + Idemp. |
| MRE-002-002 | Atualização de RI | SGT → Salesforce | Em implantação | Média | Outbox + Versionamento |

## 2. Diagnóstico AS-IS Condensado
### 2.1 Integração e Arquitetura
- Mais de 40 integrações ponto-a-ponto, com tecnologias e linguagens heterogêneas (legados de mais de 20 anos coexistindo com APIs modernas).
- Lógica de negócio densa dentro do middleware e em módulos descontinuados, assumidos como risco interno.
- Comunicação assíncrona baseada em tabelas relacionais com polling, gerando lentidão (5–20 min por transação).
- Acoplamento forte: falha em uma etapa gera efeito dominó em toda a cadeia.
- Ausência de padrão arquitetural formal e de catálogo corporativo de APIs.
### 2.2 Segurança
- Comunicação interna em texto plano (HTTP/JSON/XML/TXT).
- Credenciais hardcoded em arquivos de configuração e usuários genéricos.
- Selects diretos em bancos de produção a partir do middleware.
- Geração de tokens descentralizada.
- DR e HA inexistentes ou frágeis.
### 2.3 Operação, Observabilidade e Governança
- Observabilidade fragmentada ("colcha de retalhos").
- Identificação de falhas reativa.
- Conhecimento concentrado em pessoas-chave; dependência forte de fornecedores.
- Deploys manuais; testes automatizados inexistentes em larga escala.

## 3. Princípios e Diretrizes TO-BE
- **API-First & Contract-First** — Toda integração nasce de um contrato OpenAPI 3.1 (síncrono) ou AsyncAPI 2.x (eventos), versionado em Schema Registry e publicado no Developer Portal antes da implementação.
- **Event-Driven Architecture (EDA)** — Comunicações assíncronas trafegam por Event Broker dedicado.
- **Hexagonal (Ports & Adapters)** — Lógica de negócio nas pontas. O middleware faz roteamento, transformação técnica e políticas — não regra de negócio.
- **Idempotência & Resiliência** — Toda operação possui idempotency-key, retry com backoff exponencial, circuit breaker, timeouts e DLQ governada.
- **Observabilidade Fim-a-Fim** — OpenTelemetry como padrão; correlation-id propagado; dashboards SLI/SLO unificados.
- **Zero Trust & Security-by-Design** — TLS/mTLS east-west, OAuth2/OIDC centralizado, cofre de segredos corporativo, nada hardcoded.
- **CI/CD e DevSecOps** — Esteira CI/CD com quality gates (análise estática, SAST, SCA, DAST), testes automatizados, IaC, deploys canary/blue-green.
- **Catalogação e Governança** — Developer Portal, ADRs, C4 Model como documentação viva, ciclo de vida formal de APIs.
- **HA & DR** — Multi-zona no provedor primário; ambiente DR; RTO/RPO formalizados; failover automatizado.
- **CQRS & Cache** — Separação leitura/escrita e cache distribuído para integrações de alta volumetria (NF-e, Romaneio).

## 4. Arquitetura de Referência TO-BE
### 4.1 Diagrama de Contexto (C4 Nível 1)
```mermaid
C4Context
title C4 - Contexto TO-BE - Plataforma de Integração Vicunha

Person(admVendas, "ADM Vendas", "Suporte e monitoramento das operações comerciais (romaneio, NF-e)")
Person(assistTec, "ASSIST. TÉCNICA / REPRESENTANTES", "Gestão e operação de RIs")

System_Boundary(vicunha, "Ecossistema Vicunha (TO-BE)") {
    System(mip, "Modern Integration Platform (MIP)", "API Gateway + iPaaS + Event Broker - orquestra integrações com observabilidade, segurança e resiliência end-to-end")
    System(sgt, "SGT", "Sistema Comercial - origem de romaneios, NF-e e dados operacionais")
    System(totvs, "TOTVS Datasul", "ERP - fiscal, embarque, NF-e")
    System(salesforce, "Salesforce", "CRM - reclamações/insatisfações (RI)")
    System(observability, "Plataforma de Observabilidade", "Padrão aberto OpenTelemetry")
    System(idp, "Identity Provider", "OAuth2 / OIDC corporativo")
    System(vault, "Cofre de Segredos", "Gestão e rotação de credenciais")
}

System_Ext(vicrom, "VicRom / VicRTA / Movic", "Sistemas satélite (orquestração e produção)")

Rel(admVendas, sgt, "Suporte / monitoramento")
Rel(admVendas, totvs, "Suporte / monitoramento")
Rel(assistTec, salesforce, "Opera RI")
Rel(assistTec, sgt, "Opera RI (back-office)")

Rel(sgt, mip, "Eventos / APIs", "HTTPS, AMQP")
Rel(totvs, mip, "Eventos / APIs", "HTTPS, AMQP")
Rel(salesforce, mip, "Eventos / APIs", "HTTPS")
Rel(mip, observability, "Métricas, Logs, Traces", "OTLP")
Rel(mip, idp, "Autentica integrações", "OAuth2 / mTLS")
Rel(mip, vault, "Recupera segredos", "TLS")
Rel(vicrom, mip, "Consome dados de romaneio", "HTTPS")
```
### 4.2 Diagrama de Container (C4 Nível 2)
```mermaid
flowchart TB
    classDef boundary fill:#EAF2FA,stroke:#1F3A68,stroke-width:1px,color:#1F3A68
    classDef sys fill:#FFFFFF,stroke:#1F3A68,stroke-width:1px,color:#1F3A68
    classDef ext fill:#F5F5F5,stroke:#999,stroke-dasharray:4 2,color:#333
    classDef plat fill:#D5E8F0,stroke:#2E75B6,color:#1F3A68

    subgraph MIP["Modern Integration Platform (TO-BE)"]
        direction TB
        APIGW["API Gateway<br/>OAuth2 - mTLS - Rate Limit"]:::plat
        ESB["iPaaS / Orchestrator<br/>Hexagonal Architecture"]:::plat
        BROKER["Event Broker<br/>Dead-Letter, Retry, DLQ"]:::plat
        IDEMP["Idempotency Store"]:::plat
        OBS["Observability Stack<br/>OpenTelemetry"]:::plat
        VAULT["Cofre de Segredos"]:::plat
        REG["Schema Registry +<br/>Developer Portal<br/>OpenAPI - AsyncAPI"]:::plat
    end

    SGT["SGT (.NET)<br/>System API"]:::sys
    TOTVS["TOTVS Datasul<br/>System API (REST/SOAP)"]:::sys
    SF["Salesforce<br/>Platform Events / REST"]:::sys
    VICROM["VicRom / Movic / VicRTA"]:::ext

    SGT -- "Eventos negocio<br/>(romaneio, NF-e)" --> BROKER
    TOTVS -- "Eventos negocio<br/>(NF-e fiscal)" --> BROKER
    SF -- "Platform Events<br/>(RI)" --> APIGW
    APIGW --> ESB
    BROKER --> ESB
    ESB -- "Comandos idempotentes" --> APIGW
    APIGW -- "REST/JSON" --> TOTVS
    APIGW -- "REST/JSON" --> SGT
    APIGW -- "REST/JSON" --> SF
    VICROM -- "Consumo de eventos" --> BROKER
    ESB --> OBS
    APIGW --> OBS
    BROKER --> OBS
    ESB --> IDEMP
    ESB --> VAULT
    ESB --> REG

    class MIP boundary
```
### 4.3 Diagrama de Deployment
```mermaid
flowchart LR
    subgraph CLOUD["Nuvem Primária"]
        direction TB
        subgraph SAAS["SaaS"]
            APIG1["API Gateway"]
            ESB1["iPaaS Workers"]
            CONN["Connectors / Adapters"]
            CACHE["Cache Distribuído"]
        end
        BROKER1["Event Broker<br/>HA - 3 nós"]
        OBS1["Observability Stack<br/>OpenTelemetry"]
        VAULT1["Cofre de Segredos"]
        APIM["API Management"]
        SQL1["Database HA"]
    end

    subgraph DR["Sítio Secundário (DR)"]
        BROKER2["Event Broker (espelho)"]
        SQL2["Database (réplica)"]
        SAAS2["SaaS (cold standby)"]
    end

    subgraph ONP["On-premise (legado)"]
        SGT["SGT"]
        TOTVS["TOTVS"]
        VICROM["VicRom / Movic"]
    end

    APIM --> APIG1
    APIG1 --> ESB1
    ESB1 --> BROKER1
    ESB1 --> CACHE
    ESB1 --> CONN
    CONN --> SGT
    CONN --> TOTVS
    CONN --> VICROM
    BROKER1 -. replica .-> BROKER2
    SQL1 -. replica .-> SQL2
    SAAS -. failover .-> SAAS2
    ESB1 --> OBS1
    APIG1 --> VAULT1
```
### 4.4 Arquitetura de Segurança (Zero Trust)
```mermaid
flowchart TB
    classDef zone fill:#FFF7E6,stroke:#FFA500,color:#7A4500
    classDef sec fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20

    subgraph PERIM["Borda - Edge"]
        WAF["WAF Corporativo"]:::sec
        DDOS["DDoS Protection"]:::sec
    end

    subgraph EDGE["Zona Externa (DMZ)"]
        APIGW["API Gateway<br/>OAuth2 / OIDC / mTLS"]:::sec
        AS["Authorization Server<br/>OAuth2 / OIDC"]:::sec
    end

    subgraph INT["Zona Interna - East-West"]
        MICROGW["Microgateway (sidecar)"]:::sec
        ESB["iPaaS / Workers"]
        APPS["Sistemas Legados<br/>(SGT, TOTVS, Salesforce)"]
        VAULT["Cofre de Segredos"]:::sec
        SIEM["SIEM / SOC"]:::sec
    end

    USR["Usuario / Sistema"] --> WAF
    WAF --> DDOS --> APIGW
    APIGW <--> AS
    APIGW --> MICROGW
    MICROGW --> ESB
    ESB --> APPS
    ESB --> VAULT
    APIGW --> SIEM
    ESB --> SIEM

    class PERIM,EDGE,INT zone
```
### 4.5 Observabilidade Fim-a-Fim
```mermaid
flowchart LR
    classDef cap fill:#D5E8F0,stroke:#2E75B6
    APPS["APIs / Workers<br/>OpenTelemetry SDK"]:::cap
    COL["OTel Collector"]:::cap
    LOGS["Plataforma de Logs<br/>(estruturados)"]:::cap
    METRICS["Plataforma de Métricas"]:::cap
    TRACES["Plataforma de Traces"]:::cap
    DASH["Dashboards<br/>SLI / SLO"]:::cap
    ALERT["Plataforma de Alertas<br/>SRE on-call"]:::cap
    AUDIT["Audit Trail imutavel<br/>(retencao 5 anos)"]:::cap

    APPS -- OTLP --> COL
    COL --> LOGS
    COL --> METRICS
    COL --> TRACES
    LOGS --> DASH
    METRICS --> DASH
    TRACES --> DASH
    DASH --> ALERT
    LOGS --> AUDIT
```
### 4.6 Pipeline DevSecOps
```mermaid
flowchart LR
    classDef phase fill:#EAF2FA,stroke:#1F3A68
    DEV["Dev<br/>Git Branching - Trunk"]:::phase
    PR["Pull Request<br/>+ Code Review"]:::phase
    BUILD["Build + Unit Tests"]:::phase
    QG["Quality Gate<br/>Análise estática + SAST + SCA"]:::phase
    PKG["Container Image<br/>+ SBOM + Assinatura"]:::phase
    DEPLOY_DEV["Deploy DEV<br/>(IaC)"]:::phase
    IT["Integration Tests<br/>+ Contract Tests"]:::phase
    DEPLOY_HML["Deploy HML"]:::phase
    PERF["Perf Tests + DAST"]:::phase
    DEPLOY_PRD["Deploy PRD<br/>Canary / Blue-Green"]:::phase
    MON["Monitor + Rollback"]:::phase

    DEV --> PR --> BUILD --> QG --> PKG --> DEPLOY_DEV --> IT --> DEPLOY_HML --> PERF --> DEPLOY_PRD --> MON
```

## 5. Detalhamento das Integrações TO-BE

### 5.1 MFT-001-502 — Romaneio
_Origem/Destino: SGT → TOTVS | Volumetria: ~14.000/mês | Criticidade: Alta_

**Pain-points específicos:**
- Dependência de integração de saldo (efeito cascata).
- Regras de negócio embutidas no middleware.
- Tempo de processamento 5–20 min.
- Falta de visibilidade do estado do romaneio.

**Proposta TO-BE:**
- Evento de domínio "RomaneioCriado" publicado pelo SGT via Outbox em Event Broker.
- iPaaS Hexagonal valida, transforma tecnicamente e roteia (sem regra de negócio).
- Idempotência (romaneioId + version) via store distribuída.
- API Gateway com OAuth2 M2M + mTLS + retry exponencial + circuit breaker.
- DLQ governada e painel de reprocesso no Developer Portal.
- SLO alvo: p95 < 90s; 99,5% sem intervenção manual.

**Diagrama de Sequência:**
```mermaid
sequenceDiagram
    autonumber
    participant SGT as SGT (.NET)
    participant GW as API Gateway
    participant ESB as iPaaS Orchestrator
    participant BUS as Event Broker
    participant IDEMP as Idempotency Store
    participant TOTVS as TOTVS Datasul
    participant OBS as Observabilidade

    Note over SGT,OBS: MFT-001-502 - Romaneio<br/>~14.000/mes - target SLA p95 < 90s

    SGT->>BUS: Publica evento "RomaneioCriado"<br/>(AsyncAPI, schema versionado, correlation-id)
    BUS-->>ESB: Entrega evento (consumer group)
    ESB->>IDEMP: Verifica chave idempotencia<br/>(romaneioId + version)
    alt Mensagem ja processada
        IDEMP-->>ESB: HIT - descarta
        ESB-->>OBS: Trace "duplicate" / metrica
    else Novo
        IDEMP-->>ESB: MISS
        ESB->>ESB: Validacao schema + politicas<br/>(Ports & Adapters)
        ESB->>GW: POST /totvs/romaneios (idempotency-key)
        GW->>TOTVS: REST/JSON (mTLS, OAuth2 M2M)
        alt Sucesso
            TOTVS-->>GW: 201 Created
            GW-->>ESB: 201 Created
            ESB->>BUS: Publica "RomaneioIntegrado"
            ESB->>IDEMP: Marca como processado
        else Erro recuperavel
            TOTVS-->>GW: 5xx / timeout
            GW-->>ESB: erro
            ESB->>BUS: Retry com backoff exponencial<br/>(quota: 5 tentativas)
            ESB->>OBS: Alerta proativo se DLQ
        end
    end
    ESB-->>OBS: Trace fim-a-fim + metricas SLI
```

**Diagrama de Estados do Romaneio:**
```mermaid
stateDiagram-v2
    [*] --> Criado: SGT emite evento
    Criado --> EmValidacao: schema + politicas
    EmValidacao --> Enviado: idempotency check OK
    EmValidacao --> Rejeitado: schema invalido / DLQ
    Enviado --> Confirmado: TOTVS 2xx
    Enviado --> EmRetentativa: TOTVS 5xx / timeout
    EmRetentativa --> Confirmado: retry sucesso
    EmRetentativa --> DLQ: esgotou tentativas
    Confirmado --> [*]
    DLQ --> Reprocessado: acao manual via Developer Portal
    Reprocessado --> EmValidacao
    Rejeitado --> [*]
```

### 5.2 MFT-001-510 — Eliminação de Embarque/Romaneio
_Origem/Destino: TOTVS → SGT | Volumetria: ~800/mês | Criticidade: Alta_

**Pain-points específicos:**
- Fluxo compensatório sem orquestrador formal.
- Falta de controle transacional entre TOTVS e SGT.
- Inconsistências possíveis em falha parcial.

**Proposta TO-BE:**
- Saga (orquestração) com compensação reversa.
- Reaproveitamento do correlation-id do romaneio original.
- Idempotência por (romaneioId + ação).
- Audit Trail imutável.
- Notificação automática após retries.
- SLO alvo: p95 < 2 min; 99% sucesso automático.

**Diagrama de Sequência:**
```mermaid
sequenceDiagram
    autonumber
    participant TOTVS as TOTVS Datasul
    participant BUS as Event Broker
    participant ESB as iPaaS Orchestrator
    participant SAGA as Saga Orchestrator
    participant IDEMP as Idempotency Store
    participant GW as API Gateway
    participant SGT as SGT (.NET)
    participant OBS as Observabilidade

    Note over TOTVS,OBS: MFT-001-510 - Eliminacao de Embarque / Romaneio<br/>~800/mes - operacao compensatoria

    TOTVS->>BUS: Publica "EmbarqueEliminado"<br/>(correlation-id reaproveitado)
    BUS-->>ESB: Entrega evento
    ESB->>IDEMP: Idempotencia
    ESB->>SAGA: Inicia Saga de Compensacao
    SAGA->>GW: PATCH /sgt/romaneios/{id} (status=cancelado)
    GW->>SGT: REST (OAuth2 + mTLS)
    alt Sucesso
        SGT-->>GW: 200 OK
        GW-->>SAGA: 200 OK
        SAGA->>BUS: Publica "RomaneioCompensado"
        SAGA->>OBS: Encerra trace
    else Falha
        SGT-->>GW: 4xx/5xx
        GW-->>SAGA: erro
        SAGA->>BUS: Compensacao reversa (rollback)
        SAGA->>OBS: Alerta - acao manual via Developer Portal
    end
```

### 5.3 MFT-001-513 — Atualização de NF-e
_Origem/Destino: TOTVS → SGT | Volumetria: ~12.000/mês | Criticidade: Alta_

**Pain-points específicos:**
- Sensibilidade a duplicidade.
- Ausência de idempotência nativa.
- Lentidão por consultas e transformações.

**Proposta TO-BE:**
- Idempotency-key = chave NF-e (44 dígitos) + hash payload.
- Read Model em CQRS + cache distribuído.
- Eventos imutáveis e versionados.
- Validação rígida de schema com DLQ específica.
- SLO alvo: p95 < 30s; zero duplicidade.

**Diagrama de Sequência:**
```mermaid
sequenceDiagram
    autonumber
    participant TOTVS as TOTVS Datasul
    participant BUS as Event Broker
    participant ESB as iPaaS Orchestrator
    participant IDEMP as Idempotency Store
    participant GW as API Gateway
    participant SGT as SGT (.NET)
    participant CACHE as Cache CQRS
    participant OBS as Observabilidade

    Note over TOTVS,OBS: MFT-001-513 - Atualizacao de NF-e<br/>~12.000/mes - alta sensibilidade a duplicidade

    TOTVS->>BUS: Evento "NFeAtualizada" (idempotency-key=chave-NFe)
    BUS-->>ESB: Entrega evento
    ESB->>IDEMP: Verifica chave-NFe + hash payload
    alt Duplicidade detectada
        IDEMP-->>ESB: HIT - descarta silencioso
        ESB->>OBS: Metrica "duplicate-NFe"
    else Atualizacao valida
        IDEMP-->>ESB: MISS
        ESB->>GW: PUT /sgt/nfe/{chave}
        GW->>SGT: REST + OAuth2
        SGT-->>GW: 200 OK
        GW-->>ESB: 200 OK
        ESB->>CACHE: Invalida cache de NF-e (read model CQRS)
        ESB->>IDEMP: Marca como processado
        ESB->>BUS: Publica "NFeSincronizada"
    end
    ESB-->>OBS: Trace + SLI
```

### 5.4 MFT-001-507 — Cancelamento de NF-e
_Origem/Destino: TOTVS → SGT | Volumetria: ~80/mês | Criticidade: Crítica (regulatória)_

**Pain-points específicos:**
- Impacto regulatório direto.
- Necessidade de ordem por chave (FIFO).
- Falta de trilha de auditoria robusta.
- Risco de efeitos colaterais em cascata.

**Proposta TO-BE:**
- Particionamento FIFO por chave-NFe.
- Saga de cancelamento + auditoria imutável.
- Escalonamento humano automático em falha (P1).
- Retenção ≥ 5 anos (compliance fiscal).
- SLO alvo: p95 < 60s; zero perda.

**Diagrama de Sequência:**
```mermaid
sequenceDiagram
    autonumber
    participant TOTVS as TOTVS Datasul
    participant BUS as Event Broker (FIFO partition)
    participant ESB as iPaaS Orchestrator
    participant SAGA as Saga Orchestrator
    participant GW as API Gateway
    participant SGT as SGT (.NET)
    participant OBS as Observabilidade
    participant AUDIT as Audit Trail (imutavel)

    Note over TOTVS,OBS: MFT-001-507 - Cancelamento de NF-e<br/>~80/mes - criticidade fiscal e regulatoria

    TOTVS->>BUS: Evento "NFeCancelada" (FIFO por chave-NFe)
    BUS-->>ESB: Entrega ordenada
    ESB->>SAGA: Inicia Saga de Cancelamento
    SAGA->>GW: POST /sgt/nfe/{chave}/cancelamento
    GW->>SGT: REST + OAuth2 + mTLS
    alt Sucesso
        SGT-->>GW: 200 OK + protocolo
        GW-->>SAGA: 200 OK
        SAGA->>AUDIT: Grava trilha imutavel (hash + timestamp)
        SAGA->>BUS: Publica "NFeCanceladaSincronizada"
        SAGA->>OBS: Encerra trace
    else Erro
        SGT-->>GW: erro
        GW-->>SAGA: erro
        SAGA->>BUS: Compensacao + escalonamento humano
        SAGA->>OBS: Alerta P1
    end
```

### 5.5 MRE-002-001 — Criação de RI
_Origem/Destino: Salesforce → SGT | Volumetria: Em implantação | Criticidade: Média_

**Pain-points específicos:**
- Contrato e ownership em consolidação.
- Necessidade de near-real-time.
- Risco de duplicidade em reprocesso manual.

**Proposta TO-BE:**
- Platform Event do Salesforce recebido no API Gateway com HMAC.
- Idempotência por external-id Salesforce.
- Encaminhamento ao SGT via REST OAuth2.
- Back-reference sgt-ri-id ao Salesforce.
- Contrato OpenAPI no Developer Portal.
- SLO alvo: p95 < 5s.

**Diagrama de Sequência:**
```mermaid
sequenceDiagram
    autonumber
    participant SF as Salesforce
    participant PE as Platform Event SF
    participant GW as API Gateway
    participant ESB as iPaaS Orchestrator
    participant IDEMP as Idempotency Store
    participant SGT as SGT
    participant OBS as Observabilidade

    Note over SF,OBS: MRE-002-001 - Criacao de RI<br/>Near-real-time desejado

    SF->>PE: Dispara Platform Event "RICriada"
    PE->>GW: Webhook HTTPS (assinatura HMAC)
    GW->>ESB: Encaminha (OAuth2 M2M)
    ESB->>IDEMP: Idempotency (ri-external-id)
    alt Nova
        IDEMP-->>ESB: MISS
        ESB->>GW: POST /sgt/ri
        GW->>SGT: REST + OAuth2
        SGT-->>GW: 201 Created (sgt-ri-id)
        GW-->>ESB: 201
        ESB->>GW: PATCH /salesforce/ri/{id} (com sgt-ri-id)
        GW->>SF: REST (back-reference)
        ESB->>IDEMP: marca processado
    else Duplicidade
        IDEMP-->>ESB: HIT
        ESB->>OBS: metrica duplicate
    end
    ESB-->>OBS: trace fim-a-fim
```

### 5.6 MRE-002-002 — Atualização de RI
_Origem/Destino: SGT → Salesforce | Volumetria: Em implantação | Criticidade: Média_

**Pain-points específicos:**
- Bidirecionalidade com risco de race condition.
- Ausência de versionamento de estado.
- Consistência eventual necessária com janela curta.

**Proposta TO-BE:**
- Outbox no SGT (publicação atômica).
- Versão monotônica por RI; descarta eventos antigos.
- Idempotência (ri-id + version).
- Reconciliação noturna de proteção.
- SLO alvo: p95 < 10s; convergência < 5 min.

**Diagrama de Sequência:**
```mermaid
sequenceDiagram
    autonumber
    participant SGT as SGT
    participant BUS as Event Broker
    participant ESB as iPaaS Orchestrator
    participant IDEMP as Idempotency Store
    participant GW as API Gateway
    participant SF as Salesforce
    participant OBS as Observabilidade

    Note over SGT,OBS: MRE-002-002 - Atualizacao de RI<br/>Bidirecional via Outbox Pattern

    SGT->>BUS: Outbox "RIAtualizada" (versao incremental)
    BUS-->>ESB: Consome evento
    ESB->>IDEMP: Verifica ri-id + version
    alt Versao maior
        IDEMP-->>ESB: MISS
        ESB->>GW: PATCH /salesforce/ri/{id}
        GW->>SF: REST OAuth2
        SF-->>GW: 200 OK
        GW-->>ESB: 200 OK
        ESB->>IDEMP: marca processado
    else Versao antiga ou igual
        IDEMP-->>ESB: HIT
        ESB->>OBS: descarta evento obsoleto
    end
    ESB-->>OBS: trace + sli
```

## 6. Plataforma e Componentes Compartilhados
- **API Gateway / Microgateway:** OAuth2/OIDC, rate limit, mTLS, políticas como código.
- **iPaaS:** Hexagonal, workers stateless, Saga/Outbox/CQRS/Idempotency/ACL.
- **Event Broker:** HA com replicação; FIFO por chave quando aplicável; DLQ.
- **Schema Registry + Developer Portal:** OpenAPI + AsyncAPI, compatibilidade obrigatória.
- **Observabilidade:** OpenTelemetry, dashboards SLI/SLO, alertas proativos.
- **Segurança:** Authorization Server corporativo, cofre de segredos, WAF, SIEM, mTLS east-west, AI Gateway.
- **DevSecOps:** Esteira CI/CD, análise estática, SAST/SCA/DAST, IaC, imagens assinadas.

### 6.1 Alta Disponibilidade e Disaster Recovery
| Aspecto | Alvo TO-BE |
|---|---|
| RTO | ≤ 1 hora (críticas) |
| RPO | ≤ 5 minutos |
| HA primário | Multi-zona no provedor primário (3 zonas) |
| DR secundário | Cluster cold-standby |
| Failover | DNS health-check + roteamento global + IaC |
| Teste DR | Game day trimestral |

## 7. Governança, Operação e Documentação
### 7.1 Ciclo de Vida de APIs e Integrações
| Etapa | Entregável | Responsável | Aprovação |
|---|---|---|---|
| Design | OpenAPI/AsyncAPI + ADR | Tech Lead da integração | Arquitetura Corporativa |
| Build | Código + Testes + IaC | Squad / Fábrica | Tech Lead |
| Quality Gate | Análise estática, SAST, SCA, Contract Tests | Squad | Arquitetura |
| Deploy | Pipeline automatizado | Squad / SRE | Tech Lead |
| Operação | Dashboards, alertas, runbooks | SRE | Arquitetura |
| Decommission | Plano + sunset 90 dias | Tech Lead | Arquitetura + Negócio |

## 8. KPIs e Métricas de Sucesso
| KPI | AS-IS | Meta TO-BE | Como medir |
|---|---|---|---|
| Latência fim-a-fim Romaneio (p95) | 5–20 min | < 90s | Trace OpenTelemetry |
| Duplicidade NF-e | Existe (não medida) | 0% | Métrica idempotência |
| DLQ mensal | Não consolidada | < 0,1% | Painel do broker |
| MTTD | Horas (reativo) | < 5 min | Plataforma de alertas |
| MTTR | Horas | < 30 min | On-call SRE |
| Cobertura de testes | Baixa/isolada | ≥ 70% | Quality gate |
| % integrações com OpenAPI/AsyncAPI | Baixo | 100% novas | Developer Portal |
| % credenciais em cofre | Parcial | 100% | Auditoria |
| RTO/RPO | Não formalizado | ≤ 1h / ≤ 5min | Game day |

## 9. Riscos e Mitigações
| Risco | Impacto | Probabilidade | Mitigação |
|---|---|---|---|
| Dependência forte de TOTVS/SGT | Alto | Alta | ACL no iPaaS + adaptadores versionados; negociação formal; SLA fornecedor. |
| Resistência a abandonar middleware atual | Alto | Média | Strangler Fig, capacitação, quick wins. |
| Falhas em fechamento na transição | Alto | Média | Virada fora de fechamento; rollback; canary. |
| Volume real > capacidade | Médio | Média | Provas de carga; autoscaling; observabilidade preditiva. |
| Knowledge silos | Alto | Alta | Documentação viva, ADRs, pair programming. |
| Vazamento em legados | Alto | Média | Microgateway, mTLS, mascaramento, classificação. |
| DR indisponível | Crítico | Baixa | Game day trimestral; dry-run anual. |

## 10. Glossário
| Termo | Definição |
|---|---|
| ACL | Anti-Corruption Layer. |
| ADR | Architecture Decision Record. |
| AsyncAPI | Especificação aberta para APIs orientadas a eventos. |
| Backoff exponencial | Intervalos de retentativa que dobram a cada tentativa. |
| Circuit Breaker | Padrão de resiliência. |
| CQRS | Command-Query Responsibility Segregation. |
| DLQ | Dead-Letter Queue. |
| EDA | Event-Driven Architecture. |
| HMAC | Hash-based Message Authentication Code. |
| Idempotency-key | Chave única para evitar reprocessar a mesma operação. |
| iPaaS | Integration Platform as a Service. |
| OpenAPI | Especificação aberta para APIs HTTP. |
| OpenTelemetry | Padrão aberto de observabilidade. |
| Outbox Pattern | Publicação atômica de eventos junto com a transação. |
| Ports & Adapters | Estilo arquitetural Hexagonal. |
| RTO / RPO | Tempos de recuperação e de perda de dados. |
| Saga | Padrão de transação distribuída com compensação. |
| SLI / SLO | Service Level Indicator / Objective. |
| Strangler Fig | Modernização incremental do legado. |
| Zero Trust | Modelo de segurança que nunca confia, sempre verifica. |

## 11. Notas para Publicação na Wiki
- Copie os blocos entre ```mermaid``` integralmente para a página da wiki.
- Garanta que o renderizador Mermaid esteja habilitado (≥ 9.x).
- Para C4Context, pode ser necessário plugin C4-PlantUML.
- Os diagramas seguem o padrão C4 Model (níveis 1 e 2), Sequence, State e Deployment.
