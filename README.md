# OpenCode Engineering

**Skill de referência para construir extensões reais no OpenCode** — plugins, agentes, comandos, ferramentas, permissões e harness engineering.

## Sobre

Este é um repositório de referência de engenharia para quem quer **modificar** o OpenCode — não apenas usá-lo como agente. Documenta a arquitetura interna, a hierarquia de extensão, os formatos de arquivo, hooks, SDK, permissões e as pegadinhas conhecidas de cada versão.

Compilado a partir da documentação oficial, código-fonte do [anomalyco/opencode](https://github.com/anomalyco/opencode) e pesquisa cruzada com triangulação de divergências entre fontes.

## Descrição

- **Nome:** opencode-engineering
- **Descrição:** Referência completa para construir extensões reais no OpenCode — plugins, agentes, comandos, ferramentas, permissões e harness engineering.
- **Categoria:** Developer Tools / Agent Frameworks
- **Tags:** opencode, agent, plugin, extension, skills, engineering, claude-code, cursor

## Instalação

### Claude Code
```bash
git clone https://github.com/rianprei/opencode-engineering ~/.claude/skills/opencode-engineering
```

### OpenCode (via cópia direta)
```bash
# Global
cp -r opencode-engineering/ ~/.config/opencode/skills/opencode-engineering/

# Ou no projeto
cp -r opencode-engineering/ .opencode/skills/opencode-engineering/
```

### Cursor / Cline / Windsurf
Copie `SKILL.md` para o arquivo de regras do agente e mantenha `references/` acessível.

## Estrutura

```
opencode-engineering/
├── README.md                   # Este arquivo — sobre, descrição e instalação
├── SKILL.md                    # Entry point — enxuto, carregado sempre
└── references/                 # Pesado, carregado sob demanda
    ├── commands.md             # Sistema de comandos
    ├── agents.md               # Sistema de agentes
    ├── tools.md                # Ferramentas custom
    ├── plugins.md              # Plugins, hooks, SDK, eventos (o mais pesado)
    ├── permissions.md          # Permissões, políticas, auto-approve
    ├── harness.md              # Loop de execução, compactação, continuação, estado
    └── gotchas.md              # Bugs, regressões, contradições, checklist
```

## Como usar

1. Clone ou copie este repositório para o diretório de skills do seu agente
2. O arquivo `SKILL.md` é o entry point — carrega automaticamente quando a tarefa envolve modificar o OpenCode
3. Os arquivos em `references/` são carregados sob demanda conforme a camada de extensão relevante
4. Consulte `gotchas.md` para evitar armadilhas conhecidas

## Fontes

- Documentação oficial: https://opencode.ai/docs/
- Código-fonte: https://github.com/anomalyco/opencode
- Pesquisa cruzada Qwen/ChatGPT/Kimi (agosto 2026) com triangulação de divergências
- Issues do GitHub: #5971, #6513, #10868, #15267, #16626, #17100, #17412, #21240, #24585, #27899, #31680, #40808, #42251, #43939
- Plugins da comunidade: opencode-auto-continue, opencode-workaholic, opencode-toolkit
- Artigo "The /goal command is the most important agent primitive of 2026" (Vasu Yadav)
- Anthropic Engineering Blog: "Building Auto Mode for Claude Code"

## Licença

Livre para uso e redistribuição.

## Contribuição

PRs são bem-vindos! O OpenCode muda toda semana, então atualizações são constantemente necessárias.

## Limitações

1. **Evolui rápido.** O OpenCode muda toda semana. `gotchas.md` carrega números de issue pra você verificar o estado atual.
2. **Sem eval automatizado.** As informações vêm de doc oficial, código-fonte e pesquisa cruzada — não de benchmark próprio.
3. **Contradições existem.** Onde as fontes divergem, `gotchas.md` documenta ambos os lados. Teste no seu ambiente.
