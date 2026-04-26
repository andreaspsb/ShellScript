# Shell Script do Zero ao Profissional

Curso interativo de Shell Script (Bash) — dos fundamentos até automação de tarefas profissionais em Linux/macOS.

## Como usar

1. Abra um notebook em `notebooks/` para acompanhar as aulas interativas
   > Os notebooks usam o kernel **bash_kernel** — instale com `pip install bash_kernel && python -m bash_kernel.install`
2. Consulte os scripts em `scripts/` como referência limpa de cada módulo (executar com `bash scripts/<arquivo>.sh`)
3. Leia o livro em `livro/` para revisar teoria e exemplos

Para iniciar uma nova aula, use o prompt:
```
/nova-aula M<número> <tópico>
```

---

## Roteiro do Curso

### Módulo 1 — Fundamentos
> `notebooks/modulo_01_fundamentos.ipynb`

- [ ] O que é um shell? bash vs sh vs zsh
- [ ] Shebang (`#!/usr/bin/env bash`) e permissões (`chmod +x`)
- [ ] Variáveis: definição, expansão e convenções
- [ ] `echo`, `printf` e aspas (simples vs duplas)
- [ ] Variáveis especiais: `$0`, `$1`, `$#`, `$@`, `$$`, `$?`

### Módulo 2 — Estruturas de Controle
> `notebooks/modulo_02_controle.ipynb`

- [ ] if / elif / else e operadores de teste `[ ]` e `[[ ]]`
- [ ] case / esac
- [ ] Laço for (lista e range)
- [ ] Laços while e until
- [ ] break e continue

### Módulo 3 — Funções
> `notebooks/modulo_03_funcoes.ipynb`

- [ ] Definindo e chamando funções
- [ ] Parâmetros posicionais dentro de funções
- [ ] Variáveis locais com `local`
- [ ] Retorno de valores: exit codes e `echo`
- [ ] Funções em arquivos separados e `source`

### Módulo 4 — Manipulação de Texto
> `notebooks/modulo_04_texto.ipynb`

- [ ] `grep`: busca por padrões (básico e regex)
- [ ] `sed`: substituição e edição de fluxo
- [ ] `awk`: processamento de colunas e relatórios
- [ ] `cut`, `sort`, `uniq`, `wc`
- [ ] Pipes e redirecionamentos (`|`, `>`, `>>`, `2>&1`)

### Módulo 5 — Automação e Sistema
> `notebooks/modulo_05_automacao.ipynb`

- [ ] `find`: busca de arquivos com critérios
- [ ] `xargs`: encadeamento de comandos
- [ ] Redirecionamento avançado e `/dev/null`
- [ ] Signals e `trap`
- [ ] Cron e agendamento de tarefas (`crontab`)

### Módulo 6 — Shell Script Profissional
> `notebooks/modulo_06_profissional.ipynb`

- [ ] `getopts`: parsing de flags e argumentos
- [ ] Logging estruturado (níveis: INFO, WARN, ERROR)
- [ ] Exit codes e convenções POSIX
- [ ] `trap` para limpeza em saída (`EXIT`, `ERR`)
- [ ] Boas práticas: `set -euo pipefail`, shellcheck, portabilidade

---

## Pré-requisitos

- Bash 4.0+ (`bash --version`)
- Kernel Jupyter para Bash:

```bash
pip install bash_kernel
python -m bash_kernel.install
```

Verificar:
```bash
bash --version
```
