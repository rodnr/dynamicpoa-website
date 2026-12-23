---
title: "Power Apps model-driven: subgrids editáveis e view selectors sem lentidão"
description: "Subgrid de model-driven app travando a edição e carregando devagar? Veja editable grids, view selectors, lookup filtering e os limites que derrubam a performance."
date: '2026-12-23 19:31:14'
---
A subgrid é um dos componentes mais usados — e mais mal configurados — de um model-driven app. Ela parece trivial: arraste a tabela relacionada para o formulário e pronto. Mas em escala, uma subgrid mal desenhada é o ponto onde o formulário trava, a edição vira um vai-e-vem de telas e o usuário reclama que "o sistema está lento". A diferença entre uma subgrid que ajuda e uma que atrapalha está em decisões de configuração que raramente são discutidas: read-only vs editable grid, como o view selector é exposto, como o relacionamento filtra os registros e quais limites de plataforma você está prestes a cruzar.

**Read-only subgrid vs editable grid: dois componentes, não um botão**

Por padrão, uma subgrid renderiza registros relacionados em modo leitura — clicar em uma linha abre o formulário completo do registro filho. Isso é bom para revisão, ruim para entrada de dados em massa. A editable grid é um controle PCF nativo que permite editar inline, sem sair da linha.

São componentes diferentes com comportamentos diferentes:

* A **read-only grid** respeita o layout da view, abre o formulário do registro ao clicar e é mais leve de renderizar.
* A **editable grid** permite edição inline célula a célula, com validação client-side, mas tem suas próprias regras: nem todo tipo de coluna é editável inline (campos calculados, rollup e certos lookups compostos ficam read-only), e ela não dispara OnLoad/OnSave do formulário do filho — a lógica que você colocou no form do registro filho **não roda** na edição inline.

O erro clássico é ativar editable grid achando que ganha produtividade e descobrir em produção que uma regra de negócio crítica (uma business rule de escopo Form, um client script no OnChange do formulário filho) simplesmente não é aplicada na edição inline. Regra que precisa valer sempre tem que estar no servidor (plugin, low-code plugin ou business rule de escopo Entity) — a editable grid só reforça o que já discutimos sobre validação client-side não ser segurança nem garantia.

**View selector: dar poder ao usuário sem abrir a caixa de Pandora**

A subgrid aponta para uma view padrão, mas você pode habilitar o view selector para o usuário trocar entre views disponíveis. Parece inofensivo, mas tem implicações:

* Com view selector **desligado**, o usuário vê exatamente a view que você fixou — previsível, mas rígido.
* Com view selector **ligado (todas as views)**, o usuário pode escolher qualquer system view ou personal view daquela tabela. Isso inclui views pesadas, com muitas colunas e sem filtro restritivo, que foram desenhadas para a grid principal da tabela — não para uma subgrid embutida num formulário já carregado.

O ponto de performance: uma subgrid com view selector aberto convida o usuário a aplicar uma view de 20 colunas com link-entity, dentro de um formulário que já está renderizando outros componentes. Cada troca de view é uma nova query ao Dataverse. Em formulários com várias subgrids, isso multiplica rapidamente. A recomendação prática é: para subgrid, use views enxutas e específicas (poucas colunas, filtro já aplicado pelo relacionamento), e só habilite o selector com um conjunto controlado de views quando o cenário realmente exigir.

**Como o relacionamento filtra os registros — e o buraco do "related" vs "all"**

Uma subgrid pode ser configurada de dois modos de filtragem que mudam completamente o que aparece:

1. **Related records** — mostra apenas os registros filhos ligados ao registro atual pelo relacionamento escolhido (o caso mais comum: contatos de uma conta, linhas de um pedido). A query já vem filtrada pelo lookup, o que é bom para performance e segurança.
2. **All records** — mostra todos os registros da tabela, sem vínculo com o registro aberto, filtrados apenas pela view. Útil para um painel de referência, perigoso se usado por engano: você acaba trazendo a tabela inteira para dentro de um formulário.

Quando a subgrid é "related" e permite adicionar registros, o comportamento de "+ New" versus "Add existing" depende do tipo de relacionamento. Em 1:N, criar um registro novo pela subgrid já preenche o lookup pai automaticamente. Em N:N nativo, só existe "Add existing" — você associa, não cria com dado na relação (como já tratamos ao comparar N:N nativo com junction table). Entender isso evita o clássico chamado "não consigo cadastrar pela subgrid".

**Lookup filtering e a subgrid que precisa respeitar contexto**

Um cenário comum: a subgrid de "itens" deve mostrar só itens compatíveis com algo definido no registro pai. Em subgrid "related", o filtro do relacionamento já faz parte do trabalho, mas quando você adiciona registros existentes via lookup, pode ser necessário filtrar o lookup para não oferecer opções inválidas. Isso se resolve com:

* **Relationship-based filtering** nativo no lookup (quando há um relacionamento que justifique).
* **addPreSearch / addCustomFilter** via client script, aplicando um FetchXML de filtro no momento da busca do lookup — útil para regras dinâmicas que dependem de valores do formulário aberto.

Aqui vale o mesmo princípio de sempre: filtro de lookup é conveniência de UX, não controle de acesso. Se um valor não pode ser associado por regra de negócio ou segurança, isso tem que ser garantido no servidor, não escondido da busca.

**Os limites que derrubam a subgrid em produção**

Escala expõe armadilhas que não aparecem no ambiente de desenvolvimento com 10 registros:

* **Quantidade de subgrids por formulário.** Cada subgrid é uma query adicional no load do formulário. Um formulário com seis ou sete subgrids visíveis na aba principal paga esse custo todo de uma vez na abertura. Mitigue colocando subgrids secundárias em abas que carregam sob demanda (a query da subgrid numa aba não aberta não é disparada até você clicar nela).
* **Editable grid em volume grande.** A editable grid renderiza e mantém estado de muitas linhas; em relacionamentos com centenas de filhos, a experiência degrada. Para esses casos, uma read-only grid paginada com edição no formulário filho é mais previsível.
* **Views pesadas na subgrid.** Colunas de link-entity, muitas colunas de texto e ordenação por coluna não indexada dentro de uma subgrid somam latência a cada render e a cada troca de view.
* **Regras do formulário filho que não rodam inline.** Já citado, mas é o campeão de bug sutil: a editable grid não executa a lógica de OnLoad/OnSave do formulário do registro filho.

**Um roteiro de decisão para configurar subgrids**

1. A interação é revisar/abrir registros ou editar vários campos rápido? Revisão → read-only grid. Edição em massa de poucos campos simples → editable grid, com a lógica crítica garantida no servidor.
2. O usuário precisa trocar de view? Na maioria dos casos, não — fixe uma view enxuta específica para a subgrid. Só habilite o selector com views controladas quando houver necessidade real.
3. Os registros são filhos do registro aberto? Use "related" (filtro automático, mais rápido e seguro). "All records" só para painéis de referência conscientes.
4. O lookup de "add existing" precisa respeitar contexto? Use relationship-based filtering ou addPreSearch — mas garanta a regra no servidor também.
5. Quantas subgrids ficam na aba principal? Mantenha o mínimo visível na abertura; empurre o resto para abas de carga sob demanda.

Subgrid bem configurada é invisível: o usuário vê os dados certos, edita onde faz sentido e o formulário abre rápido. Subgrid mal configurada é o primeiro lugar onde a equipe de suporte vai bater quando o model-driven app "ficar lento". Se a sua empresa opera model-driven apps e Dynamics 365 em escala e quer formulários que escalem sem virar gargalo de performance, a Dynamic Soluções apoia na arquitetura, na revisão de performance e na governança dessas decisões — do desenho das views ao ALM das customizações.



The subgrid is one of the most used — and most poorly configured — components of a model-driven app. It looks trivial: drag the related table onto the form and you're done. But at scale, a badly designed subgrid is where the form stalls, editing turns into a back-and-forth of screens, and users complain that "the system is slow." The difference between a subgrid that helps and one that gets in the way lies in configuration decisions that are rarely discussed: read-only vs editable grid, how the view selector is exposed, how the relationship filters records, and which platform limits you're about to cross.

**Read-only subgrid vs editable grid: two components, not a toggle**

By default, a subgrid renders related records in read-only mode — clicking a row opens the child record's full form. That's good for review, bad for bulk data entry. The editable grid is a native PCF control that allows inline editing without leaving the row.

They're different components with different behaviors:

* The **read-only grid** respects the view layout, opens the record form on click, and is lighter to render.
* The **editable grid** allows cell-by-cell inline editing with client-side validation, but has its own rules: not every column type is editable inline (calculated columns, rollups, and certain composite lookups stay read-only), and it does not fire the child form's OnLoad/OnSave — the logic you placed on the child record's form **does not run** during inline editing.

The classic mistake is enabling editable grid expecting a productivity win and discovering in production that a critical business rule (a Form-scoped business rule, an OnChange client script on the child form) simply isn't applied during inline editing. A rule that must always hold has to live on the server (plugin, low-code plugin, or Entity-scoped business rule) — the editable grid only reinforces what we've discussed about client-side validation being neither security nor a guarantee.

**View selector: empowering the user without opening Pandora's box**

The subgrid points to a default view, but you can enable the view selector so the user can switch between available views. It seems harmless, but it has implications:

* With the view selector **off**, the user sees exactly the view you pinned — predictable but rigid.
* With the view selector **on (all views)**, the user can pick any system view or personal view of that table. That includes heavy views, with many columns and no restrictive filter, designed for the table's main grid — not for a subgrid embedded in an already-loaded form.

The performance angle: a subgrid with an open view selector invites the user to apply a 20-column view with link-entity, inside a form that's already rendering other components. Each view switch is a new query to Dataverse. On forms with several subgrids, this multiplies fast. The practical recommendation: for a subgrid, use lean, specific views (few columns, filtering already handled by the relationship), and only enable the selector with a controlled set of views when the scenario truly requires it.

**How the relationship filters records — and the "related" vs "all" pitfall**

A subgrid can be configured in two filtering modes that completely change what shows up:

1. **Related records** — shows only child records linked to the current record through the chosen relationship (the most common case: a company's contacts, an order's lines). The query comes pre-filtered by the lookup, which is good for performance and security.
2. **All records** — shows every record in the table, unrelated to the open record, filtered only by the view. Useful for a reference panel, dangerous if used by mistake: you end up pulling the entire table into a form.

When the subgrid is "related" and allows adding records, the behavior of "+ New" versus "Add existing" depends on the relationship type. In 1:N, creating a new record from the subgrid automatically fills the parent lookup. In native N:N, only "Add existing" exists — you associate, you don't create data on the relationship (as we covered when comparing native N:N with a junction table). Understanding this avoids the classic ticket: "I can't register anything from the subgrid."

**Lookup filtering and the subgrid that must respect context**

A common scenario: the "items" subgrid should show only items compatible with something set on the parent record. In a "related" subgrid, the relationship filter already does part of the work, but when you add existing records via a lookup, you may need to filter the lookup so it doesn't offer invalid options. This is solved with:

* Native **relationship-based filtering** on the lookup (when a justifying relationship exists).
* **addPreSearch / addCustomFilter** via client script, applying a FetchXML filter at lookup search time — useful for dynamic rules that depend on values from the open form.

The same principle applies as always: lookup filtering is UX convenience, not access control. If a value cannot be associated due to business rule or security, that must be enforced on the server, not hidden from the search.

**The limits that bring the subgrid down in production**

Scale exposes pitfalls that don't appear in a dev environment with 10 records:

* **Number of subgrids per form.** Each subgrid is an extra query on form load. A form with six or seven subgrids visible on the main tab pays all that cost at once on open. Mitigate by placing secondary subgrids on tabs that load on demand (a subgrid's query on an unopened tab isn't fired until you click into it).
* **Editable grid at high volume.** The editable grid renders and holds state for many rows; in relationships with hundreds of children, the experience degrades. For those cases, a paginated read-only grid with editing on the child form is more predictable.
* **Heavy views in the subgrid.** Link-entity columns, many text columns, and sorting on a non-indexed column within a subgrid add latency to every render and every view switch.
* **Child form rules that don't run inline.** Already mentioned, but it's the champion of subtle bugs: the editable grid does not execute the child record form's OnLoad/OnSave logic.

**A decision checklist for configuring subgrids**

1. Is the interaction reviewing/opening records or quickly editing several fields? Review → read-only grid. Bulk editing of a few simple fields → editable grid, with critical logic enforced on the server.
2. Does the user need to switch views? In most cases, no — pin a lean, specific view for the subgrid. Only enable the selector with controlled views when there's a real need.
3. Are the records children of the open record? Use "related" (automatic filter, faster and safer). "All records" only for deliberate reference panels.
4. Does the "add existing" lookup need to respect context? Use relationship-based filtering or addPreSearch — but enforce the rule on the server too.
5. How many subgrids live on the main tab? Keep the minimum visible on open; push the rest to on-demand-loading tabs.

A well-configured subgrid is invisible: the user sees the right data, edits where it makes sense, and the form opens fast. A poorly configured subgrid is the first place the support team will land when the model-driven app "gets slow." If your company runs model-driven apps and Dynamics 365 at scale and wants forms that scale without becoming a performance bottleneck, Dynamic Soluções supports you on architecture, performance review, and governance of these decisions — from view design to the ALM of customizations.
