# CLAUDE.md

Repositório de estudo: notebooks Jupyter independentes, sem pacote e sem testes. Não crie arquitetura de aplicação aqui.

## Automação
- `.github/workflows/pr-agent.yml`: revisão de PR com PR-Agent (precisa do secret `OPENAI_KEY`; `/review` em comentário pede nova revisão). Mantenha a action fixada por digest e `permissions: {}` no topo.
- `.github/dependabot.yml`: atualizações semanais de pip e actions. Revise e mescle os PRs de segurança logo que abrirem.

## Stack
- Python 3 com Jupyter (`ipykernel`), dependências em `requirements.txt`.
- Dados: pandas, numpy, pyarrow, openpyxl, pysus. ML: scikit-learn, tensorflow/keras. Visão: opencv-python, ultralytics, matplotlib, plotly.

## Layout
- `notebooks/NN_tema/*.ipynb`: um notebook por aula ou tema. Novo tema vira nova pasta numerada.
- `data/`: entradas dos exercícios. Notebooks acessam por `../../data/<arquivo>`.
- Saídas geradas (`output/`, `*.parquet`, `*.pt`, `ciclo_log.txt`) ficam ignoradas pelo Git.

## Regras
- Nunca use caminho absoluto (`C:\Users\...`). Use caminho relativo a `data/` ou download com cache (`keras.utils.get_file`).
- Nunca versione datasets ou modelos baixáveis. Arquivo acima de 5 MB só entra se não puder ser baixado.
- Nunca crie cópias de notebook (`- Copia.ipynb`). Use branch ou commit.
- Nunca grave credenciais em notebook ou JSON; leia de `.env` com `python-dotenv`.
- Ao adicionar import novo, inclua a biblioteca em `requirements.txt`.
- Antes de commitar, limpe saídas grandes ou tracebacks de interrupção (`jupyter nbconvert --clear-output --inplace <nb>`) quando não agregarem ao estudo.
- Estilo de código: direto e legível, funções curtas, early return, ternário em atribuição simples, sem ternário aninhado. Sem abstração prematura.
- Nomes de arquivo em `snake_case`, sem espaços nem acentos.

## Comandos
- Ambiente: `python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`
- Executar um notebook do início ao fim: `jupyter nbconvert --to notebook --execute --inplace notebooks/<pasta>/<nb>.ipynb`
- Validar JSON dos notebooks: `python -c "import json,glob;[json.load(open(f)) for f in glob.glob('notebooks/*/*.ipynb')]"`

## Evolução (só quando necessário)
- Lógica reaproveitada entre notebooks: extrair para `src/` com funções puras e testes `pytest`.
- Muitos notebooks com execução recorrente: CI que roda `nbconvert --execute` nos rápidos.
