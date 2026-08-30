# Agentes — `.opencode/agents/<nome>.md`

## O que é
Arquivo markdown com frontmatter YAML que define um agente (persona, ferramentas, permissões, modelo).
Local (`.opencode/agents/`) ou global (`~/.config/opencode/agents/`).

**Atenção à pasta:** versões recentes usam `agents/` (plural). Algumas versões antigas usam `agent/`
(singular). Na dúvida, crie ambas.

## Agentes built-in

| Agente   | Mode      | Função                                        |
|----------|-----------|-----------------------------------------------|
| `build`  | primary   | Desenvolvimento, todas as ferramentas          |
| `plan`   | primary   | Análise/planejamento, edit+bash em `ask`       |
| `general`| subagent  | Tarefas multi-etapa isoladas                   |
| `explore`| subagent  | Exploração read-only (read, grep, glob)        |
| `scout`  | subagent  | Pesquisa externa/documentação (webfetch, websearch) |

Troca entre primários: tecla Tab no TUI. Subagentes: `@nome` ou via ferramenta `task`.

## Frontmatter aceito

| Campo          | Tipo                | Efeito                                                    |
|----------------|---------------------|-----------------------------------------------------------|
| `description`  | string              | Obrigatório. Texto exibido no UI.                         |
| `mode`         | primary/subagent/all| primary = ciclo Tab; subagent = só via @mention; all = ambos |
| `model`        | string              | Override do modelo (formato `provider/model`).            |
| `temperature`  | number              | Temperatura de sampling.                                  |
| `top_p`        | number              | Top-P de sampling.                                        |
| `steps`        | number              | Máximo de iterações (substitui `maxSteps` deprecated).    |
| `permission`   | mapa                | Permissões específicas (sobrescreve globais).             |
| `tools`        | mapa booleano       | **DEPRECATED** — use `permission` em vez disso.           |
| `prompt`       | string              | Suporta `{file:./path}` pra incluir arquivo externo.      |
| `disable`      | boolean             | Desativa o agente sem deletar o arquivo.                  |
| `hidden`       | boolean             | Esconde do autocomplete `@`.                              |
| `color`        | string              | Cor do agente no TUI.                                     |

## Modos: primary vs subagent

| Aspecto        | primary                      | subagent                          |
|----------------|------------------------------|-----------------------------------|
| Ciclo Tab      | Sim                          | Não                               |
| Invocação      | Tab ou `@nome` se mode=all   | `@nome` ou `task` tool            |
| Contexto       | Sessão principal             | Sessão filha isolada (parentID)   |
| Estado         | Mesmo contexto               | Sessão separada                   |
| Retorno        | Direto na conversa           | Resumo retornado à sessão pai     |
| Herança modelo | Próprio                      | Herda do primary se não definido  |

## Delegação via task tool

```
task(agent: "explore", prompt: "Find where auth middleware is defined")
```

O subagente recebe só o prompt e suas ferramentas. Executa em sessão filha.
Retorna resumo textual. Não modifica arquivos da sessão pai diretamente.

## Exemplo de agente read-only

```markdown
---
description: Reviewer de segurança — só lê, não edita
mode: subagent
model: anthropic/claude-sonnet-4-20250514
temperature: 0.1
permission:
  edit: deny
  bash: deny
  write: deny
  read: allow
  grep: allow
  glob: allow
---

Você é um reviewer especializado em segurança.
Analise o código buscando vulnerabilidades.
Nunca edite nada — apenas reporte achados com evidência.
```
