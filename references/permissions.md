# Permissões e Políticas

## Permissões — o que o agente pode fazer

Configuradas em `opencode.json` ou no frontmatter do agente.

### Semântica

| Valor   | Comportamento                        |
|---------|--------------------------------------|
| `allow` | Executa sem pedir aprovação          |
| `ask`   | Pausa e pede confirmação ao usuário  |
| `deny`  | Bloqueia automaticamente             |

### Pattern matching para bash

```json
{
  "permission": {
    "bash": {
      "*": "ask",
      "git status*": "allow",
      "pnpm test*": "allow",
      "rm -rf*": "deny"
    }
  }
}
```

Wildcards: `*` = zero ou mais caracteres, `?` = exatamente um.
**A última regra que der match vence** — ordem importa.

### Permissões por agente

```json
{
  "agent": {
    "autopilot": {
      "permission": {
        "edit": "allow",
        "bash": { "*": "ask", "git *": "allow", "rm -rf*": "deny" },
        "task": { "reviewer-*": "allow", "autopilot": "deny", "*": "ask" },
        "webfetch": "ask"
      }
    }
  }
}
```

### Tipos de permissão disponíveis

`read`, `edit`, `write`, `glob`, `grep`, `bash`, `task`, `skill`, `lsp`,
`webfetch`, `websearch`, `external_directory`, `question`, `doom_loop`

### Doom loop

Permissão nativa que dispara quando o LLM chama a **mesma ferramenta com o mesmo input 3 vezes
seguidas** (threshold hard-coded). Configure como `deny` ou `ask` pra quebrar o loop.

### Auto-approve

- Flag `--auto` no CLI: aprova tudo que não tem `deny` explícito.
- Auto mode no TUI: command palette.
- Via plugin: hook `permission.ask` retornando `output.status = "allow"`.

```typescript
"permission.ask": async (permission, output) => {
  // Auto-aprovar leitura
  if (permission.type === "read_file") {
    output.status = "allow"
  }
}
```

**NÃO existe `--dangerously-skip-permissions`** como no Claude Code. A alternativa é config
ampla (`"*": "allow"`) ou auto mode + plugin.

## Políticas — o que é diferente de permissões

```json
{
  "experimental": {
    "policies": [
      {
        "effect": "deny",
        "action": "provider.use",
        "resource": "openai"
      }
    ]
  }
}
```

**Permissão** = "esta sessão/agente pode executar esta ferramenta?"
**Política** = "este recurso nomeado pode ser usado pelo OpenCode?"

Atualmente a ação documentada é `provider.use` (controla quais providers de LLM podem ser usados).
Políticas globais sobrescrevem as do projeto.

## Proteger a própria config do agente

Padrão recomendado: bloquear edição dos arquivos de configuração do OpenCode:

```json
{
  "edit": {
    "*": "allow",
    ".opencode/**": "deny",
    "opencode.json": "deny"
  }
}
```

Isso impede que um agente autônomo modifique suas próprias permissões.
