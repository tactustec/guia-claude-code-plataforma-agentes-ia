# Spec: Plataforma de Agentes de IA — V1

## Objective
Criar uma plataforma B2B de agentes de IA para consultoria, seguindo o guia "Claude Code — Plataforma de Agentes de IA". O projeto deve:
1. Estruturar o projeto com pastas padrão para agentes, skills e comandos
2. Criar um CLAUDE.md com regras do projeto
3. Implementar o orquestrador Otto e a SDR Lia como MVP
4. Definir templates para agentes e skills
5. Criar documentação de implantação

## Tech Stack
- Linguagem: Markdown (agentes/skill) + Python (scripts de apoio)
- Estrutura base: Claude Code (.claude/agents, .claude/skills, .claude/commands)
- Versionamento: Git

## Commands
```
Build: git add . && git commit -m "feat: inicializar estrutura"
Test: Não aplicável (projeto de estrutura/documentação)
Dev: claude (para continuar desenvolvimento)
```

## Project Structure
```
guia-claude-code-plataforma-agentes-ia/
├── CLAUDE.md                      # Regras do projeto
├── .claude/
│   ├── agents/                    # Agentes (Otto, Lia, Vera, Beto, Milo, Sela)
│   │   ├── orquestrador.md
│   │   └── sdr-whatsapp.md
│   ├── skills/                    # Skills reutilizáveis
│   │   └── qualificar-lead/
│   │       └── SKILL.md
│   └── commands/                  # Comandos personalizados
│       └── diagnostico.md
├── tasks/
│   └── SPC-agentes-ia-v1.md       # Spec do projeto
├── docs/
│   ├── implantacao.md
│   └── precos-e-planos.md
└── guia-claude-code-plataforma-agentes-ia.md  # Fonte de referência
```

## Code Style
- Nomes de agentes: nomes curtos de pessoa (Otto, Lia, Vera)
- Nomes de skills: kebab-case (qualificar-lead)
- Frontmatter YAML para agentes/skills

## Testing Strategy
- Revisão de especificação por pares
- Testes manuais de simulação de conversas
- Validação de templates

## Boundaries
- Always: seguir estrutura do guia, usar nomes próprios
- Ask first: criar novos agentes fora do núcleo
- Never: copiar nomes de concorrentes, usar dados reais de clientes

## Success Criteria
- [ ] Estrutura de pastas criada
- [ ] CLAUDE.md com regras definidas
- [ ] Orquestrador Otto implementado
- [ ] SDR Lia implementado
- [ ] Skill qualificar-lead criada
- [ ] Documentação básica criada
- [ ] Git inicializado e primeiro commit

## Open Questions
- Qual será o nome da plataforma?
- Qual vertical de clientes no primeiro piloto?

## Out of Scope (Deferred)
- Implementação de outros agentes (Vera, Beto, Milo, Sela)
- Integrações MCP (WhatsApp, CRM)
- Painel de métricas
- Formações e mentorias para clientes