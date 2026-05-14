# Modernização das Integrações Críticas — Proposta de Arquitetura TO-BE

## 1. Por que esta proposta existe

A operação de faturamento e expedição da Vicunha hoje depende de um conjunto de integrações que cresceu organicamente ao longo de mais de duas décadas. O resultado é uma cadeia de sistemas onde **uma falha em qualquer elo pode interromper o faturamento do dia**, com efeito multiplicado nos períodos de fechamento mensal.

Durante o levantamento AS-IS foram identificados cinco sintomas estruturais:

1. **Lentidão sistêmica** — um romaneio simples leva de 5 a 20 minutos para percorrer toda a cadeia.
2. **Acoplamento crítico** — uma falha trava toda a cadeia (efeito dominó), inclusive faturamento.
3. **Regras de negócio espalhadas no middleware** — manutenções caras, lentas e arriscadas.
4. **Visibilidade fragmentada** — incidentes só são percebidos quando o usuário liga reclamando.
5. **Segurança e governança imaturas** — credenciais hardcoded, tráfego interno sem criptografia, ausência de catálogo de APIs e de DR formal.

Esta proposta apresenta uma **arquitetura TO-BE evolutiva** — sem big bang, sem disruptura abrupta do legado — capaz de resolver os cinco sintomas e, ao mesmo tempo, preparar a Vicunha para crescer em volume, em canais e em parcerias digitais.

---

## 2. Recomendação ao comitê (TL;DR)

> **Aprovar a modernização das 6 integrações críticas adotando a arquitetura TO-BE proposta**, fundamentada em três pilares: **(i)** Plataforma de Integração Moderna (API-First + Orientação a Eventos), **(ii)** Segurança Zero Trust com governança formal de APIs e **(iii)** Observabilidade fim-a-fim com SLOs declarados.

A modernização é incremental, prioriza integrações de maior risco operacional e mantém o legado funcionando até a virada final de cada fluxo (padrão *Strangler Fig*). O impacto esperado é descrito na seção 8.

---

## 3. Escopo: as 6 integrações tratadas

| ID | Nome | Origem → Destino | Volumetria | Criticidade |
|---|---|---|---|---|
| MFT-001-502 | Romaneio | SGT → TOTVS | ~14.000/mês | Alta — pico no fechamento |
| MFT-001-510 | Eliminação de Embarque/Romaneio | TOTVS → SGT | ~800/mês | Alta — operação compensatória |
| MFT-001-513 | Atualização de NF-e | TOTVS → SGT | ~12.000/mês | Alta — impacto fiscal |
| MFT-001-507 | Cancelamento de NF-e | TOTVS → SGT | ~80/mês | **Crítica — regulatória** |
| MRE-002-001 | Criação de RI | Salesforce → SGT | Em implantação | Média |
| MRE-002-002 | Atualização de RI | SGT → Salesforce | Em implantação | Média |

Estas 6 integrações concentram o maior **impacto operacional, fiscal e regulatório** do ecossistema. Resolvê-las primeiro entrega valor rápido e cria o padrão arquitetural que será reusado nas demais.

---

## 4. A visão TO-BE em uma página

A proposta substitui as integrações ponto-a-ponto atuais por uma **Modern Integration Platform (MIP)** — um núcleo único, em modelo SaaS, que provê: API Gateway, iPaaS, Event Broker, Cofre de Segredos, Observabilidade unificada e Developer Portal.

```mermaid
flowchart TB
    classDef boundary fill:#EAF2FA,stroke:#1F3A68,stroke-width:1px,color:#1F3A68
    classDef sys fill:#FFFFFF,stroke:#1F3A68,stroke-width:1px,color:#1F3A68
    classDef ext fill:#F5F5F5,stroke:#999,stroke-dasharray:4 2,color:#333
    classDef plat fill:#D5E8F0,stroke:#2E75B6,color:#1F3A68
    classDef person fill:#FFE8B0,stroke:#B07A00,color:#3A2A00

    ADM["ADM Vendas"]:::person
    ATEC["ASSIST. TÉCNICA /<br/>REPRESENTANTES"]:::person

    subgraph MIP["Modern Integration Platform (TO-BE)"]
        direction TB
        APIGW["API Gateway<br/>OAuth2 - mTLS"]:::plat
        ESB["iPaaS / Orchestrator<br/>Hexagonal"]:::plat
        BUS["Event Broker<br/>DLQ - Retry"]:::plat
        OBS["Observabilidade<br/>OpenTelemetry"]:::plat
        VAULT["Cofre de Segredos"]:::plat
        DEVPORTAL["Developer Portal<br/>OpenAPI - AsyncAPI"]:::plat
    end

    SGT["SGT"]:::sys
    TOTVS["TOTVS Datasul"]:::sys
    SF["Salesforce"]:::sys

    ADM --> SGT
    ADM --> TOTVS
    ATEC --> SF

    SGT <--> MIP
    TOTVS <--> MIP
    SF <--> MIP

    class MIP boundary
```

**O que muda na prática:**

- Cada sistema passa a falar com a **plataforma**, não com outro sistema diretamente.
- Comunicações assíncronas trafegam por um **broker de eventos**, não mais em tabelas relacionais.
- Toda integração tem **contrato (OpenAPI/AsyncAPI) versionado e publicado** antes do desenvolvimento.
- A plataforma garante **resiliência, segurança e observabilidade** de forma padronizada — não precisa ser reimplementado por integração.

---

## 5. Os três pilares da proposta

### Pilar 1 — Modern Integration Platform (API-First + Orientação a Eventos)

A integração deixa de ser feita "dentro" do middleware e passa a ser **um contrato formal** entre sistemas:

- **Síncrono:** APIs REST descritas em OpenAPI 3.1, expostas via API Gateway com OAuth2 e rate limiting.
- **Assíncrono:** Eventos de domínio descritos em AsyncAPI 2.x, publicados em Event Broker corporativo com Dead-Letter Queue e retry com backoff exponencial.
- **Padrões obrigatórios:** Idempotência, Saga (para fluxos compensatórios), Outbox (para publicação atômica de eventos), CQRS + cache para leituras de alto volume.

**Resultado esperado:** o tempo médio de processamento de um romaneio cai de 5–20 minutos para **menos de 90 segundos (p95)**, e eliminamos duplicidade em atualização de NF-e.

### Pilar 2 — Segurança Zero Trust e Governança Formal

A segurança deixa de depender só do perímetro de rede:

- **Identidade centralizada** em Authorization Server corporativo (OAuth2/OIDC).
- **mTLS east-west** — todo tráfego interno é criptografado.
- **Cofre de Segredos** — credenciais nunca mais em arquivo de configuração ou em código.
- **WAF na borda** + SIEM integrado para análise comportamental.
- **Catálogo de APIs (Developer Portal)** com ADRs, ciclo de vida formal e versionamento N-2.

**Resultado esperado:** eliminação de credenciais hardcoded (100% em cofre), eliminação de tráfego interno em texto plano e rastreabilidade individualizada de cada chamada.

### Pilar 3 — Observabilidade Fim-a-Fim e Operação SRE

A "colcha de retalhos" atual é substituída por:

- **OpenTelemetry** como padrão para logs, métricas e traces.
- **Correlation-id** propagado em cada hop — permite seguir um romaneio do SGT ao TOTVS em uma única tela.
- **SLI/SLO formalizados** por integração, com error budget.
- **Alertas proativos** (não mais reativos) e runbooks padronizados.

**Resultado esperado:** o tempo médio para detectar um incidente cai de horas para menos de 5 minutos; o MTTR cai de horas para menos de 30 minutos.

---

## 6. Como cada integração é resolvida

Para cada uma das 6 integrações, a tabela abaixo resume **o problema atual**, **o padrão arquitetural aplicado** e **o ganho esperado**:

| Integração | Problema-chave hoje | Padrão TO-BE | Ganho |
|---|---|---|---|
| **MFT-001-502 Romaneio** | Lentidão (5–20 min), regras de negócio no middleware, efeito dominó | Evento de domínio + Outbox + Idempotência + Circuit Breaker | p95 < 90s; sem trava em fechamento |
| **MFT-001-510 Eliminação** | Rollback lógico sem orquestrador → inconsistências | Saga com compensação reversa + Audit Trail imutável | 99% de compensações automáticas; consistência garantida |
| **MFT-001-513 Atualização NF-e** | Duplicidade em reprocessos; lentidão | Idempotency-key por chave NF-e + CQRS + cache | Zero duplicidade; p95 < 30s |
| **MFT-001-507 Cancelamento NF-e** | Sem garantia de ordem, sem trilha fiscal robusta | FIFO por chave + Saga + Audit imutável + escalonamento humano | Trilha 100% auditável (retenção 5 anos) |
| **MRE-002-001 Criação de RI** | Contrato em consolidação, risco de duplicidade | Webhook com HMAC + Idempotência + back-reference | Near-real-time (p95 < 5s) |
| **MRE-002-002 Atualização de RI** | Bidirecional, sem versionamento | Outbox + versão monotônica + reconciliação noturna | Convergência total em ≤ 5 min |

Cada integração tem, no documento técnico anexo, **diagramas de sequência detalhados, requisitos não-funcionais formalizados e plano de migração**.

---

## 7. Estratégia de implantação — sem disrupção

A migração segue o padrão **Strangler Fig**: cada integração é refeita em paralelo ao legado, validada em canary (volume controlado) e, somente quando provada estável, recebe 100% do tráfego. Janelas de virada são posicionadas **fora dos períodos de fechamento mensal**.

### Sequência sugerida

1. **Fundação primeiro:** API Gateway, Cofre de Segredos, Observabilidade e esteira CI/CD — sem isso, modernizar qualquer integração é construir sobre areia.
2. **Faturamento — estabilização:** Romaneio e Eliminação, que são os fluxos de maior volume e maior dor operacional.
3. **Faturamento — fiscal:** Atualização e Cancelamento de NF-e, junto com DR/HA e CQRS+cache.
4. **RI:** Criação e Atualização de RI, com contratos formais publicados no Developer Portal.
5. **Governança avançada:** Developer Portal completo, hardening de segurança, política formal de IA.

Esta sequência prioriza **redução de risco operacional primeiro**, depois **compliance fiscal**, depois **experiência de atendimento** (RI), depois **maturidade institucional**.

---

## 8. Benefícios esperados (KPIs)

| Indicador | Hoje (AS-IS) | Alvo (TO-BE) | Como será medido |
|---|---|---|---|
| Latência fim-a-fim Romaneio (p95) | 5–20 minutos | **< 90 segundos** | Trace OpenTelemetry |
| Duplicidade em atualização de NF-e | Existente (não medida) | **0%** | Métrica de idempotência |
| Mensagens em DLQ (mensal) | Não consolidada | **< 0,1% do volume** | Painel do broker |
| Tempo médio de detecção de incidente (MTTD) | Reativo (horas) | **< 5 minutos** | Plataforma de alertas |
| Tempo médio de recuperação (MTTR) | Manual (horas) | **< 30 minutos** | On-call SRE |
| Cobertura de testes automatizados | Baixa / isolada | **≥ 70%** | Quality gate |
| % integrações com contrato formal (OpenAPI/AsyncAPI) | Baixo | **100% das novas** | Developer Portal |
| % credenciais em cofre corporativo | Parcial | **100%** | Auditoria |
| RTO / RPO formalizados | Não formalizado | **≤ 1h / ≤ 5min (críticas)** | Game day trimestral |

### Benefícios de negócio (não-funcionais)

- **Faturamento previsível em fechamento** — sem mais "torcer para o sistema aguentar".
- **Redução da dependência de fornecedores e fábricas de software** — conhecimento volta para dentro de casa, documentado em ADRs e diagramas C4.
- **Capacidade de evoluir partes do negócio sem mexer no todo** — autonomia por domínio.
- **Compliance fiscal e regulatório robusto** — trilha de auditoria imutável em cancelamentos.
- **Tempo-de-mercado menor para novos canais digitais** — API-First abre a porta para parceiros, marketplaces e B2B digital.

---

## 9. Riscos principais e como mitigamos

| Risco | Probabilidade | Mitigação |
|---|---|---|
| Dependência forte de TOTVS/SGT para mudanças contratuais | Alta | Anti-Corruption Layer no iPaaS; negociação formal com fornecedores; adaptadores versionados |
| Resistência cultural a abandonar o middleware atual | Média | Strangler Fig (coexistência), capacitação interna, vitórias rápidas em fases iniciais |
| Falhas durante a virada em período de fechamento | Média | Janelas de virada fora do fechamento; rollback automatizado; canary em volume controlado |
| Volume real superar a capacidade dimensionada | Média | Provas de carga em homologação; autoscaling; observabilidade preditiva |
| Conhecimento concentrado em pessoas-chave (silos) | Alta | Documentação viva (C4 + ADRs) no Developer Portal; pair programming; rotação de squads |
| Vazamento de dados sensíveis em sistemas legados | Média | Microgateway interno, mTLS, mascaramento em logs, classificação de dados |
| DR indisponível no momento crítico | Baixa | Game day trimestral; dry-run anual completo; métricas RTO/RPO verificadas |

Nenhum dos riscos é crítico sem mitigação. O risco residual após mitigação é **substancialmente menor que o risco de manter o cenário atual**.

---

## 10. O que NÃO está no escopo desta proposta

Para evitar confusão de escopo no comitê, registramos explicitamente o que fica fora:

- Substituição dos sistemas de origem/destino (SGT, TOTVS Datasul, Salesforce permanecem).
- Modernização das demais ~34 integrações do ecossistema — elas serão tratadas em ondas subsequentes, **reusando** o padrão e a plataforma estabelecidos pelas 6 integrações deste escopo.
- Mudança de fornecedor de ERP, CRM ou sistema comercial.
- Reestruturação organizacional ampla — apenas o ciclo de vida de APIs (RACI) é formalizado.

---

## 11. Pedidos do Comitê para destravar

Para que a equipe inicie a Wave 0 (Fundação) com tração, solicitamos ao comitê:

1. **Aprovação formal** da arquitetura TO-BE e da estratégia evolutiva (Strangler Fig).
2. **Patrocínio executivo** para a remoção do EAI-Fila como middleware de regras de negócio — o middleware passa a ser apenas roteamento e transformação técnica.
3. **Mandato para formalizar SLOs** com as áreas de negócio (Comercial, Fiscal, Atendimento) — o comitê precisa endossar publicamente as metas declaradas na seção 8.
4. **Autorização para criar um Developer Portal corporativo** como fonte única de verdade de APIs e eventos.
5. **Comprometimento de janelas técnicas** fora do fechamento mensal para as viradas das integrações críticas (uma janela por integração).
6. **Aprovação do investimento em CI/CD e IaC** estendido aos sistemas legados que serão tocados — sem esteira não há velocidade segura.

---

## 12. Próximos passos imediatos (caso a proposta seja aprovada)

| Quando | O quê | Responsável |
|---|---|---|
| Semana 1–2 | Workshop de kickoff e formalização dos SLOs com áreas de negócio | Arquitetura + Negócio |
| Semana 3–4 | Setup da Wave 0 — API Gateway, Cofre, Observabilidade, esteira CI/CD | Arquitetura + SRE |
| Semana 5–8 | Definição de contratos (OpenAPI/AsyncAPI) das 2 primeiras integrações no Developer Portal | Squads de Faturamento |
| Mês 3–5 | Construção e canary de MFT-001-502 (Romaneio) e MFT-001-510 (Eliminação) | Squads de Faturamento + SRE |
| Mês 6 | Revisão formal de resultados com o comitê + decisão de seguir para Wave 2 | Comitê |

---

## 13. Documentação complementar

Para o aprofundamento técnico, o comitê pode consultar o documento técnico completo, que inclui:

- Diagramas C4 (Contexto, Container, Deployment).
- Diagramas de sequência detalhados de cada uma das 6 integrações.
- Diagrama de estados do Romaneio.
- Arquitetura de Segurança Zero Trust.
- Arquitetura de Observabilidade fim-a-fim.
- Pipeline DevSecOps detalhado.
- Requisitos não-funcionais por integração.
- Glossário arquitetural.

**Documento técnico:** `Vicunha - Arquitetura TO-BE - Integrações Críticas.md` (versão .docx também disponível).

---

## 14. Conclusão

A Vicunha tem hoje um ecossistema de integrações que **funciona, mas opera no limite**. Cada fechamento mensal é uma operação de risco; cada novo canal digital encontra fricção desproporcional para entrar.

A arquitetura TO-BE proposta **não é um projeto de TI** — é uma **alavanca de negócio**: torna o faturamento previsível, reduz a dependência de fornecedores, abre a porta para integrações B2B modernas e devolve a autonomia para os times de domínio. Tudo isso de forma **incremental, controlada e reversível em cada etapa**.

A recomendação é clara: **aprovar a proposta** e iniciar pela Wave 0 (Fundação) imediatamente, para que os primeiros resultados de Faturamento já estejam em produção dentro do próximo ciclo trimestral.
