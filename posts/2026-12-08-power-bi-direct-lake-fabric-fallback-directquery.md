---
title: "Power BI: direct lake no Fabric e o fallback para DirectQuery"
description: "Entenda como o Direct Lake lê o Delta direto do OneLake, quando o modelo cai silenciosamente para DirectQuery e como blindar performance em capacidade Fabric."
date: '2026-12-08 02:53:29'
---
O Direct Lake é o storage mode que a Microsoft posicionou como o ponto de equilíbrio entre Import e DirectQuery no Fabric: a promessa é ter a velocidade do VertiPaq sem o custo de refresh e sem a latência de DirectQuery. Na prática, ele traz um comportamento novo — o **fallback silencioso para DirectQuery** — que, se ignorado, transforma um relatório rápido em um relatório lento sem nenhum aviso ao usuário. Este post explica o mecanismo por dentro e como operá-lo em escala.

**O que o Direct Lake realmente faz**

Em Import, você copia os dados para dentro do modelo e o VertiPaq comprime tudo em memória. Em DirectQuery, nada é copiado e cada visual vira uma query SQL na fonte. O Direct Lake é um terceiro caminho: o modelo lê diretamente os arquivos **Delta/Parquet no OneLake**, sem cópia e sem processo de refresh clássico.

O truque está no *transcoding*: na primeira vez que uma coluna é consultada, o engine carrega sob demanda os column segments do Parquet para a memória da capacidade e passa a servir as queries com a mesma estrutura em memória do VertiPaq. Ou seja, depois do primeiro acesso, a performance de leitura tende ao nível de Import — mas sem você ter rodado um refresh de dados. Quando o Delta table recebe novas versões (um novo commit), o modelo invalida os segments afetados e recarrega na próxima consulta. Esse processo é o *framing*.

* **Sem refresh de dados**: o "refresh" do Direct Lake é essencialmente um reframing de metadados que aponta para a versão atual do Delta table — barato e rápido comparado a reprocessar partições.
* **Dados sempre no OneLake**: a fonte precisa ser um Lakehouse ou Warehouse do Fabric (tabelas Delta). Isso não é opcional.
* **Memória da capacidade é o limite real**: os column segments carregados contam contra a memória do seu SKU F.

**O fallback para DirectQuery — o ponto que derruba relatórios**

Aqui está o comportamento que todo arquiteto precisa internalizar: quando o Direct Lake não consegue servir uma query puramente em memória, ele **não falha** — ele cai para DirectQuery contra o SQL endpoint do Lakehouse/Warehouse, de forma transparente. O usuário não vê erro; vê só um visual que demorou muito mais do que o anterior.

Os gatilhos clássicos de fallback:

1. **Guardrails de capacidade estourados** — cada SKU F tem limites de linhas por tabela e de tamanho de modelo em memória para Direct Lake. Ultrapassou o limite de linhas da tabela? A query daquela tabela vai para DirectQuery.
2. **Recursos não suportados em Direct Lake** — certas construções forçam DirectQuery para aquela operação.
3. **Pressão de memória na capacidade** — se não há memória para carregar os segments necessários, o engine recorre ao SQL endpoint.

O problema é que o fallback é **silencioso**. Um relatório que você validou com volume de desenvolvimento pode degradar em produção quando a fato cresce e cruza o guardrail de linhas do SKU. Para diagnosticar, use o **DAX query view** / Performance Analyzer e capture o traço no DAX Studio: se a query aparece batendo no SQL engine do Lakehouse em vez de resolver em VertiPaq, você está em fallback.

**Controle de direção do fallback**

O Direct Lake tem uma propriedade de comportamento, `DirectLakeBehavior`, com três valores que mudam tudo em produção:

* **Automatic** (padrão): cai para DirectQuery quando necessário. Bom para não quebrar, ruim para consistência de performance.
* **DirectLakeOnly**: proíbe o fallback. Se a query não puder ser servida em memória, ela **falha com erro** em vez de degradar silenciosamente. Parece agressivo, mas é a melhor opção para caçar regressões: você descobre o problema em homologação, não quando o usuário reclama.
* **DirectQueryOnly**: força DirectQuery sempre, útil para testes.

A recomendação prática: use `DirectLakeOnly` nos ambientes de teste/UAT para que qualquer construção que force fallback apareça como erro explícito, corrija o modelo, e só então promova. Em produção, decida conscientemente entre `Automatic` (prioriza disponibilidade) e `DirectLakeOnly` (prioriza previsibilidade de performance) conforme a criticidade do relatório.

**Projetar o modelo para ficar em memória**

Como o Direct Lake carrega segments sob demanda e é refém da memória da capacidade, as mesmas disciplinas de modelagem de Import valem — e ganham peso:

* **Star schema de verdade**: largas tabelas achatadas com alta cardinalidade estouram o guardrail de linhas e enchem a memória mais rápido. Dimensões e fato enxuta.
* **Reduza cardinalidade**: colunas datetime completas, GUIDs e texto livre são tóxicos aqui do mesmo jeito que no VertiPaq — eles crescem os segments e aproximam o SKU do limite.
* **Tabelas Delta otimizadas**: `OPTIMIZE` e `V-Order` no Lakehouse importam. Arquivos Parquet pequenos e fragmentados pioram o transcoding; V-Order deixa os segments mais próximos do layout que o VertiPaq quer.
* **Dimensione o SKU pela fato**: antes de prometer Direct Lake, confronte a contagem de linhas da maior tabela com o guardrail do SKU alvo. Se a fato já está acima, você não está em Direct Lake de verdade — está em DirectQuery disfarçado.

**Quando Direct Lake não é a resposta**

Direct Lake brilha quando a fonte já vive no OneLake como Delta e você quer performance de Import sem janela de refresh. Mas:

* Se os dados **não estão no Fabric/OneLake**, não há Direct Lake — é Import ou DirectQuery sobre a fonte externa (ou um shortcut, com as ressalvas de performance refém da origem).
* Se você precisa de **transformações pesadas de modelagem** que o Direct Lake restringe, pode ser mais limpo materializar uma camada gold no Lakehouse e manter o modelo simples.
* Se o volume cruza cronicamente os guardrails do SKU e você não quer escalar a capacidade, um modelo Import particionado com incremental refresh pode dar performance mais previsível pelo custo.

O Direct Lake não é mágica — é um contrato: dados em Delta no OneLake + modelo bem desenhado + capacidade dimensionada = velocidade de Import sem refresh. Quebrou um lado do contrato, você paga em fallback silencioso.

Na Dynamic Soluções, ajudamos times de dados a desenhar a arquitetura de capacidade Fabric, dimensionar SKUs pelo volume real e instrumentar relatórios para que fallback nunca passe despercebido. Se sua empresa está migrando modelos corporativos para o Fabric, falar com quem já fez essa conta antes evita surpresas de performance e de custo em produção.



Direct Lake is the storage mode Microsoft positioned as the balance point between Import and DirectQuery in Fabric: the promise is VertiPaq speed without the cost of refresh and without the latency of DirectQuery. In practice, it introduces a new behavior — the **silent fallback to DirectQuery** — that, if ignored, turns a fast report into a slow one with no warning to the user. This post explains the mechanism from the inside and how to operate it at scale.

**What Direct Lake actually does**

In Import, you copy the data into the model and VertiPaq compresses everything in memory. In DirectQuery, nothing is copied and each visual becomes a SQL query against the source. Direct Lake is a third path: the model reads **Delta/Parquet files directly in OneLake**, with no copy and no classic refresh process.

The trick is *transcoding*: the first time a column is queried, the engine loads its column segments from Parquet into capacity memory on demand and serves queries using the same in-memory VertiPaq structure. In other words, after the first access, read performance approaches Import levels — without you having run a data refresh. When the Delta table gets new versions (a new commit), the model invalidates the affected segments and reloads them on the next query. That process is *framing*.

* **No data refresh**: a Direct Lake "refresh" is essentially a metadata reframing pointing to the current version of the Delta table — cheap and fast compared with reprocessing partitions.
* **Data always in OneLake**: the source must be a Fabric Lakehouse or Warehouse (Delta tables). This is not optional.
* **Capacity memory is the real limit**: loaded column segments count against your F SKU's memory.

**The DirectQuery fallback — the thing that kills reports**

Here is the behavior every architect must internalize: when Direct Lake cannot serve a query purely in memory, it **does not fail** — it falls back to DirectQuery against the Lakehouse/Warehouse SQL endpoint, transparently. The user sees no error; they just see a visual that took far longer than the previous one.

The classic fallback triggers:

1. **Blown capacity guardrails** — each F SKU has limits on rows per table and in-memory model size for Direct Lake. Crossed the table's row limit? Queries on that table go to DirectQuery.
2. **Unsupported features in Direct Lake** — certain constructs force DirectQuery for that operation.
3. **Memory pressure on the capacity** — if there's no memory to load the needed segments, the engine resorts to the SQL endpoint.

The problem is that the fallback is **silent**. A report you validated with dev-sized volume can degrade in production when the fact table grows and crosses the SKU's row guardrail. To diagnose, use the **DAX query view** / Performance Analyzer and capture the trace in DAX Studio: if the query is hitting the Lakehouse SQL engine instead of resolving in VertiPaq, you're in fallback.

**Steering the fallback**

Direct Lake has a behavior property, `DirectLakeBehavior`, with three values that change everything in production:

* **Automatic** (default): falls back to DirectQuery when needed. Good for not breaking, bad for consistent performance.
* **DirectLakeOnly**: forbids fallback. If a query can't be served in memory, it **fails with an error** instead of degrading silently. It sounds aggressive, but it's the best option to hunt regressions: you catch the problem in staging, not when the user complains.
* **DirectQueryOnly**: forces DirectQuery always, useful for testing.

The practical recommendation: use `DirectLakeOnly` in test/UAT so any construct that forces fallback surfaces as an explicit error, fix the model, and only then promote. In production, deliberately choose between `Automatic` (prioritizes availability) and `DirectLakeOnly` (prioritizes performance predictability) based on the report's criticality.

**Designing the model to stay in memory**

Since Direct Lake loads segments on demand and is at the mercy of capacity memory, the same Import modeling disciplines apply — and carry even more weight:

* **A real star schema**: wide, flattened, high-cardinality tables blow the row guardrail and fill memory faster. Lean dimensions and fact.
* **Reduce cardinality**: full datetime columns, GUIDs, and free text are toxic here just like in VertiPaq — they grow segments and push the SKU toward its limit.
* **Optimized Delta tables**: `OPTIMIZE` and `V-Order` on the Lakehouse matter. Small, fragmented Parquet files worsen transcoding; V-Order brings segments closer to the layout VertiPaq wants.
* **Size the SKU by the fact**: before promising Direct Lake, compare the largest table's row count with the target SKU's guardrail. If the fact is already above it, you're not really in Direct Lake — you're in disguised DirectQuery.

**When Direct Lake is not the answer**

Direct Lake shines when the source already lives in OneLake as Delta and you want Import performance without a refresh window. But:

* If the data is **not in Fabric/OneLake**, there's no Direct Lake — it's Import or DirectQuery over the external source (or a shortcut, with the usual caveat of performance being at the mercy of the origin).
* If you need **heavy modeling transformations** that Direct Lake restricts, it may be cleaner to materialize a gold layer in the Lakehouse and keep the model simple.
* If volume chronically crosses the SKU guardrails and you don't want to scale the capacity, a partitioned Import model with incremental refresh may give more predictable performance for the cost.

Direct Lake isn't magic — it's a contract: Delta data in OneLake + a well-designed model + a properly sized capacity = Import speed without refresh. Break one side of the contract and you pay in silent fallback.

At Dynamic Soluções, we help data teams design Fabric capacity architecture, size SKUs by real volume, and instrument reports so fallback never goes unnoticed. If your company is migrating enterprise models to Fabric, talking to someone who has run this math before avoids both performance and cost surprises in production.
