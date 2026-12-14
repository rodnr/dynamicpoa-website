---
title: "Power Apps Canvas: coleções em memória vs delegação em escala"
description: "Entenda quando materializar dados em coleções do Power Apps canvas e quando confiar na delegação ao Dataverse, com os limites de memória, refresh e consistência que quebram apps em produção."
date: '2026-12-14 04:19:02'
---
Coleções são uma das primeiras ferramentas que todo desenvolvedor de canvas app aprende — e também uma das que mais causa problema de performance e consistência quando o app cresce. O `ClearCollect` parece resolver tudo: tira a fonte da equação, acaba com os avisos de delegação e deixa a UI rápida. O custo desse atalho, porém, aparece tarde, em produção, com dados maiores do que o ambiente de teste.

**O que uma coleção realmente é**

Uma coleção é uma tabela em memória, local, dentro da sessão do app no dispositivo do usuário. Quando você faz `ClearCollect(colPedidos, Pedidos)`, o Power Apps materializa aquele conjunto de linhas no cliente. A partir daí, filtros, ordenações e lookups sobre `colPedidos` rodam localmente, sem ida à fonte. Isso traz duas consequências que precisam estar claras:

1. **A delegação deixa de existir.** Operações sobre coleções nunca são delegadas — não há servidor para delegar. Mas isso só é seguro se a coleção inteira coube no cliente. Se ela foi preenchida com um `ClearCollect` que por sua vez não foi delegado, você já perdeu linhas na origem.
2. **A coleção é um snapshot.** Ela reflete o estado da fonte no instante do `ClearCollect`. Qualquer escrita feita por outro usuário — ou por um plugin/flow no servidor — depois disso não aparece até você recarregar.

**O limite de linhas que trai o teste**

O parâmetro mais perigoso aqui é o *Data row limit for non-delegable queries*, que por padrão vale 500 (e pode ir até 2000). Quando você escreve `ClearCollect(colPedidos, Filter(Pedidos, Status = "Aberto"))` e `Filter` com essa condição não é delegavel para a fonte, o Power Apps busca apenas as primeiras 500 linhas e filtra localmente. No ambiente de teste, com 300 pedidos, tudo funciona. Em produção, com 50 mil pedidos, a coleção silenciosamente ignora a maioria — sem erro, sem aviso em runtime. É o tipo de bug que só aparece em auditoria de dados faltando.

A regra prática: **se a query que alimenta a coleção não for delegavel, a coleção só é confiável para conjuntos comprovadamente menores que o row limit.**

**Quando materializar em coleção faz sentido**

Coleções são excelentes para cenários específicos:

* **Dados de apoio pequenos e estáveis** — listas de categorias, status, parâmetros de configuração, tabelas de de-para. Carregar uma vez no `OnStart`/`App.OnStart` e reusar evita round-trips repetidos.
* **Estado de edição em memória** — um carrinho, um formulário multi-etapa, linhas de um pedido sendo montado antes de gravar. Aqui a coleção é o rascunho local; a gravação acontece com `Patch` no fim.
* **Offline** — combinada com `SaveData`/`LoadData`, a coleção é a base do padrão offline manual.
* **Agregação/transformação que a fonte não delega** — quando você já reduziu o volume por uma query delegavel e precisa de uma manipulação local (ex.: `GroupBy`, `AddColumns` com cálculo).

**Quando confiar na delegação direta à fonte**

Para qualquer tabela que cresce com o negócio — pedidos, chamados, transações — o padrão correto é **ligar a galeria diretamente à fonte com filtros delegaveis** e deixar o Dataverse paginar sob demanda. A galeria carrega as primeiras páginas e busca mais conforme o usuário rola. Isso respeita o volume real, mantém os dados frescos e nunca esbarra no row limit de forma silenciosa.

O trabalho aqui é garantir que os filtros sejam delegaveis no Dataverse: igualdade, `StartsWith`, comparações de data, `in` com valores suportados. Funções não delegaveis (como `Search` sobre certos tipos, ou lógica complexa em `Filter`) empurram a operação de volta para o cliente — e você cai no mesmo problema das coleções.

**O padrão híbrido que escala**

Na prática, apps corporativos bem feitos combinam as duas estratégias:

* Dados de apoio pequenos → coleção carregada no início (ou melhor, via named formulas em `App.Formulas`, avaliadas sob demanda).
* Listas transacionais grandes → galeria delegada direto à fonte, com filtros server-side.
* Rascunho de edição → coleção local, gravada por `Patch`.

E um cuidado de consistência que muitos esquecem: após um `Patch`, se a fonte tem plugins/flows síncronos que alteram o registro (rollup, campos calculados, lógica de servidor), o retorno do `Patch` pode não refletir todas essas mudanças de imediato. Para galerias delegadas, um `Refresh(Fonte)` traz o estado real; para coleções, você precisa recarregar explicitamente.

**Diagnóstico antes de culpar a plataforma**

Antes de aumentar o row limit para 2000 como "solução" — o que só adia o problema e piora o tempo de carga — use o **Monitor** do Power Apps para ver exatamente quais queries estão sendo enviadas à fonte, quantas linhas voltam e onde a delegação quebrou. O aviso de delegação no Studio (triângulo azul) ajuda, mas o Monitor mostra o comportamento real em runtime, que é o que importa.

**Fechamento**

A decisão entre coleção em memória e delegação não é estética: ela define se o app continua correto quando os dados crescem. A regra de bolso é clara — materialize só o que é pequeno, estável ou rascunho local; delegue tudo que cresce. Se a sua empresa opera apps canvas críticos sobre Dataverse e quer evitar que decisões de arquitetura de dados virem bugs silenciosos em produção, a Dynamic Soluções pode ajudar na revisão de delegação, performance e governança desses apps.



Collections are one of the first tools every canvas app developer learns — and also one of the biggest sources of performance and consistency problems once the app grows. `ClearCollect` looks like it solves everything: it removes the data source from the equation, silences delegation warnings, and keeps the UI fast. The cost of that shortcut, however, shows up late, in production, with data larger than the test environment.

**What a collection really is**

A collection is an in-memory, local table living inside the app session on the user's device. When you run `ClearCollect(colOrders, Orders)`, Power Apps materializes that set of rows on the client. From then on, filters, sorts and lookups over `colOrders` run locally, with no trip back to the source. This has two consequences that must be clear:

1. **Delegation no longer exists.** Operations over collections are never delegated — there is no server to delegate to. But that's only safe if the entire collection actually fit on the client. If it was populated by a `ClearCollect` that was itself not delegated, you already lost rows at the source.
2. **A collection is a snapshot.** It reflects the state of the source at the moment of the `ClearCollect`. Any write made by another user — or by a server-side plugin/flow — after that point won't appear until you reload.

**The row limit that betrays your test**

The most dangerous parameter here is the *Data row limit for non-delegable queries*, which defaults to 500 (and can go up to 2000). When you write `ClearCollect(colOrders, Filter(Orders, Status = "Open"))` and `Filter` with that condition is not delegable to the source, Power Apps fetches only the first 500 rows and filters locally. In the test environment, with 300 orders, everything works. In production, with 50,000 orders, the collection silently ignores most of them — no error, no runtime warning. It's the kind of bug that only surfaces in a data audit of missing records.

The practical rule: **if the query feeding the collection is not delegable, the collection is only trustworthy for sets provably smaller than the row limit.**

**When materializing into a collection makes sense**

Collections are excellent for specific scenarios:

* **Small, stable reference data** — category lists, statuses, configuration parameters, lookup/mapping tables. Loading once at `App.OnStart` and reusing avoids repeated round-trips.
* **In-memory edit state** — a cart, a multi-step form, order lines being assembled before saving. Here the collection is the local draft; the write happens via `Patch` at the end.
* **Offline** — combined with `SaveData`/`LoadData`, the collection is the foundation of the manual offline pattern.
* **Aggregation/transformation the source won't delegate** — when you've already reduced the volume with a delegable query and need local manipulation (e.g. `GroupBy`, `AddColumns` with calculations).

**When to trust direct delegation to the source**

For any table that grows with the business — orders, tickets, transactions — the correct pattern is to **bind the gallery directly to the source with delegable filters** and let Dataverse paginate on demand. The gallery loads the first pages and fetches more as the user scrolls. This respects the real volume, keeps data fresh, and never silently hits the row limit.

The work here is making sure the filters are delegable in Dataverse: equality, `StartsWith`, date comparisons, `in` with supported values. Non-delegable functions (like `Search` over certain types, or complex `Filter` logic) push the operation back to the client — and you land in the same trap as collections.

**The hybrid pattern that scales**

In practice, well-built enterprise apps combine both strategies:

* Small reference data → collection loaded at startup (or better, via named formulas in `App.Formulas`, evaluated on demand).
* Large transactional lists → gallery delegated straight to the source, with server-side filters.
* Edit draft → local collection, written with `Patch`.

And a consistency concern many forget: after a `Patch`, if the source has synchronous plugins/flows that modify the record (rollups, calculated fields, server logic), the `Patch` return value may not immediately reflect all those changes. For delegated galleries, a `Refresh(Source)` brings the real state; for collections, you must reload explicitly.

**Diagnose before blaming the platform**

Before bumping the row limit to 2000 as a "fix" — which only defers the problem and worsens load time — use the Power Apps **Monitor** to see exactly which queries are sent to the source, how many rows come back, and where delegation broke. The Studio delegation warning (the blue triangle) helps, but the Monitor shows the real runtime behavior, which is what matters.

**Closing**

The choice between an in-memory collection and delegation is not cosmetic: it decides whether the app stays correct as the data grows. The rule of thumb is clear — materialize only what is small, stable or a local draft; delegate everything that grows. If your company runs critical canvas apps over Dataverse and wants to keep data-architecture decisions from turning into silent production bugs, Dynamic Soluções can help with delegation, performance and governance reviews of those apps.
