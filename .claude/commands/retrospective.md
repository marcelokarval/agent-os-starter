# retrospective - Salvar Lições da Sessão

Analisa a sessão atual e extrai lições aprendidas para a memória coletiva.

## Quando Usar

- Ao **FIM** de uma sessão onde houve descobertas importantes
- Após resolver bug que levou > 30 minutos
- Quando encontrou configuração não-óbvia
- Após descobrir incompatibilidade de versões
- Quando criou workaround para limitação de lib

## Argumentos

- `[categoria]` (opcional): `backend` | `frontend` | `devops` | `integrations`
- `[nome]` (opcional): Nome descritivo do skill (kebab-case)

Se não fornecidos, serão inferidos da sessão.

## O Que Fazer

### 1. Analisar a Sessão Atual

Revisar toda a conversa e identificar:
- Bugs/problemas resolvidos
- Configurações que funcionaram
- **Tentativas que FALHARAM** (mais importante!)
- Descobertas não-óbvias
- Workarounds implementados

### 2. Decidir se Vale um Skill

Perguntar ao usuário se necessário:

```
Identifiquei as seguintes descobertas nesta sessão:

1. [Descoberta 1] - Bug de conexão Celery resolvido com heartbeat
2. [Descoberta 2] - ...

Qual(is) deseja documentar como Skill?
```

### 3. Criar Estrutura do Skill

```bash
.claude/skills/[categoria]/[nome-do-skill]/
├── SKILL.md
└── plugin.json
```

### 4. Gerar SKILL.md

Usar este template EXATO:

```markdown
---
name: [nome-kebab-case]
description: |
  [Descrição clara de QUANDO usar este skill]
  Use quando:
  (1) [Situação 1]
  (2) [Situação 2]
  (3) [Situação 3]
author: Marcelo Karval
assisted_by: [LLM atual] ([model_id])
date: [YYYY-MM-DD]
tags: [tag1, tag2, tag3]
---

# [Nome do Skill] - Lições Aprendidas

## Contexto

| Item | Detalhe |
|------|---------|
| **Data** | [YYYY-MM-DD] |
| **Projeto** | Prop4You |
| **Stack** | [tecnologias envolvidas] |

---

## ✅ O Que Funcionou

### [Solução 1]

```[linguagem]
[código/configuração que funcionou]
```

**Por que funciona**: [explicação]

### [Solução 2]

...

---

## ❌ Tentativas que Falharam (IMPORTANTE!)

| Tentativa | Por que Falhou | Lição Aprendida |
|-----------|----------------|-----------------|
| [O que tentou] | [Por que não funcionou] | [O que fazer em vez disso] |
| ... | ... | ... |

---

## 🔧 Troubleshooting

### Erro: "[mensagem de erro]"

```
[stack trace ou log relevante]
```

**Causa**: [explicação]

**Solução**:
```[linguagem]
[código/comando que resolve]
```

---

## 📚 Referências

- [Link para doc oficial se houver]
- [Issue do GitHub se relevante]
```

### 5. Gerar plugin.json

```json
{
  "name": "[nome-kebab-case]",
  "version": "1.0.0",
  "description": "[Mesma description do frontmatter, em uma linha]",
  "author": {
    "name": "Marcelo Karval",
    "assisted_by": "[LLM] ([model_id])"
  },
  "triggers": [
    "[palavra-chave-1]",
    "[palavra-chave-2]",
    "[erro-comum]",
    "[tecnologia]"
  ],
  "skills": "./SKILL.md"
}
```

**IMPORTANTE sobre triggers**:
- Incluir nomes de tecnologias (celery, rabbitmq, react)
- Incluir mensagens de erro comuns
- Incluir sintomas do problema
- Ser ESPECÍFICO, não genérico

### 6. Confirmar com Usuário

Mostrar preview do skill gerado e perguntar:

```
📝 Skill criado: .claude/skills/[categoria]/[nome]/

Preview do SKILL.md:
[mostrar resumo]

Triggers configurados:
- [trigger1]
- [trigger2]

Deseja:
1. ✅ Salvar e commitar
2. ✏️ Editar antes de salvar
3. ❌ Cancelar
```

### 7. Salvar e Commitar (se autorizado)

```bash
git add .claude/skills/[categoria]/[nome]/
git commit -m "skill([categoria]): add [nome]

- [resumo da lição principal]
- Triggers: [lista de triggers]

Co-Authored-By: [LLM] <noreply@anthropic.com>"
```

## Exemplo de Uso

```bash
# Inferir categoria e nome
/retrospective

# Especificar categoria
/retrospective backend

# Especificar tudo
/retrospective backend celery-heartbeat-config
```

## Saída Esperada

```
🔍 Analisando sessão atual...

📋 Descobertas identificadas:
1. ✅ Resolvido: Celery tasks não executavam por heartbeat incorreto
2. ✅ Descoberto: django-db é melhor que Redis para result backend

💾 Criando skill: celery-rabbitmq-gotchas

📁 Arquivos criados:
   .claude/skills/backend/celery-rabbitmq-gotchas/SKILL.md
   .claude/skills/backend/celery-rabbitmq-gotchas/plugin.json

🎯 Triggers configurados:
   - celery
   - rabbitmq
   - heartbeat
   - "Connection reset by peer"
   - tasks não executam

✅ Skill salvo com sucesso!

Próxima vez que alguém usar /advise sobre Celery,
esta lição será automaticamente consultada.
```

## Anti-Patterns

❌ **NÃO criar skill para**:
- Solução óbvia documentada oficialmente
- Bug trivial (typo, import errado)
- Problema ainda não 100% resolvido
- Conhecimento muito específico do contexto atual

❌ **NÃO usar triggers genéricos**:
- ❌ `["backend", "error", "bug"]`
- ✅ `["celery", "rabbitmq", "Connection reset", "heartbeat"]`
