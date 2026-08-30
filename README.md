# opencode-engineering

**Skill de referência para construir extensões reais no OpenCode** — plugins, agentes, comandos, ferramentas, permissões e harness engineering.

Não é tutorial de uso do OpenCode. É referência de engenharia pra quem quer **modificar** o OpenCode.

## Instalação

### Claude Code
```bash
git clone https://github.com/<seu-user>/opencode-engineering ~/.claude/skills/opencode-engineering
```

### OpenCode (via cópia direta)
```bash
# Global
cp -r opencode-engineering/ ~/.config/opencode/skills/opencode-engineering/

# Ou no projeto
cp -r opencode-engineering/ .opencode/skills/opencode-engineering/
```

### Cursor / Cline / Windsurf
Copie `SKILL.md` pro arquivo de regras do agente e mantenha `references/` acessível.

## Estrutura

```
opencode-engineering/
├── SKILL.md                    # entry point — enxuto, carregado sempre
├── README.md                   # este arquivo
└── references/                 # pesado, carregado sob demanda
    ├── commands.md             # sistema de comandos
    ├── agents.md               # sistema de agentes
    ├── tools.md                # ferramentas custom
    ├── plugins.md              # plugins, hooks, SDK, eventos (o mais pesado)
    ├── permissions.md          # permissões, políticas, auto-approve
    ├── harness.md              # loop de execução, compactação, continuação, goal
    └── gotchas.md              # bugs, regressões, contradições, checklist
```

## Fontes

Compilado de:
- Documentação oficial: https://opencode.ai/docs/
- Código-fonte: https://github.com/anomalyco/opencode
- Pesquisa cruzada Qwen/ChatGPT/Kimi (agosto 2026) com triangulação de divergências
- Issues do GitHub: #5971, #6513, #10868, #15267, #16626, #16879, #17100, #17412, #21240, #24585, #27899, #31680, #40808, #42251, #43939
- Plugins da comunidade: opencode-auto-continue, opencode-workaholic, opencode-toolkit
- Artigo "The /goal command is the most important agent primitive of 2026" (Vasu Yadav)
- Anthropic Engineering Blog: "Building Auto Mode for Claude Code"

## Limitações

1. **Evolui rápido.** O OpenCode muda toda semana. `gotchas.md` carrega números de issue pra você verificar o estado atual. PRs de atualização são bem-vindos.
2. **Sem eval automatizado.** As informações vêm de doc oficial, código-fonte e pesquisa cruzada — não de benchmark próprio.
3. **Contradições existem.** Onde as fontes divergem, `gotchas.md` documenta ambos os lados. Teste no seu ambiente.
