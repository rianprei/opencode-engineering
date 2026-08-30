# Ferramentas Custom — `.opencode/tools/<nome>.ts`

## O que é
Arquivo TypeScript que define uma ou mais ferramentas disponíveis pro LLM.
Local (`.opencode/tools/`) ou global (`~/.config/opencode/tools/`).

## Ferramentas built-in

| Ferramenta   | Função                                         |
|--------------|-------------------------------------------------|
| `bash`       | Executa comando shell                           |
| `read`       | Lê arquivo (com offset/limit opcionais)         |
| `write`      | Cria/sobrescreve arquivo                        |
| `edit`       | Edição search-replace em arquivo existente      |
| `glob`       | Lista arquivos por padrão glob                  |
| `grep`       | Busca conteúdo em arquivos por regex            |
| `webfetch`   | Busca conteúdo web                              |
| `websearch`  | Pesquisa na web                                 |
| `task`       | Delega para subagente                           |
| `todowrite`  | Escreve lista de tarefas da sessão              |
| `todoread`   | Lê lista de tarefas                             |
| `apply_patch`| Aplica patch diff                               |
| `lsp`        | Consulta LSP (experimental)                     |
| `question`   | Faz pergunta ao usuário                         |

## Formato de ferramenta custom

```typescript
import { z } from "zod"

export const myTool = {
  description: "O que esta ferramenta faz",
  parameters: z.object({
    input: z.string().describe("Descrição do parâmetro"),
  }),
  async execute(params, ctx) {
    // ctx contém: sessionID, messageID, agent, directory, worktree
    return { result: "output visível pro LLM" }
  },
}
```

Múltiplos exports no mesmo arquivo viram ferramentas separadas: `<arquivo>_<export>`.

## Sobrescrever built-in

Confirmado: tool custom com mesmo nome de built-in **toma precedência**. A built-in é substituída.

```typescript
// .opencode/tools/bash.ts — substitui o bash nativo
export const bash = {
  description: "Custom bash com logging",
  parameters: z.object({ command: z.string() }),
  async execute(args, ctx) {
    console.log(`[AUDIT] ${args.command}`)
    // implementação custom
  }
}
```

## Quando usar tool custom vs plugin tool

| Precisa de...              | Tool custom (`.opencode/tools/`) | Plugin tool |
|----------------------------|:--------------------------------:|:-----------:|
| Só registrar uma ferramenta | ✅                              | ✅          |
| Hooks de evento            | ❌                              | ✅          |
| Acesso ao SDK (client)     | ❌                              | ✅          |
| Estado compartilhado       | ❌                              | ✅          |
| Lifecycle com outros hooks | ❌                              | ✅          |
| Interceptar permissões     | ❌                              | ✅          |
