---
title: "Dataverse: dependências, soluções e deploys que quebram por falta de componente"
description: "Importar uma solução gerenciada no Dataverse falha com dependências ausentes? Veja como mapear missing dependencies, dependency tracking e isolar camadas para deploys previsíveis."
date: '2026-12-27 18:25:01'
---
Todo arquiteto de Power Platform que já operou ALM em escala conhece a sensação: a solução foi exportada do Dev sem reclamação, passou pelo pipeline, e falha na importação do UAT com uma lista opaca de *missing dependencies*. O erro raramente é aleatório — ele expõe uma dependência que o Dataverse rastreou, mas que você não empacotou. Entender o modelo de dependências do Dataverse é a diferença entre um deploy determinístico e uma caçada de componentes a cada release.

**O que o Dataverse rastreia como dependência**

O Dataverse mantém um grafo de dependências entre componentes de solução na tabela `dependency` (e `dependencynode`). Toda vez que um componente referencia outro — um form que usa uma coluna, um plugin step vinculado a uma SDK message, uma view com um filtro sobre um lookup, uma business rule que lê um campo —, essa aresta é registrada. Há dois tipos que importam na prática:

* **Solution Internal** — a dependência está satisfeita dentro da própria solução. Você exportou o componente A e o componente B do qual ele depende. Importação tranquila.
* **Published / Unmanaged** — o componente depende de algo que existe no ambiente de origem (muitas vezes como customização unmanaged), mas que não foi incluído na solução exportada. É aqui que o deploy quebra no destino, porque lá esse "algo" não existe.

A armadilha clássica: no Dev, metade do time trabalha direto na default solution (unmanaged). Um componente da sua solução gerenciada acaba dependendo de uma coluna ou tabela que só existe na camada unmanaged default. No Dev funciona porque a camada unmanaged está ali. No UAT, que só recebe soluções gerenciadas, a dependência some e a importação falha.

**Missing dependencies: lendo o erro de verdade**

Quando a importação falha, o Dataverse gera um arquivo de log XML com a lista de `missingdependency`. Cada entrada traz o `required` (o componente que falta) e o `dependent` (o componente da sua solução que precisa dele), identificados por `type` numérico e `schemaname`/`id`. Em vez de adivinhar, abra esse log — ele diz exatamente qual coluna, relationship, optionset ou web resource está faltando e quem depende dele.

Via `pac CLI` você também consegue inspecionar dependências antes de exportar. E dentro do maker portal, a aba de dependências de cada componente (ou a mensagem ao tentar remover um componente) revela quem o referencia. O ponto é: nunca trate o erro como genérico — ele é sempre apontável para um par `required`/`dependent` concreto.

**Dependências que passam despercebidas**

Algumas dependências não são óbvias e são as que mais causam falha em produção:

1. **Colunas referenciadas em views e forms** — adicionar uma coluna de tabela relacionada numa view cria dependência sobre essa tabela e a coluna. Se a tabela relacionada não está na solução, quebra.
2. **Plugin steps e SDK messages** — um step registrado sobre uma mensagem custom (custom API/action) depende do PluginType e da mensagem. Esquecer o assembly ou a definição da API na solução gera missing dependency no import.
3. **Security roles em app** — um model-driven app empacotado pode depender de uma security role; a role precisa estar na solução ou já existir no destino.
4. **Connection references e environment variables** — não são dependência de metadado no sentido clássico, mas um flow dentro da solução referencia a connection reference pelo logical name; se ela não estiver empacotada, a importação acusa falta.
5. **Optionsets globais** — uma coluna choice que aponta para um global choice cria dependência sobre ele. Choices locais não têm esse problema, mas globais sim.

**Disciplina de empacotamento que elimina a surpresa**

A causa raiz da maioria das missing dependencies é empacotamento incompleto, não bug da plataforma. Algumas práticas que estabilizam o pipeline:

* **Trabalhe sempre dentro de uma solução nomeada no Dev, nunca na default solution.** Isso garante que tudo que você cria já nasce com publisher e prefixo corretos e evita dependências órfãs na camada default.
* **Adicione componentes com "include required components" de forma consciente.** O maker oferece incluir dependências automaticamente — útil, mas pode arrastar o tabela inteira quando você só queria a coluna. Prefira "add subcomponents" granular e revise o que entrou.
* **Separe soluções por camada de responsabilidade** (core/base com tabelas e colunas, soluções de app por cima) e respeite a ordem de importação: a base entra primeiro, as dependentes depois. Assim as dependências cross-solution são resolvidas por componentes já presentes no destino, não por empacotamento duplicado.
* **Valide o export rodando um import em um ambiente limpo** (ou com Solution Checker no pipeline) antes do UAT. Um ambiente que não tem sua camada unmanaged expõe imediatamente qualquer dependência pendurada.

**Quando a dependência é legítima entre soluções**

Nem toda dependência externa é erro. Em arquiteturas maduras você *quer* que a solução de app dependa da solução base — é o ponto de reuso. O que precisa existir é garantia de ordem: a solução base já importada no destino satisfaz a dependência como *solution internal* a partir de outra solução gerenciada presente. O erro só aparece quando o componente requerido não está em solução nenhuma no destino. Documentar esse grafo de dependências entre suas soluções (quem depende de quem) é parte da governança de ALM, não um detalhe.

Deploys de Dataverse só são previsíveis quando o grafo de dependências é entendido e respeitado desde o Dev. Se sua empresa opera soluções críticas e sofre com importações que falham a cada release, estruturar o ALM — camadas de solução, ordem de deploy, pipeline com validação em ambiente limpo — é o caminho para parar de debugar deploy em produção. É exatamente esse tipo de maturidade que a consultoria e os planos de suporte da Dynamic Soluções ajudam a estabelecer.



Every Power Platform architect who has run ALM at scale knows the feeling: the solution exported cleanly from Dev, went through the pipeline, and fails on UAT import with an opaque list of *missing dependencies*. The error is rarely random — it exposes a dependency that Dataverse tracked but that you didn't package. Understanding Dataverse's dependency model is the difference between a deterministic deploy and a component hunt at every release.

**What Dataverse tracks as a dependency**

Dataverse maintains a dependency graph between solution components in the `dependency` (and `dependencynode`) table. Every time a component references another — a form using a column, a plugin step bound to an SDK message, a view with a filter over a lookup, a business rule reading a field — that edge is recorded. Two types matter in practice:

* **Solution Internal** — the dependency is satisfied within the solution itself. You exported component A and component B that it depends on. Smooth import.
* **Published / Unmanaged** — the component depends on something that exists in the source environment (often as an unmanaged customization) but wasn't included in the exported solution. This is where the deploy breaks on the target, because over there that "something" doesn't exist.

The classic trap: in Dev, half the team works directly in the default solution (unmanaged). A component in your managed solution ends up depending on a column or table that only exists in the unmanaged default layer. It works in Dev because the unmanaged layer is right there. In UAT, which only receives managed solutions, that dependency vanishes and the import fails.

**Missing dependencies: actually reading the error**

When the import fails, Dataverse produces an XML log file with the list of `missingdependency`. Each entry carries the `required` (the missing component) and the `dependent` (the component in your solution that needs it), identified by numeric `type` and `schemaname`/`id`. Instead of guessing, open that log — it tells you exactly which column, relationship, optionset or web resource is missing and who depends on it.

With the `pac CLI` you can also inspect dependencies before exporting. And inside the maker portal, each component's dependency tab (or the message when you try to remove a component) reveals who references it. The point is: never treat the error as generic — it always points to a concrete `required`/`dependent` pair.

**Dependencies that slip through**

Some dependencies aren't obvious and are the ones that most often fail in production:

1. **Columns referenced in views and forms** — adding a related-table column to a view creates a dependency on that table and column. If the related table isn't in the solution, it breaks.
2. **Plugin steps and SDK messages** — a step registered on a custom message (custom API/action) depends on the PluginType and the message. Forgetting the assembly or the API definition in the solution produces a missing dependency on import.
3. **Security roles in an app** — a packaged model-driven app may depend on a security role; the role must be in the solution or already exist on the target.
4. **Connection references and environment variables** — not metadata dependencies in the classic sense, but a flow inside the solution references the connection reference by logical name; if it isn't packaged, the import flags it as missing.
5. **Global optionsets** — a choice column pointing to a global choice creates a dependency on it. Local choices don't have this problem, but global ones do.

**Packaging discipline that removes the surprise**

The root cause of most missing dependencies is incomplete packaging, not a platform bug. A few practices that stabilize the pipeline:

* **Always work inside a named solution in Dev, never the default solution.** This ensures everything you create is born with the correct publisher and prefix and avoids orphan dependencies in the default layer.
* **Add components with "include required components" deliberately.** The maker offers to include dependencies automatically — handy, but it can drag the whole table in when you only wanted the column. Prefer granular "add subcomponents" and review what came in.
* **Split solutions by responsibility layer** (core/base with tables and columns, app solutions on top) and respect import order: base goes first, dependents after. Cross-solution dependencies are then resolved by components already present on the target, not by duplicate packaging.
* **Validate the export by running an import in a clean environment** (or with Solution Checker in the pipeline) before UAT. An environment that lacks your unmanaged layer immediately exposes any dangling dependency.

**When the dependency is legitimate across solutions**

Not every external dependency is an error. In mature architectures you *want* the app solution to depend on the base solution — that's the reuse point. What must exist is an ordering guarantee: the base solution already imported on the target satisfies the dependency as *solution internal* from another managed solution present. The error only appears when the required component is in no solution at all on the target. Documenting that dependency graph across your solutions (who depends on whom) is part of ALM governance, not a detail.

Dataverse deploys are only predictable when the dependency graph is understood and respected from Dev onward. If your company runs critical solutions and suffers imports that fail at every release, structuring ALM — solution layers, deploy order, a pipeline with clean-environment validation — is the path to stop debugging deploys in production. That's exactly the kind of maturity the Dynamic Soluções consulting and support plans help establish.
