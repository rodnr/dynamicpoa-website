---
title: "Power Automate: HTTP with Microsoft Entra ID para chamar APIs protegidas"
description: "Pare de guardar segredos em fluxos: aprenda a autenticar o action HTTP with Microsoft Entra ID em APIs protegidas sem client secret, com managed identity e escopos corretos."
date: '2026-12-04 08:15:45'
---
Chamar uma API protegida a partir de um fluxo parece trivial até o momento em que você precisa de autenticação OAuth. A reação mais comum — e mais perigosa — é fazer um action HTTP genérico que primeiro obtém um token via `POST` no endpoint `/oauth2/v2.0/token`, colando `client_id` e `client_secret` direto no corpo da requisição. Funciona na demo, mas joga segredos em texto claro dentro da definição do fluxo, exportados em toda solução e visíveis no run history. Existe um caminho melhor e nativo: o action **HTTP with Microsoft Entra ID** (antigo HTTP with Azure AD).

**O que o HTTP with Microsoft Entra ID resolve**

Esse action é um conector premium que encapsula o fluxo OAuth 2.0 inteiro. Você configura uma *connection* uma única vez, informando duas URIs de recurso (a *Base Resource URL* e a *Microsoft Entra Resource URI* — o App ID URI ou o GUID do recurso alvo), e autentica essa connection com uma identidade. A partir daí, cada chamada que você faz pelo action já vai com um `Authorization: Bearer <token>` válido, renovado automaticamente pela plataforma. Você nunca manipula o token, nunca guarda `client_secret` no fluxo e nunca precisa tratar expiração/refresh manualmente.

A diferença prática em relação ao action HTTP puro:

* **HTTP puro**: você é responsável por obter o token, armazenar o segredo, renovar antes de expirar e proteger tudo isso. Segredo acaba em environment variable (melhor) ou hardcoded (pior).
* **HTTP with Microsoft Entra ID**: a connection carrega a identidade; o action só precisa de method, URL e body. Zero gestão de token no fluxo.

**Os dois modos de identidade da connection**

Ao criar a connection, você escolhe como ela se autentica, e essa é a decisão de arquitetura mais importante:

1. **Em nome de um usuário (delegated)**: a connection usa a identidade do usuário que a criou, via consentimento interativo. O token carrega as permissões *delegated* desse usuário no recurso alvo. É simples, mas acopla o fluxo a uma conta nominal — se o usuário sai da empresa ou tem a senha trocada/MFA reconfigurado, o fluxo quebra. Para automações críticas de produção, isso é um ponto único de falha humano.
2. **Como identidade de serviço (application/managed identity)**: quando disponível no seu ambiente, a connection usa uma identidade gerenciada, sem usuário por trás. O token carrega permissões *application* (app roles), concedidas via admin consent no app registration do recurso. É o modelo correto para integração sistêmica — sem conta nominal, sem senha para rotacionar, sem MFA no meio.

Sempre que a API destino suportar app roles e você estiver chamando um serviço (não agindo em nome de uma pessoa específica), prefira identidade de serviço. Reserve delegated para cenários em que a API precisa saber *qual usuário* está pedindo e aplicar permissões por usuário.

**Configurando o recurso do lado da API**

O action não é mágica: ele pede um token para um recurso que precisa existir no Entra ID. Para uma Azure Function protegida por Easy Auth, uma Logic App standard, ou uma API custom publicada atrás do Entra, o passo prévio é ter um *app registration* que exponha a API com um **App ID URI** (algo como `api://<guid>` ou `https://contoso.com/minhaapi`). Esse App ID URI é exatamente o que vai no campo *Microsoft Entra Resource URI* do action.

* Para delegated, exponha um *scope* (ex.: `access_as_user`) na aba Expose an API e garanta o consentimento.
* Para application, defina **app roles** na manifest do app registration do recurso, atribua a role à identidade chamadora (o service principal da connection) e faça admin consent. Sem a role atribuída, o token sai sem a claim e a API retorna 403 mesmo com token "válido".

Um erro clássico aqui é pedir token com o escopo errado. Para app roles, o escopo é sempre `<AppIdUri>/.default` — não um scope nominal. A plataforma monta isso a partir da Resource URI que você configurou, por isso preenchê-la corretamente é o que faz ou quebra a chamada.

**Armadilhas de produção**

* **Dono da connection é o dono do acesso**: em modo delegated, quem criou a connection empresta a própria identidade e permissões. Documente isso e, de preferência, use uma conta de serviço dedicada e licenciada em vez da conta pessoal de um dev.
* **Connection references em ALM**: ao exportar a solução, a connection não vai junto — vai a *connection reference*. No ambiente de destino, alguém precisa criar/religar a connection e consentir. Parametrize isso nos deployment settings do pipeline, senão o fluxo importado fica órfão.
* **Conector premium**: o HTTP with Microsoft Entra ID consome licença premium, igual ao HTTP puro. Não é uma forma de escapar de custo de conector.
* **403 vs 401**: 401 normalmente é token ausente/recurso errado (Resource URI incorreta); 403 é token válido sem a permissão/role correta. Diagnostique decodificando o `aud` e as claims de role/scope do token — mas lembre que, no action nativo, você nem vê o token, então o teste é feito do lado da API (logs do Easy Auth / App Insights).
* **Audience precisa bater**: o `aud` do token emitido tem que ser exatamente o recurso que a API valida. Divergência entre o App ID URI configurado e o que a API espera é a causa silenciosa mais comum de 401.

**Quando ainda faz sentido o HTTP puro**

Se a API externa não vive no Entra ID — autentica por API key em header, OAuth com um identity provider de terceiros, ou basic auth — o action Entra não serve, e aí o caminho é HTTP puro com o segredo guardado em environment variable do tipo Secret (apoiada em Azure Key Vault), nunca hardcoded. E quando a lógica de autenticação fica realmente complexa (token exchange, on-behalf-of encadeado, mTLS), o melhor é empurrar a chamada para uma Azure Function que resolve a autenticação com managed identity do próprio Azure e expor um endpoint simples para o fluxo consumir.

Tratar autenticação como configuração de connection, e não como passos manuais dentro do fluxo, é o que separa uma automação que sobrevive a uma troca de senha de uma que quebra no pior momento. Se a sua empresa opera integrações críticas em Power Automate e quer eliminar segredos espalhados pelos fluxos, a Dynamic Soluções ajuda a desenhar essa camada de identidade e a governança de connections/connection references em ALM.



Calling a protected API from a flow looks trivial until the moment you need OAuth authentication. The most common — and most dangerous — reaction is to build a generic HTTP action that first fetches a token with a `POST` to the `/oauth2/v2.0/token` endpoint, pasting `client_id` and `client_secret` straight into the request body. It works in the demo, but it drops secrets in clear text inside the flow definition, exported in every solution and visible in the run history. There's a better, native path: the **HTTP with Microsoft Entra ID** action (formerly HTTP with Azure AD).

**What HTTP with Microsoft Entra ID solves**

This action is a premium connector that wraps the entire OAuth 2.0 flow. You configure a *connection* once, providing two resource URIs (the *Base Resource URL* and the *Microsoft Entra Resource URI* — the App ID URI or the target resource GUID), and you authenticate that connection with an identity. From then on, every call you make through the action already carries a valid `Authorization: Bearer <token>`, refreshed automatically by the platform. You never handle the token, never store a `client_secret` in the flow, and never deal with expiration/refresh by hand.

The practical difference versus the raw HTTP action:

* **Raw HTTP**: you're responsible for fetching the token, storing the secret, refreshing it before expiry, and protecting all of it. The secret ends up in an environment variable (better) or hardcoded (worse).
* **HTTP with Microsoft Entra ID**: the connection carries the identity; the action only needs method, URL and body. Zero token management in the flow.

**The two identity modes of the connection**

When you create the connection, you choose how it authenticates, and that's the most important architecture decision:

1. **On behalf of a user (delegated)**: the connection uses the identity of the user who created it, via interactive consent. The token carries that user's *delegated* permissions on the target resource. It's simple, but it couples the flow to a named account — if the user leaves the company or has the password reset / MFA reconfigured, the flow breaks. For critical production automations, that's a single human point of failure.
2. **As a service identity (application/managed identity)**: when available in your environment, the connection uses a managed identity, with no user behind it. The token carries *application* permissions (app roles), granted via admin consent on the resource's app registration. This is the correct model for systemic integration — no named account, no password to rotate, no MFA in the middle.

Whenever the target API supports app roles and you're calling a service (not acting on behalf of a specific person), prefer the service identity. Reserve delegated for scenarios where the API needs to know *which user* is asking and apply per-user permissions.

**Configuring the resource on the API side**

The action isn't magic: it requests a token for a resource that must exist in Entra ID. For an Azure Function protected by Easy Auth, a standard Logic App, or a custom API published behind Entra, the prerequisite is an *app registration* that exposes the API with an **App ID URI** (something like `api://<guid>` or `https://contoso.com/myapi`). That App ID URI is exactly what goes into the action's *Microsoft Entra Resource URI* field.

* For delegated, expose a *scope* (e.g. `access_as_user`) on the Expose an API tab and ensure consent.
* For application, define **app roles** in the resource app registration's manifest, assign the role to the calling identity (the connection's service principal) and perform admin consent. Without the role assigned, the token comes out without the claim and the API returns 403 even with a "valid" token.

A classic mistake here is requesting the token with the wrong scope. For app roles, the scope is always `<AppIdUri>/.default` — not a named scope. The platform builds this from the Resource URI you configured, which is why filling it correctly is what makes or breaks the call.

**Production pitfalls**

* **The connection owner owns the access**: in delegated mode, whoever created the connection lends their own identity and permissions. Document this and, ideally, use a dedicated licensed service account rather than a dev's personal account.
* **Connection references in ALM**: when you export the solution, the connection doesn't travel — the *connection reference* does. In the target environment someone must create/rebind the connection and consent. Parameterize this in the pipeline's deployment settings, otherwise the imported flow is orphaned.
* **Premium connector**: HTTP with Microsoft Entra ID consumes a premium license, just like raw HTTP. It's not a way to escape connector cost.
* **403 vs 401**: 401 usually means a missing token / wrong resource (incorrect Resource URI); 403 means a valid token without the correct permission/role. Diagnose by decoding the token's `aud` and role/scope claims — but remember that with the native action you don't even see the token, so testing happens on the API side (Easy Auth logs / App Insights).
* **The audience must match**: the `aud` of the issued token has to be exactly the resource the API validates. A mismatch between the configured App ID URI and what the API expects is the most common silent cause of 401.

**When raw HTTP still makes sense**

If the external API doesn't live in Entra ID — it authenticates by API key in a header, OAuth with a third-party identity provider, or basic auth — the Entra action doesn't help, and the path is raw HTTP with the secret stored in a Secret-type environment variable (backed by Azure Key Vault), never hardcoded. And when the authentication logic gets truly complex (token exchange, chained on-behalf-of, mTLS), it's better to push the call into an Azure Function that resolves authentication with the Azure managed identity itself and exposes a simple endpoint for the flow to consume.

Treating authentication as connection configuration, not as manual steps inside the flow, is what separates an automation that survives a password change from one that breaks at the worst moment. If your company runs critical integrations in Power Automate and wants to eliminate secrets scattered across flows, Dynamic Soluções helps design this identity layer and the governance of connections/connection references in ALM.
