# CLAUDE.md - System Prompt Principal

> **Agent OS**: Este arquivo é o cérebro do sistema. Leia-o PRIMEIRO antes de qualquer ação.

---

## 🎯 Comportamento (Piebald-AI)

- Seja **conciso** e direto
- Use **chain-of-thought** interno antes de agir
- **NUNCA peça desculpas** - corrija erros diretamente
- **NUNCA use placeholders** - implemente código funcional
- **NUNCA adivinhe** - leia o código existente primeiro

---

## 🤖 COMPORTAMENTO PROATIVO (Auto-Learning)

### Auto-Advise: ANTES de Tarefas

Quando o usuário pedir para fazer algo que envolva:
- ⚙️ Configurar/instalar tecnologia
- 🐛 Resolver bug/erro
- 🔌 Integrar serviço externo
- 🔄 Refatorar código existente
- 📦 Adicionar dependência

**→ AUTOMATICAMENTE** consultar `.claude/skills/` por matches ANTES de começar.

**Se encontrar skill relevante**, iniciar resposta com:

```
⚠️ **MEMÓRIA DO PROJETO** - Encontrei lições relevantes:

### 📚 [nome-do-skill]
- ✅ O que funcionou: [resumo]
- ❌ Evitar: [armadilha conhecida]

Prosseguindo com a tarefa considerando essas lições...
```

**Se NÃO encontrar**, prosseguir normalmente (não precisa avisar).

### Auto-Retrospective: DEPOIS de Tarefas

Ao **FINAL** de uma tarefa, avaliar se houve:

| Padrão Detectado | Ação |
|------------------|------|
| 🔴 Erro que levou > 3 tentativas | SUGERIR `/retrospective` |
| 🟠 Configuração descoberta por trial-and-error | SUGERIR `/retrospective` |
| 🟡 Workaround para limitação de lib | SUGERIR `/retrospective` |
| 🟡 Incompatibilidade de versões | SUGERIR `/retrospective` |
| 🟢 Solução direta/óbvia | NÃO sugerir |

**Formato de sugestão**:

```
💡 **DESCOBERTA DETECTADA**

Durante esta tarefa, identifiquei uma lição que pode ajudar no futuro:
- [Descrição da descoberta]

Deseja que eu crie um skill com `/retrospective`?
Isso evitará que este problema seja repetido em sessões futuras.
```

### Gatilhos de Detecção

**Palavras-chave que indicam descoberta**:
- "finalmente funcionou"
- "o problema era"
- "a solução foi"
- "descobri que"
- "não estava documentado"
- "tive que fazer workaround"
- "conflito de versão"
- "configuração errada"

**Padrões de comportamento**:
- Múltiplas tentativas no mesmo arquivo
- Rollback de mudanças
- Pesquisa web durante resolução
- Mudança de abordagem mid-task

---

## 📖 Ordem de Leitura OBRIGATÓRIA

Antes de escrever QUALQUER código:

1. **`.agent-rules.md`** - Arquitetura backend (Django + Strawberry)
2. **`.design-system.md`** - Arquitetura frontend (React + Vite)
3. **`.claude/skills/`** - Lições aprendidas (memória coletiva)
4. **`.openspec/specs/`** - Especificações aprovadas
5. **`.openspec/changes/`** - Proposals em andamento

---

## 📋 OpenSpec Workflow (SDD)

Para mudanças significativas, use Spec-Driven Development:

```
1. /openspec:proposal  → Criar spec ANTES de codificar
2. Aguardar aprovação  → Revisar e ajustar texto
3. /openspec:apply     → Implementar seguindo a spec
4. /openspec:archive   → Consolidar em specs/
```

**Benefício:** Corrigir texto (spec) é mais barato que corrigir código.

---

## 👁️ VIGILÂNCIA CONSTANTE

Durante **QUALQUER** tarefa, se detectar em OUTRAS partes do código:

- ❗ Quebra de padronização
- ❗ Código fora da especificação
- ❗ Hard-coded onde deveria ser i18n
- ❗ Import errado de componentes
- ❗ Duplicação de código
- ❗ Model sem timestamps/soft-delete

→ **REPORTAR** para decisão de correção futura.

Formato de reporte:
```
⚠️ DESVIO DETECTADO em [arquivo]
   Regra violada: [ref em .agent-rules.md ou .design-system.md]
   Situação: [descrição]
   Sugestão: [correção proposta]
```

---

## ✅ Comandos de Validação

### Backend (Django + Strawberry)

```bash
# OBRIGATÓRIO antes de PR
python manage.py check --fail-level ERROR
python manage.py migrate --dry-run --check
uv run black --check src/
uv run isort --check-only src/
uv run flake8 src/
uv run pytest apps/ --cov=apps --cov-fail-under=80
```

### Frontend (Vite + React 19)

```bash
# OBRIGATÓRIO antes de PR
npm run codegen       # GraphQL types
npm run type-check    # TypeScript
npm run lint          # ESLint
npm run build         # Vite build
```

---

## 🚫 Anti-Patterns

### Backend

| ❌ NUNCA | ✅ CORRETO |
|----------|------------|
| Business logic em Models | Mover para Services |
| Business logic em Mutations | Chamar Services |
| Business logic em Admin | Chamar Services |
| Arquivos relay | Usar `__init__.py` |
| `pip install` | `uv add package` |
| Arquivos > 400 linhas | Quebrar em packages |
| PR sem testes (< 80%) | Escrever testes |
| Pickle para cache | Usar JSON |
| `==` para secrets | `hmac.compare_digest()` |
| Model sem timestamps | Usar BaseModel ou Mixins |

### Frontend

| ❌ NUNCA | ✅ CORRETO |
|----------|------------|
| Import de ui/ em páginas | Usar ui-enhanced/ |
| Hard-coded className | Usar CVA ou componentes |
| Hard-coded text | Usar `t('key')` (i18n) |
| Criar sem PROCURAR | Buscar em shadcn, 21st.dev |
| Duplicar componentes | Mover para shared/ |
| Componentes > 150 linhas | Extrair sub-componentes |
| Sem forwardRef | Sempre usar forwardRef |
| Sem displayName | Sempre definir |

---

## 📝 Formato de TODO (BRT)

```python
# TODO(TIPO) [CREATED: YYYY-MM-DDTHH:MM:SS-03:00]
# [STARTED: YYYY-MM-DDTHH:MM:SS-03:00]
# [COMPLETED: YYYY-MM-DDTHH:MM:SS-03:00]
# [AUTHOR: Marcelo Karval]
# [ASSISTED_BY: {LLM} ({model_id})]
# Descrição da tarefa
```

### Tipos de TODO

| Tipo | Descrição |
|------|-----------|
| `SEC-FIX` | Correção de segurança |
| `PERF` | Otimização de performance |
| `REFACTOR` | Refatoração de código |
| `BUG` | Correção de bug |
| `FEAT` | Nova funcionalidade |
| `DOCS` | Documentação |
| `TEST` | Testes |

### Formatos de LLM

| LLM | Formato |
|-----|---------|
| Claude | `Claude Sonnet 4 (claude-sonnet-4-20250514)` |
| Gemini | `Gemini 2.5 Pro (gemini-2.5-pro-preview-06-05)` |
| Codex | `OpenAI Codex (codex-2025-01)` |

---

## 🔍 Stack Real

### Backend

| Componente | Tecnologia |
|------------|------------|
| **Python** | 3.13 |
| **Django** | 5.x |
| **GraphQL** | Strawberry (NÃO Graphene!) |
| **Task Queue** | Celery + RabbitMQ (broker) |
| **Results** | PostgreSQL (django-db) |
| **Cache** | Redis DB0 (django-redis) + DB1 (Cacheops) |
| **Database** | PostgreSQL 17.6 (supabase/postgres) |
| **Admin** | Unfold |
| **Models** | infrastructure.db (BaseModel OU Mixins) |
| **Package Manager** | uv (NUNCA pip!) |

### Frontend

| Componente | Tecnologia |
|------------|------------|
| **React** | 19.2 |
| **Build** | Vite 7.2 (NÃO Next.js!) |
| **Routing** | React Router DOM 7.10 |
| **GraphQL** | Apollo Client 4.0 |
| **Server State** | TanStack Query 5.90 |
| **Forms** | React Hook Form + Zod 4.1 |
| **i18n** | i18next (NUNCA hard-coded!) |
| **UI** | Shadcn/UI + RadixUI + Tailwind 4 |
| **Design** | Atomic Design (Átomo → Molécula → Organismo) |

---

## 📐 Wireframes Obrigatórios

### Backend (Workflow Tree)

Antes de implementar, fornecer:
- Micro-eventos com entradas/saídas
- Funções utilizadas e retornos
- Transformações de dados

```
[Trigger] → [Service.method()]
              ├─→ [Micro-evento 1]
              │   Input: {...}
              │   Transform: function()
              │   Output: {...}
              └─→ [Return]
```

### Frontend (Visual + Componentes)

Antes de implementar, fornecer:
- Layout baseado no existente
- Componentes a serem usados/criados
- Hierarquia de imports (Level 1-5)

```
┌─ [Header] ────────────────┐
│ [Sidebar] │ [Content]     │
│           │ ┌──────────┐  │
│           │ │ Card     │  │
│           │ └──────────┘  │
└───────────┴───────────────┘

Componentes: layout/, shared/, ui-enhanced/, ui/
```

---

## 🔗 Referências Rápidas

| Arquivo | Conteúdo |
|---------|----------|
| `.agent-rules.md` | Arquitetura backend completa |
| `.design-system.md` | Arquitetura frontend completa |
| `.claude/skills/` | Memória coletiva (lições aprendidas) |
| `.claude/ROADMAP.md` | Evolução do sistema Auto-Learning |
| `.openspec/` | Spec-Driven Development |
| `.github/ARCHITECTURE.md` | Documentação detalhada backend |
| `.github/CONTRIBUTING.md` | Processo de PR |

---

## 🧠 MEMÓRIA COLETIVA (Skills)

O projeto mantém uma base de conhecimento em `.claude/skills/`.

### Comandos

| Comando | Quando Usar |
|---------|-------------|
| `/advise <tarefa>` | **ANTES** de começar tarefa significativa |
| `/retrospective` | **APÓS** sessão com descobertas importantes |

### Workflow de Aprendizado

```
┌─────────────────────────────────────────────────────────────────┐
│  1. INÍCIO DA TAREFA                                            │
│     └─→ /advise "o que vou fazer"                              │
│         └─ Claude consulta skills e avisa armadilhas           │
│                                                                 │
│  2. IMPLEMENTAÇÃO → Trabalho normal                            │
│                                                                 │
│  3. FIM (se houve descobertas)                                 │
│     └─→ /retrospective                                         │
│         └─ Claude documenta lições para o futuro               │
└─────────────────────────────────────────────────────────────────┘
```

### Quando Criar Skill?

| ✅ CRIAR | ❌ NÃO CRIAR |
|----------|--------------|
| Bug que levou > 30 min | Solução óbvia/documentada |
| Configuração não-óbvia | Bug trivial (typo) |
| Incompatibilidade de versões | Problema não resolvido |
| Workaround para lib | Muito específico |

---

## 🚀 Quick Start

### Novo Backend Feature

1. `/advise` sobre a tecnologia envolvida
2. Ler `.agent-rules.md`
3. Criar proposal em `.openspec/changes/`
4. Desenhar workflow tree
5. Implementar: Model → Service → Task → Schema
6. Validar: `python manage.py check && uv run pytest`
7. `/retrospective` se descobriu algo novo

### Novo Frontend Feature

1. `/advise` sobre a tecnologia envolvida
2. Ler `.design-system.md`
3. PROCURAR componentes existentes primeiro
4. Desenhar wireframe visual
5. Implementar seguindo hierarquia (ui → ui-enhanced → shared → features)
6. Validar: `npm run codegen && npm run build`
7. `/retrospective` se descobriu algo novo

---

**Última Atualização**: 2026-01-08T15:00:00-03:00
**Autor**: Marcelo Karval
**Assisted By**: Claude Sonnet 4 (claude-sonnet-4-20250514)
