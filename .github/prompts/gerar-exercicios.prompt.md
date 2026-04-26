---
mode: 'agent'
description: 'Gera exercícios práticos para um tópico ou módulo do curso de Shell Script.'
---

# Prompt: Gerar Exercícios de Shell Script

**Módulo**: ${input:modulo:Número do módulo (ex: 4)}
**Tópico**: ${input:topico:Tópico específico (ex: grep e sed)}
**Nível**: ${input:nivel:Nível dos exercícios — iniciante / intermediário / avançado}

## O que fazer

1. Leia o notebook `notebooks/modulo_0${input:modulo}_*.ipynb` para entender o que foi ensinado
2. Gere **5 exercícios** progressivos para o tópico indicado

### Formato de cada exercício

```markdown
## Exercício <N> — <Título>

**Conceito**: <Qual habilidade de Shell Script este exercício treina>
**Dificuldade**: ⭐ / ⭐⭐ / ⭐⭐⭐

### Enunciado
<Descrição clara do problema. Use contextos reais: logs de servidor, arquivos CSV, deploys.>

### Código inicial
```bash
#!/usr/bin/env bash
set -euo pipefail
# TODO: implemente a solução abaixo
```

### Dica
> <Uma dica que ajuda sem entregar a resposta. Mencione o shellcheck se aplicável.>

### Solução comentada
```bash
#!/usr/bin/env bash
set -euo pipefail
# <solução completa com comentários>
```
```

## Nível de dificuldade

- **Iniciante** (⭐): Um único comando ou estrutura de controle simples
- **Intermediário** (⭐⭐): Combinam pipes, funções e redirecionamentos
- **Avançado** (⭐⭐⭐): Scripts completos com tratamento de erros e boas práticas

## Regras

- Todo código deve funcionar com `bash 4.0+`
- Use sempre `[[ ]]` para condicionais e `$(...)` para substituição
- Inclua ao menos 1 exercício com parsing de arquivo de texto (CSV, log)
- Scripts completos devem ter `#!/usr/bin/env bash` e `set -euo pipefail`
