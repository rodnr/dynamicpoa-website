---
title: "Power BI: campos calculados no Query Editor vs DAX no modelo"
description: "Criar uma coluna em Power Query (M) ou em DAX muda armazenamento, refresh e performance. Entenda o critério técnico para decidir onde cada cálculo deve viver."
date: '2026-12-17 18:17:31'
---
Uma pergunta aparentemente trivial aparece em quase todo projeto de Power BI que chega com dívida técnica: aquele campo derivado — uma concatenação, uma faixa de valor, uma flag de status — deveria ter sido criado no Power Query (linguagem M) ou como coluna calculada em DAX? As duas rotas produzem uma coluna que aparece no modelo e funciona num visual. Mas o que acontece por baixo é completamente diferente, e a escolha errada aparece em refresh lento, modelo inchado e cálculos que não se comportam como você esperava.

**O que muda no momento em que cada coluna é materializada**

A diferença fundamental é *quando* e *onde* o valor é computado:

* **Coluna em Power Query (M)**: calculada durante o refresh, antes de os dados entrarem no VertiPaq. O resultado é persistido como qualquer outra coluna da tabela e comprimido pelo engine. Em runtime (ao abrir o relatório), ela já está pronta — zero custo de avaliação na consulta.
* **Coluna calculada em DAX**: também é persistida e comprimida, mas é avaliada *depois* da carga, pelo engine DAX, usando o modelo já montado (relacionamentos e outras colunas já disponíveis). Ela recalcula a cada refresh do dataset, mesmo que a tabela base não tenha mudado naquela partição.
* **Medida DAX**: não é uma coluna — é avaliada em tempo de consulta, no contexto do visual, e não ocupa espaço no modelo. É a opção certa para a maioria das agregações, mas não substitui uma coluna quando você precisa fatiar/filtrar/agrupar por aquele valor.

**Quando o cálculo pertence ao Power Query**

A regra prática: se o valor depende apenas de outras colunas *da mesma linha* e pode ser resolvido na origem, empurre para o M — idealmente com query folding, para que a transformação vire SQL executado na fonte em vez de rodar na máquina do gateway. Casos típicos:

* Limpeza e normalização (trim, upper/lower, substituição de valores, tipos de dados).
* Concatenação de chave de negócio para relacionamento ou alternate key.
* Faixas estáticas (classificar valor em "Pequeno/Médio/Grande") que não dependem do contexto do relatório.
* Qualquer coluna que você vai usar como dimensão para filtrar ou agrupar e que não precisa enxergar outras tabelas.

Fazer isso no M mantém o modelo mais previsível: a coluna está pronta antes do engine montar nada, a compressão tende a ser melhor (o M processa em ordem de linha e o VertiPaq comprime o resultado final), e você não paga avaliação DAX no refresh.

**Quando a coluna calculada em DAX é a resposta certa**

DAX como coluna só se justifica quando o cálculo precisa de algo que o Power Query não tem na mesma linha: relacionamentos já resolvidos, funções de contexto, ou valores de outras tabelas. Exemplos legítimos:

* `RELATED` / `LOOKUPVALUE` para trazer um atributo de uma dimensão relacionada para a fato (quando não dá para fazer o join no M sem fan-out).
* Ranking ou numeração dependente do conjunto (`RANKX` materializado).
* Classificação que depende de uma medida ou de agregação de outra tabela.
* Colunas que alimentam RLS estática/dinâmica e precisam de lógica relacional.

O custo é real: cada coluna DAX recalcula no refresh, consome memória durante o processamento e pode criar dependências circulares silenciosas quando cruza relacionamentos. Em modelos grandes, abusar de colunas DAX é uma das causas mais comuns de refresh que estoura a janela.

**O erro que mais aparece em produção**

O antipadrão clássico é recriar em DAX, por conforto da interface do Desktop, uma coluna que deveria estar no M — tipicamente uma concatenação ou uma condição simples por linha. O relatório funciona, mas você perdeu query folding, moveu processamento para o engine DAX e inflou o tempo de refresh sem ganho nenhum. O inverso também acontece: tentar resolver no Power Query algo que depende de relacionamento, acabando em um merge pesado que quebra o folding e multiplica linhas.

Um roteiro de decisão enxuto:

1. É uma agregação para o visual? → **medida DAX**, não coluna.
2. O valor depende só de colunas da mesma linha e resolve na origem? → **Power Query (M)**, de preferência com folding.
3. Precisa de relacionamento, contexto ou valor de outra tabela, e você vai filtrar/agrupar por ele? → **coluna DAX**.
4. Na dúvida entre M e DAX para uma coluna estática: prefira M — menos custo de refresh e modelo mais previsível.

**Fechamento**

Colocar o cálculo na camada certa é o que separa um modelo que atualiza em minutos de um que trava a cada refresh. A disciplina de empurrar transformação por linha para o Power Query (com folding) e reservar DAX para o que realmente precisa de contexto relacional é um dos ajustes de maior retorno em modelos corporativos. Se sua empresa opera relatórios Power BI em escala e sente o refresh crescendo sem controle, a equipe da Dynamic Soluções pode ajudar a revisar modelagem, governança e performance antes que o problema vire gargalo de negócio.



A seemingly trivial question shows up in nearly every Power BI project that arrives with technical debt: that derived field — a concatenation, a value band, a status flag — should it have been created in Power Query (the M language) or as a calculated column in DAX? Both routes produce a column that shows up in the model and works in a visual. But what happens underneath is completely different, and the wrong choice surfaces as slow refresh, bloated models, and calculations that don't behave the way you expected.

**What changes the moment each column is materialized**

The fundamental difference is *when* and *where* the value is computed:

* **Power Query (M) column**: computed during refresh, before the data enters VertiPaq. The result is persisted like any other table column and compressed by the engine. At runtime (when the report opens) it's already done — zero evaluation cost at query time.
* **DAX calculated column**: also persisted and compressed, but evaluated *after* load by the DAX engine, using the fully built model (relationships and other columns already available). It recomputes on every dataset refresh, even if the base table in that partition hasn't changed.
* **DAX measure**: not a column — it's evaluated at query time, in the visual's context, and takes no space in the model. It's the right option for most aggregations, but it doesn't replace a column when you need to slice/filter/group by that value.

**When the calculation belongs in Power Query**

The practical rule: if the value depends only on other columns *in the same row* and can be resolved at the source, push it into M — ideally with query folding, so the transformation turns into SQL executed at the source rather than running on the gateway machine. Typical cases:

* Cleanup and normalization (trim, upper/lower, value replacement, data types).
* Concatenating a business key for a relationship or alternate key.
* Static bands (classifying a value into "Small/Medium/Large") that don't depend on report context.
* Any column you'll use as a dimension to filter or group that doesn't need to see other tables.

Doing this in M keeps the model more predictable: the column is ready before the engine builds anything, compression tends to be better (M processes in row order and VertiPaq compresses the final result), and you don't pay DAX evaluation during refresh.

**When a DAX calculated column is the right answer**

A DAX column only justifies itself when the calculation needs something Power Query doesn't have on the same row: relationships already resolved, context functions, or values from other tables. Legitimate examples:

* `RELATED` / `LOOKUPVALUE` to pull an attribute from a related dimension into the fact (when you can't do the join in M without fan-out).
* Ranking or numbering that depends on the set (`RANKX` materialized).
* Classification that depends on a measure or an aggregation of another table.
* Columns feeding static/dynamic RLS that require relational logic.

The cost is real: every DAX column recomputes on refresh, consumes memory during processing, and can create silent circular dependencies when it crosses relationships. In large models, overusing DAX columns is one of the most common causes of refresh blowing past its window.

**The mistake that shows up most in production**

The classic antipattern is recreating in DAX — for the comfort of the Desktop interface — a column that should live in M, typically a concatenation or a simple per-row condition. The report works, but you've lost query folding, moved processing to the DAX engine, and inflated refresh time with no gain. The reverse also happens: trying to resolve in Power Query something that depends on a relationship, ending in a heavy merge that breaks folding and multiplies rows.

A lean decision guide:

1. Is it an aggregation for the visual? → **DAX measure**, not a column.
2. Does the value depend only on same-row columns and resolve at the source? → **Power Query (M)**, preferably folding.
3. Does it need a relationship, context, or a value from another table, and will you filter/group by it? → **DAX column**.
4. In doubt between M and DAX for a static column: prefer M — less refresh cost and a more predictable model.

**Closing**

Putting the calculation in the right layer is what separates a model that refreshes in minutes from one that stalls on every refresh. The discipline of pushing per-row transformation into Power Query (with folding) and reserving DAX for what truly needs relational context is one of the highest-return adjustments in enterprise models. If your company runs Power BI reports at scale and feels refresh times growing out of control, the Dynamic Soluções team can help review modeling, governance, and performance before the problem becomes a business bottleneck.
