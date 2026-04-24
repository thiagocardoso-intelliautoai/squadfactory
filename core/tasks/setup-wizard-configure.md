---
task: Configure Workspace
responsavel: "@setup-wizard"
responsavel_type: agent
atomic_layer: task
Entrada: |
  - project_name: Nome do projeto-alvo (obrigatório)
  - workspace_path: Caminho do projeto-alvo (obrigatório)
  - output_path: Onde salvar squads (opcional, default: ./output/)
  - extra_rules: Regras adicionais (opcional)
Saida: |
  - config_updated: antigravity.json atualizado
  - rules_updated: rules.md atualizado (se regras extras)
  - summary: Resumo da configuração
Checklist:
  - "[ ] Perguntar nome do projeto"
  - "[ ] Perguntar diretório do projeto-alvo"
  - "[ ] Perguntar onde salvar squads"
  - "[ ] Perguntar regras adicionais"
  - "[ ] Validar que diretório existe"
  - "[ ] Atualizar antigravity.json"
  - "[ ] Atualizar rules.md (se necessário)"
  - "[ ] Exibir resumo"
---

# *configure

Configura o workspace do Squad-Factory para apontar para um projeto-alvo.

## Fluxo

```
1. Perguntar nome do projeto
   └── Validar: não vazio, sem espaços especiais

2. Perguntar diretório do projeto-alvo
   ├── Validar: path existe no filesystem
   └── Se não existe → perguntar se quer criar

3. Perguntar onde salvar squads criados
   ├── Default: ./output/
   └── Alternativa: path dentro do projeto-alvo (ex: C:\projeto\squads)

4. Perguntar regras adicionais (opcional)
   ├── Se fornecidas → append em .antigravity/rules.md
   └── Se Enter → manter rules atual

5. Atualizar .antigravity/antigravity.json
   ├── project → nome informado
   ├── workspace → path informado
   └── paths.output → output path informado

6. Exibir resumo com ✅
```

## Implementação

O agente deve:
1. Ler o arquivo `.antigravity/antigravity.json` atual
2. Fazer as 4 perguntas sequencialmente ao usuário
3. Validar os inputs
4. Escrever o JSON atualizado de volta
5. Se regras extras foram fornecidas, fazer append no `.antigravity/rules.md`
6. Mostrar resumo formatado

### Formato de atualização do antigravity.json

```json
{
    "version": "1.0",
    "project": "<RESPOSTA_1>",
    "workspace": "<RESPOSTA_2>",
    "agents": {
        "enabled": true,
        "directory": ".antigravity\\agents",
        "default": "squad-creator"
    },
    "rules": {
        "enabled": true,
        "file": ".antigravity\\rules.md"
    },
    "features": {
        "agentActivation": true,
        "workflowAutomation": true
    },
    "paths": {
        "tasks": "core/tasks",
        "scripts": "core/scripts",
        "schemas": "core/schemas",
        "output": "<RESPOSTA_3>"
    }
}
```

## Output de Sucesso

```
✅ Configuração salva!

📋 Project: <nome>
📁 Workspace: <path>
📦 Output: <output_path>
📜 Rules: <atualizado | sem alterações>

💡 Agora use /squad-creator para criar seus squads!
```
