---
title: "Power Pages: Liquid object cache e o custo de FetchXML dinâmico"
description: "Entenda como o object cache do Power Pages funciona por tras do Liquid, por que FetchXML dinamico invalida cache e como desenhar portais externos que escalam sem derrubar o Dataverse."
date: '2026-12-16 06:25:56'
---
Portais Power Pages que funcionam bem com cinquenta usuarios internos de teste costumam travar quando o trafego real chega: cada render de pagina dispara uma rajada de consultas ao Dataverse, e a plataforma passa a lutar contra os service protection limits. A causa quase nunca e o Dataverse em si — e o jeito como o Liquid le dados e como o **object cache** do portal e (ou nao e) aproveitado. Entender esse mecanismo e o que separa um portal que escala de um que vira gargalo.

**O que o object cache do Power Pages realmente guarda**

O Power Pages mantem um cache em memoria no proprio no do portal (object cache) que armazena metadados e dados de Dataverse lidos pelo runtime. Quando uma pagina usa `entitylist`, `entityview`, Liquid tags como `{% entityview %}`/`{% fetchxml %}` ou acessa tabelas via objetos de conteudo, o resultado dessas leituras pode ser servido do cache em vez de ir ao Dataverse a cada requisicao. Isso muda tudo em escala: um portal com cache efetivo transforma milhares de pageviews em um numero pequeno de queries reais.

O ponto critico e que esse cache **nao e infinito nem incondicional**. Ele e invalidado por mudancas nos dados (via um mecanismo de notificacao de mudanca que o portal consulta periodicamente) e, principalmente, e sensivel a *como* voce escreve a consulta. Conteudo que o runtime consegue identificar como estavel e cacheado; conteudo gerado dinamicamente a cada request tende a escapar do cache.

**Por que FetchXML dinamico e o inimigo do cache**

A armadilha mais comum e montar FetchXML concatenando valores de request (querystring, usuario logado, filtros de tela) direto no texto da query Liquid:

```liquid
{% assign status = request.params['status'] %}
{% fetchxml resultados %}
<fetch>
  <entity name="nova_pedido">
    <filter>
      <condition attribute="statuscode" operator="eq" value="{{ status }}" />
    </filter>
  </entity>
</fetch>
{% endfetchxml %}
```

Cada combinacao de parametro gera um texto de query diferente, e cada texto diferente e uma chave de cache diferente — ou pior, nao e cacheado de forma util. Com filtros abertos ao usuario (datas, busca livre, ordenacao), a cardinalidade de queries explode e o portal passa a bater no Dataverse em praticamente todo request. Sob o pico de trafego, isso vira 429 por service protection limit e o portal fica lento ou retorna erro.

O mesmo vale para `entityview` com ordenacao/filtro definidos pelo usuario em query string: a flexibilidade que parece boa de produto e exatamente o que corroi o cache.

**Desenhando leituras cacheaveis**

A estrategia e separar o que e **estavel e compartilhavel** do que e **personalizado por usuario**, e empurrar o maximo para a primeira categoria:

1. **Dados de catalogo e conteudo publico** (listas de produtos, FAQ, categorias, artigos) devem ser lidos por consultas deterministicas e sem parametro de usuario — sao o caso ideal de cache e devem ser servidos do object cache para todos.
2. **Enumere filtros em vez de concatenar texto livre.** Se o usuario escolhe entre poucos status, modele cada opcao como uma rota/consulta previsivel (um conjunto pequeno e fixo de queries cacheaveis) em vez de injetar o valor cru no FetchXML.
3. **Dados personalizados (o pedido *do* contato logado)** nao devem depender de cache compartilhado — use table permissions com scope Contact/Account para a seguranca, e aceite que essa leitura e por usuario. Mantenha-a enxuta: selecione so as colunas necessarias, pagine, e nao a misture no mesmo template das listas publicas cacheaveis.
4. **Use a tag `{% cache %}`** (quando aplicavel ao cenario) para fragmentos de pagina caros e estaveis, com chave explicita e duracao controlada, em vez de confiar apenas no cache automatico.

**O gargalo N+1 escondido no Liquid**

Alem do cache, ha um antipadrao classico: iterar sobre uma colecao e, dentro do loop, acessar uma propriedade de lookup que dispara uma nova consulta por item. Num portal com uma lista de 200 registros, isso vira 1 + 200 queries. A disciplina e a mesma de qualquer camada de dados: traga os dados relacionados de uma vez (link-entity no FetchXML, colunas ja projetadas) em vez de resolver relacionamento item a item dentro do template. Em FetchXML isso significa modelar o join e selecionar as colunas da entidade relacionada na propria consulta.

**Validando em producao, nao no palpite**

Nao confie na intuicao sobre o que esta sendo cacheado. Instrumente: compare o numero de requisicoes ao Dataverse com o numero de pageviews sob carga, observe os service protection limits (os 429 com Retry-After) e teste com filtros reais de usuario, nao so o caminho feliz. Um portal saudavel mostra uma razao queries/pageview baixa e estavel conforme o trafego cresce; um portal com cache quebrado mostra essa razao crescendo linearmente — o sinal de que FetchXML dinamico ou N+1 esta furando o cache.

**Fechando**

Performance de Power Pages nao se resolve aumentando capacidade: se resolve desenhando leituras cacheaveis, isolando o que e por usuario e eliminando queries dinamicas e N+1 no Liquid. Esse tipo de decisao de arquitetura — o que cachear, onde aplicar table permissions, quando trocar Liquid por Web API — e o que mantem um portal externo rapido sob trafego real. Se sua empresa opera (ou vai operar) um portal Power Pages com volume de clientes ou parceiros, a Dynamic Solucoes pode ajudar a revisar a arquitetura de dados do portal, do modelo de cache ao licenciamento de usuarios externos, antes que o gargalo apareca em producao.



Power Pages portals that behave fine with fifty internal test users tend to fall over once real traffic arrives: every page render fires a burst of Dataverse queries, and the platform starts fighting the service protection limits. The cause is almost never Dataverse itself — it's how Liquid reads data and how the portal's **object cache** is (or isn't) being used. Understanding this mechanism is what separates a portal that scales from one that becomes a bottleneck.

**What the Power Pages object cache actually holds**

Power Pages keeps an in-memory cache on the portal node itself (the object cache) that stores metadata and Dataverse data read by the runtime. When a page uses `entitylist`, `entityview`, Liquid tags like `{% entityview %}`/`{% fetchxml %}`, or accesses tables through content objects, the result of those reads can be served from cache instead of hitting Dataverse on every request. At scale this changes everything: a portal with an effective cache turns thousands of pageviews into a small number of real queries.

The critical point is that this cache **is not infinite or unconditional**. It is invalidated by data changes (via a change-notification mechanism the portal polls periodically) and, above all, it is sensitive to *how* you write the query. Content the runtime can identify as stable gets cached; content generated dynamically per request tends to escape the cache.

**Why dynamic FetchXML is the cache's enemy**

The most common trap is building FetchXML by concatenating request values (query string, logged-in user, screen filters) straight into the Liquid query text:

```liquid
{% assign status = request.params['status'] %}
{% fetchxml results %}
<fetch>
  <entity name="nova_order">
    <filter>
      <condition attribute="statuscode" operator="eq" value="{{ status }}" />
    </filter>
  </entity>
</fetch>
{% endfetchxml %}
```

Each parameter combination produces a different query text, and each different text is a different cache key — or worse, isn't cached usefully at all. With filters exposed to the user (dates, free-text search, sorting), query cardinality explodes and the portal starts hitting Dataverse on nearly every request. Under peak traffic this turns into 429s from service protection limits, and the portal gets slow or errors out.

The same applies to `entityview` with user-defined sorting/filtering in the query string: the flexibility that looks great as a product feature is exactly what erodes the cache.

**Designing cacheable reads**

The strategy is to separate what is **stable and shareable** from what is **personalized per user**, and push as much as possible into the first category:

1. **Catalog and public content** (product lists, FAQ, categories, articles) should be read by deterministic, parameter-free queries — this is the ideal cache case and should be served from the object cache for everyone.
2. **Enumerate filters instead of concatenating free text.** If the user picks among a few statuses, model each option as a predictable route/query (a small fixed set of cacheable queries) rather than injecting the raw value into FetchXML.
3. **Personalized data (the logged-in contact's *own* order)** should not rely on a shared cache — use table permissions with Contact/Account scope for security, and accept that this read is per user. Keep it lean: select only the needed columns, paginate, and don't mix it into the same template as cacheable public lists.
4. **Use the `{% cache %}` tag** (where applicable) for expensive, stable page fragments, with an explicit key and controlled duration, instead of relying solely on automatic caching.

**The N+1 bottleneck hiding in Liquid**

Beyond caching, there's a classic antipattern: iterating over a collection and, inside the loop, accessing a lookup property that fires a fresh query per item. In a portal listing 200 records, that becomes 1 + 200 queries. The discipline is the same as any data layer: bring related data in one shot (link-entity in FetchXML, columns already projected) instead of resolving the relationship item by item inside the template. In FetchXML this means modeling the join and selecting the related entity's columns in the query itself.

**Validating in production, not by guesswork**

Don't trust intuition about what's being cached. Instrument it: compare the number of Dataverse requests against the number of pageviews under load, watch the service protection limits (the 429s with Retry-After), and test with real user filters, not just the happy path. A healthy portal shows a low, stable queries/pageview ratio as traffic grows; a portal with a broken cache shows that ratio growing linearly — the sign that dynamic FetchXML or N+1 is punching through the cache.

**Wrapping up**

Power Pages performance isn't solved by adding capacity: it's solved by designing cacheable reads, isolating what's per user, and eliminating dynamic and N+1 queries in Liquid. This kind of architectural decision — what to cache, where to apply table permissions, when to swap Liquid for the Web API — is what keeps an external portal fast under real traffic. If your company runs (or is about to run) a Power Pages portal with customer or partner volume, Dynamic Soluções can help review the portal's data architecture, from the cache model to external user licensing, before the bottleneck shows up in production.
