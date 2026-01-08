# advise - Consultar Memória Coletiva

Consulta skills existentes antes de começar uma tarefa para evitar armadilhas conhecidas.

## Quando Usar

- **ANTES** de começar qualquer tarefa significativa
- Quando for trabalhar com tecnologia que já teve problemas documentados
- Para onboarding em área desconhecida do projeto
- Quando lembrar vagamente "isso já deu problema antes"

## Argumentos

- `<tarefa>` (obrigatório): Descrição do que vai fazer

## O Que Fazer

### 1. Entender o Contexto

Analisar a descrição da tarefa para extrair:
- Tecnologias envolvidas (celery, react, stripe, etc.)
- Tipo de operação (configurar, integrar, migrar, etc.)
- Domínio (backend, frontend, devops, etc.)

### 2. Buscar Skills Relevantes

Procurar em `.claude/skills/` por matches em:

```
1. plugin.json → triggers[]
2. SKILL.md → frontmatter.tags[]
3. SKILL.md → frontmatter.description
4. SKILL.md → conteúdo (fallback)
```

**Ordem de prioridade**:
1. Match exato em triggers (ex: "celery" → skill com trigger "celery")
2. Match em tags
3. Match semântico na description
4. Match no conteúdo

### 3. Ranquear por Relevância

Para cada skill encontrado, calcular relevância:
- +3 pontos: match em trigger
- +2 pontos: match em tag
- +1 ponto: match em description/conteúdo
- +1 ponto: skill recente (< 30 dias)

### 4. Apresentar Resultados

#### Se encontrou skills relevantes:

```markdown
⚠️ **MEMÓRIA DO PROJETO** - Encontrei X skill(s) relevante(s):

---

### 📚 [nome-do-skill-1] (relevância: alta)
**Categoria**: backend | **Data**: 2026-01-08

**Resumo**: [primeira frase da description]

**Lições principais**:
- ✅ [O que funcionou - item mais importante]
- ❌ [O que NÃO fazer - item mais importante]

**Triggers**: `celery`, `rabbitmq`, `heartbeat`

---

### 📚 [nome-do-skill-2] (relevância: média)
...

---

💡 **Recomendação**: Antes de prosseguir, revise especialmente:
- [Ponto crítico do skill mais relevante]

Deseja ver o conteúdo completo de algum skill? Digite o nome.
```

#### Se NÃO encontrou skills:

```markdown
✅ **MEMÓRIA DO PROJETO** - Nenhum skill encontrado para esta tarefa.

Tecnologias detectadas: [lista]
Categorias buscadas: [lista]

Isso pode significar:
1. Área ainda não documentada no projeto
2. Nunca tivemos problemas significativos com isso
3. Os triggers não cobrem este caso

Prossiga normalmente. Se encontrar algo interessante,
use `/retrospective` ao final da sessão.
```

### 5. Oferecer Detalhes (se solicitado)

Se o usuário pedir mais detalhes de um skill:

```markdown
## 📖 [nome-do-skill] - Conteúdo Completo

[Renderizar SKILL.md completo]

---

**Arquivo**: `.claude/skills/[categoria]/[nome]/SKILL.md`
```

## Exemplo de Uso

```bash
# Consulta genérica
/advise configurar celery com rabbitmq

# Consulta específica
/advise resolver erro "Connection reset by peer" no celery

# Consulta de frontend
/advise criar componente de tabela com paginação virtual

# Consulta de integração
/advise implementar webhook do stripe
```

## Formato de Resposta Completo

```markdown
⚠️ **MEMÓRIA DO PROJETO** - Encontrei 2 skill(s) relevante(s):

---

### 📚 celery-rabbitmq-gotchas (relevância: ⭐⭐⭐ alta)
**Categoria**: backend | **Autor**: Marcelo Karval | **Data**: 2026-01-08

**Resumo**: Problemas comuns com Celery + RabbitMQ. Use quando tasks não executam,
erros de conexão com broker, ou retry infinito.

**✅ O que funcionou**:
- Usar `django-db` como result backend (não Redis)
- Configurar `broker_heartbeat=120` mínimo
- Implementar idempotência antes de `acks_late=True`

**❌ Armadilhas conhecidas**:
| Tentativa | Resultado | Evitar |
|-----------|-----------|--------|
| Redis como result backend | Resultados perdidos após TTL | Usar django-db |
| acks_late sem idempotência | Tasks duplicadas | Sempre idempotente |

**🔧 Erros comuns cobertos**:
- `Connection reset by peer`
- `CONNECTION_FORCED - broker forced connection closure`

**Triggers**: `celery`, `rabbitmq`, `heartbeat`, `Connection reset`

---

### 📚 django-async-tasks (relevância: ⭐⭐ média)
**Categoria**: backend | **Data**: 2026-01-05

**Resumo**: Padrões para tasks assíncronas no Django.

**Lições principais**:
- ✅ Sempre usar `@shared_task` (não `@task`)
- ❌ Nunca passar objetos ORM como argumento (passar IDs)

---

💡 **AÇÃO RECOMENDADA**:

Baseado nos skills encontrados, antes de configurar Celery:

1. ⚠️ Definir `CELERY_BROKER_HEARTBEAT = 120` no settings
2. ⚠️ Usar `django-db` para result backend, NÃO Redis
3. ⚠️ Implementar idempotência em todas as tasks

Deseja ver o conteúdo completo de algum skill?
```

## Integração com Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW RECOMENDADO                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Usuário: "Vou configurar Celery"                           │
│     └─→ /advise configurar celery                              │
│                                                                 │
│  2. Claude consulta .claude/skills/                            │
│     └─→ Encontra celery-rabbitmq-gotchas                       │
│                                                                 │
│  3. Claude avisa armadilhas ANTES de começar                   │
│     └─→ "Use heartbeat=120, evite Redis para results"          │
│                                                                 │
│  4. Usuário implementa JÁ SABENDO das armadilhas               │
│     └─→ Economiza tempo, evita erros                           │
│                                                                 │
│  5. Se descobrir algo novo → /retrospective                    │
│     └─→ Alimenta o ciclo para próximas sessões                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Anti-Patterns

❌ **NÃO fazer**:
- Ignorar skills encontrados e prosseguir
- Criar skill durante /advise (isso é para /retrospective)
- Buscar com termos muito genéricos ("fazer coisa")

✅ **FAZER**:
- Ser específico na descrição da tarefa
- Ler as armadilhas ANTES de começar
- Perguntar detalhes se skill parecer relevante
