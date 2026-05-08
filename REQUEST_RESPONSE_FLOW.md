# Fluxo de Requisição e Resposta — Plano de Estudo

> Protocolos de rede, infraestrutura, runtime, segurança e APIs de plataforma com a mesma profundidade de qualquer outra disciplina de engenharia de software.

---

## Visão Geral

```
Mês 1  → Rede e protocolos        (DNS, TCP/IP, TLS, HTTP, CDN)
Mês 2  → Infra + Runtime + Build  (Nginx, Node/Deno, Redis, AST, contratos de API, CI/CD)
Mês 3  → Rendering + Segurança    (Critical Path, XSS/CSRF, observabilidade)
Mês 4  → Browser por dentro       (processos, event loop, V8, navegação, cache)
Mês 5  → Segurança de verdade     (SOP, CORS, CSP, autenticação, ataques)
Mês 6  → Web APIs + Performance   (APIs modernas, rendering strategies, otimização)
```

---

## Mês 1 — Rede e Protocolos

> Entender o que acontece desde o momento em que a URL é digitada até a requisição chegar ao servidor. Fundamento de tudo que vem depois.

### Fase 1 — DNS

| Tópico | Por que importa |
|--------|----------------|
| Hierarquia Root → TLD → Authoritative → Resolver | Explica propagação, TTL por nível e split-horizon DNS |
| Tipos de registro (A, AAAA, CNAME, MX, TXT, NS, SOA) | Necessário para configurar qualquer serviço |
| Recursive vs Iterative queries | Explica onde o cache está e por que DNS "difere" entre máquinas |
| TTL e propagação | Evita surpresas em deploys e migrações |
| DNS over HTTPS / DNS over TLS | Privacidade e bloqueios corporativos via DNS |
| DNSSEC | Chain of trust e por que nem sempre está habilitado |

### Fase 2 — TCP/IP Stack

| Tópico | Por que importa |
|--------|----------------|
| Modelo em camadas (Aplicação → Transporte → Rede → Enlace → Física) | Divide responsabilidades; foco em Aplicação e Transporte |
| IPv4 vs IPv6 e notação CIDR | Configurar redes, firewalls e security groups em cloud |
| NAT | Por que o laptop tem IP `192.168.x.x`; base do WebRTC/STUN |
| TCP: three-way handshake (`SYN → SYN-ACK → ACK`) | Toda conexão HTTP/1.1 e HTTP/2 começa aqui; explica latência |
| Controle de congestionamento (slow start, AIMD) | Afeta tempo de download; explica por que keep-alive importa |
| UDP: sem garantias, máxima velocidade | Base do QUIC — latência importa mais que confiabilidade |
| Anycast | Como CDNs fazem `1.1.1.1` responder de centenas de locais |

### Fase 3 — TLS/HTTPS

| Tópico | Por que importa |
|--------|----------------|
| Os três problemas que TLS resolve | Confidencialidade, integridade e autenticação |
| Handshake TLS 1.3 (1-RTT e 0-RTT) | Explica latência adicional do HTTPS e reconexões rápidas |
| Certificados X.509 e chain of trust | Essencial para debugar erros de TLS em produção |
| Cipher Suites e Perfect Forward Secrecy | ECDHE garante que sessões passadas ficam seguras mesmo com chave comprometida |
| HSTS e preload | Elimina ataques de downgrade; `preload` é irreversível por meses |
| mTLS | Autenticação mútua em comunicação serviço-a-serviço |
| OCSP e Certificate Transparency | Revogação e detecção de certificados fraudulentos |

### Fase 4 — HTTP

| Tópico | Por que importa |
|--------|----------------|
| HTTP/1.1: métodos, status codes, headers essenciais | Vocabulário básico; pré-requisito para cache, auth e CORS |
| Head-of-line blocking no HTTP/1.1 | Motivador do HTTP/2; explica bundling e domain sharding |
| HTTP/2: multiplexing e HPACK | Elimina hacks de performance do HTTP/1.1 |
| HTTP/3 e QUIC | Remove HOL blocking do TCP; 0-RTT; connection migration |
| Cookies: atributos de segurança | `HttpOnly`, `Secure`, `SameSite` — base de auth e defesa CSRF |
| Autenticação: JWT, OAuth 2.0, OIDC | Trade-offs necessários para implementar auth corretamente |
| CORS | Exceção controlada à SOP; preflight requests |

### Fase 5 — CDN e Edge

| Tópico | Por que importa |
|--------|----------------|
| Roteamento via anycast e PoPs | Redução de latência por proximidade geográfica |
| Camadas de cache: browser → edge → origin | `max-age` vs `s-maxage`; qual header controla qual camada |
| Invalidação: purge e surrogate keys | Frequentemente mais difícil que a estratégia de caching |
| `stale-while-revalidate` e `stale-if-error` | Velocidade percebida + resiliência a falhas de origem |
| Edge Computing: casos de uso e limitações | A/B testing, auth, geo — sem acesso direto a banco, APIs restritas |

---

## Mês 2 — Infraestrutura + Runtime + Build + CI/CD

> Onde o código executa, como o tráfego chega até ele, como código-fonte vira artefato executável e como esse artefato é entregue em produção de forma confiável. Inclui contratos de API.

### Fase 6 — Load Balancer e Nginx

| Tópico | Por que importa |
|--------|----------------|
| Layer 4 vs Layer 7 load balancing | L7 habilita roteamento por URL/header; L4 é mais rápido mas cego |
| Algoritmos: Round Robin, Least Connections, IP Hash, Weighted | Afeta performance e consistência de sessão |
| Health checks e circuit breaker | Evita cascade failures quando um serviço fica lento |
| Nginx como reverse proxy | Termina TLS, serve estáticos, aplica rate limiting, usa event-driven model |
| Terminação TLS no Nginx | Centraliza certificados; `$remote_addr` vs `X-Real-IP` |
| Headers de segurança no servidor | CSP, HSTS, Referrer-Policy — garantidos em todos os endpoints |

### Fase 7 — Application Server e Runtime

| Tópico | Por que importa |
|--------|----------------|
| Node.js: libuv e fases do event loop (timers, poll, check...) | Explica `setImmediate` vs `setTimeout`; comportamento de I/O assíncrono |
| Worker Threads, Cluster e Child Processes | Trade-offs de isolamento, memória compartilhada e múltiplos cores |
| Deno: Tokio, TypeScript nativo, segurança por padrão, Web APIs | Arquitetura diferente do Node; base de runtimes modernos de edge |
| CJS vs ESM: interoperabilidade e tree-shaking | ESM é estático — permite tree-shaking; CJS é síncrono e dinâmico |
| Import maps e resolução de módulos no Deno | Sem `node_modules`; resolução por URL com cache local |
| Connection pooling | Evita esgotar conexões do banco; necessário para escalar |

### Fase 8 — Cache (Redis)

| Tópico | Por que importa |
|--------|----------------|
| Estratégias: Cache-aside, Write-through, Write-behind, Read-through | Trade-offs de consistência, latência e complexidade por carga de leitura/escrita |
| Estruturas de dados do Redis (String, Hash, List, Set, Sorted Set, Stream) | Estrutura certa elimina lógica complexa na aplicação |
| TTL e eviction policies (LRU, LFU, noeviction) | Política errada causa cache thrashing quando Redis está cheio |
| Invalidação: TTL vs evento vs versioning | Problema fundamentalmente difícil; versioning (hash na key) é o mais previsível |
| Stampede problem (thundering herd) | Locking, probabilistic expiration ou stale-while-revalidate |

### Fase 9 — Contratos de API

| Tópico | Por que importa |
|--------|----------------|
| OpenAPI: estrutura, versionamento e geração de código | Schema legível por máquina → clientes tipados, mocks, documentação automática |
| JSON Schema: `type`, `required`, `enum`, `oneOf`, `$ref` | Validação na borda antes de chegar ao banco; contratos precisos entre serviços |
| GraphQL: SDL, resolvers e problema N+1 | Schema é o contrato; cliente pede exatamente o que precisa |
| tRPC: tipagem de ponta a ponta sem geração de código | Contrato inferido dos tipos TypeScript do servidor; autocomplete no cliente |
| Contract testing com Pact | Consumer define o contrato; provider verifica — alternativa a E2E frágil |
| Breaking changes vs mudanças compatíveis | Remover campo é breaking; adicionar campo opcional não — estratégias de deprecation |

### Fase 10 — Grafo de Módulos e AST

| Tópico | Por que importa |
|--------|----------------|
| Como bundlers constroem o grafo de dependências | Base de tree-shaking, code splitting e HMR |
| Tree-shaking e dead code elimination | Só funciona com ESM estático; por isso bibliotecas publicam versões ESM |
| AST: parse → transformação → geração | Habilidade central de quem trabalha em tooling |
| Parsers: acorn, SWC (Rust), Oxc (Rust) | Ecossistema migrando para Rust por velocidade de build |
| Visitors e transformações no AST | Padrão usado por Babel, ESLint e codemods |
| Source maps (formato v3, VLQ base64) | Permitem debugar código minificado/transpilado com código-fonte original |
| Code splitting e output formats (ESM, CJS, IIFE, UMD) | Maximizar cache e minimizar o que é carregado por rota |
| Plugins de bundler: hooks de build e virtual modules | `resolve`, `load`, `transform`, `generateBundle` — base de qualquer extensão |

### Fase 11 — CI/CD e Pipeline de Entrega

| Tópico | Por que importa |
|--------|----------------|
| CI vs CD vs Continuous Deployment | Onde decisões humanas ainda fazem sentido no fluxo |
| Stages, jobs e artifacts em um pipeline | Leitura e escrita de pipelines em qualquer ferramenta (GitHub Actions, GitLab CI) |
| Deploy strategies: blue-green, canary, rolling | Blue-green tem rollback instantâneo; canary limita impacto de regressões |
| Feature flags | Desacopla deploy de release; kill switch sem novo deploy |
| Ambientes: dev, staging, produção | Staging próximo de produção evita bugs "só em produção" |
| Secrets e variáveis de ambiente | Build-time (embutido no bundle) vs runtime (lido pelo servidor) |
| Cache de dependências e build incremental | Turbo, Nx, Bazel remote cache — essencial em monorepos |

---

## Mês 3 — Browser Rendering + Segurança no Fluxo + Observabilidade

> Fechar o ciclo: o que acontece quando a resposta chega ao browser, como proteger cada camada e como enxergar o que está acontecendo em produção.

### Fase 12 — Rendering no Browser

| Tópico | Por que importa |
|--------|----------------|
| Critical Rendering Path (DOM → CSSOM → Render Tree → Layout → Paint → Composite) | Explica por que CSS no `<head>` e JS com `defer` são práticas, não dogmas |
| Reflow vs repaint vs composite | `transform`/`opacity` rodam na GPU sem passar pelo main thread |
| `defer` vs `async` vs `type="module"` | Escolha errada bloqueia rendering ou cria race conditions |
| Resource hints: `preload`, `prefetch`, `preconnect` | Hints errados desperdiçam banda ou não ajudam |
| Core Web Vitals: LCP, INP, CLS, TTFB, FCP, TBT | Métricas que medem experiência real do usuário; sinal de ranking do Google |
| Rendering strategies: CSR, SSR, SSG, ISR, Streaming SSR, RSC | Trade-offs de TTFB, frescor, SEO e complexidade por rota |

### Fase 13 — Segurança no Fluxo

| Tópico | Por que importa |
|--------|----------------|
| XSS: stored, reflected, DOM-based | `innerHTML` com dados não sanitizados é o vetor mais comum |
| CSRF | Cookies são enviados automaticamente; `SameSite=Lax` é a principal defesa moderna |
| SQL Injection e prepared statements | Input nunca deve ser concatenado em queries |
| SSRF | Servidor faz requisição para URL do atacante; whitelist de hosts como defesa |
| Clickjacking | Iframe transparente sobre conteúdo; defesa: `frame-ancestors 'none'` |
| DDoS e Rate Limiting (Token Bucket, Leaky Bucket, Sliding Window) | Aplicar na CDN/load balancer, não só na aplicação |
| Supply Chain Attacks e Subresource Integrity | Hash do recurso esperado; browser recusa recursos que não correspondam |

### Fase 14 — Observabilidade e Debugging

| Tópico | Por que importa |
|--------|----------------|
| Logging estruturado (JSON) e correlation IDs | Rastrear uma requisição de ponta a ponta em sistemas distribuídos |
| Métricas: Counter, Gauge, Histogram; método RED | p50, p95, p99 de latência; taxa de erros e throughput |
| Distributed Tracing: traces, spans e OpenTelemetry | Padrão aberto interoperável com Jaeger, Datadog, Honeycomb |
| DevTools: Network waterfall, Performance flame graph, Memory heap | Ferramentas primárias de debugging de performance no browser |
| `PerformanceObserver` e User Timing API | Medir LCP, CLS e métricas customizadas em produção (RUM) |

---

## Mês 4 — Browser por Dentro

> Parar de usar o browser como caixa preta. Entender processos, threads, event loop e V8 — o que separa quem usa a plataforma de quem a entende.

### Fase 15 — Arquitetura do Browser

| Tópico | Por que importa |
|--------|----------------|
| Processos: Browser, Renderer, GPU, Network, Utility | Isolamento por segurança; crash de tab não derruba o browser |
| Threads no Renderer: Main, Compositor, Raster | Scroll é suave mesmo com JS pesado — até um listener interferir |
| Event Loop: Call Stack → Microtask Queue → Task Queue → Rendering | Ordem de prioridade explica comportamentos "estranhos" de Promises |
| V8: Ignition (bytecode) → TurboFan (JIT) → deoptimização | Hidden classes e inline caching; tipo muda = código otimizado descartado |
| GC geracional (young/old generation) e pausas | Closures, listeners não removidos e referências circulares causam leaks |

### Fase 16 — Navegação e URL

| Tópico | Por que importa |
|--------|----------------|
| Anatomia completa: `scheme://userinfo@host:port/path?query#fragment` | Fragment nunca vai ao servidor; credenciais em userinfo ficam em logs |
| Percent-encoding: `encodeURIComponent` vs `encodeURI` vs `URL` API | Regex frágil vs API robusta para construir URLs dinamicamente |
| History API (`pushState`/`replaceState`) e Navigation API | Base de todo SPA router; interceptação de navegação com ciclo de vida |
| bfcache (Back/Forward Cache) | `unload` listener, WebSockets abertos — qualquer um quebra bfcache |
| Page Lifecycle API (active → hidden → frozen → discarded) | Salvar estado antes de tab ser descartada; restaurar ao retornar |

### Fase 17 — Cache do Browser

| Tópico | Por que importa |
|--------|----------------|
| Camadas: Memory → Service Worker → HTTP (disco) | `no-store` não basta se um Service Worker está cacheando |
| `Cache-Control`: `max-age`, `no-cache`, `immutable`, `Vary` | `Vary: Cookie` praticamente desabilita cache de CDN |
| Heuristic caching (ausência de `Cache-Control`) | `freshness = (Date − Last-Modified) × 0.1` — sempre definir explicitamente |
| Service Worker: Cache First, Network First, Stale While Revalidate | Estratégia por tipo de recurso (asset estático vs dado dinâmico) |
| Estratégia por tipo de recurso | `index.html` → `no-cache`; assets com hash → `immutable`; APIs sensíveis → `no-store, private` |

---

## Mês 5 — Segurança de Verdade

> Entender o modelo de segurança do browser de forma estrutural — não decorar ataques, mas entender os princípios que tornam cada ataque possível e cada defesa necessária.

### Fase 18 — Modelo de Segurança do Browser

| Tópico | Por que importa |
|--------|----------------|
| Same-Origin Policy: `scheme + host + port` | A regra mais fundamental; tudo mais é construído sobre ela ou é exceção controlada |
| O que SOP não bloqueia (recursos embarcados) | `<img>`, `<script src>`, iframes — exceções históricas que são vetores de ataque |
| CORS: simple requests vs preflight | `Content-Type: application/json` já dispara OPTIONS; performance e bugs em produção |
| CORS com credenciais | `credentials: 'include'` + `Allow-Credentials: true` + origem explícita (não `*`) |
| COOP, COEP e CORP | Isolamento cross-origin moderno; necessário para `SharedArrayBuffer` |

### Fase 19 — Content Security Policy

| Tópico | Por que importa |
|--------|----------------|
| Como CSP funciona | Browser bloqueia recursos de fontes não listadas — defesa mais eficaz contra XSS |
| Diretivas: `default-src`, `script-src`, `connect-src`, `frame-ancestors` | Cada diretiva tem escopo; política eficaz cobre pelo menos as quatro |
| `'unsafe-inline'` vs nonces vs hashes | `unsafe-inline` torna o CSP inútil; nonces são o padrão para SSR |
| Report-Only e rollout gradual | Testar política restritiva sem quebrar a aplicação; analisar violações antes de enforçar |
| Trusted Types | Restringe `innerHTML`, `eval`, `document.write` a policies explícitas — elimina DOM XSS |

### Fase 20 — Autenticação e Sessões

| Tópico | Por que importa |
|--------|----------------|
| Cookies: todos os atributos (`HttpOnly`, `Secure`, `SameSite=Lax/Strict/None`) | `SameSite=None` requer `Secure`; necessário para iframes cross-site |
| JWT: estrutura (header.payload.signature), validação e onde armazenar | Payload é legível; `localStorage` expõe a XSS; padrão: access em memória + refresh em `HttpOnly` |
| OAuth 2.0: Authorization Code + PKCE, Client Credentials, Device Flow | Flow errado para o contexto é uma vulnerabilidade |
| Refresh token rotation e detecção de roubo | Token antigo reutilizado = família inteira invalidada |
| Sessions vs Tokens: trade-offs | Refresh tokens opacos + access tokens JWT = revogação + escalabilidade |

---

## Mês 6 — Web APIs Modernas + Performance + Rendering

> Dominar as APIs de plataforma que definem o desenvolvimento frontend moderno — quando usar, os trade-offs e os casos extremos.

### Fase 21 — Web APIs de Plataforma

| Tópico | Por que importa |
|--------|----------------|
| Storage: `localStorage`, `sessionStorage`, IndexedDB, Cache API | `localStorage` é síncrono e limitado; IndexedDB para dados estruturados grandes |
| Web Workers: isolamento e comunicação (`postMessage`, Transferibles) | Clonar vs transferir — O(n) vs O(1) com `ArrayBuffer` |
| `SharedArrayBuffer` e `Atomics` | Memória compartilhada real; requer COOP + COEP por mitigação de Spectre |
| Observer APIs: Intersection, Resize, Mutation, Performance | Lazy loading, resize de componente, monitoramento de DOM e métricas de performance |
| File System Access API | Abrir/salvar arquivos com permissão explícita — habilita editores no browser |

### Fase 22 — APIs de Rede e Tempo Real

| Tópico | Por que importa |
|--------|----------------|
| Fetch: `AbortController`, streams, `mode: 'no-cors'` | Cancelar requisições evita race conditions; body é `ReadableStream` |
| WebSocket: ciclo de vida, `readyState`, reconexão com backoff exponencial | Reconexão automática não existe; heartbeat detecta conexões mortas |
| Server-Sent Events vs WebSocket | SSE: HTTP unidirecional, reconexão automática, `Last-Event-ID` — mais simples quando cliente não envia |
| Streams API: `ReadableStream`, `WritableStream`, `TransformStream` | Processar progressivamente sem carregar tudo na memória; `pipeThrough` compõe pipelines |

### Fase 23 — Performance e Rendering

| Tópico | Por que importa |
|--------|----------------|
| Layout thrashing | Alternar leitura/escrita de geometria em loop força recálculo — batch: ler tudo, depois escrever |
| Compositor thread e animações performáticas | Apenas `transform` e `opacity` nunca dropam frames; `will-change` promove para layer própria |
| Core Web Vitals por causa raiz | LCP → preload de imagem hero; INP → yield/workers; CLS → dimensões explícitas/skeleton |
| Rendering strategies na prática: SSR, SSG, RSC | SSR: fresco, TTFB maior; SSG: TTFB mínimo, pode ficar stale; RSC: sem JS no cliente |
| Profiling com DevTools | Flame graph (largura = tempo); heap snapshots para leaks; Coverage para code splitting |

---

## Recursos por Área

### Livros

| Livro | Área |
|-------|------|
| *High Performance Browser Networking* — Ilya Grigorik ([hpbn.co](https://hpbn.co)) | Rede, TCP, TLS, HTTP |
| *Web Application Security* — Andrew Hoffman (O'Reilly) | Segurança |
| *Designing Data-Intensive Applications* — Martin Kleppmann | Banco, cache, sistemas distribuídos |
| *HTTP: The Definitive Guide* — O'Reilly | HTTP em profundidade |

### Sites de Referência

| Site | Para quê |
|------|----------|
| [MDN Web Docs](https://developer.mozilla.org/) | Referência definitiva de browser APIs |
| [web.dev](https://web.dev/) | Performance e boas práticas do Google |
| [Jake Archibald's Blog](https://jakearchibald.com/) | Service workers, streams, CORS, event loop |
| [PortSwigger Web Security Academy](https://portswigger.net/web-security) | Laboratórios práticos de segurança |
| [Chrome Developers Blog](https://developer.chrome.com/blog) | Novidades de plataforma |
| [Cloudflare Learning](https://www.cloudflare.com/learning/) | Networking explicado com clareza |
| [ByteByteGo](https://bytebytego.com/) | System design com diagramas |
| [OpenAPI Specification](https://spec.openapis.org/) | Referência oficial do padrão |
| [Pact Documentation](https://docs.pact.io/) | Contract testing na prática |

### Ferramentas de Diagnóstico

```bash
# Rede e protocolos
dig exemplo.com +trace               # hierarquia DNS completa
traceroute exemplo.com               # saltos de roteamento
curl -v https://exemplo.com          # inspecionar request/response completo
openssl s_client -connect site:443   # inspecionar certificado TLS

# Contratos de API
npx @redocly/cli lint openapi.yml    # lint de schema OpenAPI

# Segurança
# https://securityheaders.com           — analisar headers de segurança
# https://csp-evaluator.withgoogle.com  — validar política CSP
# https://jwt.io                        — decodificar e inspecionar JWTs
# https://portswigger.net/web-security  — laboratórios de ataque

# Performance
# Lighthouse (DevTools ou CLI)          — auditar Core Web Vitals
# Chrome DevTools: Network, Performance, Memory, Coverage
```
