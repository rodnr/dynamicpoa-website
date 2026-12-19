---
title: "Power Automate: expression language vs variaveis em fluxos complexos"
description: "Entenda quando resolver dados com expressoes inline e quando usar variaveis no Power Automate, evitando lost update em paralelo, custo de acoes e fluxos ilegiveis."
date: '2026-12-19 17:30:40'
---
Em fluxos pequenos a escolha entre usar uma variavel ou uma expressao inline parece irrelevante. Em automacoes corporativas com dezenas de acoes, loops e paralelismo, essa decisao define legibilidade, custo de acoes consumidas e — o que e pior — a corretude dos dados sob concorrencia. Vale a pena tratar expression language e variaveis como ferramentas com papeis distintos, nao como preferencia de estilo.

**O que a Workflow Definition Language resolve por baixo**

Todo fluxo do Power Automate e, por tras da interface, um documento JSON na Workflow Definition Language (a mesma base das Logic Apps). As expressoes que voce escreve (`outputs()`, `body()`, `coalesce()`, `if()`, `addDays()`) sao avaliadas pelo runtime em tempo de execucao, sem materializar nada no estado do fluxo. Uma expressao e sempre uma funcao pura do que ja existe: ela le outputs de acoes anteriores, do trigger ou de variaveis, e retorna um valor derivado.

Isso tem uma consequencia pratica importante: uma expressao nao e uma acao. `coalesce(body('Get_item')?['email'], 'sem-email')` dentro do campo de outra acao nao consome uma acao adicional nem aparece no run history como passo. Ja um `Initialize variable` + `Set variable` sao duas acoes faturaveis e dois passos no historico.

**O custo real das variaveis**

Variaveis no Power Automate tem tres caracteristicas que pesam em escala:

1. **Cada manipulacao e uma acao.** `Initialize variable`, `Set variable`, `Append to array variable` e `Increment variable` contam para os action limits do fluxo (o teto por run) e para o consumo faturavel no modelo pay-as-you-go. Um loop que faz `Append` em cada iteracao multiplica isso pela quantidade de itens.
2. **Variaveis sao escopo global do fluxo.** Nao existe variavel local de escopo. Toda variavel inicializada vale para o run inteiro, o que vira ruido em fluxos grandes e abre espaco para efeito colateral acidental entre ramos.
3. **Variaveis quebram em paralelo.** Esta e a armadilha mais perigosa. Em um `Apply to each` com concurrency control ligado, um `Set variable`/`Increment variable` que depende do valor anterior sofre lost update: duas iteracoes leem o mesmo valor, incrementam e gravam, e uma sobrescreve a outra silenciosamente. Nao ha erro — so numero errado.

**Quando ficar na expressao e usar Compose**

Para qualquer valor derivado e deterministico, prefira expressao inline ou a acao `Compose`. O `Compose` nao e uma variavel: ele apenas materializa o resultado de uma expressao como output nomeado e imutavel, que voce referencia depois com `outputs('Compose_x')`. Isso da legibilidade (voce ve o valor calculado no run history, otimo para depurar) sem o peso de estado mutavel.

Casos tipicos de expressao/Compose em vez de variavel:

* Formatar uma data, concatenar strings, montar um objeto JSON de payload.
* Tratar nulo com `coalesce()` ou `?[]` (safe navigation) em vez de um `if` dentro de variavel.
* Transformar uma colecao inteira com `select()`, `filter()`, `join()` — isso substitui um `Apply to each` com `Append to array variable`, eliminando o loop, as acoes por item e o risco de concorrencia de uma so vez.
* Agregar com `sum()`, `max()`, `length()` sobre um array ja existente.

**Quando a variavel e inevitavel (e correta)**

Variavel ainda e a ferramenta certa quando voce precisa de **estado mutavel acumulado ao longo do fluxo**, especialmente em iteracao sequencial:

* Um contador ou acumulador num `Apply to each` com concorrencia **desligada** (sequencial), onde a ordem e o valor anterior importam.
* Um flag de controle (`boolDeuErro`) escrito em um `Scope` de catch e lido no `Finally`.
* Construir incrementalmente um array quando `select()`/`filter()` nao da conta da logica — e, mesmo assim, prefira coletar via expressao sobre os outputs do loop quando possivel.

A regra pratica: se o valor depende apenas de dados ja disponiveis naquele ponto, e expressao. Se depende de um valor que voce mesmo foi mutando ao longo do run, e variavel — e entao nunca em paralelo sem repensar o desenho.

**Padrao de referencia para transformar colecao sem loop**

Um antipadrao comum: `Apply to each` sobre a saida de um `List rows`, com `Append to array variable` montando um novo objeto por item. Em 2.000 linhas isso sao mais de 2.000 acoes e minutos de execucao. O desenho correto e um unico `select()`:

```
select(
  body('List_rows')?['value'],
  {
    "id": item()?['accountid'],
    "nome": item()?['name'],
    "status": coalesce(item()?['statuscode@OData.Community.Display.V1.FormattedValue'], 'N/D')
  }
)
```

Uma acao, sem loop, sem variavel, sem risco de concorrencia — e o resultado ja pronto para um `Compose` ou direto no corpo de um HTTP/Create. Esse tipo de refatoracao costuma derrubar o tempo de run e o custo faturavel de forma expressiva.

**Legibilidade e governanca**

Expressoes longas e aninhadas tambem tem limite: uma expressao de tres niveis de `if` dentro de outro `if` e tao ruim de manter quanto uma teia de variaveis. Nesse ponto, quebre o calculo em `Compose` nomeados e encadeados — cada passo com um nome claro — para manter o fluxo auditavel. Em solucoes gerenciadas e cenarios de ALM, isso tambem facilita revisao e diff entre versoes.

Se a sua empresa opera automacoes criticas em escala e sente que os fluxos ficaram lentos, caros em acoes consumidas ou produzem numeros inconsistentes sob paralelismo, vale uma revisao de arquitetura. A Dynamic Solucoes atua exatamente nesse tipo de refatoracao e governanca de Power Automate, tanto em projetos pontuais quanto nos planos de suporte continuo.



In small flows, choosing between a variable and an inline expression feels irrelevant. In corporate automations with dozens of actions, loops and parallelism, this decision drives readability, consumed-action cost and — worse — data correctness under concurrency. It pays to treat expression language and variables as tools with distinct roles, not as a matter of style.

**What the Workflow Definition Language resolves underneath**

Every Power Automate flow is, behind the interface, a JSON document in the Workflow Definition Language (the same foundation as Logic Apps). The expressions you write (`outputs()`, `body()`, `coalesce()`, `if()`, `addDays()`) are evaluated by the runtime at execution time, without materializing anything into the flow's state. An expression is always a pure function of what already exists: it reads outputs from prior actions, from the trigger or from variables, and returns a derived value.

This has an important practical consequence: an expression is not an action. `coalesce(body('Get_item')?['email'], 'no-email')` inside another action's field consumes no extra action and does not show up as a step in the run history. An `Initialize variable` + `Set variable`, on the other hand, are two billable actions and two steps in the history.

**The real cost of variables**

Variables in Power Automate have three traits that weigh at scale:

1. **Each manipulation is an action.** `Initialize variable`, `Set variable`, `Append to array variable` and `Increment variable` count toward the flow's action limits (the per-run ceiling) and toward billable consumption in the pay-as-you-go model. A loop that does `Append` on every iteration multiplies that by the item count.
2. **Variables are global to the flow.** There is no local-scope variable. Every initialized variable lives for the whole run, which becomes noise in large flows and opens room for accidental side effects between branches.
3. **Variables break under parallelism.** This is the most dangerous trap. In an `Apply to each` with concurrency control on, a `Set variable`/`Increment variable` that depends on the previous value suffers lost update: two iterations read the same value, increment and write, and one silently overwrites the other. There is no error — just a wrong number.

**When to stay with an expression and use Compose**

For any deterministic derived value, prefer an inline expression or the `Compose` action. `Compose` is not a variable: it merely materializes the result of an expression as a named, immutable output that you reference later with `outputs('Compose_x')`. This gives readability (you see the computed value in the run history, great for debugging) without the weight of mutable state.

Typical cases for expression/Compose instead of a variable:

* Formatting a date, concatenating strings, building a JSON payload object.
* Handling null with `coalesce()` or `?[]` (safe navigation) instead of an `if` wrapped in a variable.
* Transforming an entire collection with `select()`, `filter()`, `join()` — this replaces an `Apply to each` with `Append to array variable`, eliminating the loop, the per-item actions and the concurrency risk all at once.
* Aggregating with `sum()`, `max()`, `length()` over an existing array.

**When a variable is unavoidable (and correct)**

A variable is still the right tool when you need **mutable state accumulated across the flow**, especially in sequential iteration:

* A counter or accumulator in an `Apply to each` with concurrency **off** (sequential), where order and the previous value matter.
* A control flag (`boolHadError`) written in a catch `Scope` and read in `Finally`.
* Incrementally building an array when `select()`/`filter()` cannot express the logic — and even then, prefer collecting via an expression over the loop's outputs when possible.

The practical rule: if the value depends only on data already available at that point, it is an expression. If it depends on a value you have been mutating along the run, it is a variable — and then never in parallel without rethinking the design.

**Reference pattern for transforming a collection without a loop**

A common antipattern: `Apply to each` over the output of a `List rows`, with `Append to array variable` building a new object per item. On 2,000 rows this is 2,000+ actions and minutes of execution. The correct design is a single `select()`:

```
select(
  body('List_rows')?['value'],
  {
    "id": item()?['accountid'],
    "name": item()?['name'],
    "status": coalesce(item()?['statuscode@OData.Community.Display.V1.FormattedValue'], 'N/A')
  }
)
```

One action, no loop, no variable, no concurrency risk — and the result is ready for a `Compose` or straight into the body of an HTTP/Create. This kind of refactor typically cuts run time and billable cost significantly.

**Readability and governance**

Long, nested expressions have their limit too: a three-level `if` inside another `if` is as hard to maintain as a web of variables. At that point, break the computation into named, chained `Compose` actions — each step with a clear name — to keep the flow auditable. In managed solutions and ALM scenarios, this also makes review and diffing between versions easier.

If your company runs critical automations at scale and feels the flows have become slow, expensive in consumed actions or produce inconsistent numbers under parallelism, an architecture review is worthwhile. Dynamic Solucoes works precisely on this kind of Power Automate refactoring and governance, both in one-off projects and in continuous support plans.
