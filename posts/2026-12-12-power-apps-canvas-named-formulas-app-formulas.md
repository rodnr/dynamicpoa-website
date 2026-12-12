---
title: "Power Apps Canvas: formulas named e App.Formulas contra OnStart"
description: "Named formulas no Power Apps canvas substituem variaveis de OnStart por valores declarativos e reativos. Veja o impacto em performance e manutencao."
date: '2026-12-12 06:27:51'
---
Todo app canvas de porte acabou acumulando um `OnStart` gigante: `Set` atras de `Set`, `Collect` de tabelas de referencia, leitura do usuario atual, calculo de temas e configuracoes. Esse padrao imperativo e a maior fonte de telas brancas na abertura e de bugs sutis de "valor que nao atualiza". As **named formulas** (`App.Formulas`) sao a resposta declarativa e reativa da plataforma para boa parte disso, e mudam a forma como voce estrutura o estado de um app corporativo.

**O que muda: imperativo vs declarativo**

Uma variavel criada com `Set(gblUsuario, User())` no `OnStart` e imperativa: ela so recebe valor quando a linha executa, e so muda quando outro `Set` roda. Se o `OnStart` falha no meio ou demora, a variavel fica vazia ou desatualizada. Uma named formula declarada em `App.Formulas` e diferente:

```
UsuarioAtual = User();
MinhasConfiguracoes = LookUp(Configuracoes, Email = User().Email);
TemaEscuro = MinhasConfiguracoes.ModoEscuro;
```

Aqui voce nao esta atribuindo valor — esta **definindo o que a formula significa**. O Power Fx avalia `UsuarioAtual` quando algo realmente precisa dela, e reavalia automaticamente quando uma dependencia muda. E uma definicao, nao um comando. Isso elimina toda uma classe de bug de ordem de execucao: named formulas nao tem ordem, cada uma e um no de um grafo de dependencias que a plataforma resolve sozinha.

**O impacto em performance de abertura**

O ganho pratico mais visivel e na abertura do app. Valores em `OnStart` sao calculados de forma sincrona e sequencial antes de o usuario ver a primeira tela — e o app fica preso ate o ultimo `Set` terminar. Named formulas sao avaliadas sob demanda (lazy): se a tela inicial nao usa `MinhasConfiguracoes`, essa consulta ao Dataverse nem roda na abertura. O trabalho e empurrado para o momento em que o valor e de fato lido, distribuindo o custo em vez de concentra-lo no `OnStart`.

Na pratica, migrar um `OnStart` pesado para named formulas costuma derrubar o tempo de carga perceptivel de forma significativa, porque voce para de pagar adiantado por dados que muitas telas nunca abrem.

**O que migrar — e o que NAO migrar**

Nem tudo cabe em named formula. O criterio e simples: named formula e para **valor derivado e deterministico**, nao para efeito colateral.

* Migre: leitura do usuario, consultas de referencia (`LookUp`/`Filter` de tabelas de config), calculos de tema, constantes derivadas, listas estaticas. Qualquer coisa que seja "isto e sempre igual a aquela expressao".
* Mantenha imperativo: `Collect`/`ClearCollect` em colecoes que voce escreve e muta, `Navigate`, `Patch`, `Set` de estado que o usuario altera clicando (um filtro de tela, um registro selecionado). Named formula nao pode ter efeito colateral e nao pode ser reatribuida em um `OnSelect`.

A regra de bolso: se o valor **so depende** de outros dados e nunca e "setado" por uma interacao, vira named formula. Se ele representa um estado que o usuario controla, continua variavel.

**Armadilhas de producao**

* **Nao sao constantes de runtime cacheadas eternamente.** Uma named formula reavalia quando suas dependencias mudam. Se ela faz `LookUp` no Dataverse e voce espera que o valor "congele" no inicio da sessao, cuidado: dependendo do que ela referencia, pode reconsultar. Para um snapshot imutavel do inicio da sessao, `Set` no `OnStart` ainda e o caminho.
* **Delegacao continua valendo.** Named formula nao magica a delegacao: um `Filter` nao delegavel dentro dela sofre o mesmo limite de 500/2000 linhas. Trate a formula como qualquer outra expressao Power Fx.
* **Depuracao diferente.** Como nao ha ordem de execucao, voce nao "segue o passo a passo" como num `OnStart`. Use o painel de formulas e o Monitor para ver quando cada uma e avaliada.
* **`App.Formulas` e configuracao de app, versionada com o app** — trate mudancas nela com a mesma disciplina de ALM (ambientes Dev/Test/Prod, solucao gerenciada) de qualquer outra parte do canvas.

**Roteiro pratico**

1. Abra o `OnStart` atual e classifique cada linha: derivado/deterministico vai para `App.Formulas`; efeito colateral/estado mutavel fica.
2. Mova as leituras de usuario e as tabelas de referencia para named formulas primeiro — sao o maior ganho de abertura.
3. Substitua as referencias a `gblXxx` por `Xxx` no app inteiro.
4. Meca o tempo de abertura antes e depois com o Monitor.
5. Mantenha no `OnStart` so o que precisa mesmo ser inicializado de forma imperativa.

Reestruturar o estado de um app canvas corporativo — named formulas, delegacao, concorrencia, ALM — e exatamente o tipo de refino que separa um app que trava na abertura de um que escala. Se sua equipe quer revisar a arquitetura de apps criticos em Power Platform, os planos de suporte e o portal self-service da Dynamic Solucoes existem para isso.



Every sizable canvas app ends up accumulating a giant `OnStart`: `Set` after `Set`, `Collect` of reference tables, reading the current user, computing themes and settings. This imperative pattern is the biggest source of white screens on launch and of subtle "the value doesn't update" bugs. **Named formulas** (`App.Formulas`) are the platform's declarative, reactive answer to much of this, and they change how you structure state in a corporate app.

**What changes: imperative vs declarative**

A variable created with `Set(gblUser, User())` in `OnStart` is imperative: it only gets a value when the line runs, and only changes when another `Set` runs. If `OnStart` fails halfway or runs slowly, the variable is empty or stale. A named formula declared in `App.Formulas` is different:

```
CurrentUser = User();
MySettings = LookUp(Settings, Email = User().Email);
DarkTheme = MySettings.DarkMode;
```

Here you aren't assigning a value — you're **defining what the formula means**. Power Fx evaluates `CurrentUser` when something actually needs it, and re-evaluates automatically when a dependency changes. It's a definition, not a command. This eliminates an entire class of execution-order bugs: named formulas have no order; each one is a node in a dependency graph that the platform resolves on its own.

**The impact on launch performance**

The most visible practical gain is in app launch. Values in `OnStart` are computed synchronously and sequentially before the user sees the first screen — and the app is blocked until the last `Set` finishes. Named formulas are evaluated on demand (lazy): if the initial screen doesn't use `MySettings`, that Dataverse query doesn't even run on launch. The work is pushed to the moment the value is actually read, spreading the cost instead of concentrating it in `OnStart`.

In practice, migrating a heavy `OnStart` to named formulas usually cuts perceived load time significantly, because you stop paying up front for data that many screens never open.

**What to migrate — and what NOT to**

Not everything fits in a named formula. The criterion is simple: named formulas are for **derived, deterministic values**, not for side effects.

* Migrate: reading the user, reference queries (`LookUp`/`Filter` of config tables), theme calculations, derived constants, static lists. Anything that is "this is always equal to that expression".
* Keep imperative: `Collect`/`ClearCollect` into collections you write and mutate, `Navigate`, `Patch`, `Set` of state the user changes by clicking (a screen filter, a selected record). A named formula cannot have side effects and cannot be reassigned in an `OnSelect`.

Rule of thumb: if the value **only depends** on other data and is never "set" by an interaction, it becomes a named formula. If it represents state the user controls, it stays a variable.

**Production pitfalls**

* **They are not runtime constants cached forever.** A named formula re-evaluates when its dependencies change. If it does a `LookUp` in Dataverse and you expect the value to "freeze" at the start of the session, be careful: depending on what it references, it may re-query. For an immutable snapshot of session start, `Set` in `OnStart` is still the path.
* **Delegation still applies.** Named formulas don't magically fix delegation: a non-delegable `Filter` inside one suffers the same 500/2000-row limit. Treat the formula like any other Power Fx expression.
* **Different debugging.** Since there's no execution order, you don't "step through" it like `OnStart`. Use the formula pane and the Monitor to see when each one is evaluated.
* **`App.Formulas` is app configuration, versioned with the app** — treat changes to it with the same ALM discipline (Dev/Test/Prod environments, managed solution) as any other part of the canvas.

**Practical roadmap**

1. Open the current `OnStart` and classify each line: derived/deterministic goes to `App.Formulas`; side effect/mutable state stays.
2. Move user reads and reference tables to named formulas first — they're the biggest launch gain.
3. Replace references to `gblXxx` with `Xxx` across the whole app.
4. Measure launch time before and after with the Monitor.
5. Keep in `OnStart` only what genuinely needs imperative initialization.

Restructuring the state of a corporate canvas app — named formulas, delegation, concurrency, ALM — is exactly the kind of refinement that separates an app that stalls on launch from one that scales. If your team wants to review the architecture of critical Power Platform apps, Dynamic Solucoes' support plans and self-service portal exist for that.
