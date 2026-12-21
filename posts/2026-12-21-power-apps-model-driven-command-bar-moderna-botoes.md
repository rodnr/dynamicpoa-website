---
title: "Power Apps model-driven: command bar moderna com JavaScript e Power Fx"
description: "A ribbon do model-driven ganhou editor moderno: entenda como criar botões com visibilidade dinâmica em JavaScript ou Power Fx sem recorrer ao Ribbon Workbench."
date: '2026-12-21 21:37:13'
---
A barra de comandos (command bar) dos model-driven apps é um dos pontos onde mais se acumula dívida técnica silenciosa. Por anos a única forma séria de customizá-la foi o Ribbon Workbench, editando o RibbonDiffXml na unha. Hoje existe o **modern command bar designer**, com suporte a Power Fx, e a decisão entre os dois caminhos deixou de ser óbvia. Quem opera model-driven em escala precisa entender o que mudou por baixo para não misturar paradigmas e acabar com botões que ninguém consegue manter.

**O que é a command bar, de verdade**

A command bar que aparece no topo de uma main form, de uma view/grid ou de uma subgrid não é um objeto único: são quatro locais distintos (Main grid, Main form, Subgrid view e Associated view), cada um com sua própria coleção de comandos. Cada botão tem três ingredientes:

* **Visibility** — se o botão aparece (enable rules / display rules no modelo clássico).
* **Action** — o que ele executa ao ser clicado.
* **Command** — a amarração entre os dois, com os parâmetros passados para a ação.

No modelo clássico tudo isso vive no RibbonDiffXml da tabela, um XML notoriamente verboso onde display rules e enable rules referenciam funções JavaScript por nome de biblioteca. É poderoso, mas ilegível e difícil de versionar com clareza em solução.

**O que o modern command designer mudou**

O designer moderno (acessível por *Edit command bar* no maker portal) reescreve essa experiência. O ganho central é poder definir a lógica de **visibilidade e a ação em Power Fx**, direto no designer, sem escrever uma linha de JavaScript nem tocar em XML:

* A **Visible** de um botão vira uma expressão Power Fx que retorna booleano — por exemplo, mostrar *Aprovar* só quando `Self.Selected.Item.'Status Reason' = 'Em análise'` e o usuário pertencer a uma equipe específica.
* A **ação OnSelect** também é Power Fx: `Patch`, `Notify`, `Navigate`, chamadas a uma custom API via `Environment` ou flows, tudo no mesmo paradigma de canvas.

Isso elimina a cerimônia de registrar uma web resource JavaScript, referenciá-la no XML e esperar o cache do navegador para testar. Para a maioria das regras de negócio de UI (habilitar/esconder por status, por role, por seleção na grid), o Power Fx resolve com muito menos atrito.

**Quando ainda vale JavaScript / Client API**

Power Fx na command bar não cobre tudo. Continue no JavaScript (via Client API) quando:

* Você precisa de **lógica assíncrona complexa** antes de agir — múltiplas chamadas à Web API encadeadas, agregações, validações que dependem de dados não disponíveis na seleção.
* O botão manipula o **formContext** de forma fina (abrir diálogos customizados, alterar vários controles, disparar `data.save` com tratamento de erro elaborado).
* Há **reuso pesado** entre tabelas/forms, onde uma biblioteca JavaScript bem estruturada evita duplicar expressões Power Fx em dezenas de comandos.
* Você depende de recursos ainda não expostos no Power Fx da command bar (certos namespaces de `Xrm.Utility`, por exemplo).

A regra prática: regra de visibilidade determinística e ação simples/declarativa → Power Fx; orquestração assíncrona ou manipulação profunda de UI → Client API em web resource.

**Armadilhas de produção**

Independentemente do caminho, há cuidados que separam uma command bar sustentável de uma bomba de manutenção:

1. **Performance de visibilidade.** Toda expressão/regra de visibilidade é avaliada no carregamento da barra. Visibilidade que faz lookup remoto (Web API no JavaScript, ou leitura pesada em Power Fx) atrasa a renderização e pisca o botão. Prefira avaliar sobre dados já carregados na seleção/no form.
* **Comandos clássicos e modernos coexistindo.** Se a tabela já tem RibbonDiffXml legado, o designer moderno convive com ele — e isso gera confusão sobre *onde* um botão está definido. Inventarie antes de migrar; não espalhe metade em XML e metade no designer sem documentar.
* **ALM e solução gerenciada.** Comandos são componentes de solução. Mudanças feitas no designer moderno precisam entrar na solução correta e seguir o pipeline Dev→Test→Prod; editar direto em produção cria unmanaged layer que trava deploys futuros (o mesmo problema de camadas que afeta qualquer componente).
* **Segurança não é visibilidade.** Esconder um botão por role é UX, não controle de acesso. A regra de negócio real (quem pode mudar o status) tem que estar no servidor — plugin ou business rule de entidade. Um botão escondido não impede uma chamada direta à Web API.
* **Seleção na grid.** Em Main grid/Subgrid, `Self.Selected.AllItems` e `Self.Selected.Item` se comportam diferente para seleção única vs múltipla; botões que agem em lote precisam tratar o caso de zero e de N selecionados explicitamente.

**Um roteiro de decisão**

Antes de abrir o Ribbon Workbench por reflexo, pergunte:

1. A lógica é de visibilidade determinística sobre dados da seleção/form e a ação é `Patch`/`Navigate`/flow? → **Power Fx no modern designer.**
2. Precisa de encadeamento assíncrono, manipulação fina de formContext ou reuso em larga escala? → **JavaScript via Client API**, registrado como web resource e referenciado no comando.
3. A tabela tem muito RibbonDiffXml legado e você só precisa ajustar um botão existente? → avalie manter no **Ribbon Workbench** para não fragmentar, mas planeje a migração.
4. A regra protege dados sensíveis? → implemente a validação real no **servidor**, independentemente do botão.

Modernizar a command bar não é só estética: é reduzir o custo de manter a camada de interação dos seus model-driven apps. Na Dynamic Soluções ajudamos times a padronizar essa camada — decidindo caso a caso entre Power Fx e Client API, organizando os comandos em soluções gerenciadas com ALM previsível e garantindo que a regra de negócio crítica viva no servidor, onde ela realmente protege. Se seus aplicativos corporativos já operam em escala e a ribbon virou um ponto cego, vale conversar sobre estruturar isso com governança.



The command bar of model-driven apps is one of the spots where silent technical debt piles up fastest. For years, the only serious way to customize it was the Ribbon Workbench, editing the RibbonDiffXml by hand. Today there's the **modern command bar designer**, with Power Fx support, and the choice between the two paths is no longer obvious. Anyone running model-driven apps at scale needs to understand what changed under the hood to avoid mixing paradigms and ending up with buttons nobody can maintain.

**What the command bar actually is**

The command bar at the top of a main form, a view/grid, or a subgrid is not a single object: there are four distinct locations (Main grid, Main form, Subgrid view, and Associated view), each with its own collection of commands. Every button has three ingredients:

* **Visibility** — whether the button appears (enable rules / display rules in the classic model).
* **Action** — what it runs when clicked.
* **Command** — the binding between the two, with the parameters passed to the action.

In the classic model all of this lives in the table's RibbonDiffXml, a notoriously verbose XML where display rules and enable rules reference JavaScript functions by library name. It's powerful, but unreadable and hard to version clearly inside a solution.

**What the modern command designer changed**

The modern designer (reachable via *Edit command bar* in the maker portal) rewrites that experience. The core gain is being able to define the **visibility logic and the action in Power Fx**, right in the designer, without writing a line of JavaScript or touching XML:

* A button's **Visible** becomes a Power Fx expression returning a boolean — for example, showing *Approve* only when `Self.Selected.Item.'Status Reason' = 'Under review'` and the user belongs to a specific team.
* The **OnSelect action** is also Power Fx: `Patch`, `Notify`, `Navigate`, calls to a custom API via `Environment` or flows, all in the same canvas paradigm.

This removes the ceremony of registering a JavaScript web resource, referencing it in XML, and fighting browser cache to test. For most UI business rules (enable/hide by status, by role, by grid selection), Power Fx solves it with far less friction.

**When JavaScript / Client API still pays off**

Power Fx on the command bar doesn't cover everything. Stay in JavaScript (via the Client API) when:

* You need **complex async logic** before acting — multiple chained Web API calls, aggregations, validations that depend on data not available in the selection.
* The button manipulates the **formContext** in fine-grained ways (opening custom dialogs, changing several controls, triggering `data.save` with elaborate error handling).
* There is **heavy reuse** across tables/forms, where a well-structured JavaScript library avoids duplicating Power Fx expressions across dozens of commands.
* You depend on features not yet exposed in command bar Power Fx (certain `Xrm.Utility` namespaces, for instance).

The practical rule: deterministic visibility and a simple/declarative action → Power Fx; async orchestration or deep UI manipulation → Client API in a web resource.

**Production pitfalls**

Whichever path you take, some care separates a sustainable command bar from a maintenance bomb:

1. **Visibility performance.** Every visibility expression/rule is evaluated when the bar loads. Visibility that does a remote lookup (Web API in JavaScript, or a heavy read in Power Fx) slows rendering and makes the button flicker. Prefer evaluating over data already loaded in the selection/form.
* **Classic and modern commands coexisting.** If the table already has legacy RibbonDiffXml, the modern designer lives alongside it — and that creates confusion about *where* a button is defined. Inventory before migrating; don't scatter half in XML and half in the designer without documenting.
* **ALM and managed solutions.** Commands are solution components. Changes made in the modern designer must land in the right solution and follow the Dev→Test→Prod pipeline; editing straight in production creates an unmanaged layer that blocks future deploys (the same layering problem affecting any component).
* **Security is not visibility.** Hiding a button by role is UX, not access control. The real business rule (who can change the status) must live on the server — a plugin or entity-level business rule. A hidden button doesn't prevent a direct Web API call.
* **Grid selection.** In Main grid/Subgrid, `Self.Selected.AllItems` and `Self.Selected.Item` behave differently for single vs multiple selection; buttons that act in bulk must handle the zero-selected and N-selected cases explicitly.

**A decision checklist**

Before reflexively opening the Ribbon Workbench, ask:

1. Is the logic deterministic visibility over selection/form data, and the action a `Patch`/`Navigate`/flow? → **Power Fx in the modern designer.**
2. Do you need async chaining, fine formContext manipulation, or large-scale reuse? → **JavaScript via Client API**, registered as a web resource and referenced in the command.
3. Does the table have a lot of legacy RibbonDiffXml and you only need to tweak an existing button? → consider keeping it in the **Ribbon Workbench** to avoid fragmenting, but plan the migration.
4. Does the rule protect sensitive data? → implement the real validation on the **server**, regardless of the button.

Modernizing the command bar isn't just aesthetics: it's lowering the cost of maintaining the interaction layer of your model-driven apps. At Dynamic Soluções we help teams standardize this layer — deciding case by case between Power Fx and Client API, organizing commands into managed solutions with predictable ALM, and ensuring critical business rules live on the server, where they actually protect. If your enterprise apps already run at scale and the ribbon has become a blind spot, it's worth talking about structuring this with governance.
