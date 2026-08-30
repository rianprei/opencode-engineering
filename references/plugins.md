# Plugins — `.opencode/plugins/<nome>.ts`

## O que é
Módulo JS/TS que roda dentro do processo do servidor OpenCode (via Bun). Acesso total:
hooks, SDK, eventos, estado, shell, ferramentas, interceptação de permissões.

## Locais de carregamento (em ordem)
1. Config global (`opencode.json` global)
2. Config projeto (`opencode.json` local)
3. `~/.config/opencode/plugins/`
4. `.opencode/plugins/`

Hooks do mesmo tipo em plugins diferentes executam na ordem de carregamento.

## Dependências npm
Declare em `.opencode/package.json` — o OpenCode roda `bun install` no startup.

## Estrutura básica

```typescript
import type { Plugin } from "@opencode-ai/plugin"
import { tool } from "@opencode-ai/plugin"

export const MyPlugin: Plugin = async ({ directory, worktree, client, $ }) => {
  // directory = raiz do projeto
  // worktree = worktree git atual (se diferente)
  // client = SDK completo do OpenCode
  // $ = Bun shell API (tagged template)

  return {
    // Ferramentas customizadas
    tool: {
      my_tool: tool({
        description: "...",
        args: { input: tool.schema.string().describe("...") },
        async execute(args, ctx) {
          // ctx: sessionID, messageID, agent, directory, worktree
          return "resultado"
        }
      })
    },

    // Hooks (seções abaixo)
    "tool.execute.before": async (input, output) => { ... },
    "tool.execute.after": async (input, output) => { ... },
    event: async ({ event }) => { ... },
    // etc.
  }
}

export default MyPlugin
```

## Hooks completos — referência

### Tool hooks

#### `tool.execute.before`
```typescript
// Input: { tool: string, sessionID: string, callID: string }
// Output mutável: { args: any }
"tool.execute.before": async (input, output) => {
  // Pode modificar output.args antes da execução
  // Pode lançar erro para bloquear a execução
  // GOTCHA: issue #31680 — mutações em output.args NÃO tinham efeito em v1.17.1
}
```

#### `tool.execute.after`
```typescript
// Input: { tool: string, sessionID: string, callID: string, args: any }
// Output mutável: { title: string, output: string, metadata: any }
"tool.execute.after": async (input, output) => {
  // Pode observar ou mutar o resultado da ferramenta
}
```

#### `tool.definition`
```typescript
// Modifica definição da ferramenta antes de enviar ao LLM
// Input: { toolID: string }
// Output mutável: { description: string, parameters: any }
"tool.definition": async (input, output) => {
  // Útil pra injetar instruções na descrição de uma tool
}
```

### Chat hooks

#### `chat.message`
```typescript
// Dispara quando nova mensagem do USUÁRIO é recebida (NÃO do assistente — issue #24585)
// Input: { sessionID, agent?, model?, messageID?, variant? }
// Output mutável: { message: UserMessage, parts: Part[] }
"chat.message": async (input, output) => { ... }
```

#### `chat.params`
```typescript
// Antes de enviar para LLM — modifica parâmetros de inferência
// Input: { sessionID, agent, model, provider, message }
// Output mutável: { temperature, topP, topK, maxOutputTokens, options }
"chat.params": async (input, output) => {
  // Isso modifica parâmetros reais do LLM, não prompt
  output.temperature = 0.1
}
```

#### `chat.headers`
```typescript
// Modifica headers HTTP enviados ao provider
// Input: { sessionID, agent, model, provider, message }
// Output mutável: { headers: Record<string, string> }
"chat.headers": async (input, output) => { ... }
```

### Permission hooks

#### `permission.ask`
```typescript
// Quando uma permissão é solicitada — plugin pode auto-aprovar ou bloquear
// Input: Permission
// Output mutável: { status: "ask" | "deny" | "allow" }
"permission.ask": async (permission, output) => {
  if (someCondition) output.status = "allow"  // auto-approve
}
```

#### `permission.replied`
```typescript
// Quando o usuário responde a uma permissão (observação, não modificação)
"permission.replied": async (input) => { ... }
```

### Session/event hooks

#### `event` (fire-and-forget, NÃO awaited)
```typescript
event: async ({ event }) => {
  // event.type: string — todos os eventos do bus
  // event.properties: objeto com dados do evento
  // NÃO é awaited — não pode bloquear transições (issue #16879)
  if (event.type === "session.idle") { ... }
  if (event.type === "session.status") { ... }
}
```

Eventos de sessão disponíveis:
- `session.created` / `session.updated` / `session.deleted`
- `session.idle` (**deprecated** — use `session.status` com type=idle)
- `session.status` — { type: "idle" | "busy" | "retry" } (moderno)
- `session.compacted` / `session.error` / `session.diff`

Eventos de mensagem:
- `message.updated` / `message.removed`
- `message.part.updated` / `message.part.removed`

Outros eventos:
- `command.executed` / `file.edited` / `file.watcher.updated`
- `server.connected` / `installation.updated` / `todo.updated`

### Shell hook

#### `shell.env`
```typescript
// Injeta variáveis de ambiente em comandos shell
// Input: { cwd: string, sessionID?, callID? }
// Output mutável: { env: Record<string, string> }
"shell.env": async (input, output) => {
  output.env.MY_VAR = "value"
}
```

### Command hook

#### `command.execute.before`
```typescript
// Antes de executar um slash command
// Input: { command: string, sessionID: string, arguments: string }
// Output mutável: { parts: Part[] }
"command.execute.before": async (input, output) => { ... }
```

### Experimental hooks

#### `experimental.session.compacting`
```typescript
// Antes da compactação — injeta contexto que SOBREVIVE ao corte de tokens
// Input: { sessionID: string }
// Output mutável: { context: string[], prompt?: string }
"experimental.session.compacting": async (input, output) => {
  output.context.push("Estado crítico: goal X ativo, milestone 5")
  // output.prompt = "..." // substitui o prompt de compactação inteiro
}
```

#### `experimental.compaction.autocontinue`
```typescript
// Após compactação — controla se o agente continua automaticamente
// Input: { sessionID, agent, model, provider, message, overflow }
// Output mutável: { enabled: boolean }
"experimental.compaction.autocontinue": async (input, output) => {
  output.enabled = true  // mantém continuação pós-compactação
}
```

#### `experimental.chat.system.transform`
```typescript
// CUIDADO: bug #17100 — mutações são silenciosamente descartadas
// Input: { sessionID?, model }
// Output mutável: { system: string[] }
// NÃO CONFIE NESTE HOOK pra injetar system prompt
```

#### `experimental.chat.messages.transform`
```typescript
// Transforma mensagens antes de enviar ao LLM
// Input: {}
// Output mutável: { messages: { info: Message, parts: Part[] }[] }
```

## SDK — chamadas principais

### Injetar mensagem (continuar sessão)
```typescript
await client.session.prompt({
  path: { id: sessionID },
  body: {
    parts: [{ type: "text", text: "Continue trabalhando." }],
    // noReply: true — injeta sem disparar resposta (BUG #6513: pode responder mesmo assim)
  }
})
```

### Executar comando
```typescript
await client.session.command({
  path: { id: sessionID },
  body: { command: "/compact" }
})
```

### TUI
```typescript
await client.tui.showToast({ body: { message: "...", variant: "warning" } })
await client.tui.appendPrompt({ body: { text: "..." } })
// TUI hooks falham silenciosamente em modo headless (opencode run)
```

### Logging
```typescript
await client.app.log({
  body: { service: "meu-plugin", level: "error", message: "..." }
})
```

## Estado persistente

| Método              | Sobrevive a compactação | Sobrevive a restart | Performance |
|---------------------|:-----------------------:|:-------------------:|:-----------:|
| `Map` em memória    | ✅                      | ❌                  | Rápido      |
| Arquivo JSON disco  | ✅                      | ✅                  | Médio       |
| SQLite              | ✅                      | ✅                  | Bom         |

Não existe API oficial de storage pra plugins (issue #10868 propôs, não implementada).
Área de dados da aplicação: `~/.local/share/opencode/`.
