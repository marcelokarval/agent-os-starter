# Changes - Proposals em Andamento

Este diretório contém proposals de mudanças que estão sendo:
1. Especificadas
2. Revisadas
3. Aguardando aprovação

## Estrutura de uma Proposal

```
changes/
└── [feature-name]/
    ├── proposal.md       # Especificação da mudança
    ├── tasks.md          # Tarefas detalhadas (opcional)
    └── notes.md          # Notas de revisão (opcional)
```

## Ciclo de Vida

```
1. DRAFT     → Proposal sendo escrita
2. REVIEW    → Aguardando revisão humana
3. APPROVED  → Pronta para implementação
4. APPLYING  → Sendo implementada
5. ARCHIVED  → Movida para specs/
```

## Template de Proposal

```markdown
# Proposal: [Nome da Feature]

**Status**: DRAFT | REVIEW | APPROVED
**Data**: YYYY-MM-DD
**Autor**: Nome

## 🎯 Problema
O que estamos resolvendo?

## ✅ Solução Proposta
Como vamos resolver?

## 📁 Arquivos Afetados
- `backend/src/...`
- `frontend-react/src/...`

## 🧪 Testes
- [ ] Teste unitário X
- [ ] Teste de integração Y

## 📋 Checklist de Implementação
- [ ] Criar model
- [ ] Criar service
- [ ] Criar mutation
- [ ] Atualizar frontend

## ❓ Questões Abertas
- Questão 1?
- Questão 2?
```
