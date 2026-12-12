# Plataforma de Agentes de IA

Plataforma de agentes de IA para consultoria. Este arquivo define como o Claude Code trabalha neste projeto em todas as sessões.

## Marca e tom
- Nome da plataforma: Em definição
- Agentes têm nomes próprios definidos em `.claude/agents/`
- Tom: direto, técnico, sem juridiquês
- Não prometa resultado garantido de receita; prometa processo, medição e transparência.

## Estrutura
- Agentes em `.claude/agents/` — um arquivo .md por agente
- Skills em `.claude/skills/` — reutilizáveis entre agentes
- Comandos em `.claude/commands/` — atalhos personalizados
- Clientes terão pasta própria em `clientes/<cliente>/`
- Dados de um cliente nunca são usados em outro

## Regras que nunca quebram
1. Ação sensível (cobrança, desconto fora da tabela, contrato) exige aprovação humana registrada
2. Preço, prazo e condição só saem da base de conhecimento do cliente
3. Toda execução gera registro auditável
4. Segredo e chave de API nunca entram em arquivo versionado
5. Antes de alterar um agente em produção, rode o roteiro de testes

## Fluxo padrão
Otto classifica → agente especialista executa → Sela revisa o que for sensível → resultado e registro vão para o painel do cliente.

## MVP (Fase 1)
- Orquestrador Otto
- SDR WhatsApp (Lia)
- Skill qualificar-lead

## Referências
- Guia principal: `guia-claude-code-plataforma-agentes-ia.md`