# Comandos — `.opencode/commands/<nome>.md`

## O que é
Arquivo markdown com frontmatter YAML. O nome do arquivo vira o slash command (`/nome`).
Pode ser local (`.opencode/commands/`) ou global (`~/.config/opencode/commands/`).
Também pode ser definido em `opencode.json` via chave `command`.

## Frontmatter aceito

| Campo         | Tipo    | Efeito                                                       |
|---------------|---------|--------------------------------------------------------------|
| `description` | string  | Obrigatório. Texto exibido no palette de comandos.           |
| `agent`       | string  | Qual agente executa o comando (build, plan, ou custom).      |
| `model`       | string  | Override do modelo só pra este comando.                      |
| `subtask`     | boolean | `true` roda como subagente (sessão filha isolada).           |

## Placeholders no corpo

| Placeholder     | Substituição                                              |
|-----------------|-----------------------------------------------------------|
| `$ARGUMENTS`    | Todo o texto após o nome do comando                       |
| `$1`, `$2`      | Argumentos posicionais                                    |
| `` !`comando` `` | Executa shell no worktree e injeta stdout no prompt       |
| `@arquivo`      | Injeta conteúdo do arquivo no contexto                    |

## Exemplo

```markdown
---
description: Roda testes e diagnostica falhas
agent: build
---

!`pnpm test --reporter=verbose`

Se algum teste falhou acima, abra os arquivos falhando e proponha correções.
Caso contrário, resuma a cobertura.
```

## O que um comando NÃO pode fazer

- Persistir estado entre invocações
- Executar código real (além do `!` bash de setup)
- Modificar o harness/loop de execução
- Acessar o SDK (client, events)
- Interceptar output do LLM
- Registrar hooks

Pra qualquer uma dessas, a camada certa é **plugin**.
