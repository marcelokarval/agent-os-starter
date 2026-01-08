# 🗺️ Roadmap: Sistema de Auto-Learning

> **Última Atualização**: 2026-01-08
> **Autor**: Marcelo Karval
> **Assisted By**: Claude Sonnet 4 (claude-sonnet-4-20250514)

Este documento descreve a evolução planejada do sistema de memória coletiva (Skills).

---

## 📊 Visão Geral das Fases

```
┌─────────────────────────────────────────────────────────────────────┐
│                    EVOLUÇÃO DO AUTO-LEARNING                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  FASE 1 ✅                 FASE 2 🔜                FASE 3 🔮       │
│  ══════════               ══════════               ══════════       │
│  CLAUDE.md                + Hooks                  + MCP Server     │
│  Proativo                   Nativos                  Dedicado       │
│                                                                     │
│  Status: IMPLEMENTADO     Status: AGUARDANDO      Status: FUTURO   │
│  Data: 2026-01-08         Data: ~Q1 2026          Data: ~Q2 2026   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## ✅ Fase 1: CLAUDE.md Proativo (IMPLEMENTADO)

**Status**: ✅ Completo
**Data**: 2026-01-08
**Referência**: Artigo Sionic AI - https://huggingface.co/blog/sionic-ai/claude-code-skills-training

### O que foi implementado

| Componente | Arquivo | Função |
|------------|---------|--------|
| Comportamento Proativo | `CLAUDE.md` | Regras de auto-advise e auto-retrospective |
| Comando `/advise` | `.claude/commands/advise.md` | Consultar skills antes de tarefas |
| Comando `/retrospective` | `.claude/commands/retrospective.md` | Salvar lições após descobertas |
| Estrutura de Skills | `.claude/skills/` | Armazenamento da memória coletiva |
| Skill de Exemplo | `.claude/skills/devops/agent-os-setup/` | Template funcional |

### Como funciona

```
┌─────────────────────────────────────────────────────────────────┐
│  ANTES da tarefa:                                               │
│  - Claude detecta tipo de tarefa (config, bug, integração)      │
│  - Consulta .claude/skills/ por matches                         │
│  - Se encontrar, avisa armadilhas conhecidas                    │
│                                                                 │
│  DEPOIS da tarefa:                                              │
│  - Claude detecta padrões de descoberta                         │
│  - Se detectar, sugere criar skill                              │
│  - Usuário aprova → skill criado                                │
└─────────────────────────────────────────────────────────────────┘
```

### Limitações da Fase 1

- ❌ Depende do modelo "lembrar" as instruções
- ❌ Pode ser ignorado em contextos muito longos
- ❌ Não é 100% automático (sugestão, não ação)
- ❌ Sem persistência entre reinícios do contexto

---

## 🔜 Fase 2: Hooks Nativos (PLANEJADO)

**Status**: 🔜 Aguardando maturidade do Claude Code
**Data Estimada**: Q1 2026
**Dependência**: Claude Code hooks `Stop` e `PreToolUse` estáveis

### O que será implementado

```json
// .claude/settings.json (futuro)
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit|Bash",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Antes de executar, verifique .claude/skills/ por lições relevantes para esta operação."
          }
        ]
      }
    ],
    "Stop": [
      {
        "matcher": ".*",
        "hooks": [
          {
            "type": "prompt", 
            "prompt": "Analise esta sessão. Houve descobertas importantes? Se sim, sugira /retrospective."
          }
        ]
      }
    ]
  }
}
```

### Benefícios da Fase 2

| Benefício | Descrição |
|-----------|-----------|
| ✅ Automação real | Hooks são executados automaticamente |
| ✅ Não depende de memória | Sistema força a verificação |
| ✅ Fim de sessão | Hook `Stop` captura TODA sessão |
| ✅ Nativo | Usa infraestrutura do Claude Code |

### Pré-requisitos

- [ ] Claude Code v2.1+ com hooks `Stop` estáveis
- [ ] Documentação oficial de hooks completa
- [ ] Testes em ambiente de desenvolvimento

### Referências para Acompanhar

- [Claude Code Changelog](https://www.npmjs.com/package/@anthropic-ai/claude-code?activeTab=versions)
- [Piebald System Prompts](https://github.com/Piebald-AI/claude-code-system-prompts/blob/main/CHANGELOG.md)
- [Claude Code Docs](https://docs.anthropic.com/claude-code)

---

## 🔮 Fase 3: MCP Server Dedicado (FUTURO)

**Status**: 🔮 Planejamento inicial
**Data Estimada**: Q2 2026
**Dependência**: Fase 2 completa + necessidade comprovada

### Conceito

Criar um MCP Server `skills-memory` que:

```
┌─────────────────────────────────────────────────────────────────┐
│                    MCP SERVER: skills-memory                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Tools expostas:                                                │
│  ├── skills_search(query) → skills relevantes                  │
│  ├── skills_create(data) → cria novo skill                     │
│  ├── skills_suggest() → analisa contexto e sugere              │
│  └── skills_stats() → métricas de uso                          │
│                                                                 │
│  Recursos:                                                      │
│  ├── Estado persistente (SQLite/JSON)                          │
│  ├── Analytics de skills mais usados                           │
│  ├── Auto-discovery de padrões                                 │
│  └── Cross-session learning                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Arquitetura Proposta

```
~/.mcp.json
{
  "mcpServers": {
    "skills-memory": {
      "command": "npx",
      "args": ["-y", "@prop4you/skills-memory-mcp"],
      "env": {
        "SKILLS_PATH": "/path/to/.claude/skills"
      }
    }
  }
}
```

### Benefícios da Fase 3

| Benefício | Descrição |
|-----------|-----------|
| ✅ Estado persistente | Dados sobrevivem entre sessões |
| ✅ Analytics | Saber quais skills são mais úteis |
| ✅ Auto-discovery | Detectar padrões automaticamente |
| ✅ Cross-project | Compartilhar skills entre projetos |
| ✅ Versionamento | Skills com histórico de mudanças |

### Pré-requisitos

- [ ] Fase 2 implementada e validada
- [ ] Demanda comprovada por funcionalidades avançadas
- [ ] Recursos para desenvolver e manter MCP server

---

## 📋 Checklist de Evolução

### Fase 1 → Fase 2

- [ ] Monitorar releases do Claude Code para hooks `Stop`
- [ ] Testar hooks em branch separado quando disponível
- [ ] Documentar configuração de hooks
- [ ] Migrar regras do CLAUDE.md para hooks
- [ ] Manter CLAUDE.md como fallback

### Fase 2 → Fase 3

- [ ] Avaliar se hooks são suficientes
- [ ] Identificar gaps que MCP resolveria
- [ ] Prototipar MCP server
- [ ] Testar em projeto piloto
- [ ] Documentar e publicar se útil

---

## 🔗 Referências

### Inspiração

- [Sionic AI - Claude Code Skills](https://huggingface.co/blog/sionic-ai/claude-code-skills-training)
- [Piebald AI - System Prompts](https://github.com/Piebald-AI/claude-code-system-prompts)
- [OpenSpec - Fission AI](https://github.com/Fission-AI/OpenSpec)

### Documentação Interna

- [CLAUDE.md](../CLAUDE.md) - System Prompt com comportamento proativo
- [.claude/skills/README.md](skills/README.md) - Documentação do sistema de skills
- [.claude/commands/advise.md](commands/advise.md) - Comando /advise
- [.claude/commands/retrospective.md](commands/retrospective.md) - Comando /retrospective

### Monitorar

- [Claude Code npm](https://www.npmjs.com/package/@anthropic-ai/claude-code) - Releases
- [Claude Code Docs](https://docs.anthropic.com/claude-code) - Features oficiais
- [MCP Specification](https://modelcontextprotocol.io/) - Padrão MCP

---

## 📝 Histórico de Decisões

| Data | Decisão | Motivo |
|------|---------|--------|
| 2026-01-08 | Começar com CLAUDE.md proativo | Funciona imediatamente, padrão da indústria (Sionic) |
| 2026-01-08 | Adiar hooks para Fase 2 | Hook `Stop` ainda em desenvolvimento no Claude Code |
| 2026-01-08 | MCP Server como Fase 3 | Complexidade alta, benefício incerto até validar Fases 1-2 |

---

## 🎯 Métricas de Sucesso

### Fase 1
- [ ] Skills sendo criados organicamente
- [ ] `/advise` encontrando skills relevantes
- [ ] Redução de tempo em problemas recorrentes

### Fase 2
- [ ] Hooks funcionando sem intervenção
- [ ] 100% das sessões avaliadas para retrospective
- [ ] Redução de "esqueci de criar skill"

### Fase 3
- [ ] Analytics mostrando skills mais úteis
- [ ] Cross-project sharing funcionando
- [ ] Comunidade usando/contribuindo

---

**Próxima Revisão**: 2026-02-08 (ou quando Claude Code lançar hooks `Stop` estáveis)
