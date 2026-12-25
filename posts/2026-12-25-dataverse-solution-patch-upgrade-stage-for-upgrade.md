---
title: "Dataverse: solution patch vs upgrade vs stage for upgrade na prática"
description: "Entenda como escolher entre patch, upgrade e stage for upgrade ao publicar soluções gerenciadas no Dataverse e evitar que componentes removidos fiquem órfãos em produção."
date: '2026-12-25 19:15:27'
---
Quem publica soluções gerenciadas no Dataverse em produção mais cedo ou mais tarde encontra uma decisão que o portal de ambientes não explica bem: ao importar uma nova versão de uma solução, deve usar **upgrade**, **stage for upgrade** ou **update**? E quando vale empacotar um **patch** em vez de uma versão nova? A escolha errada aqui não dá erro vermelho na hora — ela se manifesta semanas depois, como um campo que deveria ter sido removido ainda aparecendo em formulário, um plugin step órfão disparando ou uma solução que ninguém mais consegue reimportar limpa. Vale entender o que cada modo faz com a camada gerenciada.

**Os três modos de importação e o que cada um faz com os componentes removidos**

Quando você importa uma versão nova de uma solução já instalada, o Dataverse oferece caminhos diferentes, e a diferença crítica está no tratamento de componentes que existiam na versão anterior e não existem mais na nova.

* **Update** substitui a solução gerenciada no lugar, mas **não remove** componentes que sumiram entre uma versão e outra. Se a v1 tinha uma coluna `custo_antigo` e a v2 não traz mais essa coluna, após um update ela continua lá — órfã, sem dono na solução. É o modo mais rápido e o mais perigoso para higiene de longo prazo.
* **Upgrade** faz o que a maioria das pessoas espera de um deploy: instala a nova versão e **remove** os componentes que não existem mais nela, deixando o ambiente consistente com o que você empacotou. É o modo correto para a maioria dos deploys que mudam estrutura.
* **Stage for Upgrade** importa a nova versão como um *holding solution* separado, sem aplicar o upgrade imediatamente. O upgrade (com a remoção de órfãos) só acontece quando você explicitamente aplica. Serve para janelas em que você quer subir o pacote, validar e só então consolidar — e para casos em que há dependências a resolver antes da remoção.

O ponto que pega as equipes desprevenidas: pipelines, `pac solution import` e a própria UI nem sempre deixam esse modo explícito, e o default histórico de muitas ferramentas tende a `update`. Resultado: ambientes que acumulam colunas, steps e web resources mortos por anos.

**Patch: para que serve e onde ele atrapalha**

Um **patch** é uma solução derivada de uma base, que carrega apenas um subconjunto de componentes alterados. Ele parece atraente porque o pacote é menor e a importação é rápida — ideal para um hotfix pontual.

Mas patch tem um custo de governança que raramente é lembrado:

* Patches **só adicionam ou atualizam** componentes; não removem. Um patch nunca vai limpar um campo obsoleto.
* Você acumula uma cadeia de patches sobre a base, e em algum momento precisa fazer **rollup** (consolidar todos os patches de volta na base) para manter a solução gerenciável. Equipes que esquecem o rollup acabam com uma pilha de patches difícil de raciocinar.
* Patches são ótimos para correções urgentes entre releases planejados, mas **não** devem virar o mecanismo principal de deploy. Mudança estrutural recorrente pede versão nova com upgrade.

Regra prática: patch é exceção controlada para hotfix; upgrade é o fluxo normal de release.

**Por que órfãos importam mais do que parece**

Um componente órfão não é só sujeira estética. Ele tem efeitos concretos em produção:

* Um plugin step órfão **continua executando** no event framework, podendo disparar lógica que você achava que tinha removido.
* Uma coluna órfã continua ocupando o schema, aparecendo em views, em exports e no dicionário de dados — e confunde quem mantém o modelo.
* Um web resource ou JavaScript órfão pode continuar referenciado por um formulário antigo e quebrar silenciosamente.
* Pior: quando a solução órfã perde o dono gerenciado, resolver depende de deletar manualmente o componente, o que nem sempre é possível se houver dependências.

Essa é a razão de o `upgrade` ser o padrão defensável: ele mantém o ambiente igual ao que está versionado no seu repositório de origem, sem acúmulo invisível.

**Como isso se integra ao seu pipeline de ALM**

Se você usa Power Platform Pipelines ou Azure DevOps, a recomendação é explicitar o modo em vez de aceitar o default:

1. No `pac solution import`, use o modo de upgrade quando a versão mudar estrutura, e reserve stage-for-upgrade para janelas com validação antes da consolidação.
2. Trate `update` como exceção — útil em cenários onde você sabe que nada foi removido e quer o deploy mais rápido, mas documente essa decisão.
3. Mantenha um inventário periódico de componentes do ambiente (via Web API ou `pac`) comparado com o que está na solução de origem, para caçar órfãos herdados de deploys antigos feitos em `update`.
4. Para patches, mantenha disciplina de rollup antes de iniciar o próximo ciclo de release, para não arrastar a cadeia indefinidamente.

**Roteiro de decisão rápido**

* Release planejado que muda estrutura (adiciona e remove componentes) → **upgrade**.
* Release com janela de validação antes de consolidar remoções → **stage for upgrade** e depois aplicar.
* Deploy em que você tem certeza de que nada foi removido e quer rapidez → **update** (documentado).
* Hotfix urgente de poucos componentes entre releases → **patch**, com rollup planejado.

ALM previsível no Dataverse é menos sobre ferramenta e mais sobre disciplina: escolher conscientemente o modo de importação e não deixar órfãos se acumularem. Se a sua empresa opera soluções críticas em produção e quer uma esteira de deploy confiável, sem surpresas de componentes mortos ou ambientes que divergem do repositório, a Dynamic Soluções ajuda a desenhar e operar esse processo de governança de ponta a ponta.



Anyone who publishes managed solutions to Dataverse in production eventually runs into a decision the environment portal doesn't explain well: when importing a new version of a solution, should you use **upgrade**, **stage for upgrade** or **update**? And when is it worth packaging a **patch** instead of a new version? The wrong choice here doesn't throw a red error at the moment — it surfaces weeks later, as a field that should have been removed still showing on a form, an orphaned plugin step firing, or a solution nobody can cleanly reimport anymore. It's worth understanding what each mode does to the managed layer.

**The three import modes and what each does with removed components**

When you import a new version of an already-installed solution, Dataverse offers different paths, and the critical difference lies in how it handles components that existed in the previous version and no longer exist in the new one.

* **Update** replaces the managed solution in place, but **does not remove** components that disappeared between versions. If v1 had a `old_cost` column and v2 no longer ships it, after an update it stays there — orphaned, with no owner in the solution. It's the fastest mode and the most dangerous for long-term hygiene.
* **Upgrade** does what most people expect from a deploy: it installs the new version and **removes** components that no longer exist in it, leaving the environment consistent with what you packaged. It's the correct mode for most deploys that change structure.
* **Stage for Upgrade** imports the new version as a separate *holding solution*, without applying the upgrade immediately. The upgrade (with orphan removal) only happens when you explicitly apply it. It's useful for windows where you want to stage the package, validate, and only then consolidate — and for cases where there are dependencies to resolve before removal.

The point that catches teams off guard: pipelines, `pac solution import` and the UI itself don't always make this mode explicit, and the historical default of many tools tends toward `update`. The result: environments that accumulate dead columns, steps and web resources over years.

**Patch: what it's for and where it gets in the way**

A **patch** is a solution derived from a base, carrying only a subset of changed components. It looks attractive because the package is smaller and the import is fast — ideal for a targeted hotfix.

But patches carry a governance cost that's rarely remembered:

* Patches **only add or update** components; they don't remove. A patch will never clean up an obsolete field.
* You accumulate a chain of patches over the base, and at some point you need to **roll up** (consolidate all patches back into the base) to keep the solution manageable. Teams that forget the rollup end up with a stack of patches that's hard to reason about.
* Patches are great for urgent fixes between planned releases, but should **not** become the main deployment mechanism. Recurring structural change calls for a new version with upgrade.

Rule of thumb: a patch is a controlled exception for a hotfix; upgrade is the normal release flow.

**Why orphans matter more than they seem**

An orphaned component isn't just cosmetic clutter. It has concrete effects in production:

* An orphaned plugin step **keeps executing** in the event framework, potentially firing logic you thought you had removed.
* An orphaned column keeps occupying the schema, showing up in views, exports and the data dictionary — confusing whoever maintains the model.
* An orphaned web resource or JavaScript may still be referenced by an old form and break silently.
* Worse: once the orphaned solution loses its managed owner, fixing it depends on manually deleting the component, which isn't always possible if dependencies exist.

This is why `upgrade` is the defensible default: it keeps the environment identical to what's versioned in your source repository, with no invisible buildup.

**How this fits into your ALM pipeline**

If you use Power Platform Pipelines or Azure DevOps, the recommendation is to make the mode explicit rather than accept the default:

1. In `pac solution import`, use upgrade mode when the version changes structure, and reserve stage-for-upgrade for windows with validation before consolidation.
2. Treat `update` as an exception — useful in scenarios where you know nothing was removed and you want the fastest deploy, but document that decision.
3. Keep a periodic inventory of environment components (via Web API or `pac`) compared against what's in the source solution, to hunt down orphans inherited from old deploys done in `update`.
4. For patches, keep rollup discipline before starting the next release cycle, so you don't drag the chain on indefinitely.

**Quick decision guide**

* Planned release that changes structure (adds and removes components) → **upgrade**.
* Release with a validation window before consolidating removals → **stage for upgrade**, then apply.
* Deploy where you're certain nothing was removed and want speed → **update** (documented).
* Urgent hotfix of a few components between releases → **patch**, with a planned rollup.

Predictable ALM in Dataverse is less about tooling and more about discipline: consciously choosing the import mode and not letting orphans accumulate. If your company runs critical solutions in production and wants a reliable deploy pipeline — free of dead-component surprises or environments that drift from the repository — Dynamic Soluções helps design and operate that governance process end to end.
