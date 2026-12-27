# Notebooks de estudo PNAAT

Notebooks Jupyter de Python, dados públicos, aprendizado de máquina e visão computacional.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `notebooks/01_fundamentos/` | Sintaxe, listas, condicionais, funções, leitura e escrita de arquivos (`aula_3_3`, `aula_4_2`, `aula_5_6`, `seriestemporais`) |
| `notebooks/02_dados_publicos/` | Compras.gov com o catálogo CATMAT (`comprasgov`) e DATASUS via PySUS (`datasus_pesq`) |
| `notebooks/03_machine_learning/` | Regressão com dados simulados de máquinas (`regressao`) |
| `notebooks/04_visao_computacional/` | OpenCV (`visao_computacional`), CNN com MNIST (`visao_computacional_cnn`), YOLOv8 (`yolo`) |
| `data/` | Arquivos de entrada dos exercícios (CSV, JSON, TXT, XLSX) |

Os notebooks leem os dados por caminho relativo (`../../data/...`), então o kernel deve rodar na pasta do próprio notebook, que é o padrão do Jupyter e do VS Code.

## Ambiente

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab                      # ou abra a pasta no VS Code
```

## Dados baixados na execução

- MNIST: o Keras baixa e guarda em cache (`~/.keras/datasets/`).
- `yolov8n.pt`: o Ultralytics baixa na primeira execução.
- DATASUS: o PySUS baixa os arquivos e o notebook grava os agregados em `output/`.

Esses arquivos ficam fora do Git (ver `.gitignore`).

## Observações

- `aula_5_6` e `seriestemporais` regravam `data/config.json` e `data/temps.csv`. Para descartar a mudança: `git checkout -- data/`.
- `data/config.json` contém credenciais fictícias de exemplo. Nunca coloque credenciais reais no repositório; use `.env`.
