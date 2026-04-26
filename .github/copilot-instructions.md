# Repositório: Shell Script do Zero ao Profissional

## Contexto do Aluno
- **Nível em Shell Script**: Iniciante (usa o terminal mas não escreve scripts)
- **Objetivo**: Automatizar tarefas repetitivas e administrar sistemas Linux/macOS com Bash

## Estrutura do Curso

O curso é dividido em 6 módulos progressivos. Cada módulo possui **dois artefatos complementares**:

| Módulo | Tema | Notebook (interativo) | Script (referência) |
|--------|------|-----------------------|---------------------|
| 1 | Fundamentos | `notebooks/modulo_01_fundamentos.ipynb` | `scripts/modulo_01_fundamentos.sh` |
| 2 | Estruturas de Controle | `notebooks/modulo_02_controle.ipynb` | `scripts/modulo_02_controle.sh` |
| 3 | Funções | `notebooks/modulo_03_funcoes.ipynb` | `scripts/modulo_03_funcoes.sh` |
| 4 | Manipulação de Texto | `notebooks/modulo_04_texto.ipynb` | `scripts/modulo_04_texto.sh` |
| 5 | Automação e Sistema | `notebooks/modulo_05_automacao.ipynb` | `scripts/modulo_05_automacao.sh` |
| 6 | Shell Script Profissional | `notebooks/modulo_06_profissional.ipynb` | `scripts/modulo_06_profissional.sh` |

### Papel de cada artefato

- **Notebook (`.ipynb`)** — Aula interativa com o kernel **bash_kernel**. Células markdown com teoria intercaladas com células Bash executáveis. Cada tópico novo é appended ao notebook do módulo.
- **Script (`.sh`)** — Código de referência standalone. Executar com `bash scripts/<arquivo>.sh`.
- **Livro (`livro/`)** — Versão em Markdown gerada automaticamente a cada aula, com sumário em `livro/SUMARIO.md`.

## Convenções de Código

- **Shell**: Bash 4.0+ com shebang `#!/usr/bin/env bash`
- **Modo seguro**: Todo script começa com `set -euo pipefail`
- Scripts ficam em `scripts/`, notebooks em `notebooks/`
- Todo script deve ser executável com `bash scripts/<arquivo>.sh` sem argumentos obrigatórios

### Padrão de Comentários
Cada bloco de código deve ser precedido por um comentário explicando o **porquê**, não apenas o **o quê**:
```bash
# Usamos [[ ]] em vez de [ ] porque é mais robusto:
# suporta operadores && e || sem problemas com variáveis vazias.
if [[ "$resposta" == "sim" ]]; then
```

### Padrão de Seções nos Scripts
```bash
# ============================================================
# MÓDULO X — Nome do Módulo
# Shell Script do Zero ao Profissional
# ============================================================

# ------------------------------------------------------------
# 1. Título da Seção
# ------------------------------------------------------------
```

## Estilo de Ensino

Ao gerar qualquer conteúdo neste repositório, siga sempre esta sequência:
1. **Intuição** — Explique o conceito em linguagem simples: "para que serve no dia a dia de um sysadmin ou desenvolvedor?"
2. **Teoria** — Sintaxe e regras do Bash; diferenças entre `sh` e `bash` quando relevante
3. **Exemplo passo a passo** — Execute mentalmente o script linha a linha, mostrando o estado das variáveis
4. **Código Bash** — Implemente com comentários pedagógicos e `set -euo pipefail`
5. **Armadilha comum** — Mostre o erro clássico (aspas faltando, `[ ]` vs `[[ ]]`, etc.) e como evitar

## Diretrizes Gerais

- Sempre use `[[ ]]` para condicionais e `$(...)` para substituição de comandos (nunca backticks)
- Cite o **shellcheck** como ferramenta de validação
- Exemplos devem ser seguros: nunca demonstre `rm -rf` sem proteção explícita
- Conecte cada conceito a um caso de uso real: backup automatizado, deploy de aplicação, monitoramento
- Após cada tópico, inclua uma seção `# EXERCÍCIOS` com 3 a 5 desafios práticos
