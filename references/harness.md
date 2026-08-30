# Harness Engineering — Loop, Compactação, Continuação, Goal

## O que é o harness

O loop de execução do agente:
```
mensagem → contexto → LLM → tool calls? → execução → resultado → LLM → ... → texto final → idle
```

O turno **para** quando: o LLM retorna texto sem tool calls, `steps` é atingido,
erro/abort, permissão negada, ou condição de loop resolvida.

## O que define "idle"

A sessão vai pra `idle` quando o loop acima termina. Dois mecanismos:
- `session.idle` (evento legacy, deprecated mas funcional)
- `session.status` com `{ type: "idle" }` (moderno)

O `run` CLI aguarda idle antes de considerar execução encerrada.

## Auto-continue — como construir

O OpenCode NÃO tem `/goal` ou auto mode nativo. A réplica usa plugin:

```typescript
event: async ({ event }) => {
  // Escuta AMBOS os mecanismos por compatibilidade
  let sessionID = null

  if (event.type === "session.idle") {
    sessionID = event.properties?.sessionID ?? event.sessionID
  } else if (event.type === "session.status") {
    const status = event.properties?.status?.type ?? event.properties?.status
    if (status === "idle") {
      sessionID = event.properties?.sessionID ?? event.sessionID
    }
  }

  if (!sessionID) return

  // Verificar se deve continuar (estado do goal, limite de iterações, etc.)
  // ...

  await client.session.prompt({
    path: { id: sessionID },
    body: {
      parts: [{ type: "text", text: "Continue trabalhando no objetivo." }]
    }
  })
}
```

**Gotchas críticos:**
- Guard contra re-entrância — use um Set pra impedir duas injeções simultâneas na mesma sessão
- Limite de iterações — sem ele, loop infinito queima tokens indefinidamente
- Race condition em `opencode run` (#15267) — o processo pode morrer antes do stream completar
- `session.idle` é fire-and-forget — o plugin não pode bloquear a transição

## Compactação — o que sobrevive e o que morre

Quando o contexto enche, o OpenCode pede ao LLM pra resumir o histórico.
Mensagens originais são substituídas pelo resumo.

**O que sobrevive:**
- Estado do plugin em memória (Map, variáveis) — o módulo não recarrega
- Arquivos em disco que o plugin tenha escrito
- Metadados de sessão no servidor

**O que morre:**
- Histórico detalhado de mensagens (vira resumo)
- Contexto que não foi injetado via `experimental.session.compacting`
- Instruções que estavam só no prompt original e não foram repetidas

### Injetar contexto na compactação

```typescript
"experimental.session.compacting": async (input, output) => {
  const goalState = getMyGoalState(input.sessionID)
  if (goalState) {
    output.context.push([
      "## GOAL ATIVO — preservar",
      `Outcome: ${goalState.outcome}`,
      `Verification: ${goalState.verification}`,
      `Milestone: ${goalState.milestoneCount}`,
    ].join("\n"))
  }
}
```

### Continuação pós-compactação

```typescript
"experimental.compaction.autocontinue": async (input, output) => {
  const goalState = getMyGoalState(input.sessionID)
  if (goalState?.status === "active") {
    output.enabled = true // mantém continuação ativa
  }
}
```

## Goal Engineering — o completion contract

Um goal real tem 6 componentes (framework do Codex, documentado no artigo do Vasu Yadav):

1. **Outcome** — o que deve ser literalmente verdade quando terminar
2. **Verification surface** — comando/teste que PROVA isso (executável, não descritivo)
3. **Constraints** — o que não pode regredir
4. **Boundaries** — arquivos/ferramentas dentro vs fora do escopo
5. **Iteration policy** — como decidir o próximo passo após cada tentativa
6. **Blocked stop condition** — quando parar e reportar que não resta caminho

Pular qualquer um → não é um goal, é um `while True` loop.

### Evidence-based completion

A verificação de conclusão deve ser baseada em evidência real (exit code, output de comando),
não em confiança do agente ("parece que terminei"). Implementação via tool customizada que
executa o comando de verificação e recusa completion se o exit code não for 0.

### Independent audit (Claude Code)

O Claude Code usa um segundo modelo, sem memória do raciocínio da implementação, pra
confirmar conclusão. Em réplicas sem segundo modelo, a alternativa mais fraca é o próprio
agente relendo o resultado com ceticismo — funcional mas vulnerável a viés de confirmação.

## Arquitetura recomendada pra harness custom

```
┌─────────────────────────┐
│   OpenCode Server       │
│   (loop nativo)         │
└───────────┬─────────────┘
            │
   Plugin Harness Layer
            │
  ┌─────────┼──────────┐
  │         │          │
State    Policy     Goal Engine
Store    Engine    (completion test)
  │         │          │
JSON     allow/     goalmax_verify
disco    deny       goalmax_complete
  │         │          │
  └─────────┼──────────┘
            │
     client.session.prompt()
            │
            ▼
       Próximo turno
```

O plugin não substitui o loop — orquestra ao redor dele.

## As 4 alavancas mais poderosas

1. **`event`** (+ `session.status`) — observa mudanças de estado
2. **`client.session.prompt()`** — inicia nova atividade
3. **`permission.ask`** — controla autorização
4. **`experimental.session.compacting`** — controla o que sobrevive ao corte

Combinadas, permitem construir um segundo harness encima do OpenCode sem recompilar.
