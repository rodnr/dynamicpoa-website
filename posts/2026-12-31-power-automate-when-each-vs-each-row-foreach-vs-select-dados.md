---
title: "Power Automate: when a REST action vs connector action for Dataverse"
description: "Transformar coleções em Power Automate sem estourar ações: entenda quando usar select(), filter() e Apply to each, e por que o loop virou gargalo."
date: '2026-12-31 20:28:22'
---
Transformar um array de objetos em outro formato é uma das operações mais corriqueiras em fluxos corporativos: pegar o retorno de um List rows do Dataverse e montar o payload de uma API, reduzir colunas, renomear campos, filtrar registros antes de gravar. A reação instintiva de quem vem de programação imperativa é abrir um Apply to each e ir empilhando ações dentro dele. Em escala, essa escolha custa caro — em tempo de execução, em ações faturadas e em legibilidade. As **Data Operations** (`Select`, `Filter array`, `Join`, `Compose`) e as funções de array da expression language resolvem a mesma transformação sem loop, de forma declarativa e muito mais barata. Este post trata de quando cada caminho vale.

**Por que o Apply to each vira gargalo em transformação de array**

O Apply to each não é um `for` de linguagem compilada. Cada iteração é orquestrada pelo runtime do Power Automate como uma sequência de ações independentes, e cada ação dentro do loop é uma chamada contabilizada. Um loop que roda sobre 500 registros com três ações internas (um Compose, um Append to array variable e um Set variable) consome 1.500 ações — mais o overhead de agendamento de cada iteração. Isso tem três efeitos concretos:

* **Tempo de execução.** Mesmo com concurrency control ligado, a orquestração de milhares de ações tem latência inerente. Transformações que o `Select` faz em uma única ação levam minutos no loop.
* **Action limits.** Há um teto de ações por execução de fluxo (na casa dos milhares, dependendo do plano). Um loop volumoso derruba o fluxo com `ActionLimitExceeded` muito antes do que você espera.
* **Lost update.** Se você usa `Append to array variable` dentro de um Apply to each em paralelo (o padrão quando concurrency está ligado), as escritas concorrentes na variável se perdem silenciosamente — o array de saída vem incompleto e sem erro.

**O que o Select faz que o loop não precisa fazer**

A ação `Select` recebe um array de entrada e um mapa de transformação (modo key-value ou um único campo em modo texto) e devolve um novo array do mesmo tamanho, com cada item remapeado. Ela roda como **uma única ação**, independentemente de o array ter 10 ou 5.000 itens. Dentro do mapa você usa `item()` para referenciar o elemento corrente:

```
From: outputs('List_rows')?['body/value']
Map:
  id:   item()?['accountid']
  nome: item()?['name']
  uf:   item()?['address1_stateorprovince']
```

Isso substitui integralmente um Apply to each que montava o mesmo objeto item a item. O resultado é um array pronto para virar o `body` de uma requisição HTTP ou para alimentar um `Create rows` em lote. Quando você precisa de um array plano (só um campo, não objetos), o `Select` em modo texto devolve, por exemplo, uma lista de e-mails pronta para `join()`.

**Filter array antes de iterar, não dentro do loop**

Um antipadrão comum é entrar no Apply to each com o array inteiro e, na primeira ação, um Condition que decide se aquela iteração faz algo. Você paga o custo de iterar sobre todos os registros para agir só em alguns. A ação `Filter array` reduz o conjunto **antes** — em uma única ação — para que o loop (quando ainda for necessário) rode só sobre o que importa:

```
Filter array
  From: body('Select')
  Where: item()?['uf'] is equal to 'RS'
```

Combinar `Select` (remapear) + `Filter array` (reduzir) + `Join` (concatenar) resolve declarativamente a maioria dos pipelines de transformação sem abrir um único loop.

**Quando o Apply to each ainda é inevitável**

O `Select` transforma dados puros; ele não executa ações com efeito colateral. Você continua precisando do Apply to each quando cada item exige uma **chamada real** — um `Update a row` por registro, um approval por item, uma chamada HTTP por elemento. Nesses casos:

* Reduza o array **antes** com `Filter array` para iterar só sobre o necessário.
* Dimensione o concurrency control pelo gargalo externo (o limite de throttling da API ou os service protection limits do Dataverse), não pelo máximo.
* Torne o corpo do loop idempotente — Upsert com alternate key em vez de Create — porque retry de iteração é regra, não exceção.
* Prefira operações em lote quando existirem: `$batch` com changesets no Dataverse substitui N chamadas por uma.

**O custo de legibilidade e governança do Select encadeado**

Transformações complexas inteiramente em expression language (`addProperty`, `union`, `xpath`, ternários aninhados dentro do Map) ficam ilegíveis e impossíveis de depurar em produção, onde não há passo a passo. O equilíbrio é usar `Select`/`Filter array`/`Compose` como passos nomeados e visíveis no desenhador — cada um com um propósito claro — em vez de condensar tudo numa única expressão monstruosa. O nome da ação documenta a intenção; o output fica inspecionável no histórico de execução. Isso importa para quem for dar manutenção no fluxo seis meses depois.

**Roteiro de decisão**

1. A operação só remapeia/reduz dados, sem chamada externa? → `Select` + `Filter array` + `Join`, zero loop.
2. Cada item precisa de uma ação com efeito colateral? → Apply to each, mas reduza o array antes e verifique se existe operação em lote (`$batch`).
3. A transformação ficou uma expressão ilegível? → quebre em passos nomeados de Data Operations em vez de um Map gigante.
4. O loop é grande e idempotente? → concurrency dimensionado pelo gargalo externo + Upsert.

Revisar fluxos legados trocando loops de transformação por Data Operations costuma derrubar tempo de execução e consumo de ações de forma expressiva, sem mudar o resultado. Se a sua empresa opera automações críticas em escala e quer otimizar custo e performance sem refazer tudo, a Dynamic Soluções apoia esse tipo de revisão de arquitetura e governança na Power Platform — tanto em projetos pontuais quanto nos planos de suporte contínuo.



Transforming an array of objects into another shape is one of the most routine operations in corporate flows: taking the output of a Dataverse List rows and building an API payload, trimming columns, renaming fields, filtering records before writing. The instinctive reaction from anyone with an imperative-programming background is to open an Apply to each and stack actions inside it. At scale, that choice is expensive — in execution time, in billed actions and in readability. The **Data Operations** (`Select`, `Filter array`, `Join`, `Compose`) and the expression language array functions solve the same transformation without a loop, declaratively and far more cheaply. This post is about when each path makes sense.

**Why Apply to each becomes a bottleneck in array transformation**

Apply to each is not a `for` from a compiled language. Each iteration is orchestrated by the Power Automate runtime as a sequence of independent actions, and every action inside the loop is a counted call. A loop running over 500 records with three inner actions (a Compose, an Append to array variable and a Set variable) consumes 1,500 actions — plus the scheduling overhead of each iteration. This has three concrete effects:

* **Execution time.** Even with concurrency control on, orchestrating thousands of actions carries inherent latency. Transformations that `Select` handles in a single action take minutes in a loop.
* **Action limits.** There is a ceiling of actions per flow run (in the thousands, depending on the plan). A bulky loop fails with `ActionLimitExceeded` far sooner than you'd expect.
* **Lost update.** If you use `Append to array variable` inside a parallel Apply to each (the default when concurrency is on), concurrent writes to the variable are silently lost — the output array comes back incomplete, with no error.

**What Select does that the loop doesn't need to do**

The `Select` action takes an input array and a transformation map (key-value mode or a single field in text mode) and returns a new array of the same size, with each item remapped. It runs as **a single action**, regardless of whether the array has 10 or 5,000 items. Inside the map you use `item()` to reference the current element:

```
From: outputs('List_rows')?['body/value']
Map:
  id:   item()?['accountid']
  name: item()?['name']
  state: item()?['address1_stateorprovince']
```

This fully replaces an Apply to each that was building the same object item by item. The result is an array ready to become the `body` of an HTTP request or to feed a batched `Create rows`. When you need a flat array (one field, not objects), `Select` in text mode returns, for example, a list of emails ready for `join()`.

**Filter array before iterating, not inside the loop**

A common antipattern is to enter the Apply to each with the whole array and, in the first action, a Condition that decides whether that iteration does anything. You pay to iterate over every record just to act on a few. The `Filter array` action reduces the set **beforehand** — in a single action — so the loop (when still needed) runs only over what matters:

```
Filter array
  From: body('Select')
  Where: item()?['state'] is equal to 'RS'
```

Combining `Select` (remap) + `Filter array` (reduce) + `Join` (concatenate) declaratively solves most transformation pipelines without opening a single loop.

**When Apply to each is still unavoidable**

`Select` transforms pure data; it doesn't execute side-effecting actions. You still need Apply to each when each item requires a **real call** — an `Update a row` per record, an approval per item, an HTTP call per element. In those cases:

* Reduce the array **first** with `Filter array` to iterate only over what's needed.
* Size concurrency control by the external bottleneck (the API's throttling limit or Dataverse's service protection limits), not by the maximum.
* Make the loop body idempotent — Upsert with an alternate key instead of Create — because iteration retry is the rule, not the exception.
* Prefer batch operations when they exist: `$batch` with changesets in Dataverse replaces N calls with one.

**The readability and governance cost of chained Select**

Complex transformations written entirely in expression language (`addProperty`, `union`, `xpath`, nested ternaries inside the Map) become unreadable and impossible to debug in production, where there's no step-by-step. The balance is to use `Select`/`Filter array`/`Compose` as named, visible steps in the designer — each with a clear purpose — instead of condensing everything into one monstrous expression. The action name documents intent; the output stays inspectable in the run history. That matters for whoever maintains the flow six months later.

**Decision guide**

1. Does the operation only remap/reduce data, with no external call? → `Select` + `Filter array` + `Join`, zero loops.
2. Does each item require a side-effecting action? → Apply to each, but reduce the array first and check for a batch operation (`$batch`).
3. Did the transformation turn into an unreadable expression? → break it into named Data Operations steps instead of one giant Map.
4. Is the loop large and idempotent? → concurrency sized by the external bottleneck + Upsert.

Reviewing legacy flows by swapping transformation loops for Data Operations usually cuts execution time and action consumption significantly, without changing the result. If your company runs critical automations at scale and wants to optimize cost and performance without rebuilding everything, Dynamic Soluções supports this kind of architecture and governance review on the Power Platform — both in one-off projects and in ongoing support plans.
