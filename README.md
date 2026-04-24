# 🏗️ Squad-Factory

Repositório standalone para criação de squads AIOX. Abra este repo sempre que precisar criar um novo squad para **qualquer projeto**.

## Quick Start

1. Abra este repo no VS Code / Cursor com Antigravity
2. Execute `/setup-wizard` para configurar o projeto-alvo
3. Execute `/squad-creator` para criar squads

## Fluxo

```
/setup-wizard          → Configura workspace e projeto-alvo (4 perguntas)
/squad-creator         → Ativa o agente de criação de squads
  *create-squad nome   → Cria um novo squad
  *validate-squad nome → Valida um squad existente
  *design-squad        → Design guiado a partir de docs
  *analyze-squad nome  → Analisa estrutura de um squad
  *extend-squad nome   → Adiciona componentes a um squad
  *list-squads         → Lista squads criados
```

## Estrutura

```
Squad-Factory/
├── .agents/workflows/      ← Triggers dos agentes
├── .antigravity/           ← Config do Antigravity + agentes
├── core/
│   ├── tasks/              ← Tasks executáveis
│   ├── scripts/squad/      ← Engine de geração/validação
│   └── schemas/            ← JSON Schemas
├── output/                 ← Squads criados aqui
└── package.json
```

## Setup

```bash
npm install
```

## Dependências

- Node.js 18+
- Antigravity (extensão VS Code)
