---
name: opencode-engineering
description: >-
  Referência completa para construir extensões reais no OpenCode — plugins, agentes, comandos,
  ferramentas, permissões e harness engineering. Ativa automaticamente quando a tarefa envolve
  modificar, estender ou debugar o OpenCode. Não é tutorial de uso — é referência de engenharia.
---

## Quando esta skill ativa

Sempre que a tarefa envolve: criar/editar plugin do OpenCode, criar agente custom, criar comando,
criar ferramenta custom, configurar permissões, modificar o loop de execução, construir auto-continue,
injetar contexto na compactação, ou qualquer coisa que mexa no comportamento do OpenCode além de
simplesmente usar ele como agente.

## Hierarquia de extensão (do mais simples ao mais poderoso)

Escolha a camada certa — não use plugin pra o que um comando resolve.

1. **Comando** (`.opencode/commands/<nome>.md`) — template de prompt disparado por slash. Sem estado,
   sem código, sem hooks. Pra quando o que você quer é um atalho de prompt.
2. **Agente** (`.opencode/agents/<nome>.md`) — persona com ferramentas/permissões/modelo próprios.
   Pra quando o que você quer é um modo de operação diferente (reviewer read-only, explorador, etc.).
3. **Ferramenta custom** (`.opencode/tools/<nome>.ts`) — nova tool disponível pro LLM. Sem hooks,
   sem SDK, sem lifecycle. Pra quando o que você quer é uma capacidade nova isolada.
4. **Plugin** (`.opencode/plugins/<nome>.ts`) — acesso total: hooks, SDK, eventos, estado, shell,
   ferramentas, interceptação de permissões. Pra quando o que você quer é modificar o harness.
5. **Core** (fork do repo `anomalyco/opencode`) — só quando nenhuma das 4 acima resolve.

Detalhe de cada camada, formatos, frontmatter, hooks, SDK, permissões, gotchas e exemplos:
- [references/commands.md](references/commands.md) — sistema de comandos
- [references/agents.md](references/agents.md) — sistema de agentes
- [references/tools.md](references/tools.md) — ferramentas custom
- [references/plugins.md](references/plugins.md) — plugins, hooks, SDK, eventos (o mais pesado)
- [references/permissions.md](references/permissions.md) — permissões, políticas, auto-approve
- [references/harness.md](references/harness.md) — loop de execução, compactação, continuação, estado
- [references/gotchas.md](references/gotchas.md) — bugs conhecidos, regressões, contradições entre versões

Ler só o arquivo da camada relevante, não todos de uma vez.

## Regras fixas (invioláveis)

1. **Pasta é `agents/` (plural) e `commands/` (plural)** nas versões recentes — `agent/` e `command/`
   (singular) funcionam em algumas versões mais antigas. Na dúvida, crie ambas.
2. **`tools` no frontmatter de agente é deprecated** — use `permission` em vez disso.
3. **`maxSteps` é deprecated** — use `steps`.
4. **`session.idle` está deprecated** — use `session.status` com `type=idle`. Escute ambos por
   compatibilidade.
5. **Plugin tool com mesmo nome de built-in sobrescreve a built-in** — use com cautela.
6. **Hooks de evento (`event`) são fire-and-forget** — não são awaited. Use `event.sync` se precisar
   bloquear (mas verifique se sua versão suporta).
7. **`noReply: true` tem bug conhecido (#6513)** — o assistente pode responder mesmo assim.
8. **`experimental.chat.system.transform` descarta mutações silenciosamente (#17100)** — não confie
   nele pra injetar system prompt.
9. **Nunca force CoT explícito em modelo reasoning-native** — degrada a saída.
10. **State do plugin em memória sobrevive a compactação mas NÃO a restart do servidor** — pra
    persistência real, use arquivo em disco.
