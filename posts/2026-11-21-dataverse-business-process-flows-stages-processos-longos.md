---
title: "Dataverse: business process flows e stages em processos longos"
description: "Como modelar business process flows no Dataverse para processos de várias etapas sem travar a operação: stages, branching, a tabela de instância e os limites reais."
date: '2026-11-21 20:00:25'
---
Processos de negócio que atravessam várias etapas — onboarding de cliente, aprovação de crédito, abertura de chamado com SLA — costumam viver espalhados em campos soltos, status codes e lógica de fluxo duplicada. O **business process flow (BPF)** do Dataverse existe justamente para dar um esqueleto visual e um controle de estado a esses processos, mas é um recurso frequentemente mal compreendido: muita gente o trata como simples barra decorativa no topo do formulário e ignora que, por baixo, ele é uma tabela de verdade com dados, segurança e limites próprios.

**O que um BPF realmente é por baixo**

Quando você ativa um business process flow, o Dataverse cria uma tabela de instância dedicada para aquele processo (uma entidade própria, não uma coluna na tabela de negócio). Cada registro que entra no fluxo ganha uma linha nessa tabela de instância, que guarda o stage ativo, os timestamps de entrada em cada etapa e o vínculo com o registro principal. Isso tem consequências práticas:

* O stage atual **não** é uma coluna simples da sua tabela — consultá-lo exige ir à tabela de instância do BPF.
* A instância do BPF tem **ownership e security role próprios**. Um usuário pode ver o registro de negócio mas não a barra do processo se não tiver privilégio na entidade do BPF.
* Um mesmo registro pode ter **mais de uma instância de BPF** (processos concorrentes), e o usuário pode alternar entre eles — o que muda qual barra aparece no formulário.

**Stages, steps e o que cada camada controla**

Um BPF se organiza em *stages* (as bolinhas da barra) e, dentro de cada stage, *steps* (campos a preencher). A diferença crítica é:

* **Stage obrigatório** só impede o avanço se você marcar os steps como *required*. Sem isso, a barra é puramente visual e não garante nada.
* Steps podem apontar para campos de **tabelas diferentes** dentro do mesmo fluxo — um BPF pode cruzar até cinco entidades conectadas por relacionamento, o que permite modelar um processo que vai de Lead para Opportunity, por exemplo.
* Avançar de stage é um evento: você pode disparar lógica no `OnStageChange`/`OnStageSelected` via client scripting, ou reagir à mudança do campo de stage ativo em um plugin/flow no servidor.

**Branching: condição, não código**

BPFs suportam *branching* condicional — o próximo stage depende do valor de um campo. Isso cobre bifurcações como "se valor > X, passa por aprovação de diretoria". Os limites valem conhecer antes de desenhar: o branching é avaliado por regras declarativas (até certa profundidade de condições), não é Turing-completo, e ramos que reconvergem precisam ser modelados com cuidado para não duplicar stages. Quando a lógica de decisão vira uma árvore complexa com muitos cruzamentos, isso é sinal de que a regra pertence a um plugin ou a um flow, e o BPF deve ficar com a representação macro do processo.

**Os limites reais que mordem em produção**

* **Número de BPFs ativos por entidade e por organização** é limitado — não saia criando um fluxo para cada variação; prefira branching dentro de um fluxo bem desenhado.
* **Stages por processo e steps por stage** têm teto. Processos com dezenas de etapas são um indício de que você está tentando usar o BPF como motor de workflow, e não como mapa de estado.
* A tabela de instância **cresce indefinidamente** se você nunca limpa processos concluídos ou abandonados. Em volume alto, isso vira carga morta que afeta backup e consultas.
* **Segurança**: esquecer de conceder privilégio na entidade do BPF faz a barra sumir silenciosamente para alguns perfis — um clássico de chamado difícil de diagnosticar.
* O BPF **não substitui validação de servidor**. Como os steps required só agem na UI, qualquer gravação via API, flow ou importação ignora a regra. Regras que não podem ser violadas têm que estar em plugin no servidor.

**Quando usar BPF e quando não usar**

Use business process flow quando o valor está em **guiar pessoas** por um processo padronizado em um model-driven app, dar visibilidade do estágio atual, medir tempo por etapa (os timestamps da instância alimentam relatórios de duração de ciclo) e orquestrar preenchimento progressivo de dados espalhados por entidades relacionadas.

Não use BPF como motor de automação sem interação humana — para isso há Power Automate e plugins. Não use quando o processo é majoritariamente sistêmico (ingestão, integração, batch), nem quando a barra visual não agrega nada ao usuário final. E lembre: o estado canônico que outros sistemas vão consultar normalmente deve ser uma **status reason/choice na sua própria tabela**, mantida em sincronia com o stage por lógica de servidor — depender da tabela de instância do BPF como fonte de verdade para integração é frágil.

**Roteiro curto de decisão**

1. O processo tem etapas que uma pessoa percorre em um model-driven app? Se não, provavelmente é flow/plugin, não BPF.
2. Você precisa medir tempo por etapa? BPF entrega isso de graça pelos timestamps.
3. A regra de avanço pode ser violada por API/import? Então ela precisa estar em plugin, não só nos steps required.
4. A lógica de decisão virou árvore complexa? Simplifique o BPF e empurre a decisão para o servidor.
5. Vai crescer em volume? Planeje limpeza das instâncias concluídas.

Modelar processos longos com clareza — separando o que é mapa visual, o que é regra inviolável e o que é automação de bastidor — é o tipo de decisão de arquitetura que evita retrabalho caro meses depois. Se a sua empresa está estruturando processos de negócio sobre Dataverse e Dynamics 365, os times de consultoria e os planos de suporte da Dynamic Soluções ajudam a desenhar esse equilíbrio desde o início, em vez de remendar depois.



Business processes that span several steps — customer onboarding, credit approval, ticket handling with SLAs — tend to end up scattered across loose fields, status codes and duplicated flow logic. The Dataverse **business process flow (BPF)** exists precisely to give those processes a visual skeleton and state control, but it is a frequently misunderstood feature: many people treat it as a decorative bar at the top of the form and ignore that, underneath, it is a real table with its own data, security and limits.

**What a BPF actually is under the hood**

When you activate a business process flow, Dataverse creates a dedicated instance table for that process (its own entity, not a column on the business table). Each record that enters the flow gets a row in this instance table, which stores the active stage, the entry timestamps for each step and the link to the main record. This has practical consequences:

* The current stage is **not** a simple column on your table — querying it means going to the BPF instance table.
* The BPF instance has its **own ownership and security role**. A user may see the business record but not the process bar if they lack privilege on the BPF entity.
* A single record can have **more than one BPF instance** (concurrent processes), and the user can switch between them — which changes which bar appears on the form.

**Stages, steps and what each layer controls**

A BPF is organized into *stages* (the dots on the bar) and, within each stage, *steps* (fields to fill). The critical distinction is:

* A **required stage** only blocks advancement if you mark the steps as *required*. Without that, the bar is purely visual and guarantees nothing.
* Steps can point to fields on **different tables** within the same flow — a BPF can span up to five related entities, which lets you model a process that goes from Lead to Opportunity, for instance.
* Advancing a stage is an event: you can trigger logic on `OnStageChange`/`OnStageSelected` via client scripting, or react to the active-stage field change in a server-side plugin/flow.

**Branching: condition, not code**

BPFs support conditional *branching* — the next stage depends on a field value. This covers forks such as "if value > X, route through director approval." The limits are worth knowing before you design: branching is evaluated by declarative rules (up to a certain condition depth), it is not Turing-complete, and branches that reconverge must be modeled carefully to avoid duplicating stages. When decision logic turns into a complex tree with many crossings, that's a signal the rule belongs in a plugin or a flow, and the BPF should keep only the macro representation of the process.

**The real limits that bite in production**

* **The number of active BPFs per entity and per organization** is limited — don't spin up a flow for every variation; prefer branching inside one well-designed flow.
* **Stages per process and steps per stage** have ceilings. Processes with dozens of steps are a hint that you're trying to use the BPF as a workflow engine rather than a state map.
* The instance table **grows indefinitely** if you never clean up completed or abandoned processes. At high volume this becomes dead weight that affects backups and queries.
* **Security**: forgetting to grant privilege on the BPF entity makes the bar silently disappear for some roles — a classic hard-to-diagnose ticket.
* The BPF **does not replace server validation**. Since required steps only act on the UI, any write via API, flow or import ignores the rule. Rules that cannot be violated have to live in a server-side plugin.

**When to use a BPF and when not to**

Use a business process flow when the value is in **guiding people** through a standardized process in a model-driven app, giving visibility of the current stage, measuring time per step (the instance timestamps feed cycle-duration reports) and orchestrating progressive data entry spread across related entities.

Don't use a BPF as an automation engine without human interaction — Power Automate and plugins exist for that. Don't use it when the process is mostly systemic (ingestion, integration, batch), nor when the visual bar adds nothing for the end user. And remember: the canonical state that other systems will query should usually be a **status reason/choice on your own table**, kept in sync with the stage by server logic — relying on the BPF instance table as the source of truth for integration is fragile.

**Short decision checklist**

1. Does the process have steps a person walks through in a model-driven app? If not, it's probably a flow/plugin, not a BPF.
2. Do you need to measure time per step? The BPF gives you that for free through the timestamps.
3. Can the advancement rule be violated via API/import? Then it must live in a plugin, not only in required steps.
4. Has the decision logic grown into a complex tree? Simplify the BPF and push the decision to the server.
5. Will it grow in volume? Plan cleanup of completed instances.

Modeling long processes clearly — separating what is a visual map, what is an unbreakable rule and what is backstage automation — is the kind of architecture decision that avoids costly rework months later. If your company is structuring business processes on Dataverse and Dynamics 365, Dynamic Soluções' consulting teams and support plans help design that balance from the start, instead of patching it afterward.
