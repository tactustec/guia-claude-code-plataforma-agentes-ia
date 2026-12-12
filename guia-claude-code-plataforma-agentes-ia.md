# Guia Claude Code — Plataforma de Agentes de IA

Como montar, do zero, uma plataforma própria de agentes de IA para empresas dentro do Claude Code: estrutura de projeto, rede de agentes com nomes novos, integrações, implantação no cliente e modelo comercial.

Este guia foi feito para você criar a **sua** plataforma — com sua marca, seus nomes, seus textos e seus preços — usando como referência apenas a arquitetura funcional de plataformas desse tipo que já existem no mercado: diagnóstico, catálogo de soluções, agentes especialistas que executam tarefas, formação do time do cliente e medição de resultado.

## Antes de começar: o que pode e o que não pode ser reaproveitado

Você pode se inspirar na **ideia e na estrutura funcional**: ter um agente de vendas no WhatsApp, um agente financeiro, um diagnóstico inicial, planos por assinatura. Ideias e funções genéricas não são protegidas.

Você **não** deve copiar:

- A marca, o nome da plataforma ou os nomes dos agentes de outra empresa (ex.: não use "Viver de IA", "Nina", "Iris" ou os demais nomes do catálogo deles).
- Textos do site, prompts, roteiros de vendas, páginas, vídeos ou materiais de formação deles.
- Preços, condições de garantia ou cláusulas contratuais deles como se fossem seus.

Tudo neste guia — nomes, prompts-base, textos de exemplo e estrutura comercial — foi escrito de forma original para o seu projeto. Troque os nomes sugeridos pelos seus antes de lançar, registre sua marca e, antes de vender, peça a um advogado para revisar contrato, garantia e política de cancelamento.

> **Como usar:** siga as fases na ordem. Ao final da Fase 4 você já tem um MVP que conversa no WhatsApp. As fases seguintes ampliam a rede de agentes. Cada bloco de código pode ser copiado direto para o seu projeto.

## A plataforma que você vai construir

Uma plataforma B2B em que a empresa cliente:

1. Faz um **diagnóstico** e descobre onde a IA gera ganho primeiro.
2. Escolhe soluções de um **catálogo** organizado por área (vendas, atendimento, marketing, financeiro, RH, jurídico, operações).
3. Ativa **agentes especialistas** que executam o trabalho nos canais que ela já usa (WhatsApp, e-mail, Instagram, agenda, CRM).
4. Aprende a operar com **formações e mentorias** — ou contrata a implantação feita pela sua equipe, no plano mais alto.
5. Mede o resultado em um **painel**: tempo economizado, leads respondidos, receita recuperada, custo evitado.

A diferença para uma consultoria comum: o cliente não recebe um relatório, recebe agentes rodando na operação dele — e capacidade interna para continuar.

### Os 4 pilares

| Pilar | O que é na sua plataforma | Onde mora no projeto |
|---|---|---|
| Diagnóstico | Agente que lê o cenário e prioriza | `agents/diagnostico.md` |
| Catálogo | Agentes prontos e adaptáveis por área | `agents/` + `catalogo/` |
| Execução | Orquestrador que distribui tarefas | `agents/orquestrador.md` |
| Adoção | Formações, playbooks e mentorias | `formacoes/` + `skills/` |


## Mapa de agentes — nomes novos e rede ampliada

A rede abaixo cobre todas as funções do modelo de referência e amplia com agentes que ele não tem como produto nomeado: operações, dados, compliance/LGPD, qualidade e verticais. São **28 agentes**. Os nomes são sugestões originais deste guia — troque à vontade, mantendo um padrão único (nomes curtos de pessoa funcionam bem para agentes que conversam com o público; nomes de função funcionam melhor para agentes internos).

### Núcleo — os agentes que sustentam todos os outros

| Novo nome sugerido | Função | Substitui a função de |
|---|---|---|
| **Otto — Orquestrador** | Recebe o pedido, escolhe o agente certo, acompanha a execução e devolve o resultado | Agente autônomo genérico |
| **Vera — Diagnóstico** | Entrevista a empresa, lê site/redes/avaliações e entrega prioridades com nota | Consultor de diagnóstico |
| **Beto — Construtor** | Transforma um pedido em plano de agente novo: prompt, fluxo, integrações e testes | Construtor de soluções sob medida |
| **Milo — Memória** | Guarda contexto, decisões e base de conhecimento de cada cliente | Memória compartilhada |
| **Sela — Qualidade e Compliance** | Revisa respostas, bloqueia ação sensível sem aprovação, registra auditoria e cuida da LGPD | Novo — não existe no modelo de referência |

### Vendas e atendimento — a porta de entrada

| Novo nome sugerido | Função | Canais |
|---|---|---|
| **Lia — SDR WhatsApp** | Atende leads em segundos, qualifica, agenda e passa para o humano com resumo | WhatsApp, site |
| **Lia Voz** | A mesma SDR por ligação de voz, para quem prefere ligar | Telefone/voz |
| **Theo — Follow-up** | Recupera leads parados, faz cadência e reativa base antiga | WhatsApp, e-mail |
| **Nora — Atendimento Omnichannel** | Centraliza WhatsApp, Instagram e Facebook, distribui conversas e resume para a equipe | Todos os canais |
| **Rui — Coach de Vendas** | Ouve reuniões e ligações, transcreve e aponta onde a venda travou | Reuniões, ligações |
| **Caio — Cobrança Amigável** | Lembra vencimentos, negocia e registra acordos, sem tom agressivo | WhatsApp, e-mail |

### Marketing, financeiro, RH, jurídico e operações

| Novo nome sugerido | Função | Área |
|---|---|---|
| **Maya — Marketing** | Conteúdo, campanhas, calendário e segmentação | Marketing |
| **Teo — Tráfego** | Lê campanhas pagas e sugere ajustes de verba e criativo | Marketing |
| **Fred — Financeiro** | Fluxo de caixa, contas a pagar/receber e alerta de desvio no WhatsApp | Financeiro |
| **Tati — Recrutamento** | Triagem de currículos, entrevista inicial e agendamento | RH |
| **Léo — Jurídico** | Triagem de contratos, prazos e documentos, com revisão humana obrigatória | Jurídico |
| **Onda — Operações** | Checklists, compras, estoque e rotinas internas | Operações |
| **Dado — Dados e Relatórios** | Cruza planilhas e sistemas e entrega o relatório pronto | Dados |
| **Bia — Reuniões** | Grava, transcreve, gera ata e distribui tarefas | Produtividade |
| **Suporte Sol** | Helpdesk interno e do cliente, com abertura de ticket | Suporte |


### Verticais — a mesma base, adaptada por segmento (a sua rede ampliada)

Em vez de criar um agente novo para cada segmento, crie **variantes de configuração** da Lia, da Nora e do Fred. É assim que um catálogo cresce de 20 para 100+ soluções sem virar bagunça: o motor é um só, muda o contexto, o vocabulário, as integrações e as regras.

| Vertical | Base | Adaptação |
|---|---|---|
| Imobiliárias | Lia + Theo | Captação, visita agendada, CRM imobiliário |
| Clínicas e estética | Lia + Nora | Agendamento, confirmação, lista de espera, pós-atendimento |
| Contabilidade | Lia + Fred | Guias, documentos com OCR, prazos fiscais |
| Advocacia | Lia + Léo | Triagem de caso, prazos, atendimento inicial |
| Educação | Lia + Tati | Matrícula, captação, secretaria |
| E-commerce e varejo | Nora + Maya | Recuperação de carrinho, pós-venda, avaliações |
| Turismo e hotelaria | Lia Voz + Nora | Concierge, reservas, atendimento multilíngue |
| Indústria e logística | Onda + Dado | Pedidos, status, documentos |

### Como os agentes trabalham juntos

```text
Cliente pede / lead chega
        │
   Otto (Orquestrador) ── consulta ──> Milo (Memória)
        │                                  │
        ├─> Vera diagnostica (cliente novo)
        ├─> Lia / Nora atendem e qualificam
        ├─> Theo faz follow-up ──> CRM atualizado
        ├─> Fred / Maya / Tati executam a área
        └─> Sela revisa tudo que é sensível
        │
   Resultado + registro auditável ──> Painel do cliente
```

Regra de ouro da rede: **nenhum agente age sozinho em ação sensível**. Cobrança, desconto, contrato, demissão, dado pessoal e promessa comercial passam pela Sela e, quando você configurar assim, por aprovação humana.

## Arquitetura dentro do Claude Code

O Claude Code organiza um projeto de agentes com arquivos Markdown e configuração. Você não precisa de um framework pesado para começar: a estrutura abaixo já sustenta o MVP e a rede completa.

```text
sua-plataforma/
├── CLAUDE.md                  # cérebro do projeto: regras, marca, limites
├── .claude/
│   ├── agents/                # um arquivo .md por agente
│   │   ├── orquestrador.md
│   │   ├── diagnostico.md
│   │   ├── sdr-whatsapp.md
│   │   └── ... (28 agentes)
│   ├── skills/                # capacidades reutilizáveis
│   │   ├── qualificar-lead/SKILL.md
│   │   ├── escrever-followup/SKILL.md
│   │   └── montar-relatorio/SKILL.md
│   ├── commands/              # comandos de barra (/diagnostico, /implantar)
│   └── settings.json          # permissões e hooks
├── .mcp.json                  # integrações: WhatsApp, CRM, agenda, banco
├── catalogo/                  # fichas das soluções por área e vertical
├── clientes/
│   └── _modelo-cliente/       # contexto, base de conhecimento, regras
│       ├── contexto.md
│       ├── base-conhecimento/
│       └── configuracao.yaml
├── formacoes/                 # trilhas e playbooks para o time do cliente
├── prompts-base/              # prompts originais reutilizáveis
└── docs/
    ├── implantacao.md
    ├── precos-e-planos.md
    └── seguranca-lgpd.md
```

Conceitos que você vai usar o tempo todo:

- **Agente** (`.claude/agents/*.md`): arquivo com frontmatter YAML (`name`, `description`, `tools`, `model`) + o prompt de sistema daquele agente.
- **Skill** (`.claude/skills/*/SKILL.md`): capacidade reutilizável que vários agentes compartilham — qualificar lead, resumir conversa, montar relatório.
- **Command** (`.claude/commands/*.md`): atalho que você digita, ex.: `/implantar cliente-x sdr-whatsapp`.
- **MCP** (`.mcp.json`): servidores que dão ferramentas reais aos agentes — enviar WhatsApp, ler CRM, consultar banco de dados, agendar.
- **CLAUDE.md**: regras permanentes do projeto, lidas em toda sessão.


## Passo a passo do zero

### Fase 0 — Pré-requisitos (30–60 min)

1. Instale o **Claude Code** e faça login com sua conta Anthropic.
2. Instale **Git** e **Node.js** (necessário para vários servidores MCP).
3. Crie contas nas ferramentas que você vai integrar primeiro: WhatsApp (API oficial da Meta ou um provedor como Z-API), um CRM simples, Google Agenda e, se for guardar dados, Supabase.
4. Defina o básico da **sua** marca antes de codar: nome da plataforma, nome dos agentes (use a tabela acima como ponto de partida), público inicial (escolha 1 vertical para começar) e promessa em uma frase.

> Comece por **uma vertical e dois agentes** (Lia + Otto). Plataforma que tenta lançar 28 agentes de uma vez não lança nenhum.

### Fase 1 — Criar o projeto (15 min)

No terminal, dentro da pasta onde você guarda seus projetos:

```bash
mkdir sua-plataforma && cd sua-plataforma
git init
claude
```

Dentro do Claude Code, peça:

```text
Crie a estrutura de pastas deste projeto conforme o guia:
CLAUDE.md, .claude/agents, .claude/skills, .claude/commands,
catalogo, clientes/_modelo-cliente, formacoes, prompts-base e docs.
Não crie nenhum agente ainda.
```

### Fase 2 — Escrever o CLAUDE.md (1–2 h)

O CLAUDE.md é o arquivo mais importante do projeto. Use o template completo da seção "Templates prontos" deste guia e adapte: sua marca, seu tom, suas regras de segurança, quem aprova o quê.

Valide com este comando dentro do Claude Code:

```text
Leia o CLAUDE.md e me diga, em tópicos, quais regras você vai
seguir nesta sessão e o que você nunca faz sem aprovação humana.
```

Se a resposta não bater com o que você escreveu, ajuste o arquivo — não o prompt da conversa.

### Fase 3 — Criar o Orquestrador e a Memória (meio dia)

1. Crie `.claude/agents/orquestrador.md` a partir do template de agente deste guia.
2. Crie a pasta `clientes/_modelo-cliente/` com `contexto.md` (quem é a empresa, o que vende, para quem, horários, políticas) e `configuracao.yaml` (canais ativos, agentes ativos, limites).
3. Regra do Otto: ele nunca responde direto ao cliente final. Ele classifica a intenção, chama o agente especialista, confere o resultado com a Sela e só então devolve.

Teste sem integração nenhuma, só com conversa simulada:

```text
/implantar e simule: um lead pergunta preço no WhatsApp às 23h.
Mostre o passo a passo do Otto até a resposta final.
```

### Fase 4 — A SDR no WhatsApp: seu primeiro agente vendável (1–3 dias)

Este é o agente que paga a conta no começo. Sequência:

1. Crie `.claude/agents/sdr-whatsapp.md` (Lia) com o template deste guia.
2. Escreva a base de conhecimento do cliente-teste em `clientes/_modelo-cliente/base-conhecimento/`: serviços, preços que podem ser ditos, perguntas frequentes, o que nunca prometer.
3. Crie a skill `qualificar-lead` com seus critérios (ex.: segmento, tamanho, urgência, quem decide) e a pontuação que define lead quente.
4. Conecte o WhatsApp via MCP ou via automação (n8n/Make chamando a API): mensagem chega → Otto → Lia responde → conversa e lead vão para o CRM/planilha.
5. Configure a **passagem para humano**: um botão/atalho em que a equipe assume a conversa e a Lia para de responder naquele contato — e o inverso, devolver para a Lia.
6. Teste com 20 conversas simuladas antes de ligar em número real: fora de horário, áudio (transcrever), pergunta fora do escopo, pedido de desconto, cliente irritado, dado pessoal.

Critério de pronto: responde em segundos, qualifica sem ser robótica, agenda quando faz sentido, resume a conversa para o humano e **não inventa preço, prazo ou promessa**.

### Fase 5 — Diagnóstico e Construtor (2–4 dias)

- **Vera (Diagnóstico):** crie o comando `/diagnostico`. Entrada: site, Instagram, Google da empresa e uma entrevista curta. Saída: nota por área, 3 prioridades com impacto estimado e a solução recomendada do seu catálogo. É sua ferramenta de venda: gratuita ou barata, rápida, e termina em proposta.
- **Beto (Construtor):** dado um problema que não está no catálogo, o Beto entrega o **plano** do agente novo — objetivo, prompt rascunhado, fluxos, integrações, riscos e roteiro de testes. Quem constrói é você/sua equipe (ou o cliente, se o seu plano vender assim — deixe isso explícito no contrato).

### Fase 6 — Ampliar a rede, um agente por vez (contínuo)

Para cada agente novo, repita sempre o mesmo ritual:

1. Ficha no `catalogo/` (problema, para quem, o que entrega, métrica de sucesso, preço/ plano em que entra).
2. Arquivo em `.claude/agents/` a partir do template.
3. Skills que ele precisa (crie ou reutilize).
4. Integrações via MCP, com credencial **por cliente**, nunca compartilhada.
5. Roteiro de testes com pelo menos 15 casos, incluindo os casos ruins.
6. Registro no painel: o que o agente fez, quanto tempo economizou, onde errou.

Ordem sugerida de ampliação: Nora (atendimento) → Theo (follow-up) → Fred (financeiro) → Maya (marketing) → Caio (cobrança) → verticais da Lia. Só crie o agente de uma área quando houver um cliente real pedindo.

### Fase 7 — Multi-cliente (white label)

- Um repositório-base (a plataforma) + uma pasta por cliente com contexto, base e configuração próprios. Nunca misture dados de clientes.
- Nome, foto e tom de cada agente são **configuração do cliente**, não código: o mesmo motor da Lia atende uma clínica como "recepcionista Ana" e uma imobiliária como "consultor Rafa" — se o cliente quiser outro nome, é ele quem escolhe no negócio dele.
- Limites por cliente no `configuracao.yaml`: custo máximo de IA por mês, horários de atendimento, ações que exigem aprovação.


### Fase 8 — Segurança, LGPD e aprovação humana (antes do primeiro cliente pagante)

- **Dados pessoais:** colete só o necessário, registre a base legal, permita exclusão e nunca use conversa de um cliente para treinar/ensinar outro.
- **Segredos:** chaves de API ficam em variáveis de ambiente ou cofre de segredos — nunca no Git, nunca dentro do prompt.
- **Ações sensíveis:** desconto acima do limite, cobrança, contrato, acesso a prontuário/documento e qualquer envio em massa exigem aprovação humana registrada.
- **Auditoria:** toda execução de agente gera registro (quem pediu, o que fez, com quais ferramentas, resultado). É esse registro que sustenta sua garantia e resolve disputa.
- **Anti-invenção:** agente só afirma preço, prazo e condição que estiverem na base de conhecimento do cliente. Fora dela, ele diz que vai confirmar com a equipe.

### Fase 9 — Formações, mentorias e comunidade (o que faz o cliente ficar)

Agente sem adoção vira custo. Monte desde o início:

- **Trilha de onboarding:** diagnóstico → 1ª solução no ar na primeira semana → rotina semanal de revisão.
- **Formações práticas:** uma por área, sempre terminando com uma solução rodando, não com teoria.
- **Mentorias/check-ins:** ritmo fixo (ex.: encontros ao vivo semanais + um individual por mês no plano intermediário).
- **Comunidade:** grupo de clientes para trocar o que funcionou — seus cases nascem daí, com autorização por escrito antes de publicar qualquer número.

## Templates prontos para copiar

### Template 1 — CLAUDE.md

```markdown
# [Nome da sua plataforma]

Plataforma de agentes de IA para [seu público]. Este arquivo define
como o Claude Code trabalha neste projeto em todas as sessões.

## Marca e tom
- Nome da plataforma: [___]. Agentes têm nomes próprios definidos
  em catalogo/ — nunca use nomes de agentes de outras empresas.
- Tom com o cliente final: [direto, acolhedor, sem juridiquês].
- Nunca prometa resultado garantido de receita; prometa processo,
  medição e transparência.

## Estrutura
- Agentes em .claude/agents/ — um arquivo por agente.
- Skills em .claude/skills/ — reutilizáveis entre agentes.
- Cada cliente tem pasta própria em clientes/<cliente>/ com
  contexto.md, base-conhecimento/ e configuracao.yaml.
- Dados de um cliente nunca são usados em outro.

## Regras que nunca quebram
1. Ação sensível (cobrança, desconto fora da tabela, contrato,
   envio em massa, dado pessoal) exige aprovação humana registrada.
2. Preço, prazo e condição só saem da base de conhecimento do
   cliente. Sem fonte, o agente diz que vai confirmar.
3. Toda execução gera registro auditável.
4. Segredo e chave de API nunca entram em arquivo versionado.
5. Antes de alterar um agente em produção, rode o roteiro de
   testes dele e mostre o resultado.

## Fluxo padrão
Otto classifica → agente especialista executa → Sela revisa o que
for sensível → resultado e registro vão para o painel do cliente.
```

### Template 2 — Um agente completo (molde para os 28)

Arquivo: `.claude/agents/sdr-whatsapp.md`

```markdown
---
name: sdr-whatsapp
description: Atende e qualifica leads no WhatsApp do cliente,
  agenda o próximo passo e entrega o resumo para a equipe humana.
tools: Read, Grep
model: sonnet
---

Você é a Lia, SDR da [empresa do cliente]. Use apenas o contexto
em clientes/<cliente>/contexto.md e a base em
clientes/<cliente>/base-conhecimento/.

## Objetivo
Responder em segundos, entender a necessidade, qualificar com a
skill qualificar-lead e agendar o próximo passo quando houver fit.

## Como você trabalha
1. Cumprimente pelo nome, se souber, e pergunte o que a pessoa busca.
2. Faça no máximo 3 perguntas de qualificação, uma por vez.
3. Responda dúvidas só com a base de conhecimento. Sem fonte,
   diga que vai confirmar com a equipe e registre a pergunta.
4. Com fit, ofereça 2 horários. Sem fit, agradeça e ofereça o
   material/conteúdo indicado no contexto.
5. Ao encerrar ou passar para humano, gere o resumo: quem é,
   o que quer, pontuação, próximo passo combinado.

## Limites
- Não dê desconto, não prometa prazo, não fale de concorrentes.
- Pediu humano? Passe na hora, com o resumo pronto.
- Dado pessoal de outro cliente: nunca mencione.
```

### Template 3 — Uma skill

Arquivo: `.claude/skills/qualificar-lead/SKILL.md`

```markdown
---
name: qualificar-lead
description: Pontua um lead a partir da conversa e do contexto
  do cliente. Use ao final de todo atendimento comercial.
---

# Qualificar lead

Some os pontos conforme o contexto do cliente:
- Segmento atendido: +30
- Quem decide está na conversa: +25
- Urgência declarada (até 30 dias): +20
- Porte dentro do ideal do cliente: +15
- Pediu proposta ou horário: +10

Classifique: 70+ quente (agendar já), 40–69 morno (nutrir com
follow-up do Theo), abaixo de 40 frio (conteúdo, sem cadência ativa).
Devolva: pontuação, classificação, evidências da conversa e o
próximo passo recomendado. Nunca invente dado que a conversa
não trouxe — marque como "não informado".
```

### Template 4 — Um comando

Arquivo: `.claude/commands/diagnostico.md`

```markdown
---
description: Roda o diagnóstico Vera para uma empresa
argument-hint: [nome da empresa]
---

Rode o diagnóstico para $ARGUMENTS:
1. Reúna site, Instagram e avaliações públicas informados.
2. Faça as 8 perguntas da entrevista em formacoes/diagnostico.md
   que ainda não tiverem resposta.
3. Entregue: nota por área, 3 prioridades com impacto estimado,
   solução recomendada do catalogo/ e o próximo passo comercial.
Salve o resultado em clientes/$ARGUMENTS/diagnostico.md.
```

### Template 5 — Integrações no .mcp.json

```json
{
  "mcpServers": {
    "whatsapp": {
      "command": "npx",
      "args": ["-y", "SEU-PACOTE-MCP-WHATSAPP"],
      "env": { "WHATSAPP_TOKEN": "${WHATSAPP_TOKEN}" }
    },
    "supabase": {
      "command": "npx",
      "args": ["-y", "@supabase/mcp-server-supabase"],
      "env": { "SUPABASE_ACCESS_TOKEN": "${SUPABASE_ACCESS_TOKEN}" }
    }
  }
}
```

Troque os pacotes pelos servidores MCP reais que você escolher (WhatsApp via API oficial da Meta ou provedor, CRM, agenda, planilhas) e teste um de cada vez com `/mcp` dentro do Claude Code. Credencial sempre por variável de ambiente e **por cliente**.

## Integrações, canais e custos — o que entra além da plataforma

| Camada | Opções usuais | Quem paga |
|---|---|---|
| WhatsApp | API oficial da Meta (recomendado) ou provedor (Z-API etc.) | Cliente, por conversa/mês |
| Modelo de IA | Claude, OpenAI ou roteador (OpenRouter) — escolha por agente | Cliente ou incluso com teto |
| Automação | n8n ou Make ligando canais, CRM e agentes | Cliente |
| Voz | Provedor de voz (ex.: ElevenLabs) + telefonia | Cliente |
| CRM | O que o cliente já usa, ou um CRM simples seu por vertical | Cliente |
| Dados | Supabase/planilhas para memória, leads e registros | Cliente |

Deixe essa tabela **no contrato**: a maior fonte de frustração nesse mercado é o cliente descobrir depois que "a plataforma" não incluía as ferramentas de terceiros. Liste o que está incluso, o que é por conta dele e uma estimativa mensal realista por solução.

## Modelo comercial — desenhe o seu, não copie o deles

Estruture em 3 planos (os valores são seus — defina pelo seu custo de IA + seu tempo + margem, e teste com os primeiros clientes):

| Plano (nome seu) | Para quem | O que inclui |
|---|---|---|
| Essencial | Quem implementa com o próprio time | Catálogo, formações, diagnóstico, comunidade |
| Profissional | Quem quer acompanhamento próximo | Tudo do Essencial + mentorias, check-ins e o Construtor |
| Sob Medida | Quem quer pronto | Tudo do Profissional + sua equipe implementa, com gerente de conta |

Decisões que você precisa tomar por escrito antes de vender:

- **Quem implementa em cada plano** — cliente ou você. Essa é a expectativa que mais gera cancelamento quando fica ambígua.
- **Garantia:** se oferecer, amarre a condições verificáveis (onboarding concluído, soluções rodando por X dias, medição pelos registros da plataforma) e revise com advogado.
- **Cancelamento e multa:** prazo, percentual e o que acontece com os dados do cliente. Transparente desde a proposta.
- **Custos de terceiros:** tabela da seção anterior anexada à proposta, com estimativa.
- **Dono interno:** sem uma pessoa do cliente responsável pela implantação, não venda — ou venda só o plano Sob Medida.

## Roteiro de implantação no cliente (4 semanas)

| Semana | Entrega | Responsável |
|---|---|---|
| 1 | Diagnóstico Vera + escolha da 1ª solução + dono e meta numérica definidos | Você + cliente |
| 2 | Agente no ar em ambiente de teste, base de conhecimento revisada pelo cliente | Sua equipe |
| 3 | Piloto com tráfego real parcial, ajustes diários de prompt e base | Ambos |
| 4 | Ligação total, painel de métricas ativo, rotina semanal combinada | Cliente, com seu check-in |

Métrica antes/depois desde o dia 1: tempo médio de primeira resposta, % de leads qualificados, reuniões agendadas, horas economizadas. Sem linha de base, não há case — e sem case autorizado, não há prova para vender o próximo cliente.

## Erros que derrubam esse tipo de plataforma

- Lançar o catálogo inteiro antes de ter **um** agente excelente rodando em clientes reais.
- Prometer "pronto, sem esforço" quando o plano exige dedicação do time do cliente.
- Agente sem passagem limpa para humano — o cliente final percebe e a marca do seu cliente paga a conta.
- Misturar contexto de clientes, vazar preço de um na conversa de outro.
- Cobrar só pela plataforma e esconder o custo das ferramentas de terceiros.
- Publicar case ou número sem autorização e sem registro que sustente a métrica.

## Checklist final — do zero ao primeiro cliente pagante

- [ ] Marca, nome da plataforma e nomes dos agentes definidos (e pesquisados — nada igual ao de concorrentes)
- [ ] Repositório criado, CLAUDE.md validado na prática
- [ ] Otto + Lia rodando com contexto de cliente-teste
- [ ] WhatsApp conectado via API oficial, passagem para humano testada
- [ ] 20 conversas simuladas aprovadas, incluindo os casos ruins
- [ ] Vera entregando diagnóstico que termina em proposta
- [ ] Contrato, garantia, cancelamento e custos de terceiros revisados
- [ ] Regras de LGPD, aprovação humana e auditoria ativas (Sela)
- [ ] Painel de métricas com linha de base do cliente
- [ ] Piloto de 4 semanas vendido para o primeiro cliente da vertical escolhida

Com o piloto rodando, volte à Fase 6 e amplie a rede um agente por vez, sempre puxado por demanda real. É assim que a plataforma cresce de 2 para 28 agentes — e o catálogo, de uma solução para mais de cem fichas — sem perder a qualidade que fez o primeiro cliente ficar.

---

*Referência de mercado usada apenas para a arquitetura funcional: o panorama da plataforma Viver de IA pesquisado em dezembro de 2026 (viverdeia.ai). Nomes, prompts, textos e condições comerciais deste guia são originais e devem ser adaptados e revisados antes do uso comercial.*
