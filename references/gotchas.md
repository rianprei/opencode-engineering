# Gotchas — Bugs, Regressões e Armadilhas

## Bugs confirmados por issue

| Bug | Issue | Impacto | Workaround |
|-----|-------|---------|------------|
| `experimental.chat.system.transform` descarta mutações silenciosamente | #17100 | Não dá pra injetar system prompt via plugin | Use `experimental.session.compacting` + context injection |
| `noReply: true` não previne resposta do assistente | #6513 | Assistente responde mesmo quando era só pra injetar contexto | Não confie em noReply; use como best-effort |
| `tool.execute.before` mutações sem efeito | #31680 | Modificar `output.args` não afetava a execução real (v1.17.1) | Verificar na sua versão; pode estar corrigido |
| Race condition em auto-continue no `opencode run` | #15267 | Processo morre antes do stream completar | Guard com try/catch, não assuma que prompt() retornando = trabalho feito |
| Continuações ilimitadas com `finish=unknown` | #43939 | Respostas completas gerando continuações repetidas (v1.18.21) | Sempre imponha limite próprio de iterações |
| Sessão vai pra idle sem mostrar erro | #42251 | `idle` não significa "sucesso" | Trate idle como "turno acabou", não "objetivo concluído" |

## Armadilhas de arquitetura

### Hooks de evento não são awaited
Issue #16879. O handler de `event` é fire-and-forget — o runtime não espera resolver.
Se você fizer um `await client.session.prompt()` dentro de um handler de evento, o prompt vai
ser enviado, mas o runtime não vai esperar a resposta antes de continuar processando eventos.
Proposta de `event.sync` (awaited) existe mas não está confirmada em todas as versões.

### Não existe hook pra interceptar ANTES do loop parar
Issue #16626. `session.idle` dispara DEPOIS que o loop já quebrou. Um hook `session.stopping`
(que permitiria continuar sem criar mensagem visível nova) foi proposto mas NÃO implementado.
Consequência: auto-continue via plugin sempre cria uma mensagem nova visível no histórico.

### `chat.message` só dispara pra mensagens do USUÁRIO
Issue #24585. Não dispara pra respostas do assistente. Se você precisa interceptar o que o
assistente disse, use `message.part.updated` (streaming) ou `tool.execute.after`.

### Ordem de hooks entre plugins
A doc confirma load order, mas NÃO documenta uma matriz completa de precedência quando
múltiplos plugins mutam o mesmo objeto no mesmo hook. Último a mutar ganha (sobrescrição).

### Concorrência em `session.prompt()`
Não há documentação de locking quando múltiplos plugins chamam `session.prompt()` na mesma
sessão simultaneamente. Use guard próprio (Set de sessões em injeção).

## Divergências entre versões

| Aspecto | Versões antigas | Versões recentes (v1.17+) |
|---------|-----------------|---------------------------|
| Pasta de agentes | `agent/` (singular) | `agents/` (plural) |
| Pasta de comandos | `command/` (singular) | `commands/` (plural) |
| Limite de steps | `maxSteps` | `steps` |
| Ferramentas no agente | `tools: { bash: true }` | `permission: { bash: allow }` |
| Evento de idle | `session.idle` | `session.status` (idle depreciado) |
| Plugin API | V1 (nomes de evento diferentes) | V2 (migração #40808) |

**Regra prática:** crie ambas as pastas (singular e plural), use `permission` em vez de `tools`,
use `steps` em vez de `maxSteps`, escute ambos os mecanismos de idle.

## Contradições entre fontes (pesquisa cruzada ago/2026)

| Tópico | Qwen diz | ChatGPT diz | Kimi diz |
|--------|----------|-------------|----------|
| Core language | Go | TypeScript/Bun/Effect | Go |
| `permission.ask` funciona? | "Dead code" (#27899) | Funciona, pode retornar allow | Funciona |
| `session.idle` status | Funcional | Deprecated | Deprecated |

**Recomendação:** teste no seu ambiente antes de depender de qualquer uma dessas afirmações.
O OpenCode evolui rápido e a doc nem sempre acompanha o código.

## Diferenças CLI vs Desktop App

- Plugin logic pertence ao lado servidor — funciona em ambos
- TUI hooks (`tui.*`) podem falhar silenciosamente no Desktop (bridge Tauri)
- TUI hooks falham silenciosamente em modo headless (`opencode run`)
- Desktop App v2 (v1.17+) tem Chrome-style tabs — comportamento de sessão pode diferir

## Lista de verificação antes de publicar um plugin

- [ ] Testei em modo interativo (TUI) E headless (`opencode run`)?
- [ ] Meus hooks de TUI têm `.catch()` pra não crashar em headless?
- [ ] Meu auto-continue tem limite de iterações?
- [ ] Meu auto-continue tem guard contra re-entrância?
- [ ] Estou escutando AMBOS `session.idle` e `session.status`?
- [ ] Meu estado crítico sobrevive a compactação (via `experimental.session.compacting`)?
- [ ] Meu estado crítico sobrevive a restart (persistência em disco)?
- [ ] Testei com a versão específica do OpenCode que vou distribuir?
