# OpenSpec - Spec-Driven Development (SDD)

> **Baseado em:** [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)

## 🎯 Conceito

OpenSpec alinha humanos e assistentes de IA com desenvolvimento orientado por especificação.
**Concordamos no QUE construir ANTES de qualquer código ser escrito.**

## 📁 Estrutura

```
.openspec/
├── specs/          # Source of truth - Especificações APROVADAS
├── changes/        # Proposals em andamento (spec antes de código)
├── AGENTS.md       # Instruções automáticas para IAs (se gerado)
└── README.md       # Este arquivo
```

## 🔄 Workflow

### 1. Proposal (O Contrato)

Ao invés de pedir código diretamente, crie uma proposta:

```
/openspec:proposal Adicionar autenticação com Google
```

A IA cria um arquivo em `changes/[feature]/proposal.md` descrevendo:
- O que será feito
- Quais arquivos serão tocados
- Quais testes serão criados

### 2. Review & Approve

- Leia o Markdown da proposta
- Se errado, ajuste o TEXTO (não o código)
- Aprovar quando satisfeito

### 3. Apply (A Execução)

```
/openspec:apply [feature-name]
```

A IA implementa o código **estritamente seguindo o plano aprovado**.

### 4. Archive (A Memória)

```
/openspec:archive [feature-name]
```

A proposta aprovada é movida para `specs/` como documentação permanente.

## 📋 Comandos Disponíveis

| Comando | Descrição |
|---------|-----------|
| `/openspec:proposal` | Criar nova proposta de mudança |
| `/openspec:apply` | Implementar proposta aprovada |
| `/openspec:archive` | Arquivar e consolidar em specs/ |

## 💡 Benefícios

- **Reduz Tokens**: Spec é compacta, contexto não precisa ser repetido
- **Evita Loops de Erro**: Corrigir plano é mais barato que corrigir código
- **Documentação Automática**: `specs/` sempre atualizado

## 🔗 Referências

- [OpenSpec GitHub](https://github.com/Fission-AI/OpenSpec)
- [OpenSpec Documentation](https://openspec.dev/)

---
**Última Atualização**: 2025-01-08
**Autor**: Marcelo Karval (com auxílio de Claude)
