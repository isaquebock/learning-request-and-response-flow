# Fase 1 — DNS (Domain Name System)

## 1. O que é e por que existe

DNS é o sistema distribuído e hierárquico que traduz nomes de domínio legíveis por humanos (`google.com`) em endereços IP roteáveis por máquinas (`142.250.79.46`). Ele foi criado em 1983 por Paul Mockapetris (RFC 882/883, posteriormente substituídos pelo RFC 1034/1035) para substituir um único arquivo `HOSTS.TXT` que todo host na ARPANET precisava baixar periodicamente — modelo que colapsou conforme a rede cresceu.

**Por que importa para o frontend:** Toda requisição HTTP começa com uma resolução DNS. O tempo de resolução (`dns_lookup` no DevTools) afeta diretamente o TTFB (Time To First Byte). Técnicas como `dns-prefetch` e `preconnect` existem precisamente para esconder essa latência.

```html
<!-- Pré-resolve o DNS antes de precisar do recurso -->
<link rel="dns-prefetch" href="//fonts.googleapis.com">

<!-- Vai além: resolve DNS + estabelece TCP + TLS -->
<link rel="preconnect" href="//fonts.googleapis.com" crossorigin>
```

---

## 2. Hierarquia: Root → TLD → Authoritative → Resolver

A hierarquia DNS funciona como uma árvore invertida. Cada nó delega autoridade para o nível abaixo.

```
                        . (root)
                       /|\
                      / | \
                   .com .net .br  ← TLD (Top-Level Domain)
                    |
                 google.com       ← Authoritative Nameserver
                    |
               www.google.com     ← Registro final (A/AAAA)
```

### Root Servers

Existem 13 endereços lógicos de root servers (A a M), operados por diferentes organizações (ICANN, NASA, RIPE NCC, etc.). Na prática, são centenas de máquinas físicas via anycast. Você pode ver a lista em [root-servers.org](https://root-servers.org). Eles não sabem o IP de `google.com`, mas sabem quem é responsável por `.com`.

### TLD Servers

Gerenciados por registros como Verisign (`.com`, `.net`), NIC.br (`.br`). Eles sabem quais nameservers são autoritativos para cada domínio dentro do TLD.

### Authoritative Nameserver

O servidor final que tem a resposta definitiva para um domínio. Quando você compra um domínio e configura no Cloudflare ou Route53, você está apontando para os nameservers deles, que se tornam o authoritative para seu domínio.

### Resolver (Recursive Resolver)

O intermediário que faz o trabalho pesado. Quando seu browser precisa resolver `google.com`:
1. Pergunta para o resolver configurado no sistema (geralmente `8.8.8.8` do Google ou `1.1.1.1` da Cloudflare)
2. O resolver percorre a cadeia (root → TLD → authoritative) em seu nome
3. Cacheia o resultado pelo TTL
4. Retorna o IP para o browser

> **Referências:**
> - [RFC 1034](https://datatracker.ietf.org/doc/html/rfc1034) — Conceitos e facilidades do DNS
> - [RFC 1035](https://datatracker.ietf.org/doc/html/rfc1035) — Implementação e especificação
> - [How DNS Works — Cloudflare Learning](https://www.cloudflare.com/learning/dns/what-is-dns/)

---

## 3. Tipos de Registros

| Tipo | Descrição | Exemplo |
|------|-----------|---------|
| `A` | Mapeia domínio → IPv4 | `example.com → 93.184.216.34` |
| `AAAA` | Mapeia domínio → IPv6 | `example.com → 2606:2800:220:1:248:1893:25c8:1946` |
| `CNAME` | Alias para outro domínio | `www.example.com → example.com` |
| `MX` | Servidor de email (com prioridade) | `10 mail.example.com` |
| `TXT` | Texto livre (SPF, DKIM, verificações) | `v=spf1 include:_spf.google.com ~all` |
| `NS` | Nameservers autoritativos do domínio | `ns1.cloudflare.com` |
| `SOA` | Start of Authority — metadados da zona | Serial, refresh, retry, expire |
| `PTR` | Reverso — IP → domínio (rDNS) | `34.216.184.93.in-addr.arpa → example.com` |
| `SRV` | Localização de serviços (porta + protocolo) | `_https._tcp.example.com` |
| `CAA` | Quais CAs podem emitir certificados | `0 issue "letsencrypt.org"` |

### CNAME tem uma restrição importante

Você **não pode** criar um CNAME no apex do domínio (`example.com` sem subdomínio) — isso viola o RFC. É por isso que serviços como Cloudflare e Route53 criaram soluções proprietárias (`ALIAS`, `ANAME`, `CNAME Flattening`) que se comportam como CNAME mas retornam um A record.

### TXT e SPF/DKIM

Quando você recebe um email de `no-reply@github.com`, o servidor de destino faz lookups DNS para verificar se o GitHub autorizou aquele envio:
- **SPF** (`TXT`): lista de IPs/domínios autorizados a enviar email pelo domínio
- **DKIM** (`TXT` em `selector._domainkey.dominio`): chave pública para verificar assinatura criptográfica do email
- **DMARC** (`TXT` em `_dmarc.dominio`): política de o que fazer quando SPF/DKIM falham

> **Referências:**
> - [DNS Record Types — Cloudflare](https://www.cloudflare.com/learning/dns/dns-records/)
> - [RFC 2782](https://datatracker.ietf.org/doc/html/rfc2782) — SRV records
> - [RFC 8659](https://datatracker.ietf.org/doc/html/rfc8659) — CAA records

---

## 4. Recursive vs Iterative Queries

### Iterative (o servidor faz o mínimo)

O resolver pergunta ao root server, que responde "não sei, pergunte ao TLD". O resolver pergunta ao TLD, que responde "não sei, pergunte ao authoritative". O resolver pergunta ao authoritative, que finalmente responde com o IP. **O trabalho de seguir a cadeia é do resolver.**

```
Client → Resolver: "qual o IP de www.example.com?"
Resolver → Root: "qual o IP de www.example.com?"
Root → Resolver: "não sei, mas .com está em ns.verisign.com"
Resolver → TLD (.com): "qual o IP de www.example.com?"
TLD → Resolver: "não sei, mas example.com está em ns1.example.com"
Resolver → Authoritative: "qual o IP de www.example.com?"
Authoritative → Resolver: "93.184.216.34"
Resolver → Client: "93.184.216.34" (e cacheia por TTL)
```

### Recursive (o servidor faz tudo)

Quando um servidor DNS aceita uma query recursiva, ele próprio percorre toda a cadeia e retorna a resposta final. Root servers **não aceitam** queries recursivas por questões de escalabilidade — eles só fazem iterativo.

**Na prática:** seu computador faz uma query recursiva para o resolver configurado (ex: `1.1.1.1`). Esse resolver faz queries iterativas para root, TLD e authoritative. Do ponto de vista do seu computador, é tudo "recursivo" — você pede e recebe a resposta final.

> **Ferramenta:** `dig +trace google.com` mostra o caminho iterativo completo, passo a passo.

---

## 5. TTL e Propagação

TTL (Time To Live) é um valor em segundos que indica por quanto tempo um registro pode ser cacheado. Cada nível da cadeia cacheia independentemente.

```
google.com A record: TTL=300 (5 minutos)
```

### O que acontece em uma troca de IP

1. Você muda o A record de `example.com` de `1.2.3.4` para `5.6.7.8`
2. Usuários que já têm o registro cacheado continuam indo para `1.2.3.4` até o TTL expirar
3. Diferentes resolvers ao redor do mundo têm TTLs diferentes — alguns renovaram, outros não
4. Por isso a "propagação DNS" demora até 48h com TTLs altos

### Estratégia para migrações

```
1 semana antes: reduza o TTL para 300s (5 min)
No momento da troca: altere o registro
Após a troca: aumente o TTL novamente para 3600s ou mais
```

### TTL recomendado por caso de uso

| Caso | TTL |
|------|-----|
| Produção estável | 3600–86400s |
| Antes de migração | 300s |
| Load balancing com anycast | 30–60s |
| Desenvolvimento | 60s |

> **Referência:** [RFC 1035, Section 3.2.1](https://datatracker.ietf.org/doc/html/rfc1035#section-3.2.1)

---

## 6. DNS over HTTPS (DoH) e DNS over TLS (DoT)

Por padrão, queries DNS usam UDP/TCP na porta 53, em texto plano. Qualquer roteador, provedor ou intermediário pode ver quais domínios você resolve — mesmo que o site use HTTPS.

### DoT (RFC 7858)

Envolve o protocolo DNS padrão em TLS. Usa porta **853**. Vantagem: protocolo DNS intacto. Desvantagem: a porta 853 é facilmente bloqueável por firewalls.

### DoH (RFC 8484)

Encapsula queries DNS dentro de requisições HTTPS normais. Usa porta **443**. Muito mais difícil de bloquear. É o que browsers modernos usam (Firefox, Chrome têm DoH habilitado por padrão com fallback para DNS do sistema).

```bash
# Query DoH direto pelo curl (JSON)
curl -H "accept: application/dns-json" \
  "https://cloudflare-dns.com/dns-query?name=example.com&type=A"
```

```json
{
  "Status": 0,
  "Answer": [
    {
      "name": "example.com.",
      "type": 1,
      "TTL": 3517,
      "data": "93.184.216.34"
    }
  ]
}
```

**Provedores DoH públicos:**
- Cloudflare: `https://cloudflare-dns.com/dns-query`
- Google: `https://dns.google/resolve`
- NextDNS: `https://dns.nextdns.io`

> **Referências:**
> - [RFC 7858](https://datatracker.ietf.org/doc/html/rfc7858) — DNS over TLS
> - [RFC 8484](https://datatracker.ietf.org/doc/html/rfc8484) — DNS over HTTPS
> - [Firefox DoH](https://support.mozilla.org/en-US/kb/firefox-dns-over-https)

---

## 7. DNSSEC

DNSSEC (DNS Security Extensions) adiciona assinaturas criptográficas aos registros DNS. Resolve um problema fundamental: como verificar que a resposta DNS que você recebeu não foi adulterada?

### O problema que DNSSEC resolve: DNS Spoofing / Cache Poisoning

Um atacante na posição de homem-no-meio pode retornar um IP falso para `yourbank.com`. Sem DNSSEC, não há como verificar a autenticidade da resposta.

### Como funciona

```
Root (.)
  └─ assina com KSK (Key Signing Key) → DNSKEY record
       └─ KSK assina ZSK (Zone Signing Key)
            └─ ZSK assina todos os registros da zona → RRSIG records
                 └─ DS record no TLD aponta para KSK do domínio filho
```

Cada zona tem dois tipos de chaves:
- **KSK**: chave de longa vida, assina apenas a ZSK
- **ZSK**: chave rotacionada com frequência, assina os registros

O resolver valida a chain of trust: confia nos root servers (âncora de confiança hardcoded), que validam o TLD, que valida o domínio.

### Por que nem sempre está habilitado

- Aumenta o tamanho das respostas DNS (pode causar fragmentação UDP)
- Operação complexa (rotação de chaves, risco de ficar inacessível com configuração errada)
- Não protege confidencialidade — apenas integridade

Você pode verificar DNSSEC em: [dnssec-analyzer.verisignlabs.com](https://dnssec-analyzer.verisignlabs.com)

> **Referências:**
> - [RFC 4033](https://datatracker.ietf.org/doc/html/rfc4033) — Introdução e requisitos do DNSSEC
> - [RFC 4034](https://datatracker.ietf.org/doc/html/rfc4034) — Resource Records para DNSSEC
> - [DNSSEC — Cloudflare Learning](https://www.cloudflare.com/dns/dnssec/)

---

## Ferramentas para Explorar DNS

```bash
# Lookup básico
dig example.com
dig example.com A
dig example.com MX
dig example.com TXT

# Trace completo (mostra a cadeia iterativa)
dig +trace example.com

# Usar resolver específico
dig @1.1.1.1 example.com
dig @8.8.8.8 example.com

# Ver TTL
dig +ttl example.com

# Reverse DNS
dig -x 93.184.216.34

# Verificar DNSSEC
dig +dnssec example.com
```

Alternativas online: [dnschecker.org](https://dnschecker.org), [toolbox.googleapps.com/apps/dig](https://toolbox.googleapps.com/apps/dig)

---

## Projeto Prático — DNS Inspector

### Objetivo

Construir uma SPA que permite consultar registros DNS em tempo real usando a API pública de DNS-over-HTTPS da Cloudflare e do Google, comparar resultados entre os dois resolvers e visualizar TTL. Nenhum backend é necessário — tudo roda no browser.

### O que você vai construir

**DNS Inspector** — uma ferramenta de debug DNS com:
- Campo de busca de domínio com disparo por Enter
- Seleção de tipo de registro (A, AAAA, CNAME, MX, TXT, NS, SOA, CAA)
- Consulta simultânea em dois resolvers (Cloudflare `1.1.1.1` e Google `8.8.8.8`)
- Exibição do TTL de cada registro com barra de progresso visual
- Alerta quando os dois resolvers retornam respostas diferentes
- Histórico clicável das queries da sessão
- Seção explicativa sobre os conceitos usados

### Estrutura de arquivos

```
dns-inspector/
├── index.html
├── style.css
└── main.js
```

---

### Passo 1 — Entender a API que você vai usar

Antes de escrever qualquer linha, teste a API manualmente no terminal:

```bash
curl -H "accept: application/dns-json" \
  "https://cloudflare-dns.com/dns-query?name=example.com&type=A"
```

Observe a resposta JSON. Os campos que importam para o projeto são:
- `Status` — código de resposta DNS (0 = NOERROR, 3 = NXDOMAIN)
- `Answer` — array de registros retornados
- `Answer[].data` — o valor do registro (IP, hostname, texto)
- `Answer[].TTL` — tempo de vida em segundos
- `AD` — Authenticated Data: `true` indica que DNSSEC validou o registro

Faça o mesmo para a API do Google (`https://dns.google/resolve`) e compare as respostas. Elas têm o mesmo formato.

> Documentação: [Cloudflare DoH](https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/make-api-requests/dns-json/) | [Google DoH](https://developers.google.com/speed/public-dns/docs/doh/json)

---

### Passo 2 — Montar a estrutura HTML

Crie o `index.html` com as seguintes seções, nesta ordem:

1. **Cabeçalho** — título e subtítulo da ferramenta
2. **Formulário de consulta** — contendo:
   - `<input type="text">` para o domínio
   - `<select>` com as opções de tipo de registro: A, AAAA, CNAME, MX, TXT, NS, SOA, CAA
   - `<button>` para disparar a consulta
   - Dois `<input type="checkbox">` para ativar/desativar cada resolver (Cloudflare e Google), ambos marcados por padrão
3. **Seção de resultados** — inicialmente oculta (`hidden`), com:
   - Um título mostrando o domínio e tipo consultado
   - Um texto com o tempo total da query
   - Uma grade onde os cards de cada resolver serão inseridos
4. **Histórico da sessão** — inicialmente oculto, lista de queries anteriores
5. **Seção explicativa** — cards estáticos explicando DoH, TTL, múltiplos resolvers e tipos de registro

Garanta que cada elemento interativo tenha um `id` claro, pois o JS vai precisar referenciá-los.

---

### Passo 3 — Estilizar com CSS

Crie o `style.css`. Pontos de atenção:

- Use **CSS custom properties** (variáveis) para cores e espaçamentos — você vai reusar os mesmos valores em muitos lugares
- A grade de resolvers (`resolvers-grid`) deve usar `grid` com `auto-fit` e `minmax` para ser responsiva sem media queries
- Cada card de resolver deve ter um **header** com nome, IP e badge de status, e um **body** com os registros
- A barra de TTL é um `div` filho de um container, com largura em `%` definida via `style` inline — CSS Animation com `transition: width` cria o efeito suave
- A cor da barra deve mudar conforme o TTL está alto (verde), médio (amarelo) ou quase expirado (vermelho) — use classes CSS para isso
- O estado de loading deve ter um spinner animado com `@keyframes`

---

### Passo 4 — Implementar a função de query

No `main.js`, comece pela função que faz uma única chamada DoH. Ela recebe o resolver, domínio e tipo, e deve:

1. Construir a URL com `new URL(baseUrl)` e `url.searchParams.set()`
2. Medir a latência com `performance.now()` antes e depois do `fetch`
3. Passar o header `accept: application/dns-json` na requisição
4. Retornar o JSON parseado junto com a latência medida
5. Lançar um erro se `response.ok` for `false`

---

### Passo 5 — Implementar a função principal de consulta

A função `runQuery` deve:

1. Ler os valores do input de domínio e do select de tipo
2. Checar quais resolvers estão ativos pelos checkboxes
3. Desabilitar o botão enquanto a query está em andamento
4. Renderizar cards de loading imediatamente (feedback visual antes da resposta)
5. Disparar as queries dos resolvers ativos **em paralelo** com `Promise.allSettled` — use `allSettled` em vez de `all` para que uma falha em um resolver não cancele o outro
6. Calcular o tempo total com `performance.now()`
7. Substituir os cards de loading pelos cards com resultado
8. Detectar divergência e exibir o alerta

---

### Passo 6 — Renderizar os cards de resultado

Crie uma função que recebe o resultado de um resolver e retorna um elemento DOM. Ela deve cobrir três estados:

- **Erro de rede** — o fetch falhou (sem conexão, CORS, timeout)
- **Sem registros** — a query funcionou mas `Answer` está vazio ou o status é NXDOMAIN
- **Com registros** — iterar sobre `Answer` e renderizar cada um com seu `data`, `TTL` e barra proporcional

Para a barra de TTL: calcule o TTL máximo entre todos os registros retornados e use isso como 100%. Cada registro mostra sua largura relativa (`ttl / maxTtl * 100`%). Isso torna visível quando registros do mesmo domínio têm TTLs diferentes (common em round-robin DNS).

---

### Passo 7 — Detectar divergência entre resolvers

Após receber as respostas dos dois resolvers, compare os conjuntos de valores retornados. Se os valores de `data` forem diferentes entre Cloudflare e Google, exiba um banner de aviso explicando que um dos resolvers pode estar com cache desatualizado.

Isso simula em tempo real o problema da propagação DNS — é o conceito de TTL independente por resolver materializado na prática.

---

### Passo 8 — Implementar o histórico

Cada vez que uma query é executada com sucesso, adicione um item à lista de histórico. Ao clicar em um item do histórico, preencha o input e o select e execute a query novamente.

---

### Passo 9 — Testar os cenários relevantes

Após terminar a implementação, valide os seguintes casos manualmente:

| Cenário | O que testar |
|---|---|
| `google.com` tipo `A` | Retorna IPv4, TTL curto (~300s) |
| `google.com` tipo `AAAA` | Retorna IPv6 |
| `github.com` tipo `TXT` | Retorna SPF e verificações de domínio |
| `google.com` tipo `MX` | Retorna múltiplos registros com prioridade no campo `data` |
| `dominioinexistente.xyz` tipo `A` | Status NXDOMAIN, sem registros |
| Desabilitar um resolver | Apenas um card é exibido |
| Desabilitar os dois | Alerta solicitando seleção de pelo menos um |

---

### O que cada decisão de implementação ensina

| Decisão | Conceito consolidado |
|---|---|
| `fetch` com `accept: application/dns-json` para `cloudflare-dns.com` | DoH na prática — DNS encapsulado em HTTPS |
| `Promise.allSettled` em vez de `Promise.all` | Resiliência: falha de um resolver não bloqueia o outro |
| Largura da barra proporcional ao TTL | TTL como valor relativo, não absoluto |
| Comparação dos `data` entre resolvers | Caches independentes e propagação DNS |
| Histórico clicável | Fluxo natural de investigação/debug de DNS |

---

### Extensões opcionais

1. **DNSSEC indicator** — o campo `AD` (Authenticated Data) na resposta é `true` quando DNSSEC validou o registro; exiba um badge indicando isso
2. **Trace visual** — encadeie queries NS a partir do domínio para mostrar a hierarquia root → TLD → authoritative
3. **Export** — botão para copiar o resultado como JSON ou como o comando `dig` equivalente
4. **Diff de domínios** — compare dois domínios lado a lado (útil para checar migrações)
5. **TTL countdown** — use `setInterval` para decrementar o TTL exibido e animar a barra diminuindo em tempo real

---

## Leitura complementar

- *Computer Networking: A Top-Down Approach* — Kurose & Ross, Capítulo 2.4
- [How DNS Works](https://howdns.works/) — quadrinhos interativos explicando o fluxo completo
- [mess with dns](https://messwithdns.net/) — sandbox para criar registros e ver propagação em tempo real
- [dns.toys](https://www.dns.toys/) — `dig weather.dns.toys` retorna clima via DNS (DNS como API)
