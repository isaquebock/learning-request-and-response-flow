# Fase 2 — TCP/IP

## 1. O modelo em camadas

A pilha TCP/IP divide a comunicação em camadas com responsabilidades isoladas. Cada camada só conversa com a imediatamente acima e abaixo, o que permite trocar implementações sem quebrar o restante do sistema — você pode mudar de IPv4 para IPv6 na camada de Rede sem alterar HTTP na camada de Aplicação.

```
┌─────────────────────────────────┐
│  Aplicação  (HTTP, TLS, DNS)    │  ← onde vive o código frontend
├─────────────────────────────────┤
│  Transporte  (TCP, UDP)         │  ← confiabilidade e multiplexação
├─────────────────────────────────┤
│  Rede / Internet  (IP, ICMP)    │  ← endereçamento e roteamento
├─────────────────────────────────┤
│  Enlace  (Ethernet, Wi-Fi)      │  ← comunicação entre nós adjacentes
├─────────────────────────────────┤
│  Física  (cabos, ondas de rádio)│  ← bits viram sinais elétricos/luz/rádio
└─────────────────────────────────┘
```

**Por que importa para o frontend:** quando o DevTools mostra `Stalled`, `DNS Lookup`, `Initial connection`, `SSL`, `TTFB` e `Content Download`, ele está expondo cada camada separadamente. Saber a que camada cada fase pertence indica onde está o gargalo.

| Fase no DevTools | Camada |
|---|---|
| DNS Lookup | Aplicação (DNS) |
| Initial connection | Transporte (TCP handshake) |
| SSL | Aplicação (TLS sobre TCP) |
| TTFB | Aplicação (HTTP — tempo de resposta do servidor) |
| Content Download | Transporte/Aplicação (transferência dos dados) |

> **Referências:**
> - [RFC 1122](https://datatracker.ietf.org/doc/html/rfc1122) — Requisitos para hosts Internet (camadas de Enlace, Rede e Transporte)
> - *Computer Networking: A Top-Down Approach* — Kurose & Ross, Capítulo 1.5
> - [Cloudflare Learning: What is the network layer?](https://www.cloudflare.com/learning/network-layer/what-is-the-network-layer/)

---

## 2. IPv4 vs IPv6

### IPv4

Criado em 1981 (RFC 791), usa endereços de **32 bits** escritos em quatro octetos decimais: `192.168.1.1`. Isso dá ~4,3 bilhões de endereços únicos — esgotados oficialmente em 2011 pelo IANA. A sobrevida do IPv4 se deve ao NAT (seção 3).

### IPv6

Criado para substituir o IPv4, usa endereços de **128 bits** escritos em oito grupos hexadecimais de 16 bits: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`. Isso dá 3,4 × 10³⁸ endereços — suficiente para cada grão de areia da Terra ter bilhões de IPs.

Regras de notação abreviada:
- Grupos de zeros consecutivos podem ser suprimidos uma vez com `::`: `2001:db8::1`
- Zeros à esquerda em cada grupo são opcionais: `0db8` → `db8`

### Dual-stack

A realidade atual é que IPv4 e IPv6 coexistem. Servidores modernos ouvem nos dois. Browsers implementam o algoritmo **Happy Eyeballs** (RFC 8305): tentam IPv6 primeiro e, se não conectar em ~250ms, fazem fallback para IPv4 em paralelo — o que responder primeiro vence.

### Notação CIDR

CIDR (Classless Inter-Domain Routing) expressa intervalos de endereços com uma máscara de prefixo:

```
192.168.1.0/24
│           │
│           └─ 24 bits de prefixo fixo → 8 bits variáveis → 256 endereços
└─ endereço de rede
```

| Notação | Hosts disponíveis | Uso típico |
|---|---|---|
| `/32` | 1 | Um único host |
| `/24` | 254 | Rede local pequena |
| `/16` | 65.534 | VPC em cloud |
| `/8` | 16.777.214 | ISPs e grandes redes |

Saber ler CIDR é necessário para configurar security groups na AWS/GCP, regras de firewall, e subnets de VPC.

> **Referências:**
> - [RFC 791](https://datatracker.ietf.org/doc/html/rfc791) — IPv4
> - [RFC 8200](https://datatracker.ietf.org/doc/html/rfc8200) — IPv6
> - [RFC 8305](https://datatracker.ietf.org/doc/html/rfc8305) — Happy Eyeballs v2
> - [RFC 4632](https://datatracker.ietf.org/doc/html/rfc4632) — CIDR

---

## 3. NAT (Network Address Translation)

NAT é o mecanismo que permite que múltiplos dispositivos com IPs privados compartilhem um único IP público. Seu roteador doméstico faz NAT: todos os dispositivos da sua rede aparecem para a internet com o mesmo IP, mas internamente têm IPs distintos.

### Faixas de IP privado (RFC 1918)

```
10.0.0.0    – 10.255.255.255   (/8)   → grandes redes corporativas
172.16.0.0  – 172.31.255.255   (/12)  → uso geral
192.168.0.0 – 192.168.255.255  (/16)  → redes domésticas
```

Esses endereços nunca são roteados na internet pública — roteadores os descartam se chegarem.

### Como o NAT funciona

O roteador mantém uma **tabela de tradução** que mapeia `(IP privado, porta privada)` → `(IP público, porta pública)`. Quando um pacote de resposta chega, o roteador consulta essa tabela e encaminha para o dispositivo correto.

```
Dispositivo (192.168.1.5:54321) → Roteador → Internet (203.0.113.1:54321)
                                       ↑
                              tabela de tradução
```

### Implicações para o desenvolvedor

- **WebRTC e P2P**: conexões diretas entre dois peers atrás de NAT exigem STUN/TURN para descobrir o IP público e perfurar o NAT (ICE — Interactive Connectivity Establishment)
- **Servers em casa**: sem port forwarding explícito, serviços rodando no seu computador não são acessíveis da internet
- **IPv6 elimina o NAT**: cada dispositivo tem seu próprio IP público globalmente único — mas traz desafios de segurança, pois não há mais o "firewall implícito" do NAT

> **Referências:**
> - [RFC 3022](https://datatracker.ietf.org/doc/html/rfc3022) — NAT tradicional
> - [RFC 5389](https://datatracker.ietf.org/doc/html/rfc5389) — STUN
> - [MDN: WebRTC connectivity](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Connectivity)

---

## 4. TCP: Three-Way Handshake e Garantias

TCP (Transmission Control Protocol) é um protocolo **orientado a conexão** que garante entrega ordenada e sem duplicatas. Antes de qualquer byte de dados ser trocado, uma conexão precisa ser estabelecida.

### Three-Way Handshake

```
Client                    Server
  │                          │
  │──── SYN (seq=x) ────────►│   Client quer conectar
  │                          │
  │◄─── SYN-ACK (seq=y, ─────│   Server aceita, envia seu seq
  │      ack=x+1)            │
  │                          │
  │──── ACK (ack=y+1) ──────►│   Client confirma
  │                          │
  │    [conexão estabelecida]│
  │                          │
  │──── dados HTTP ─────────►│
```

Cada `SYN` e `SYN-ACK` consome **1 RTT** (Round Trip Time) antes de qualquer dado ser enviado. Para uma conexão nova com HTTPS, o custo é:

```
DNS lookup  +  TCP handshake (1 RTT)  +  TLS handshake (1-2 RTT)  +  request
```

É por isso que reusar conexões (keep-alive, HTTP/2 multiplexing) reduz latência — o handshake já foi pago.

### Encerramento: Four-Way Handshake

```
Client                    Server
  │──── FIN ───────────────►│
  │◄─── ACK ────────────────│
  │◄─── FIN ────────────────│
  │──── ACK ───────────────►│
  │   [conexão encerrada]   │
```

O estado `TIME_WAIT` mantém a conexão "morta" por ~2 minutos para absorver pacotes atrasados ainda em trânsito na rede.

### Garantias do TCP

- **Entrega confiável**: todo segmento recebe um ACK; se não receber, é retransmitido
- **Ordenação**: segmentos chegam fora de ordem são reordenados pelo número de sequência
- **Controle de fluxo**: o receptor anuncia o tamanho do seu buffer (`receive window`) para o emissor não o sobrecarregar
- **Controle de congestionamento**: o emissor reduz a taxa ao detectar perda de pacotes

> **Referências:**
> - [RFC 793](https://datatracker.ietf.org/doc/html/rfc793) — TCP original
> - [RFC 9293](https://datatracker.ietf.org/doc/html/rfc9293) — TCP atualizado (2022)
> - [Cloudflare: What is TCP?](https://www.cloudflare.com/learning/ddos/glossary/tcp-ip/)

---

## 5. Controle de Congestionamento: Slow Start e AIMD

TCP não conhece a capacidade do caminho de rede. Para não inundar intermediários (roteadores com buffers limitados), ele usa algoritmos que descobrem a capacidade disponível progressivamente.

### Slow Start

Ao iniciar uma conexão, o TCP começa com uma **janela de congestionamento** (`cwnd`) pequena — tipicamente 10 segmentos (≈14 KB). A cada RTT sem perda, o `cwnd` dobra:

```
RTT 1: cwnd = 10 segmentos  →   ~14 KB
RTT 2: cwnd = 20 segmentos  →   ~28 KB
RTT 3: cwnd = 40 segmentos  →   ~56 KB
...
```

Isso explica por que **transferências pequenas são proporcionalmente mais lentas** — elas terminam antes do TCP atingir a velocidade de cruzeiro.

### AIMD (Additive Increase, Multiplicative Decrease)

Após atingir o limiar (`ssthresh`), o TCP muda de slow start para crescimento linear (AIMD):
- **Additive Increase**: aumenta `cwnd` em 1 segmento por RTT sem perda
- **Multiplicative Decrease**: ao detectar perda, reduz `cwnd` pela metade

```
cwnd
 │        /\
 │       /  \
 │      /    \___/\
 │    /            \___
 │   /
 │  / (slow start)
 └────────────────────→ tempo
```

### Implicações para performance frontend

- **Recursos grandes acima de ~14 KB** precisam de múltiplos RTTs apenas para o TCP "esquentar" — uma razão extra para servir o critical path com menos de 14 KB
- **HTTP keep-alive** e **HTTP/2** preservam conexões TCP já "aquecidas", reutilizando o `cwnd` acumulado
- **BBR** (Bottleneck Bandwidth and RTT), algoritmo moderno do Google, substitui AIMD por modelagem ativa da rede — usado no Google e Cloudflare

> **Referências:**
> - [RFC 5681](https://datatracker.ietf.org/doc/html/rfc5681) — TCP Congestion Control
> - [RFC 7414](https://datatracker.ietf.org/doc/html/rfc7414) — Roteiro de RFCs sobre TCP
> - [Google BBR](https://research.google/pubs/pub45646/) — paper original do BBR

---

## 6. UDP: Sem Garantias, Máxima Velocidade

UDP (User Datagram Protocol) é o oposto do TCP: não há handshake, não há ACK, não há ordenação, não há retransmissão. Um datagrama é enviado e o emissor nunca sabe se chegou.

```
Client                    Server
  │                          │
  │──── dados ──────────────►│   sem handshake prévio
  │──── dados ──────────────►│   sem confirmação de entrega
  │──── dados ──────────────►│   sem garantia de ordem
```

### Quando UDP é a escolha certa

| Caso de uso | Por quê UDP |
|---|---|
| DNS | Queries simples de um pacote; retransmissão manual se não responder |
| Streaming de vídeo/áudio | Pacote perdido é melhor ignorado do que esperar retransmissão |
| Jogos online | Latência importa mais que integridade; o jogo interpola frames perdidos |
| WebRTC | Comunicação em tempo real; cada aplicação implementa só as garantias que precisa |
| QUIC (HTTP/3) | UDP como base; garantias reimplementadas em nível de aplicação, com menos overhead |

### UDP é a base do QUIC

HTTP/3 roda sobre QUIC, que roda sobre UDP. O motivo: TCP tem **head-of-line blocking** — se um segmento é perdido, todos os dados seguintes ficam bloqueados até a retransmissão, mesmo que pertençam a streams independentes. QUIC reimplementa controle de fluxo e retransmissão por stream, eliminando esse bloqueio — e faz o handshake de transporte junto com o TLS em 1-RTT (0-RTT para conexões repetidas).

> **Referências:**
> - [RFC 768](https://datatracker.ietf.org/doc/html/rfc768) — UDP
> - [RFC 9000](https://datatracker.ietf.org/doc/html/rfc9000) — QUIC
> - [RFC 9114](https://datatracker.ietf.org/doc/html/rfc9114) — HTTP/3

---

## 7. Anycast: Mesmo IP, Múltiplos Locais

Anycast é uma técnica de roteamento onde o **mesmo endereço IP é anunciado por múltiplos servidores geograficamente distribuídos**. A rede (via BGP) encaminha cada pacote para o servidor anunciante mais próximo, sem que o cliente saiba.

```
         [servidor São Paulo]
        /
Cliente ──── IP 1.1.1.1 ────── [servidor Nova York]   ← BGP escolhe o mais próximo
        \
         [servidor Frankfurt]
```

### Por que isso importa

- `1.1.1.1` (Cloudflare DNS) responde de ~300 locais ao redor do mundo — mas é um único IP
- CDNs inteiras funcionam assim: `cdn.exemplo.com` resolve para o mesmo IP, mas cai em servidores diferentes dependendo de onde o cliente está
- Root servers DNS usam anycast para escalar globalmente com 13 IPs lógicos

### Anycast vs Unicast vs Multicast

| Tipo | De | Para | Uso |
|---|---|---|---|
| Unicast | 1 | 1 | Maioria das comunicações |
| Multicast | 1 | Grupo específico | Streaming corporativo, IPTV |
| Anycast | 1 | O mais próximo do grupo | DNS, CDN, DDoS mitigation |
| Broadcast | 1 | Todos na rede | ARP, DHCP (rede local apenas) |

### Anycast e mitigação de DDoS

Anycast distribui o tráfego de um ataque entre todos os pontos de presença. Em vez de um único servidor absorver 1 Tbps, centenas de servidores absorvem fatias menores — tornando ataques volumétricos muito mais difíceis de sustentar.

> **Referências:**
> - [RFC 4786](https://datatracker.ietf.org/doc/html/rfc4786) — Anycast com BGP
> - [Cloudflare: What is Anycast?](https://www.cloudflare.com/learning/cdn/glossary/anycast-network/)

---

## Ferramentas para Explorar TCP/IP

```bash
# Ver rota de pacotes até um host (cada linha = um roteador intermediário)
traceroute google.com
traceroute -n google.com  # sem resolução DNS, mais rápido

# Windows
tracert google.com

# Latência simples (ICMP, usa IP diretamente)
ping google.com -c 5

# Ver conexões TCP ativas no sistema
ss -tnp          # Linux
netstat -an      # macOS/Windows

# Ver qual IP (e se IPv4 ou IPv6) uma conexão usa
curl -v https://example.com 2>&1 | grep "Connected to"

# Forçar IPv4 ou IPv6
curl -4 https://example.com
curl -6 https://example.com

# Ver o RTT de uma requisição HTTP (DNS + TCP + TLS + TTFB)
curl -w "\n\nDNS: %{time_namelookup}s\nTCP: %{time_connect}s\nTLS: %{time_appconnect}s\nTTFB: %{time_starttransfer}s\nTotal: %{time_total}s\n" \
  -o /dev/null -s https://example.com
```

---

## Projeto Prático — Connection Timing Inspector

### Objetivo

Construir uma ferramenta que usa a **Resource Timing API** do browser para medir e visualizar cada fase da conexão de rede ao carregar recursos — DNS, TCP handshake, TLS, TTFB e download — como um waterfall chart simplificado. Nenhum backend necessário.

A Resource Timing API expõe os mesmos dados que a aba Network do DevTools, mas via JavaScript, permitindo construir visualizações customizadas.

### O que você vai construir

**Connection Timing Inspector** — um visualizador de fases de conexão com:
- Campo para digitar uma URL e disparar um `fetch`
- Waterfall chart mostrando as fases da conexão proporcionalmente
- Valores numéricos de duração para cada fase
- Indicação visual de quando a conexão foi reutilizada (sem DNS/TCP/TLS — keep-alive)
- Comparação de múltiplas requisições na mesma sessão
- Explicação do que cada fase representa

### Estrutura de arquivos

```
connection-timing-inspector/
├── index.html
├── style.css
└── main.js
```

---

### Passo 1 — Entender a Resource Timing API

Antes de escrever qualquer linha, explore a API no console do browser. Acesse qualquer site e abra o DevTools:

```js
// lista todos os recursos carregados e seus timings
performance.getEntriesByType('resource')

// inspecione um item específico
const entry = performance.getEntriesByType('resource')[0]
console.log({
  name: entry.name,
  domainLookupStart: entry.domainLookupStart,
  domainLookupEnd: entry.domainLookupEnd,
  connectStart: entry.connectStart,
  secureConnectionStart: entry.secureConnectionStart,
  connectEnd: entry.connectEnd,
  requestStart: entry.requestStart,
  responseStart: entry.responseStart,
  responseEnd: entry.responseEnd,
})
```

Os campos mais importantes e o que cada um significa:

| Campo | Fase | Camada |
|---|---|---|
| `domainLookupEnd - domainLookupStart` | DNS lookup | Aplicação (DNS) |
| `connectEnd - connectStart` | TCP handshake | Transporte |
| `connectEnd - secureConnectionStart` | TLS handshake | Aplicação (TLS) |
| `responseStart - requestStart` | TTFB | Aplicação (HTTP) |
| `responseEnd - responseStart` | Download | Transporte |

**Conexão reutilizada (keep-alive):** quando `connectStart === connectEnd`, não houve TCP handshake — a conexão já existia. Isso é visível ao fazer duas requisições para o mesmo origin.

> Documentação: [MDN — Resource Timing API](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API/Resource_timing)

---

### Passo 2 — Lidar com a limitação de CORS dos timings

Por segurança, a Resource Timing API **oculta os timings detalhados** de recursos cross-origin que não incluem o header `Timing-Allow-Origin`. Campos como `connectStart`, `requestStart` e `responseStart` retornam `0`.

Estratégias para contornar isso durante o desenvolvimento:
- Use URLs do mesmo origin (arquivos locais via `localhost`)
- Use recursos de serviços que já incluem `Timing-Allow-Origin: *` (ex: Cloudflare CDN, Google Fonts)
- Para qualquer URL, `duration` e `responseEnd - startTime` sempre estão disponíveis, mesmo cross-origin

Faça os testes exploratórios antes de construir a UI. Descubra quais endpoints retornam dados completos e quais retornam apenas `duration`. Trate ambos os casos na sua implementação.

---

### Passo 3 — Montar a estrutura HTML

Crie o `index.html` com as seguintes seções:

1. **Cabeçalho** — título e descrição da ferramenta
2. **Formulário de request** — contendo:
   - `<input type="url">` para a URL alvo
   - `<button>` para disparar o fetch
   - Opção para adicionar um header customizado (ex: `Cache-Control: no-cache`)
3. **Seção de resultado da requisição mais recente** — inicialmente oculta, com:
   - Status HTTP e URL
   - Waterfall chart das fases (um `div` por fase com largura proporcional)
   - Valores numéricos de cada fase em milissegundos
   - Indicador se a conexão foi reutilizada (sem TCP/TLS)
4. **Histórico comparativo** — tabela com todas as requisições da sessão, mostrando URL, total e duração de cada fase resumida
5. **Legenda** — explicação de cada fase com a camada TCP/IP correspondente

---

### Passo 4 — Implementar o fetch e capturar o timing

A função de fetch deve:

1. Registrar o nome da URL antes da requisição (para consultar depois no `performance`)
2. Disparar `fetch(url)` com `mode: 'no-cors'` para URLs cross-origin onde só interessa `duration`, ou sem modificação para same-origin
3. Aguardar `response.arrayBuffer()` para garantir que o download completo foi registrado antes de consultar o timing
4. Buscar o entry correspondente com `performance.getEntriesByName(url)` — pode retornar múltiplos; pegue o último
5. Calcular as durações de cada fase subtraindo os timestamps relevantes
6. Detectar se a conexão foi reutilizada verificando se `connectStart === connectEnd` (ou ambos são `0`)

---

### Passo 5 — Construir o waterfall chart

O waterfall é a visualização central do projeto. Cada fase é representada como uma barra horizontal com largura proporcional ao total da requisição.

Pontos de atenção na implementação:

- Use o tempo total (`responseEnd - startTime`) como 100% da largura disponível
- Cada fase tem início e fim absolutos — a barra começa em `(startTime / total * 100)%` e tem largura de `(duration / total * 100)%`
- Fases com duração zero (conexão reutilizada) não devem renderizar barra — apenas um indicador textual
- Cada fase deve ter uma cor distinta e consistente com a legenda
- Ao passar o mouse sobre uma barra, mostre o valor em ms em um tooltip

As fases e a ordem esperada no waterfall:

```
[DNS        ][TCP      ][TLS          ][TTFB                  ][Download  ]
```

---

### Passo 6 — Implementar a comparação de requisições

Cada requisição disparada deve ser adicionada ao histórico. A tabela comparativa deve mostrar:
- URL (abreviada se necessária)
- Duração total em ms
- Uma miniatura do waterfall (barras proporcionais em escala menor)
- Indicador de conexão reutilizada

Isso torna visível o efeito do keep-alive: a segunda requisição para o mesmo origin elimina DNS, TCP e TLS — os valores são próximos de zero ou ausentes.

---

### Passo 7 — Estilizar o waterfall

O CSS do waterfall merece atenção especial:

- O container do waterfall deve ter `position: relative` com altura fixa
- Cada barra deve ter `position: absolute`, `left` e `width` calculados via `style` inline
- Use uma paleta de cores consistente — sugestão: cinza para DNS, azul para TCP, verde para TLS, amarelo para TTFB, roxo para download
- A legenda deve usar as mesmas cores exatas das barras
- Em telas pequenas, considere exibir o waterfall na vertical (fases empilhadas) em vez de horizontal

---

### Passo 8 — Testar os cenários que ensinam os conceitos

| Cenário | O que observar |
|---|---|
| Primeira requisição para um domínio | DNS + TCP + TLS todos presentes |
| Segunda requisição para o mesmo origin | DNS zerado (cache), TCP e TLS zerados (keep-alive) |
| Requisição para `localhost` | TCP extremamente rápido (~0ms), sem TLS |
| Recurso de imagem grande vs pequeno | Diferença na fase de Download |
| URL com redirect | `fetch` segue o redirect; o timing é da URL final |
| Cross-origin sem `Timing-Allow-Origin` | Maioria dos campos é `0`; só `duration` disponível |

---

### O que cada decisão de implementação ensina

| Decisão | Conceito consolidado |
|---|---|
| `connectEnd - connectStart` presente na segunda request | TCP keep-alive elimina o handshake |
| `secureConnectionStart` separado do `connectStart` | TLS é uma camada sobre TCP, não substituição |
| `responseStart - requestStart` como TTFB | TTFB é tempo de servidor + rede, não só servidor |
| Fases com duração `0` em conexões reutilizadas | Slow start já foi "pago"; conexão existente é mais rápida |
| `arrayBuffer()` necessário antes de ler o timing | Download só completa quando o body é consumido |

---

### Extensões opcionais

1. **Simulação de slow start** — faça N requisições sequenciais para o mesmo arquivo grande e plote `duration` ao longo do tempo; observe como a transferência acelera nas primeiras requisições à medida que o `cwnd` cresce
2. **Comparação IPv4 vs IPv6** — use `curl -4` e `curl -6` para medir a diferença de latência entre os dois protocolos para o mesmo host
3. **Exportar como HAR** — gere um arquivo `.har` (HTTP Archive) com os timings capturados, compatível com o WebPageTest e o DevTools
4. **Detector de anycast** — faça a mesma requisição de múltiplas vezes com pequeno delay e plote a latência; variações altas sugerem que o anycast está roteando para servidores diferentes
5. **Modo comparação A/B** — dois inputs de URL para comparar lado a lado o waterfall de dois endpoints ou duas versões do mesmo recurso

---

## Leitura complementar

- *Computer Networking: A Top-Down Approach* — Kurose & Ross, Capítulos 3 (Transporte) e 4 (Rede)
- [High Performance Browser Networking](https://hpbn.co/) — Ilya Grigorik (gratuito online) — capítulos sobre TCP, UDP e otimização
- [Cloudflare Learning: TCP](https://www.cloudflare.com/learning/ddos/glossary/tcp-ip/)
- [MDN: Resource Timing API](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API/Resource_timing)
- [web.dev: Network reliability](https://web.dev/reliable/) — artigos sobre latência e performance de rede
