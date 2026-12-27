<div align="center">

# Notebooks PNAAT

**Notebooks de estudo em Python: fundamentos, dados de sensores, dados públicos, aprendizado de máquina e visão computacional.**

![Python](https://img.shields.io/badge/Python-3.12_e_3.14-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.3-150458?logo=pandas&logoColor=white)
![PySUS](https://img.shields.io/badge/PySUS-DATASUS-2E7D32)

</div>

---

## Sumário

- [Visão geral](#visão-geral)
- [Notebooks](#notebooks)
- [Começando](#começando)
- [Dados baixados na execução](#dados-baixados-na-execução)
- [Fluxo de contribuição](#fluxo-de-contribuição)

---

## Visão geral

Coleção de exercícios e experimentos, um tema por notebook, organizados em `notebooks/` por assunto. Os arquivos de entrada (CSV, JSON, TXT e XLSX) ficam em `data/`, e os notebooks os leem por caminho relativo (`../../data/...`). Por isso o kernel deve rodar na pasta do próprio notebook, que é o padrão do Jupyter e do VS Code.

## Notebooks

| Notebook | Tema |
| --- | --- |
| [`01_fundamentos/aula_3_3.ipynb`](notebooks/01_fundamentos/aula_3_3.ipynb) | Variáveis, operadores e funções |
| [`01_fundamentos/aula_4_2.ipynb`](notebooks/01_fundamentos/aula_4_2.ipynb) | Listas com leituras de temperatura |
| [`01_fundamentos/aula_5_6.ipynb`](notebooks/01_fundamentos/aula_5_6.ipynb) | Condicionais, arquivos CSV e JSON, NumPy e `asyncio` |
| [`01_fundamentos/seriestemporais.ipynb`](notebooks/01_fundamentos/seriestemporais.ipynb) | Repetição, dicionários e leituras de sensores |
| [`02_dados_publicos/comprasgov.ipynb`](notebooks/02_dados_publicos/comprasgov.ipynb) | Busca de itens na planilha `data/Lista_CATMAT.xlsx` |
| [`02_dados_publicos/datasus_pesq.ipynb`](notebooks/02_dados_publicos/datasus_pesq.ipynb) | Consulta a dados do DATASUS com PySUS |
| [`03_machine_learning/regressao.ipynb`](notebooks/03_machine_learning/regressao.ipynb) | Regressão linear com scikit-learn |
| [`04_visao_computacional/visao_computacional.ipynb`](notebooks/04_visao_computacional/visao_computacional.ipynb) | Filtros e detecção de bordas com OpenCV |
| [`04_visao_computacional/visao_computacional_cnn.ipynb`](notebooks/04_visao_computacional/visao_computacional_cnn.ipynb) | Classificação do MNIST com Keras |
| [`04_visao_computacional/yolo.ipynb`](notebooks/04_visao_computacional/yolo.ipynb) | Detecção de objetos em vídeo com YOLO |

## Começando

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Abra os notebooks no VS Code ou no Jupyter e selecione o kernel da `.venv`.

- `datasus_pesq`, `regressao` e `visao_computacional_cnn` foram executados com Python 3.12; os demais, com 3.14 ou 3.15.
- `regressao`, `visao_computacional` e `yolo` também instalam as próprias bibliotecas com `%pip`.
- `aula_5_6` e `seriestemporais` regravam `data/config.json` e `data/temps.csv`. Para descartar a mudança: `git checkout -- data/`.
- `data/config.json` contém credenciais fictícias de exemplo. Nunca coloque credenciais reais no repositório; use `.env`.

## Dados baixados na execução

- MNIST: o Keras baixa e guarda em cache (`~/.keras/datasets/`).
- `yolov8n.pt`: o Ultralytics baixa na primeira execução.
- DATASUS: o PySUS baixa os arquivos e o notebook grava os agregados em `output/`.

Esses arquivos ficam fora do Git (ver `.gitignore`).

## Fluxo de contribuição

1. Crie uma branch a partir de `main`.
2. Abra um pull request com o que mudou, por quê e como foi verificado.

O Dependabot propõe atualizações semanais de pacotes e actions. O PR-Agent comenta a revisão nos pull requests quando o secret `OPENAI_KEY` está cadastrado; quem tem acesso ao repositório pode pedir outra com o comentário `/review`.
