---
title: "Power BI: object-level security (OLS) para esconder tabelas e colunas"
description: "Diferente do RLS, que filtra linhas, o OLS esconde tabelas e colunas inteiras por role no Power BI. Veja como configurar via Tabular Editor e os cuidados em modelos corporativos."
date: '2026-11-29 21:14:21'
---
Quando o assunto é segurança em modelos semânticos do Power BI, quase todo mundo pensa em **Row-Level Security (RLS)** — filtrar as linhas que cada usuário enxerga. Mas há um cenário que o RLS simplesmente não resolve: esconder a *existência* de uma tabela ou coluna inteira para determinados perfis. É aí que entra o **Object-Level Security (OLS)**, um recurso muito menos conhecido e que resolve um problema real de confidencialidade em modelos corporativos compartilhados.

**A diferença conceitual entre RLS e OLS**

RLS atua no nível da linha: o usuário vê a tabela, vê as colunas, mas só enxerga o subconjunto de registros autorizado por uma expressão DAX de filtro. A estrutura do modelo continua visível para todos. OLS atua no nível do metadado: para a role sem permissão, a tabela ou a coluna deixa de existir — não aparece no painel de campos, não pode ser referenciada em uma query, e qualquer visual que dependa dela quebra com um erro genérico. Não é um filtro de dados, é uma remoção de superfície.

O caso de uso clássico é uma tabela de `Salario` ou `Remuneracao` dentro de um modelo de RH compartilhado com a empresa inteira. Com RLS você conseguiria filtrar quais funcionários aparecem, mas a coluna de salário continuaria visível na estrutura. Com OLS, para a role `Geral`, a coluna `Salario` simplesmente não existe; só a role `RH` a enxerga.

**Como se configura: Tabular Editor, não o Desktop**

Este é o primeiro ponto prático importante: o Power BI Desktop **não tem interface nativa** para OLS. Você configura via External Tool, tipicamente o **Tabular Editor**, editando a propriedade de metadata object permission de cada tabela/coluna por role.

O fluxo é:

1. Criar as roles no Desktop (em *Manage roles*), com ou sem filtro RLS.
2. Abrir o modelo no Tabular Editor via External Tools.
3. Para cada role, selecionar a tabela ou coluna e definir a `MetadataPermission` como `None` (esconde) ou `Read` (padrão, mostra).
4. Salvar de volta ao modelo (ou publicar via XMLA write em capacidade Premium/PPU/Fabric).

Uma role com OLS em uma coluna ainda pode ter RLS em outra tabela — os dois mecanismos coexistem e são complementares, não excludentes.

**A armadilha dos visuais e medidas que quebram**

O maior risco de OLS em produção é que ele não degrada graciosamente. Se um visual referencia uma coluna escondida para a role do usuário, o visual inteiro retorna um erro, não um valor em branco. Isso significa que **um único relatório não serve para todos os perfis** se ele contém visuais sobre objetos restritos.

Os pontos de atenção que mais causam incidente:

* **Medidas que dependem de coluna escondida.** Se uma medida faz `SUM(Folha[Salario])` e a role não enxerga `Salario`, a medida quebra para aquela role — mesmo que a coluna em si não esteja no visual. A dependência é transitiva.
* **Colunas usadas em relacionamento.** Esconder uma coluna que participa de um relacionamento pode invalidar o relacionamento para a role, afetando filtros em cadeia.
* **Q&A e export.** O recurso de perguntas em linguagem natural e as exportações respeitam OLS, o que é bom para segurança, mas pode gerar resultados inconsistentes entre perfis.
* **Combinação com RLS.** Uma role pode ter RLS *e* OLS; teste a interação, porque um filtro RLS sobre uma tabela parcialmente escondida tem comportamento que precisa ser validado em cada role.

**OLS vs. dividir em modelos separados**

Antes de aplicar OLS em um modelo grande, vale o roteiro de decisão:

* Se o conjunto de objetos sensíveis é pequeno e o público geral e o restrito compartilham a maior parte das análises, **OLS é a escolha certa** — evita duplicar o modelo.
* Se os relatórios são estruturalmente diferentes entre os perfis (o público restrito tem páginas inteiras que o geral nunca veria), pode ser mais limpo manter **relatórios separados sobre o mesmo dataset** com RLS/OLS, em vez de um único relatório cheio de visuais condicionais.
* Se há muitas combinações de confidencialidade e a matriz de permissões fica complexa, considere **dividir em modelos semânticos distintos** — a governança de um modelo com dezenas de regras de OLS entrelaçadas com RLS vira um pesadelo de manutenção.

**Governança e versionamento**

Como OLS vive no metadado do modelo, trate-o como código: versione as definições de role (idealmente via formato TMDL/PBIP no Git) e valide as permissões no pipeline com o Best Practice Analyzer do Tabular Editor. Documente para cada role quais objetos estão com `MetadataPermission = None` — porque, ao contrário de um filtro RLS visível no Desktop, uma coluna escondida é literalmente invisível para quem não sabe que ela existe, e isso vale também para o próprio time de BI que herda o modelo depois.

Segurança em camadas no Power BI raramente é só RLS. Em modelos corporativos com dados de RH, financeiro ou jurídico convivendo com análises de uso geral, combinar RLS (linha), OLS (tabela/coluna) e column-level security na origem no Dataverse é o que separa um modelo auditável de um vazamento esperando acontecer. Se sua empresa opera modelos semânticos compartilhados em escala e precisa estruturar essa governança de ponta a ponta, a Dynamic Soluções pode ajudar a desenhar a arquitetura de segurança e o ALM que a sustenta.



When the topic is security in Power BI semantic models, almost everyone thinks of **Row-Level Security (RLS)** — filtering the rows each user can see. But there is a scenario RLS simply cannot solve: hiding the *existence* of an entire table or column from certain profiles. That is where **Object-Level Security (OLS)** comes in — a far less known feature that solves a real confidentiality problem in shared corporate models.

**The conceptual difference between RLS and OLS**

RLS works at the row level: the user sees the table, sees the columns, but only sees the subset of records allowed by a DAX filter expression. The model structure stays visible to everyone. OLS works at the metadata level: for a role without permission, the table or column ceases to exist — it does not appear in the fields pane, cannot be referenced in a query, and any visual that depends on it breaks with a generic error. It is not a data filter, it is a removal of surface.

The classic use case is a `Salary` or `Compensation` table inside an HR model shared with the whole company. With RLS you could filter which employees appear, but the salary column would still be visible in the structure. With OLS, for the `General` role, the `Salary` column simply does not exist; only the `HR` role sees it.

**How to configure it: Tabular Editor, not Desktop**

This is the first important practical point: Power BI Desktop has **no native interface** for OLS. You configure it through an External Tool, typically **Tabular Editor**, editing the metadata object permission of each table/column per role.

The flow is:

1. Create the roles in Desktop (under *Manage roles*), with or without an RLS filter.
2. Open the model in Tabular Editor via External Tools.
3. For each role, select the table or column and set `MetadataPermission` to `None` (hides) or `Read` (default, shows).
4. Save back to the model (or publish via XMLA write in Premium/PPU/Fabric capacity).

A role with OLS on a column can still have RLS on another table — the two mechanisms coexist and are complementary, not mutually exclusive.

**The trap of broken visuals and measures**

The biggest OLS risk in production is that it does not degrade gracefully. If a visual references a column hidden from the user's role, the entire visual returns an error, not a blank value. This means **a single report does not serve every profile** if it contains visuals over restricted objects.

The pain points that most often cause incidents:

* **Measures that depend on a hidden column.** If a measure does `SUM(Payroll[Salary])` and the role cannot see `Salary`, the measure breaks for that role — even if the column itself is not in the visual. The dependency is transitive.
* **Columns used in a relationship.** Hiding a column that participates in a relationship can invalidate the relationship for the role, affecting chained filters.
* **Q&A and export.** Natural language Q&A and exports honor OLS, which is good for security but can produce inconsistent results across profiles.
* **Combination with RLS.** A role can have RLS *and* OLS; test the interaction, because an RLS filter over a partially hidden table has behavior that must be validated per role.

**OLS vs. splitting into separate models**

Before applying OLS to a large model, run the decision checklist:

* If the set of sensitive objects is small and the general and restricted audiences share most analyses, **OLS is the right choice** — it avoids duplicating the model.
* If the reports are structurally different across profiles (the restricted audience has entire pages the general one would never see), it may be cleaner to keep **separate reports over the same dataset** with RLS/OLS, instead of one report full of conditional visuals.
* If there are many confidentiality combinations and the permission matrix gets complex, consider **splitting into distinct semantic models** — governing one model with dozens of OLS rules intertwined with RLS becomes a maintenance nightmare.

**Governance and versioning**

Since OLS lives in the model metadata, treat it as code: version the role definitions (ideally via TMDL/PBIP format in Git) and validate permissions in the pipeline with Tabular Editor's Best Practice Analyzer. Document, per role, which objects have `MetadataPermission = None` — because, unlike an RLS filter visible in Desktop, a hidden column is literally invisible to whoever does not know it exists, and that applies to the BI team that inherits the model later too.

Layered security in Power BI is rarely just RLS. In corporate models where HR, finance or legal data live alongside general-purpose analytics, combining RLS (row), OLS (table/column) and column-level security at the source in Dataverse is what separates an auditable model from a leak waiting to happen. If your company runs shared semantic models at scale and needs to structure this governance end to end, Dynamic Soluções can help design the security architecture and the ALM that sustains it.
