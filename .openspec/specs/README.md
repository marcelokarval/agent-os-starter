# Specs - Especificações Aprovadas

Este diretório contém as especificações que foram:
1. Propostas em `changes/`
2. Revisadas e aprovadas
3. Implementadas com sucesso
4. Arquivadas aqui como source of truth

## Organização

```
specs/
├── auth/                 # Autenticação e autorização
├── billing/              # Faturamento e pagamentos
├── lead-finder/          # Busca de leads
├── skip-trace/           # Skip tracing
└── ...                   # Outras features
```

Cada spec segue o formato:

```markdown
# [Feature Name]

## Resumo
Breve descrição da feature.

## Decisões Técnicas
- Escolha A: Motivo
- Escolha B: Motivo

## Arquivos Afetados
- `path/to/file.py`
- `path/to/component.tsx`

## Testes
- Descrição dos testes implementados

## Data de Implementação
YYYY-MM-DD
```
