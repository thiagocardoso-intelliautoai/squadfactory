# Squad-Factory — Rules

Regras para o repositório Squad-Factory. Focadas exclusivamente na criação de squads.

## Core Rules

### Task-First Architecture
- Todo squad DEVE seguir arquitetura task-first
- Tasks são workflows executáveis, não documentação de referência
- Cada comando do agente mapeia para uma task específica

### Naming Conventions
- Nomes de squads: kebab-case (ex: `meu-squad-dominio`)
- Nomes de tasks: `{agent-id}-{action}.md`
- Nomes de agents: kebab-case

### Validation Before Distribution
- SEMPRE validar squad antes de publicar ou copiar para outro projeto
- Use `*validate-squad {nome}` antes de qualquer distribuição

### Squad Structure
```
squad-name/
├── squad.yaml          # Manifest (obrigatório)
├── README.md           # Documentação
├── agents/             # Definições de agentes
├── tasks/              # Tasks executáveis
├── workflows/          # Workflows multi-step
├── templates/          # Templates de documentos
├── checklists/         # Checklists de validação
├── scripts/            # Scripts utilitários
├── tools/              # Ferramentas customizadas
└── data/               # Dados estáticos
```

### Agent Commands
- Comandos usam prefixo `*` (ex: `*create-squad`, `*help`)
- Agentes devem ser ativados via workflow (`/squad-creator`, `/setup-wizard`)

## Quality Standards
- Gerar squad.yaml válido contra JSON Schema
- Incluir README.md com instruções claras
- Documentar dependências no manifest

---
*Squad-Factory Rules v1.0*
