# Remote Pi — Protocol & Security

Documentação canônica do protocolo Remote Pi e do modelo de proteção.
Atualizada em 2026-07-18.

---

## Visão de 30 segundos

- **Mesh de agentes coding** rodando em múltiplos PCs do mesmo usuário
- **Cada PC** roda o `pi-remote` (Node.js daemon) com **uma Pi-key** Ed25519 no Keychain do sistema (macOS/Linux/Windows)
- **Celular** é o **autenticador inicial** (estilo WhatsApp Web QR) — depois do pareamento, PCs operam autonomamente entre si
- **Owner-key** Ed25519 vive no Keychain do celular (iOS Keychain / Android Block Store), sincroniza entre devices do mesmo Apple ID / Google Account
- **Relay** WebSocket roteia e armazena/verifica `mesh_versions` assinadas pelo Owner; autoriza co-membership direta
- **Cross-PC routing** por Pi-key canônica no Relay; a Extension `0.6` mantém por uma release o prefixo wire legado para interoperar com Extensions antigas, sem substituir aliases receiver-local públicos

---

## Identidades

| Chave | Algoritmo | Onde mora | Quem cria | Quem usa |
|---|---|---|---|---|
| **Owner-key** | Ed25519 | iOS Keychain (sync iCloud) / Android Block Store (sync Google) | App mobile no 1º boot | Assina `mesh_versions`, prova autoridade pra parear/revogar PCs |
| **Pi-key** | Ed25519 | `@napi-rs/keyring` no PC (Keychain macOS / libsecret Linux / Credential Manager Windows). Fallback `~/.pi/remote/identity.json` (`0600`) com warning em sistemas headless | pi-remote no 1º boot | Autentica a conexão WS no relay e fornece a identidade técnica canônica usada no `from_pc` autenticado e no roteamento por `to_pc`; não assina envelopes cross-PC individuais |
| **App-key** | Ed25519 efêmera | RAM do app mobile | App por sessão de pareamento | Establishment de canal autenticado durante pair |

**Identidade técnica** de cada Pi/PC é a chave pública Ed25519 bruta de 32 bytes. Nas fronteiras do protocolo, Pi-key e Owner-key usam Base64 RFC 4648 padrão **com padding** como representação canônica; entradas URL-safe ou sem padding podem ser aceitas apenas para normalização. Nicknames e aliases locais efetivos nunca substituem essa identidade técnica.

**Constraint fixada**: "1 Pi-key por PC; troca de hardware = re-pareamento". Não há migração de Pi-key entre máquinas. Owner-key compensa (Owner sincroniza cross-device via Keychain do sistema).

---

## Camadas do protocolo

```
┌─────────────────────────────────────────────────────────────────────┐
│  Agent layer       Pi coding agent (futuro: Claude Code, OpenCode)  │
├─────────────────────────────────────────────────────────────────────┤
│  Envelope          {from, to, id, re, body}  — JSONL 5 campos       │
├─────────────────────────────────────────────────────────────────────┤
│  Routing           Local UDS broker  /  Cross-PC via relay forward  │
│                    Público [<alias-local-do-receptor>:]<cwd>@<agent>│
│                    Local <cwd>@<agent>; `broker` reservado          │
├─────────────────────────────────────────────────────────────────────┤
│  ACK protocol      received | busy | denied | timeout               │
│                    Broker/BrokerRemote gera ACK sem LLM             │
├─────────────────────────────────────────────────────────────────────┤
│  Transport         UDS (local)  /  WebSocket sobre TLS (relay)      │
├─────────────────────────────────────────────────────────────────────┤
│  Trust             Ed25519 challenge-response                       │
│                    Owner-sig em mesh_versions                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Envelope

Formato único pra todo o sistema. Funciona local (UDS) e cross-PC (relay forward).

```text
{
  "from": "<sender-name>",
  "to": "<recipient-name>" | ["<r1>", "<r2>"] | "broadcast",
  "id": "<UUID v7 normal gerado pela Extension>",
  "re": "<id-of-message-being-replied-to>" | null,
  "body": <any JSON>
}
```

Naming:
- **Local**: `<cwd>@<agent>`; `broker` é um endereço local reservado.
- **Endereço público**: `[<alias-local-do-receptor>:]<cwd>@<agent>`; o alias é apresentação/roteamento local ao receptor, não identidade estável nem alegação do remetente.
- Cada byte UTF-8 fora de `[A-Za-z0-9._-]` no nickname vira `%HH` literal em maiúsculas. Assim `:`, `%`, `~`, espaços, controles e Unicode nunca aparecem crus; `~<prefixo-base64url-da-chave>` é reservado para resolver colisões.
- Para cada chave canônica, coletam-se candidatos de nickname não vazios das contribuições Owner diretas e escolhe-se o menor já codificado em ASCII; em empate, vence o menor UTF-8 bruto. Ausente/vazio usa `pc-<prefixo-base64url-da-chave-canônica>` com prefixo inicial de 8 caracteres. Reservam-se todas as bases e, em colisões, cada candidato recebe `~<prefixo-da-chave-base64url>`, expandido adaptativamente dos 8 caracteres até a chave completa de 43 caracteres para não colidir; assim chave→alias e alias→chave são bijetivos.
- Ao enviar, um alias remoto conhecido vence primeiro. A exceção é um endereço Windows de drive absoluto (`C:\...@agent`) exatamente registrado, que permanece local; outros endereços locais exatos são fallback quando não resolvem para alias remoto. O alias remoto resolve para a Pi-key canônica e o `to_pc` canônico é o alvo técnico.
- Durante a compatibilidade de uma release da Extension `0.6`, o prefixo cross-PC no wire é o nickname assinado bruto selecionado deterministicamente ou, sem nickname, os primeiros 8 caracteres da Pi-key canônica Base64 padrão com padding. Esse label legado nunca vira identidade, autorização ou endereço público.
- Ao receber pelo relay, o broker renderiza `envelope.from` com seu próprio alias local para `from_pc` e remove apenas o prefixo de apresentação/compatibilidade de destino: o relay já entregou ao PC autenticado selecionado por `to_pc`. ACKs retornam ao `from` wire exato recebido.

UUID v7 garante ordenação temporal sem coordenação para envelopes normais gerados pela Extension.

---

## ACK protocol

Em unicast, cada chamada de `agent_send` aguarda um ACK rápido (default 5s) gerado pelo `Broker` local ou pelo `BrokerRemote` receptor após a entrega — não pelo LLM. Custo: microsegundos local, milissegundos cross-PC. Os resultados públicos atuais de unicast são `received | denied | timeout`; broadcast é enviado como `sent`, sem ACK.

| Status compatível de ACK | Significado |
|---|---|
| `received` | Peer online aceitou/recebeu a mensagem, inclusive durante um turn; ela será processada no turno atual ou seguinte. |
| `busy` | Compatibilidade defensiva com um broker líder antigo: a mensagem foi descartada. Não é comportamento atual; reinicie/substitua o líder antigo antes de reenviar. |
| `denied` | Peer recusou; abandona. |
| `timeout` | ACK não chegou em 5s; silêncio genuíno não tem reason. |

Os motivos fechados do relay são `offline`, `not_authorized` e `bad_envelope`: `offline → timeout`; `not_authorized | bad_envelope → denied`. O resultado carrega reason/error explícito (`transport_error: <reason>`) quando o relay confiável o informou.

**Reply de conteúdo** é assíncrona: peer responde com **outro send normal** carregando `re: <send-id-original>`. Sender vê a reply na inbox no próximo turn. `agent_request` continua disponível apenas como comportamento legado/deprecado; o fluxo preferido é `agent_send` + reply assíncrona.

---

## Cross-PC routing

Hoje cross-PC é mediado pelo relay (não P2P direto — fica pra futuro).

A Extension `0.6` inclui por uma release um label wire legado para a janela
mixed-version. Nova↔antiga funciona quando os dois lados selecionam o mesmo
nickname assinado, único e sem `:`, ou quando nenhum tem nickname e ambos usam o
prefixo de 8 caracteres da chave Base64 padrão canônica. Nicknames com delimitador
ou colisão e visões divergentes de nickname não são cobertos; o receptor antigo
pode descartá-los silenciosamente. Por isso todos os participantes Extension/MCP
devem ser atualizados na mesma janela de manutenção, não gradualmente.

### Frame wire WS (Pi-A → Relay)

```jsonc
{
  "type": "pi_envelope",
  "to_pc": "<Pi-B-key Base64 RFC 4648 padrão com padding>",
  "envelope": {
    "from": "<label-wire-legado-de-A>:/Users/alice/projeto@frontend",
    "to": "<label-wire-legado-de-B>:/home/bob/projeto@backend",
    // demais campos do envelope
  }
}
```

### Frame entregue pelo relay (Relay → Pi-B)

```jsonc
{
  "type": "pi_envelope_in",
  "from_pc": "<Pi-A-key canônica Base64 RFC 4648 padrão com padding, autenticada>",
  "envelope": { /* envelope encaminhado */ }
}
```

### Autorização e anti-spoof

Antes de consultar presença do destino, o Relay permite `A → B` somente se encontrar **um** blob corretamente assinado por um Owner que liste diretamente ambas as Pi-keys. Essa checagem valida assinatura e conteúdo, mas não prova que o Owner pareou ou controla qualquer Pi. Não há fechamento transitivo: `{A,B}` e `{B,C}` não autoriza `A → C`. Um membro malformado invalida toda a contribuição daquele Owner. O cache por remetente é limitado a 1.024 entradas; grants positivos expiram em até 60 segundos e misses negativos em 1 segundo.

No receptor, `from_pc` canônico e autenticado é a única identidade técnica: ele deve pertencer ao snapshot de irmãos diretos, ou o frame é rejeitado. O receptor substitui o prefixo de `envelope.from` pelo seu alias local para essa chave e remove só o prefixo de apresentação/compatibilidade de `envelope.to`, pois `to_pc` já selecionou o destino técnico. Texto de nickname/prefixo enviado pelo remetente nunca é identidade nem regra anti-spoof.

### Erros de transporte com proveniência confiável

O relay envia erros como o seguinte `pi_envelope_in` reservado:

```jsonc
{
  "type": "pi_envelope_in",
  "from_pc": "_relay",
  "envelope": {
    "from": "_relay",
    "to": "<endereço original não vazio ou _unknown>",
    "id": "<UUID válido para o parser da Extension; atualmente UUIDv4>",
    "re": "<UUID original válido ou null>",
    "body": {
      "type": "transport_error",
      "reason": "offline | not_authorized | bad_envelope"
    }
  }
}
```

Somente esse outer autenticado, com essa gramática interna exata, reason fechado e correlação UUID válida, pode virar localmente `from: "broker"` e liquidar uma operação pendente. Um erro confiável é consumido internamente no máximo uma vez. Frames outer privilegiados `_relay` malformados são descartados. Já conteúdo com forma `transport_error` de um peer comum — inclusive texto `_relay` — continua conteúdo comum de inbox/handler, mas nunca liquida pending maps nem ganha proveniência `broker`.

### Compatibilidade e rollout

Implante o Relay `0.3` primeiro: uma Extension antiga pode consumir os erros UUID do Relay novo. Depois coordene a atualização para Extension `0.6` e minimize o período com Extensions antigas e novas, pois a interoperabilidade de wire labels mistos fora dos casos limitados descritos acima permanece adiada. A Extension `0.6` aceita o ID legado lowercase de 32 hex apenas no caminho autenticado e fechado de erro `_relay`, para Relay antigo ou rollback do Relay; esse shim não é o motivo de Relay-first ser seguro. Envelopes comuns continuam exigindo UUID.

---

## Mesh membership

`mesh_versions` é o "cartório" assinado pelo Owner.

### Estrutura

Blob canônico decodificado e assinado pelo Owner:

```json
{
  "version": 7,
  "issued_at": 1780000000000,
  "owner_pk": "<Owner-key Base64 padrão com padding, 32B>",
  "members": [
    { "remote_epk": "<Pi-key Base64 padrão com padding, 32B>", "relay_url": "wss://...", "paired_at": "2026-05-22T...", "nickname": "casa" },
    { "remote_epk": "<Pi-key Base64 padrão com padding, 32B>", "relay_url": "wss://...", "paired_at": "2026-05-23T...", "nickname": null }
  ]
}
```

O envelope wire/storage carrega esse JSON canônico como `blob` Base64 e sua assinatura Ed25519 como `sig` Base64:

```json
{
  "blob": "<Base64 padrão do JSON canônico acima>",
  "sig": "<Base64 padrão da assinatura Ed25519 do blob por owner_sk>"
}
```

`nickname` pode faltar, ser `null` ou string. Apenas contribuições Owner válidas que contêm diretamente a Pi local podem adicionar irmãos; histórico, transitividade e nickname não concedem confiança.

### Storage

Relay armazena o blob inteiro em SQLite, indexado por `owner_pk_hash`: SHA-256 em hexadecimal minúsculo dos 32 bytes brutos decodificados da Owner-key.

- **POST /mesh/<hash>**: cliente publica nova versão (relay verifica assinatura + version monotônica)
- **GET /mesh/<hash>**: cliente lê última versão; valida assinatura localmente

LWW (last-write-wins) em conflito concorrente. Anti-rollback via version monotônica.

### Self-revoke

Pi-extension faz polling periódico. Se sua Pi-pubkey saiu de `members`, faz self-revoke (sai do mesh) graciosamente.

Detalhes em `plan/24-mesh-membership.md`.

---

## App actions

Vocabulário curado de ações tipadas que o app mobile invoca sobre a sessão do Pi pareado. Cada ação tem payload estruturado e mapeia pra uma API pública do SDK. Pi-extension lida; app não parseia nada.

O **canal de comandos** (`/slash` e `!shell`) é um caminho irmão, não uma exceção a este desenho: o app manda a linha crua e quem classifica é o Pi (que é quem conhece o vocabulário). Os dois convivem — as ações tipadas continuam sendo o que a UI estruturada usa, e `/` existe pro que só tem nome.

| Action | ClientMessage | SDK call no pi-remote |
|---|---|---|
| Compact context | `session_compact` | `ctx.compact()` |
| New session | `session_new` | `ctx.newSession()` |
| Set model | `model_set {provider, model_id}` | `ModelRegistry.find(...)` + `pi.setModel(model)` |
| Set thinking | `thinking_set {level}` | `pi.setThinkingLevel(level)` |
| List models | `list_models` | `ModelRegistry.getAvailable()` |

### Wire — exemplos

```json
// Request
{ "type": "session_compact", "id": "<uuid>" }

// Success reply
{ "type": "action_ok", "in_reply_to": "<uuid>", "action": "session_compact" }

// Failure reply
{ "type": "action_error", "in_reply_to": "<uuid>", "action": "session_compact",
  "error": "compact unavailable (no active session ctx)" }
```

```json
// Model list request → reply
{ "type": "list_models", "id": "<uuid>" }
{
  "type": "models_list",
  "in_reply_to": "<uuid>",
  "models": [
    { "id": "claude-opus-4-7", "name": "Claude Opus 4.7", "provider": "anthropic",
      "reasoning": true, "context_window": 200000 }
  ],
  "current": { "id": "claude-opus-4-7", "name": "Claude Opus 4.7", "...": "..." }
}
```

### Canal de comandos (`/slash` e `!shell`)

O composer aceita comandos direto. `text` viaja **verbatim** (com a barra inicial): o app não mantém lista de nomes, então um Pi que ganha um builtin ou uma extensão nova não precisa de release do app.

```json
// Palette do `/` — catálogo do que ESTA sala pode rodar
{ "type": "list_commands", "id": "<uuid>" }
{
  "type": "commands_list", "in_reply_to": "<uuid>",
  "commands": [
    { "name": "compact", "description": "Compact the session context",
      "source": "builtin", "scope": "all", "supported": true },
    { "name": "deploy", "description": "Ship it",
      "source": "extension", "scope": "daemon", "supported": true },
    { "name": "login", "description": "Configure provider authentication",
      "source": "builtin", "scope": "tui", "supported": false }
  ]
}
```

```json
// Linha `/...` (com a barra) → roteada pelo Pi
{ "type": "command_invoke", "id": "<uuid>", "text": "/compact manter as notas de migração" }
{ "type": "action_ok", "in_reply_to": "<uuid>", "action": "command_invoke" }
{ "type": "action_error", "in_reply_to": "<uuid>", "action": "command_invoke",
  "error": "/login is only available in the Pi TUI, not from the app" }

// `!cmd` (sem o `!`) → shell no Pi; saída volta como card `bash`
{ "type": "bash_exec", "id": "<uuid>", "command": "git status -sb",
  "exclude_from_context": false, "timeout_ms": 120000 }
```

Três destinos possíveis, decididos no Pi:

| Tipo de nome | Caminho | Onde funciona |
|---|---|---|
| `/compact` `/new` `/model` `/thinking` `/name` | Chamadas SDK que a extensão já tem (mesmas das ações tipadas) | Qualquer sala |
| Comando de extensão (`pi.registerCommand`), `/skill:name`, prompt template | RPC stdin do Pi (`AgentSession.prompt` com expansão ligada) | Só sala **daemon** (supervisor, `pi --mode rpc`) |
| Resto (`/login`, `/settings`, `/tree`, `/share`, …) | Recusado pelo nome | — |

Por que o split: `user_message` passa por `pi.sendUserMessage`, que o SDK implementa como `AgentSession.prompt(text, {expandPromptTemplates: false})` — esse flag é o que faz texto do app ser texto. Ele também pula comandos de extensão, skills e templates. E builtins não têm API programática: as 22 vivem no loop do TUI. Então o Pi classifica (nunca o app), e o que ele não consegue rodar ele **recusa explicando** em vez de deixar a linha virar mensagem literal pro modelo.

`bash_exec` não usa RPC: a extensão roda no shell e no cwd do próprio Pi e publica o resultado como um card `bash` normal (mais uma mensagem `custom` — `customType: "bash-exec"`, `display: false` — pro modelo ver a saída no próximo turno, igual ao `!` do TUI; `!!`/`exclude_from_context: true` mantém fora do contexto). Assim `!` funciona em TUI-hosted e daemon.

### Thinking levels (enum fixo)

```
"off" | "minimal" | "low" | "medium" | "high" | "xhigh"
```

`"xhigh"` só é honrado em famílias de modelo específicas (Anthropic 4.x reasoning, OpenAI o-series). Pi cai pra um nível vizinho quando não suporta — sem erro.

### Raciocínio do modelo (conteúdo do thinking)

O nível acima é a *configuração*; o **conteúdo** do raciocínio é outro canal,
introduzido depois e aditivo (clientes antigos ignoram o tipo desconhecido).

Streaming, espelhando `agent_chunk` (mesmo `in_reply_to` da turn):

```jsonc
{ "type": "agent_thinking", "in_reply_to": "msg-1", "delta": "…" }
```

No histórico (`session_history`) o bloco inteiro viaja como evento próprio, na
ordem do content array do SDK (thinking antes do texto da mesma mensagem):

```jsonc
{ "ts": 1730000000000, "type": "agent_thinking", "in_reply_to": "sync_…", "text": "…", "duration_ms": 12400 }
```

`duration_ms` é o tempo que o bloco levou para streamar (medido no Pi, do
`thinking_start` ao `thinking_end`) — o app mostra "Thought for 12s". Fica
**ausente** quando o Pi não pôde medir (histórico re-semeado do arquivo de
sessão após restart do daemon): aí o app omite o número em vez de inventar um.
Ao vivo o app também mede o próprio bloco, então um bloco em streaming vai
contando o tempo no cabeçalho.

Semântica de segmentos: cada bloco de thinking é um fragmento próprio,
fechado quando chega texto (`agent_chunk`), uma tool (`tool_request`) ou o fim
da turn (`agent_done`) — então `thinking → texto → tool → thinking → texto`
renderiza na ordem certa. Blocos `redacted` (ciphertext de safety filter) não
são enviados. O `text` replayado é truncado por bloco (16 KiB) pra preservar o
orçamento de bytes do mirror; o streaming ao vivo não tem limite. Modelos sem
superfície de reasoning não são afetados: nenhum frame novo é emitido.

### Granularidade do streaming (`agent_chunk` / `agent_thinking`)

O SDK emite um `message_update` por token, e o delta medido numa sessão real é
de poucos caracteres (mediana 3, p90 7). Um frame de relay por token custa
~240 bytes de envelope para 3 bytes de texto — e, pior, cada frame vira um
segmento TCP/TLS próprio, então o rádio do telefone nunca ociosa enquanto a turn
dura. A janela precisa acompanhar a velocidade do modelo: as turnos medidas vão
de 4 a 150 tok/s com mediana de 94, então 40 ms só reduziria 3,3× — 100 ms
reduz 7,9× e 150 ms 11,8×. Por isso os deltas são **coalescidos** antes de ir
pro fio:

- janela de 100 ms (`STREAM_DELTA_FLUSH_MS`); texto e thinking acumulam na mesma janela;
- a ordem entre os dois é preservada: um flush sempre emite `agent_thinking`
  antes de `agent_chunk` da mesma janela (o app fecha o segmento de raciocínio
  no primeiro frame de texto);
- todo limite que introduz um frame diferente faz flush primeiro —
  `tool_execution_start`/`end`, `message_end`, `agent_end`, e o teardown do
  relay (`/remote-pi stop`) — então nenhum delta é reordenado nem perdido;
- o último delta da turn sai **antes** do `agent_done`.

Nada muda no shape dos frames: o app recebe o mesmo texto, na mesma ordem, em
menos frames. Clientes antigos não percebem diferença além do streaming chegar
em pedaços um pouco maiores.

### Resultado de tool com diff (`edit`)

`tool_result` ganhou um campo opcional `diff` (aditivo; clientes antigos
ignoram). Ele é o diff que a **própria tool** reporta ter aplicado — hoje só
`edit` tem um (`details.diff`), e já vem no formato de exibição do Pi
(`+ 12 texto` / `- 12 texto`), o mesmo que a extensão gera pro preview em
`args.hunks`:

```jsonc
{ "type": "tool_result", "tool_call_id": "tc-1", "result": "Successfully replaced 1 block(s)…", "diff": "- 13 const b = 2;\n+ 13 const b = 3;" }
```

O app renderiza esse diff no cartão da tool (colorido por linha, fonte
mono) em vez do preview dos args, e **não repete** o texto do resultado quando
há diff — o `edit` só reafirma o caminho que já está na linha de comando.
O motivo de existir: o preview é um palpite que o daemon calcula lendo o
arquivo **antes** da edição e que `session_history` **não** replaya; o diff da
tool é o que de fato aconteceu e sobrevive a um re-sync. Sem `details.diff`
(qualquer outra tool) o campo simplesmente não vai — o shape antigo fica
idêntico.

### Marca de escrita (`tool_write`)

O Pi classifica cada chamada de tool como escrita ou leitura e publica o veredito
num evento próprio (`tool_write`), aditivo — clientes antigos ignoram):

```jsonc
{ "type": "tool_write", "tool_call_id": "tc-1", "write": true }
```

Por que um evento separado em vez de um campo em `tool_request`: as regras
locais decidem no início da chamada (o veredito chega **antes** de
`tool_request`), mas o classificador — um modelo pequeno — decide chamadas
difíceis (`bash` com heredoc, script, comando desconhecido) e responde
**depois** de `tool_result`. O app aplica pelo `tool_call_id` em qualquer ordem.
Só `write: true` é memorizado: o veredito vira um marcador
`role:"toolWrite"` em `_messageBuffer` e é replayado em `session_history`
como `{ "type": "tool_write", "tool_call_id", "write" }`; o Pi também persiste
o veredito no arquivo da sessão (entrada custom `pi.write-verdict`), então um
restart do daemon re-semeia o marcador em vez de perdê-lo.

### Side-effects

Os replies (`action_ok` / `models_list`) só confirmam dispatch. Efeitos visíveis chegam pelos canais normais:
- Compact concluído → `agent_chunk`/`agent_done` no chat
- Modelo trocado → `room_meta_updated` broadcast pra todos os owners conectados
- Nova sessão → `pair_ok` (ou equivalente) com novo `session_started_at`

No `hello.room_meta` (base do snapshot da sala) e no `room_meta_update.meta`,
`model` continua sendo o nome de exibição. `model_provider` e `model_id` são
strings opcionais que, juntas, identificam a entrada do catálogo. O Pi envia
os três juntos quando disponíveis, mesmo se só o provedor mudar. O relay
repassa a identidade em `room_announced`, snapshots `rooms` e
`room_meta_updated`. Um update de modelo sem identidade invalida o par
anterior; `null` explícito limpa o valor. Sem o par, o app mostra apenas
o nome, sem inferir o provedor.

### Por que ações tipadas *e* `/` em vez de só um dos dois

O SDK (`@earendil-works/pi-coding-agent`) não expõe API genérica de invocação dos slash commands builtin (`/compact`, `/model`, `/fork`, `/copy`, etc.) — apenas alguns têm equivalente em `ExtensionContextActions`. Um picker que só oferecesse o que tem chamada pronta seria um mirror manual da lista builtin, com matriz de invocabilidade pra manter a cada bump.

As ações tipadas continuam sendo o caminho da UI estruturada (payload com sentido, `action_ok`/`action_error` casados por `in_reply_to`). O canal de comandos cobre o resto sem mirror: a lista vem do `pi.getCommands()` (extensões, templates, skills) mais uma tabela de builtins que só declara **o que a extensão sabe fazer**, e o que ela não sabe recusa por nome em vez de virar mensagem literal. O que viabilizou isso não foi o SDK mudar: foi existir um canal RPC (plan/26) por onde `AgentSession.prompt` é alcançável.

Limite explícito: `/login`, `/settings`, `/tree` e companhia **não** entram — vivem no loop do TUI e aparecem na palette como `scope: "tui"`, desabilitados. O adapter `pi-telegram` segue o padrão de vocabulário curado.

Detalhes em `plan/28-pi-commands.md`.

---

## Imagens (plan/30)

`user_message` aceita um anexo de imagem inline (uma por mensagem hoje),
opcional e retrocompatível — mensagem só-texto não muda no fio.

### Wire
ClientMessage `user_message` ganha `images?`:

```jsonc
{ "type": "user_message", "id": "msg-1", "text": "o que é isto?",
  "images": [{ "data": "<base64>", "mime": "image/jpeg" }] }
```

`WireImage = { data: string /* base64 */, mime: string }`. O echo ServerMessage
`user_message` (broadcast a todos os owners) também carrega `images`, pra cada
device renderizar o mesmo balão.

### Mapeamento pro modelo
O Pi monta o content multimodal do SDK na ordem **imagem(ns) → texto**:
`[{ type:"image", data, mimeType: mime }, { type:"text", text }]` →
`sendUserMessage(content)`. `mime` (wire) vira `mimeType` (SDK). Sem `images` →
`sendUserMessage(text)` (string), idêntico ao anterior.

### Capacidade do modelo
`WireModel` (em `models_list` / `current`) ganha `vision: boolean`, derivado de
`Model.input.includes("image")`. O app desabilita o anexo quando o modelo ativo
tem `vision:false`.

### Transporte
A imagem vai **inline** na `user_message` (base64), dentro do `ct` atual: no caminho App↔Pi ele pode ser encaminhado sem parse, mas é Base64 de JSON em claro, não ciphertext/E2E, e o operador do relay pode lê-lo. Custo: double-base64 (~+77%),
aceito nesta fatia por usar imagem comprimida (~150–400 KB). Histórico/
`session_sync` trafega os bytes (decisão #8). Canal binário fica pra Trilha 2.

---

## Arquivos de texto (upload)

`user_message` aceita também um arquivo de texto (um por mensagem hoje),
opcional e retrocompatível. O que conta como "texto" é decidido **pelo
conteúdo, nunca pelo nome**: sem byte NUL e decodificável como UTF-8 (BOM
opcional) ou UTF-16 (BOM obrigatório). `Makefile`, `id_rsa.pub`, `.log`,
`.gitignore` ou config sem extensão valem; um `.txt` binário não. Teto de
1 MiB por arquivo (o app corta e marca o conteúdo). O teto vem do envelope
externo do relay — 4 MiB de payload decodificado, o default com que o nosso
roda — e não de um limite do Pi: o conteúdo viaja como string JSON, cujo
escape pode dobrar o tamanho no caso patológico, então 1 MiB é o maior teto
que ainda não estoura o envelope com nenhum conteúdo.

Ao contrário da imagem, o arquivo **não vira conteúdo do prompt**: o Pi grava
no disco e passa ao agente o caminho absoluto, para ele ler/editar com as
ferramentas normais (arquivo grande não custa token até ser aberto).

### Wire

ClientMessage `user_message` ganha `files?`:

```jsonc
{ "type": "user_message", "id": "msg-1", "text": "resume isto",
  "files": [{ "name": "notas.md", "text": "# olá" }] }
```

`WireFile = { name: string, text?: string, path?: string }` — `text` só no
sentido App→Pi (o conteúdo nunca volta); `path` carrega a referência App→Pi
do upload de binário (Plan/62) e o caminho no sentido Pi→App (echo/
histórico). O echo
ServerMessage `user_message` carrega `files` com o nome + caminho, e o evento
`user_input` do `session_history` também, pra cada device renderizar o mesmo
chip.

### Mapeamento pro modelo

O Pi grava cada arquivo em `<home>/.pi/remote/uploads/<room_id>/<nome>` (nome
sanitizado a um único segmento; reenvio idêntico reusa o arquivo, nome
diferente ganha sufixo `-1`, `-2`, …) e monta o content do SDK na ordem
**avisos de upload → imagem(ns) → texto**:

```text
[Uploaded file: notas.md → /Users/p/.pi/remote/uploads/<room>/notas.md]
```

O aviso é a única fonte de verdade: o mapper de histórico o extrai de volta
para `files` e o remove do texto, então um re-sync (ou um restart do daemon
que semeia o espelho do arquivo de sessão) reconstrói o mesmo chip sem
estado paralelo.

### Capacidade do modelo

Nenhuma: `vision` gateia só imagem. Arquivo de texto funciona em qualquer
modelo, então o app mantém o anexo alcançável e desabilita apenas as opções
Câmera / Galeria quando o modelo ativo não aceita imagem.

---

## Upload de binário em pedaços (Plan/62)

PDF, Office, zip e os demais binários não cabem num envelope de 4 MiB (nem
como texto), então viajam em pedaços de base64, cada um abaixo do teto do
relay. O app abre uma sessão (`upload_start`), envia os pedaços
(`upload_chunk` ×N) e fecha com o hash (`upload_done`). O Pi recebe o
arquivo, verifica tamanho + sha256 e só então responde o caminho — depois a
mensagem `user_message` carrega apenas a referência `{ name, path }`, sem
bytes.

### Wire

```jsonc
{ "type": "upload_start",  "id": "up-abc12345", "name": "doc.pdf", "size": 262144000 }
{ "type": "upload_chunk",  "id": "up-abc12345", "index": 0, "data": "<base64 de até 2 MiB>" }
{ "type": "upload_done",   "id": "up-abc12345", "sha256": "<hex 64>" }

// Pi → app, ao concluir:
{ "type": "upload_complete", "in_reply_to": "up-abc12345", "id": "up-abc12345",
  "name": "doc.pdf", "path": "/home/p/.pi/remote/uploads/<room>/doc.pdf" }
```

Falhas (`tamanho estourado`, `hash divergente`, `pedaço fora de ordem`,
sessão desconhecida — também no `upload_chunk`, com resposta em todo caso —
e `4ª sessão` com o teto de 3 concorrentes) usam o frame `error` existente
(`code` `upload_too_large` / `upload_hash_mismatch` / `upload_rejected` /
`upload_size_mismatch` / `invalid_message`) e matam a sessão + o arquivo
parcial. Erros de disco são `internal_error`. O app interrompe a transmissão
assim que recebe um `error` endereçado à sessão.

### Mapeamento pro modelo

Mesma regra do upload de texto: os bytes já estão no disco do Pi
(`<home>/.pi/remote/uploads/<room_id>/<nome>`, nome sanitizado, reenvio
idêntico reusa o arquivo pelo hash, diferente ganha sufixo `-1`, `-2`, …) e
o prompt recebe só a linha de aviso `[Uploaded file: … → …]` — o mapper de
histórico reconstrói o chip da mesma forma que no upload de texto.

### Teto: por que 250 MiB e pedaços de 2 MiB

- **Pedaço = 2 MiB**: base64 dá ~2.7 MiB no JSON interno, `ct` fica em
  ~3.7 MiB — dentro do teto de 4 MiB com folga de 11%.
- **Arquivo = 250 MiB** (~125 pedaços): teto prático de transferência pelo
  celular; o daemon aceita o mesmo teto e o app reusa a mesma constante.
- **Sessão**: `id` gerado pelo app (`^[A-Za-z0-9_-]{8,64}$`, também vira o
  nome do arquivo parcial), `size` > 0, `sha256` em hex minúsculo.
- **Concorrência**: 3 sessões por Pi; a `upload_start` seguinte é respondida
  com `upload_rejected` — o app só tenta de novo quando uma terminar.
- **Reap**: sessão ociosa por 2 min (sem pedaço) ou com 1 h de duração é
  removida (arquivo parcial excluído). Se o daemon morrer no meio, os pedaços
  órfãos são varridos no próximo `upload_start` (com 1 h de idade).
- Sem P2P nem storage: o relay continua opaco para o app↔Pi — as novas frames
  são JSON comum no envelope existente, sem mudança no relay.
- `index` é seqüencial e o Pi exige a ordem (o WebSocket já garante; a
  checagem é defesa em segundo grau). Sem retomada de pedaço: uma queda
  reinicia o upload inteiro.

### Capacidade do modelo

Nenhuma: o agente só recebe o caminho, igual ao upload de texto — qualquer
modelo aceita.

---

## Arquivos do Pi para o app (`send_to_phone`)

O espelho do upload: o agente entrega um arquivo que **já está no disco do Pi**
e ele aparece como card na timeline do chat. O conteúdo vem de volta porque o
celular não tem como ler o filesystem do Pi.

### Teto: por que ~2 MB

O relay aceita envelope externo de 4 MiB (`RELAY_MAX_CT_MIB`, medido sobre
`ct`, que é Base64 do JSON interno). Pior caso, com `B` bytes originais:

```text
B → base64 (JSON interno) ≈ 4/3·B → ct = base64(JSON) ≈ 16/9·B ≈ 1.78·B
16/9·B ≤ 4 MiB  ⇒  B ≤ ~2.3 MB
```

Teto adotado por frame: **2 MiB**. Imagem acima disso é **reduzida** no Pi (o
`resizeImage` do próprio SDK — Photon/WASM, sem dependência nova) até caber;
texto tem teto próprio de 1 MiB. O que não couber — e qualquer binário — segue
pelo caminho em pedaços (`file_send_*`, ver a seção seguinte); nada é truncado.

### Wire

ServerMessage `file_offer` (Pi → App):

```jsonc
{ "type": "file_offer", "id": "att_<toolCallId>", "name": "chart.png",
  "path": "/home/p/chart.png", "mime": "image/png", "size": 184320,
  "data": "<base64>", "note": "opcional", "resized": true,
  "original_size": 3145728, "in_reply_to": "get_1" }
```

ClientMessage `file_get` (App → Pi):

```jsonc
{ "type": "file_get", "id": "get_1", "path": "/home/p/chart.png",
  "attachment_id": "att_<toolCallId>" }
```

O `id` é `att_` + `toolCallId` nos **três** lugares (offer ao vivo, replay de
histórico, resposta do `file_get`), então o app faz upsert por id: o replay
nunca duplica o card nem apaga bytes já baixados. `in_reply_to` só aparece na
resposta a um `file_get`.

Evento de `session_history`:

```jsonc
{ "ts": 1730, "type": "attachment", "id": "att_tc-1", "name": "chart.png",
  "path": "/…", "mime": "image/png", "size": 184320, "note": "…" }
```

**Sem `data`, de propósito**: o `session_history` tem teto de 3 MiB e corta os
eventos mais antigos quando estoura, então embedder base64 (≈270 KB por
screenshot) expulsaria meia conversa em ~10 arquivos. O app puxa sob demanda
com `file_get` — a história fica barata e o byte trafega uma vez, quando alguém
realmente olha. O pull é **manual** (toque no card): abrir uma sala antiga não
pode baixar tudo que já foi enviado.

### O gatilho, do lado Pi

Tool `send_to_phone(path, note?)` — um arquivo por chamada. O que conta como
imagem e o que conta como texto é decidido **pelos bytes, nunca pelo nome**
(mesma regra do upload): assinatura PNG/JPEG/GIF/WebP/BMP → imagem; senão
assinatura de container (`%PDF-`, `PK`, gzip/xz/7z/rar, `SQLite format 3`,
ELF, `ftyp`) ou UTF-8/UTF-16 estrito sem NUL → texto; senão binário. Imagem e
texto pequenos vão em um `file_offer`; binário e o que não cabe vão em pedaços.
`path` sai pelo `realpath`, então symlink e `~` nunca reportam outro lugar que
não o nomeado.

O tool **não** publica `tool_request`/`tool_result` para o app: o card de
anexo É a renderização dessa chamada, e um segundo card seria duplicata. Uma
**falha** continua aparecendo como tool card — é o único lugar onde o usuário
vê que não foi.

A metadata do card entra na sessão como custom message `display:false`
(`remote-pi:attachment`, `details` = metadados): o prefixo a marca como dado
puro (nenhum custo de token) e o `details` **sobrevive em disco** — ao
contrário do `details` de um toolResult, que o arquivo de sessão descarta. É
essa a fonte de verdade do replay, mesma lição da linha de aviso do upload.

### No app

Bytes vão para `<dir do box Hive>/attachments/<id>.bin`; o registro guarda só
metadados + o nome do blob (um base64 de 2 MB dentro de uma row do Hive
carregaria a sala inteira na memória a cada leitura). Cache com teto de 64 MB,
varredura do mais antigo primeiro. Card: imagem vira thumbnail (220 px), texto
vira nome + preview, sem bytes vira "toque para carregar", erro vira a causa.
Tocar abre a tela cheia (pinch/double-tap de zoom, texto rolável e selecionável)
e **salvar** copia o blob para o armazenamento do aparelho via MediaStore —
imagem em `Pictures/Remote Pi`, o resto em `Download/Remote Pi`, sem pedir
permissão nenhuma e sem diálogo do sistema por salvamento.

---

## Arquivos grandes: push em pedaços (Pi → App)

O espelho do `upload_*`, na direção contrária: o arquivo que não cabe em um
envelope (ou que não é imagem/texto) é oferecido, transmitido em pedaços e
conferido por hash no celular.

### Wire

```jsonc
// Pi → App
{ "type": "file_send_start", "id": "att_<toolCallId>", "name": "report.pdf",
  "path": "/home/p/report.pdf", "mime": "application/pdf", "size": 12345678,
  "note": "opcional" }
{ "type": "file_send_chunk", "id": "att_<toolCallId>", "index": 0, "data": "<base64>" }
{ "type": "file_send_end",   "id": "att_<toolCallId>", "sha256": "<hex>" }

// App → Pi
{ "type": "file_send_ready",    "id": "att_<toolCallId>" }
{ "type": "file_send_ack",      "id": "att_<toolCallId>", "index": 0 }
{ "type": "file_send_complete", "id": "att_<toolCallId>" }
{ "type": "file_send_abort",    "id": "att_<toolCallId>", "code": "hash_mismatch",
  "message": "explicação para o modelo" }
```

### Regras

- Pedaço = 2 MiB (mesmo motivo do upload: `ct` ≈ 3.7 MiB < 4 MiB). Arquivo até
  **250 MiB**; acima disso a tool recusa com a mensagem acionável de antes.
- Backpressure é o `ack`: um pedaço por vez, o próximo só depois do anterior.
  `send` do lado Pi confirma a escrita no socket, não que o celular tem espaço —
  sem essa espera, um arquivo de 100 MiB encheria os buffers do relay e do app.
- O `id` é o MESMO do card (`att_<toolCallId>`, ou o `attachment_id` do
  `file_get` respondido), então o app faz upsert do card que um `file_offer`
  criaria — um arquivo entregue em pedaços não vira dois cards.
- O card nasce no `file_send_start` (metadados, sem bytes). O progresso é estado
  em memória do app: nada de barra persistida no Hive.
- O app só publica os bytes como blob do card e responde `file_send_complete`
  depois de conferir tamanho + sha256 do que realmente ficou no disco.
- Sem retomada: uma queda reinicia a transferência (a tool falha com a razão
  para o modelo). O Pi reusa a mesma decisão de caminho no `file_get`.
- Ponto a ponto: só o dispositivo que abriu a transferência recebe (acessos por
  pedaço não fazem sentido com N aparelhos). Um segundo aparelho pareado
  continua vendo os arquivos que cabem em um `file_offer`.
- Sem P2P nem storage no relay: frames JSON comuns no envelope existente.

### Escolha do caminho, no Pi

Imagem → `file_offer`, reduzida se passar de 2 MiB. Texto ≤ 1 MiB →
`file_offer`. O resto (binário, texto grande, imagem que não reduziu) → pedaços.
O `mime` do card vem primeiro da assinatura do container e só depois do nome: um
`.txt` que é PDF vira `application/pdf` em vez de um preview de texto cheio de
código-fonte de PDF.

`file_get` (o toque no card para baixar de novo) usa exatamente a mesma decisão,
respondendo `file_offer` ou abrindo uma transferência com o mesmo id.

### No app

Os bytes vão para `<attachments>/.incoming/<id>.part` — subdiretório de
propósito, porque a varredura do cache só apaga arquivos do nível de cima, então
um download em andamento nunca é confundido com cache velho e apagado no meio.
Os pedaços são somados na ordem de `index` e só viram o blob do card
(`<id>.bin`) depois da conferência de tamanho + sha256. Card: barra de progresso
enquanto chega; depois, o comportamento de sempre (imagem inline, texto com
preview, binário com "on this phone · save to open it") e o botão de salvar no
armazenamento do aparelho. Blob acima de 4 MiB nem é lido para a memória: o card
mostra metadados e o salvamento vai por caminho de arquivo.

---

## Mensagem enfileirada durante turn ativo

Fila curta **Pi-side, em memória**, de propriedade do Android: enquanto há turn
ativo, o app pode guardar próximos prompts textuais de follow-up. A
Pi-extension drena um item quando o turn atual acaba. Não é fila offline do
relay; restart perde o estado.

### Wire

```jsonc
// app → Pi-extension
{ "type": "queued_message_set", "id": "msg-2", "text": "próximo prompt" }
{ "type": "queued_message_clear", "id": "clear-1", "target_id": "msg-2" }
{ "type": "queued_message_clear", "id": "clear-all" }

// Pi-extension → app(s)
{
  "type": "queued_message_state",
  "id": "msg-2",
  "text": "próximo prompt",
  "items": [
    { "id": "msg-2", "text": "próximo prompt", "editable": true, "created_at": 1782250000000 }
  ]
}
{ "type": "queued_message_state", "items": [] } // vazio
```

### Semântica

- `queued_message_set`: cria/substitui uma pendência textual Android-owned. `id`
  vira o id do `user_message` drenado.
- `queued_message_clear.target_id`: cancela um item. Sem `target_id`, cancela
  todos os itens Android-owned (compat com o antigo clear de slot único).
- Enquanto o Pi está ocupado, cada mudança broadcasta o estado completo para
  todos os owners conectados.
- Se `queued_message_set` chega quando o Pi já está idle, a extensão drena
  imediatamente como `user_message` normal e broadcasta estado vazio, para não
  deixar item preso esperando um turn futuro.
- Drain: quando `currentTurnId == null`, `working != true` e não há compaction
  ativa, remove um item, broadcasta `queued_message_state`, faz handoff para o
  SDK, e só então ecoa `user_message` normal para todos os owners.
- `session_sync`: envia o `queued_message_state` atual antes do histórico.
- Só texto. `images` seguem apenas no `user_message` imediato.
- Filas internas do Pi/TUI não são expostas/editáveis neste MVP: a extension API
  não fornece ids estáveis nem mutação segura dessa fila.
- Relay inalterado; não há E2E e o operador do relay pode ler o conteúdo atual.

---

## Lista de tarefas do agente (pi-todo)

A extensão `@juicesharp/rpiv-todo` (aqui, o fork `fenlyin0420/pi-todo`)
registra a tool `todo` e mantém um painel de tarefas acima do editor do Pi. O
app mostra a mesma lista como um balão flutuante na sala: `done/total` no
balão, a lista completa ao tocar.

### Fonte da verdade

Nada é recalculado a partir das chamadas da tool. O `rpiv-todo` grava o
snapshot **completo** pós-mutação em uma entrada `custom` do branch da sessão
(`customType: "rpiv-todo-state"`, `data` = o mesmo envelope `details` da tool)
a cada mudança — é assim que o painel dele sobrevive a `/reload`, `/resume` e
compactação. O remote-pi lê a **última** dessas entradas no branch:

- cobre `todo` chamado de dentro de um script de codemode, cuja chamada nunca
  aparece como `toolResult` próprio;
- é o que um re-sync depois de um restart do daemon reproduz;
- cai na mesma fonte secundária que o pacote usa quando o branch não tem
  nenhuma entrada de estado: o `details` do último `toolResult` com
  `toolName: "todo"` (sessões gravadas antes das entradas existirem). Entrada de
  estado, quando há, sempre vence.

Sem a extensão instalada não há snapshot e a lista publicada é vazia: uma única
frame `tasks: []` por conexão, mais a que `session_sync` reenvia — inofensiva, o
app não desenha nada para lista vazia.

O tipo de entrada e o shape do snapshot são o contrato de persistência
publicado pelo próprio pacote (`docs/tool-schema.md`), não um detalhe interno.

### Wire

```jsonc
// Pi → app, quando a lista muda (e reenviada em `session_sync`)
{ "type": "todo_state", "tasks": [
  { "id": 1, "subject": "Adaptar o app", "status": "in_progress",
    "active_form": "implementando o balão" },
  { "id": 2, "subject": "Rodar testes", "status": "pending", "blocked_by": [1] }
] }
{ "type": "todo_state", "tasks": [] }  // sem lista
```

### Semântica

- `tasks` é a lista inteira, em ordem de id, com as linhas **não deletadas**:
  tombstones (`deleted`) ficam no Pi. `active_form` é o rótulo do que está em
  progresso; `blocked_by` são as dependências; `owner` é quem a tarefa foi
  atribuída. `status` traz os valores conhecidos (`pending` / `in_progress` /
  `completed`) e o app aceita outros: um pacote mais novo que acrescente um
  estado continua aparecendo, só o glifo é o neutro. Linhas sem `subject` não
  são publicadas (não há como identificá-las na lista).
- `description` e `metadata` **não** vão no wire: são anotação do agente, nunca
  renderizadas na lista.
- `tasks: []` significa "sem lista" — sessão nova, lista limpa com
  `/todos`-style `clear`, rewind de branch, ou pacote ausente. O app esconde o
  balão; não é um erro.
- Broadcast só quando a lista muda (comparação serializada), então uma sessão
  sem atividade de todo fica silenciosa.
- `session_new` e substituição de sessão (`/new`, `/resume`, `/fork`) publicam a
  lista da sessão nova — a que o branch dela tiver: vazia no `/new`, a lista
  restaurada no `/resume`. O app substitui o que estava mostrando.
- `session_sync` responde o `todo_state` atual **depois** do `session_history`,
  por sender — a lista não faz parte do espelho de histórico, então um device
  que conecta depois (ou reconecta) só a conhece por aqui.
- Relay inalterado; sem mudança de envelope nem de criptografia.

---

## Histórico incremental (`session_sync.since`)

O `session_history` nasceu como espelho completo: o app SUBSTITUI o cache local
pelo que chega. Isso custa caro, porque o app pede sync em três momentos (entrar
no chat, aresta de online, e o debounce pós-conexão) e um reconnect pode disparar
dois deles. Medido em nove dias de uso normal: 1564 replays, 911 MB de JSON de
eventos, um único room reenviando os mesmos 526 KB dez vezes em noventa segundos.

O caminho rápido é um delta. O Pi continua sendo a autoridade e o replay
completo continua existindo como fallback.

### Wire

```jsonc
// App → Pi (campo aditivo: Pi antigo ignora e responde o espelho completo)
{ "type": "session_sync", "id": "sync-1", "since": "1700000000000:9f2c…" }

// Pi → App
{ "type": "session_history", "in_reply_to": "sync-1",
  "session_started_at": 1700000000000,
  "mode": "delta",            // ausente = Pi antigo → tratar como "full"
  "cursor": "1700000000000:4a1b…",
  "events": [ /* só os que vieram depois do cursor */ ],
  // Estado ATUAL, não histórico (campos aditivos; Pi antigo omite):
  "model": { "id": "qwen3-27b", "name": "Qwen3.8-27B", "provider": "vllm",
             "reasoning": true, "context_window": 131072, "vision": true },
  "thinking": "high",
  "eos": true, "truncated": false }
```

### Modelo/thinking atuais (`model` / `thinking`)

As linhas de `events` dizem qual modelo gerou cada resposta **passada**; elas não
dizem qual o Pi está usando **agora**. Sem o snapshot no reply, o app inferia o
modelo da sala a partir da última linha `agent_message` — e uma troca de modelo
recém-feita aparecia revertida em todo replay (reentrar na sala, reconnect,
troca de sessão), inclusive ficando gravada no cache local.

Regras para o app:

- `model` presente → adote o **nome** dele para a sala; não olhe as linhas.
- `model` ausente (Pi antigo) → só preencha a sala quando ela não tiver modelo
  nenhum. Nunca sobrescreva um modelo já confirmado por `room_meta`.
- `thinking` presente → mesmo tratamento do `room_meta.thinking`.

O `models_list.current` continua sendo a fonte estruturada (id + provider) do
modelo em uso; é o que o picker usa para marcar a linha selecionada.

### O cursor

`<session_started_at>:<sha256 dos campos do evento, primeiros 16 hex>`.

Endereçado por conteúdo de propósito: o replay corta do **mais antigo** para
caber no orçamento de bytes, então um índice ou uma contagem se desloca debaixo
do pé do app — o evento em si não. O prefixo da sessão faz um cursor de uma
sessão anterior (`/resume`, `/fork`, `session_new`) falhar a busca, que é
exatamente o que o app precisa nesse caso.

O cursor é **opaco**: só o Pi o interpreta. O app guarda o que recebeu e devolve
igual; mudar o formato não é quebra de protocolo.

### Decisão do Pi

1. procura o cursor entre os eventos mapeados, **de trás para frente** (uma
   conversa pode conter dois eventos idênticos; retomar depois do último é a
   leitura que nunca reenvia o que o app já tem);
2. achou → responde `mode: "delta"` com os eventos seguintes (pode ser vazio);
3. não achou (sessão diferente, evento cortado pelo orçamento) → `mode: "full"`,
   o comportamento antigo;
4. o delta passou do orçamento → também `mode: "full"`. Um delta parcial deixaria
   o cursor do app apontando para o meio dele.

O `cursor` acompanha **sempre** o último evento da resposta — inclusive numa
resposta truncada, para que o próximo sync seja um delta mesmo quando este
precisou descartar os eventos mais antigos.

### No app

- O cursor vive no índice da sessão (`SessionIndexRecord.syncCursor`), então um
  cold start retoma em vez de rebaixar o histórico inteiro.
- `mode: "delta"` é **append**: as linhas já gravadas + as novas passam pelo
  mesmo reconcile (carregar blobs em cache, restaurar fotos que um replay sem
  bytes apagaria, diff de escrita mínima). O delta continua a numeração de `seq`
  a partir das linhas existentes — alguns ids de linha embutem essa posição.
- Um `session_history` sem `mode` (Pi antigo) ou com `mode: "full"` continua
  substituindo o cache, exatamente como antes.

---

## Pareamento

QR code mostra Pi-pubkey + room hint + token de uso único.

1. App escaneia QR, conecta no relay como peer efêmero
2. App envia `pair_request` assinado com **Owner-sk** (prova autoridade)
3. Pi-extension valida assinatura, adiciona App-key na sua `peers.json` local
4. App adiciona Pi-pubkey no seu `mesh_versions` local + publica versão nova no relay
5. Pi-extension passa a aceitar mensagens daquele Owner

Múltiplos Owners podem parear o mesmo PC (concomitância — `peers.json` aceita N entries).

Detalhes em `plan/04-pairing.md`.

---

## Modelo de proteção (Trust Model)

### O que está protegido

- **Pareamento autenticado**: pair_request assinado pela Owner-sk; spoofing requer Owner-sk
- **WS pro relay sobre TLS**: ninguém na rota (ISP, NAT, MITM clássico) vê o tráfego em claro
- **Cross-PC checagem assinada**: o Relay só encaminha quando encontra um blob corretamente assinado que liste diretamente ambas as Pi-keys, sem transitividade. Isso não prova pareamento ou controle pelo Owner
- **Anti-spoof entre Pis**: broker aceita somente `from_pc` canônico autenticado que exista entre irmãos diretos e renderiza seu alias local
- **Anti-rollback de membership em processo**: versão monotônica + assinatura rejeita regressão durante a vida da instância. O floor da Extension reinicia com o processo; `issued_at` é informativo e memberships não expiram. Persistência anti-rollback entre reinícios não é implementada
- **Pi-secret protegida**: Keychain do sistema (macOS Keychain / libsecret Linux desktop / Credential Manager Windows). Atacante precisa contexto do user logado E unlock do Keychain
- **Owner-secret protegida**: iOS Keychain / Android Block Store, sincroniza via iCloud/Google account; recuperável trocando de device

### O que NÃO está protegido (declarado honestamente)

- **Relay vê plaintext do conteúdo atual**. TLS protege o trânsito, mas App↔Pi usa `ct` como Base64 de JSON em claro (pode ser encaminhado sem parse, não é ciphertext), e conteúdo Pi↔Pi, controle/routing/erros e membership assinada são parseados em memória pelo relay conforme necessário. Operador vê quem manda para quem e o conteúdo. Mitigação: **self-hosting** do relay (open source)
- **Não há E2E** entre app e pi-remote nem entre Pis cross-PC. **Não afirmamos E2E em copy nenhuma do produto**
- **Headless Linux** (Docker, VPS sem D-Bus session): Pi-key cai pra arquivo `0600` em disco com warning loud. Atacante com acesso ao user pode ler. Recomenda-se GNOME Keyring / KWallet pra hardening real
- **Backup encriptado completo** (Time Machine, iCloud Drive criptografado etc) pode carregar a Keychain. Atacante precisa do user passphrase do backup
- **Clone detection ainda não implementado**: 2 PCs com mesma Pi-key (via cópia de arquivo headless ou comprometimento) podem coexistir no relay sem alerta. Em roadmap (plan/27 Wave E3)

### Threat model resumido

| Adversário | Capacidade | Protegido? |
|---|---|---|
| Network passive | Sniff TLS | ✅ Sim (cipher TLS) |
| Network active (MITM) | Sniff + inject | ✅ Sim (TLS + Ed25519 pairing) |
| Operador do relay público | Lê tudo que passa, persiste | ⚠️ Parcial (mitigação: self-host) |
| Outro user no PC do alvo | Lê filesystem do alvo | ✅ Sim (Keychain user-bound) |
| Atacante com root no PC do alvo | Memory dump, processo injection | ❌ Não (modelo de threat aceitável: root = jogo perdido) |
| Atacante com backup do disco | Restaura disco em outro Mac | ✅ Sim em macOS com FileVault on (recomendado) |
| Atacante que rouba só `peers.json` | Vê metadata pública (Owner-pubkeys + nicks) | Privacy issue, não impersonation |

---

## Failure modes

| Falha | Comportamento |
|---|---|
| Relay desconecta | pi-remote reconnect com backoff; agentes locais continuam falando entre si via UDS broker |
| Pi-B offline durante envio cross-PC | Sender recebe `timeout` com `transport_error: offline` imediatamente. Sem queue offline no relay |
| Nenhum blob corretamente assinado lista Pi-A e Pi-B diretamente | Sender recebe `denied` com `transport_error: not_authorized`; a checagem ocorre antes de presença |
| Owner revoga Pi-A da mesh | Pi-A detecta na próxima poll de mesh_versions, faz self-revoke, sai gracefully |
| WS Pi reconecta frequente (NAT timeout) | Relay dedupa peer_online emit (transição offline→online apenas); cliente dedupa snapshots idênticos |
| Relay crash | Tudo cross-PC para; agentes locais continuam funcionando (UDS) |

---

## Roadmap arquitetural (público)

Curto prazo:
- Wave E2: `chmod 0o600` em `peers.json` + atomic write
- Wave E3: detecção de clone server-side (alerta quando 2 WS mesma Pi-pubkey de IPs diferentes)

Médio prazo:
- **Wrappers de harness** (`remote-pi claude`, `remote-pi opencode`): outros agentes coding plugam no broker UDS local via wrapper, ganham mesh sem reimplementar protocolo
- E2E cifragem do payload (Curve25519 + ChaCha20-Poly1305 entre App ↔ Pi; opcional cross-PC)

Longo prazo:
- PC-to-PC direto via WebRTC/QUIC (relay vira fallback)
- HW-bound Pi-key opcional via Secure Enclave (Apple Silicon) / TPM (Linux/Windows)

---

## Implementações de referência

- **Relay** (Rust, axum): [`relay/src/`](relay/src/)
- **Pi-extension** (Node/TS): [`pi-remote/src/`](pi-remote/src/)
- **App mobile** (Flutter): [`app/lib/`](app/lib/)
- **Planos arquiteturais**: [`plan/`](plan/) (especialmente `plan/03-protocol.md`, `plan/23-owner-key-sync.md`, `plan/24-mesh-membership.md`, `plan/25-pc-mesh-bootstrap.md`)

---

## Reportar problemas de segurança

[Definir canal] — por enquanto, abra issue marcando como `security` ou contate maintainers diretamente.
