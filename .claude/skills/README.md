# 🧠 Skills - Memória Coletiva do Projeto

> **O PASSADO**: O que aprendemos e NÃO devemos repetir.

Este diretório contém lições aprendidas durante o desenvolvimento do projeto.
Skills são documentação **ativa** - o Claude consulta automaticamente antes de tarefas.

---

## 📁 Estrutura

```
.claude/skills/
├── backend/              # Django, Celery, Strawberry, etc.
│   └── [skill-name]/
│       ├── SKILL.md      # Conhecimento documentado
│       └── plugin.json   # Triggers para ativação automática
├── frontend/             # React, Vite, Apollo, etc.
├── devops/               # Docker, CI/CD, Deploy
├── integrations/         # APIs externas (Stripe, DirectSkip, etc.)
└── README.md             # Este arquivo
```

---

## 🔧 Comandos

### `/advise <tarefa>` - Consultar Antes de Começar

```bash
/advise configurar celery com rabbitmq
/advise criar componente de tabela paginada
/advise integrar stripe webhooks
```

O Claude busca skills relevantes e avisa sobre:
- ✅ Configurações que funcionaram
- ❌ Armadilhas conhecidas
- 🔧 Workarounds documentados

### `/retrospective` - Salvar Lições ao Fim

```bash
/retrospective
/retrospective backend celery-connection-issues
```

O Claude analisa a sessão e documenta:
- Bugs resolvidos
- Configurações não-óbvias
- **Tentativas que falharam** (mais valioso!)

---

## 📋 Quando Criar um Skill?

### ✅ CRIAR quando:

| Situação | Exemplo |
|----------|---------|
| Bug que levou > 30 min | Race condition em transações |
| Configuração não-óbvia | `broker_heartbeat=120` no Celery |
| Incompatibilidade de versões | React 19 + lib X conflita |
| Workaround para limitação | Patch em lib third-party |
| Descoberta de performance | N+1 query em Strawberry |

### ❌ NÃO criar quando:

| Situação | Motivo |
|----------|--------|
| Solução óbvia/documentada | Já está na doc oficial |
| Bug trivial (typo, import) | Não vale o overhead |
| Ainda não resolvido | Skill deve ter solução verificada |
| Específico demais | Não ajuda outros contextos |

---

## 📜 Formato de um Skill

### `SKILL.md` (Obrigatório)

```markdown
---
name: celery-rabbitmq-gotchas
description: |
  Problemas comuns com Celery + RabbitMQ. Use quando:
  (1) Tasks não estão sendo executadas
  (2) Erro de conexão com broker
author: Marcelo Karval
assisted_by: Claude Sonnet 4 (claude-sonnet-4-20250514)
date: 2026-01-08
tags: [celery, rabbitmq, backend]
---

# Celery + RabbitMQ - Lições Aprendidas

## Contexto
| Item | Detalhe |
|------|---------|
| **Data** | 2026-01-08 |
| **Projeto** | Prop4You Backend |

---

## ✅ O Que Funcionou

(código/config que deu certo)

---

## ❌ Tentativas que Falharam (IMPORTANTE!)

| Tentativa | Por que Falhou | Lição |
|-----------|----------------|-------|
| ... | ... | ... |

---

## 🔧 Troubleshooting

(erros comuns e soluções)
```

### `plugin.json` (Obrigatório)

```json
{
  "name": "celery-rabbitmq-gotchas",
  "version": "1.0.0",
  "description": "Problemas comuns Celery + RabbitMQ...",
  "author": {
    "name": "Marcelo Karval",
    "assisted_by": "Claude Sonnet 4"
  },
  "triggers": [
    "celery",
    "rabbitmq",
    "task queue",
    "broker"
  ],
  "skills": "./SKILL.md"
}
```

---

## 🔄 Workflow Completo

```
┌─────────────────────────────────────────────────────────────────┐
│                    CICLO DE APRENDIZADO                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. INÍCIO DA TAREFA                                            │
│     └─→ /advise "o que vou fazer"                              │
│         └─ Claude consulta skills e avisa armadilhas           │
│                                                                 │
│  2. IMPLEMENTAÇÃO                                               │
│     └─→ Trabalho normal (pode encontrar problemas)             │
│                                                                 │
│  3. FIM DA SESSÃO (se houve descobertas)                       │
│     └─→ /retrospective                                         │
│         └─ Claude documenta lições para o futuro               │
│                                                                 │
│  4. PRÓXIMA SESSÃO                                              │
│     └─→ /advise já conhece as lições anteriores                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 Métricas de Sucesso

Um skill é valioso quando:

1. **É referenciado**: `/advise` encontra e usa
2. **Evita repetição**: Alguém não cometeu o mesmo erro
3. **Está atualizado**: Informação ainda é válida
4. **É específico**: Triggers bem definidos

---

## 🔗 Referências

- [Sionic AI - Claude Code Skills](https://huggingface.co/blog/sionic-ai/claude-code-skills-training)
- [CLAUDE.md](../../../CLAUDE.md) - System Prompt principal
- [.claude/ROADMAP.md](../ROADMAP.md) - Evolução do sistema (Fases 1-3)
- [.agent-rules.md](../../../.agent-rules.md) - Regras backend
- [.design-system.md](../../../.design-system.md) - Regras frontend

---

**Última Atualização**: 2026-01-08
**Autor**: Marcelo Karval
**Assisted By**: Claude Sonnet 4 (claude-sonnet-4-20250514)
