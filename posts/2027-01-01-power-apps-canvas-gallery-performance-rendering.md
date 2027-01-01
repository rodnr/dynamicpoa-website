---
title: "Power Apps Canvas: gallery performance e o custo de delegation warning"
description: "Galerias lentas em apps canvas raramente são culpa da fonte de dados. Veja como render de controles, fórmulas por linha e delegação derrubam a performance de scroll."
date: '2027-01-01 20:46:09'
---
Toda equipe que mantém apps canvas em produção eventualmente recebe o mesmo chamado: "a tela da lista está travando". O reflexo é culpar a fonte de dados (Dataverse, SharePoint, SQL), mas na maior parte dos casos o gargalo está no próprio controle de galeria e em como as fórmulas são avaliadas por linha visível. Entender o ciclo de renderização da gallery é o que separa um app que rola suave de um que engasga a cada scroll.

**Como a gallery realmente renderiza**

Uma galeria em Power Apps não renderiza todas as linhas de uma vez — ela materializa apenas os templates visíveis na viewport mais um pequeno buffer, e recicla esses controles conforme o usuário rola. A consequência prática é que **toda fórmula dentro do template é reavaliada para cada linha que entra em tela**. Se o template tem 12 controles e cada um tem uma propriedade com uma fórmula não-trivial, cada linha visível dispara dezenas de avaliações de Power Fx a cada frame de scroll.

Isso muda completamente o critério de otimização. Não adianta só reduzir o número de registros retornados: é preciso reduzir o *custo por linha renderizada*. Os dois eixos de performance da gallery são independentes:

1. **Custo de carga** — quantos registros vêm da fonte e quão delegável é a query.
2. **Custo de render** — quanto trabalho o template faz por linha visível.

Um app pode ter uma query perfeitamente delegada e ainda assim travar no scroll porque o template é pesado.

**Fórmulas por linha que matam o scroll**

Os antipadrões mais comuns dentro do template de uma galeria:

* **LookUp dentro do item** — uma propriedade como `Text = LookUp(Usuarios, Id = ThisItem.ResponsavelId).Nome` dispara uma chamada (ou uma varredura local) por linha visível. Com scroll, isso vira dezenas de LookUps por segundo. Resolva trazendo o nome já na query (relação/coluna expandida no Dataverse) ou materializando um mapa em coleção antes de abrir a tela.
* **Filter/CountRows aninhado** — contar filhos por linha (`CountRows(Filter(Pedidos, ClienteId = ThisItem.Id))`) é O(n) por linha renderizada. Prefira rollup column no Dataverse ou agregação pré-calculada.
* **Concatenação e formatação condicional pesada** — `Switch`/`If` encadeados em `Color`, `Visible`, `Fill` são baratos individualmente, mas somam. Se um valor é estável por linha, compute uma vez e referencie.
* **Imagens via URL que disparam request por linha** — avatares e thumbnails carregados por item geram I/O de rede durante o scroll. Considere lazy loading visual ou placeholder.

**Delegação: o warning que vira bug silencioso**

O delegation warning (o triângulo azul) não é um detalhe cosmético. Quando uma função não é delegável para a fonte, o Power Apps **baixa apenas os primeiros N registros** (padrão 500, configurável até 2000) e avalia a fórmula localmente. Em uma tabela pequena ninguém percebe; quando a tabela cresce além do limite, o app passa a **mostrar dados incompletos sem erro nenhum** — o pior tipo de bug, porque não quebra, só mente.

Pontos de atenção por fonte:

* **Dataverse** delega a maior parte de operadores comuns, mas funções como `Search` em certos casos, `in` sobre coleções e comparações com valores não-delegáveis escapam.
* **SharePoint** tem delegação mais limitada — `StartsWith` delega, mas muitas combinações com colunas calculadas ou lookup não.
* Operadores sobre o **lado direito não-delegável** (ex.: comparar com resultado de outra query) forçam avaliação local.

A regra operacional: trate todo delegation warning como dívida técnica a resolver, não como aviso a ignorar. Reescreva a fórmula para ser delegável, filtre no servidor e só então refine localmente sobre um conjunto já reduzido.

**Estratégias de arquitetura para listas grandes**

* **Filtre antes de exibir.** Nunca jogue a tabela inteira na galeria esperando o usuário rolar. Exija pelo menos um filtro delegável (status, responsável, período) que reduza o conjunto a algo razoável.
* **Paginação explícita.** Para tabelas transacionais grandes, implemente "carregar mais" com um contador, em vez de confiar no data row limit como paginação implícita.
* **Materialize dados de apoio uma vez.** Listas de opções, nomes de usuários e dimensões estáveis vão para coleções no `OnVisible`/`App.Formulas`, não para LookUp por linha.
* **Mova agregação para o servidor.** Contagens e somas por linha viram rollup column, coluna formula ou campo pré-calculado por plugin/flow.
* **Enxugue o template.** Menos controles por linha, menos propriedades com fórmula, valores estáveis computados uma vez.

**Diagnóstico com o Monitor**

Não otimize no escuro. O **Monitor** (em Advanced settings do app) mostra cada chamada de rede, o tempo de cada operação e os eventos disparados durante o scroll. É ali que você vê a galeria disparando um `LookUp` por linha, ou uma query voltando com exatamente 500 registros (sinal claro de truncamento por delegação). Combine com a função `Trace` para instrumentar fórmulas suspeitas e medir antes/depois de cada mudança.

Performance de app canvas em escala não é sobre um truque mágico, e sim sobre disciplina: reduzir o que vem da fonte, reduzir o que o template faz por linha e nunca ignorar um delegation warning. Na Dynamic Soluções, esse tipo de revisão de performance e governança de apps canvas faz parte do nosso trabalho de consultoria e dos planos de suporte contínuo — se sua empresa depende de apps críticos que já começaram a engasgar em produção, contar com uma revisão especializada costuma recuperar a experiência sem reescrever tudo do zero.



Every team running canvas apps in production eventually gets the same ticket: "the list screen is freezing." The reflex is to blame the data source (Dataverse, SharePoint, SQL), but in most cases the bottleneck is the gallery control itself and how formulas get evaluated per visible row. Understanding the gallery rendering cycle is what separates an app that scrolls smoothly from one that stutters on every scroll.

**How the gallery actually renders**

A Power Apps gallery doesn't render all rows at once — it materializes only the templates visible in the viewport plus a small buffer, and recycles those controls as the user scrolls. The practical consequence is that **every formula inside the template is re-evaluated for each row that enters the screen**. If the template has 12 controls and each has a property with a non-trivial formula, each visible row triggers dozens of Power Fx evaluations on every scroll frame.

That completely changes the optimization criterion. Reducing the number of returned records isn't enough: you have to reduce the *cost per rendered row*. The two performance axes of a gallery are independent:

1. **Load cost** — how many records come from the source and how delegable the query is.
2. **Render cost** — how much work the template does per visible row.

An app can have a perfectly delegated query and still stutter on scroll because the template is heavy.

**Per-row formulas that kill scrolling**

The most common antipatterns inside a gallery template:

* **LookUp inside the item** — a property like `Text = LookUp(Users, Id = ThisItem.OwnerId).Name` fires a call (or a local scan) per visible row. With scrolling, that becomes dozens of LookUps per second. Fix it by bringing the name along in the query (expanded relationship/column in Dataverse) or by materializing a map in a collection before opening the screen.
* **Nested Filter/CountRows** — counting children per row (`CountRows(Filter(Orders, CustomerId = ThisItem.Id))`) is O(n) per rendered row. Prefer a rollup column in Dataverse or precomputed aggregation.
* **Heavy conditional formatting** — chained `Switch`/`If` in `Color`, `Visible`, `Fill` are cheap individually, but they add up. If a value is stable per row, compute it once and reference it.
* **URL images that trigger a request per row** — avatars and thumbnails loaded per item generate network I/O during scroll. Consider visual lazy loading or placeholders.

**Delegation: the warning that becomes a silent bug**

The delegation warning (the blue triangle) isn't cosmetic. When a function can't be delegated to the source, Power Apps **downloads only the first N records** (500 by default, configurable up to 2000) and evaluates the formula locally. On a small table nobody notices; once the table grows past the limit, the app starts **showing incomplete data with no error at all** — the worst kind of bug, because it doesn't break, it just lies.

Things to watch per source:

* **Dataverse** delegates most common operators, but functions like `Search` in certain cases, `in` over collections, and comparisons against non-delegable values escape.
* **SharePoint** has more limited delegation — `StartsWith` delegates, but many combinations with calculated or lookup columns don't.
* Operators over a **non-delegable right-hand side** (e.g., comparing against another query's result) force local evaluation.

The operational rule: treat every delegation warning as technical debt to resolve, not a notice to ignore. Rewrite the formula to be delegable, filter on the server, and only then refine locally over an already-reduced set.

**Architecture strategies for large lists**

* **Filter before displaying.** Never dump the whole table into the gallery expecting the user to scroll. Require at least one delegable filter (status, owner, period) that reduces the set to something reasonable.
* **Explicit pagination.** For large transactional tables, implement a "load more" with a counter instead of relying on the data row limit as implicit pagination.
* **Materialize supporting data once.** Option lists, user names and stable dimensions go into collections in `OnVisible`/`App.Formulas`, not a per-row LookUp.
* **Move aggregation to the server.** Per-row counts and sums become rollup columns, formula columns or precomputed fields via plugin/flow.
* **Trim the template.** Fewer controls per row, fewer formula-driven properties, stable values computed once.

**Diagnosing with the Monitor**

Don't optimize blind. The **Monitor** (in the app's Advanced settings) shows every network call, the timing of each operation and the events fired during scroll. That's where you see the gallery firing a `LookUp` per row, or a query returning exactly 500 records (a clear sign of delegation truncation). Combine it with the `Trace` function to instrument suspicious formulas and measure before/after each change.

Canvas app performance at scale isn't about a magic trick — it's about discipline: reduce what comes from the source, reduce what the template does per row, and never ignore a delegation warning. At Dynamic Soluções, this kind of performance review and canvas app governance is part of our consulting work and ongoing support plans — if your business depends on critical apps that have started stuttering in production, a specialized review usually restores the experience without rewriting everything from scratch.
