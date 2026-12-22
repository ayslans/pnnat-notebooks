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
- [Fluxo de contribuição](#fluxo-de-contribuição)

---

## Visão geral

Coleção de exercícios e experimentos, um tema por notebook. Os arquivos CSV, JSON e TXT da raiz são dados de exemplo usados nas aulas.

## Notebooks

| Notebook | Tema |
| --- | --- |
| [`aula_3_3.ipynb`](aula_3_3.ipynb) | Variáveis, operadores e funções |
| [`aula_4_2.ipynb`](aula_4_2.ipynb) | Listas com leituras de temperatura |
| [`aula_5_6.ipynb`](aula_5_6.ipynb) | Condicionais, arquivos CSV e JSON, NumPy e `asyncio` |
| [`seriestemporais.ipynb`](seriestemporais.ipynb) | Repetição, dicionários e leituras de sensores |
| [`comprasgov.ipynb`](comprasgov.ipynb) | Busca de itens na planilha `Lista_CATMAT.xlsx` |
| [`datasus_pesq.ipynb`](datasus_pesq.ipynb) | Consulta a dados do DATASUS com PySUS |
| [`regressao.ipynb`](regressao.ipynb) | Regressão linear com scikit-learn |
| [`visao_computacional.ipynb`](visao_computacional.ipynb) | Filtros e detecção de bordas com OpenCV |
| [`visao_computacional_cnn.ipynb`](visao_computacional_cnn.ipynb) | Classificação do MNIST com Keras |
| [`yolo.ipynb`](yolo.ipynb) | Detecção de objetos em vídeo com YOLO |

`aula_5 - Copia.ipynb` e `aula_5 - Copia (2).ipynb` são cópias de trabalho da aula 5.

## Começando

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Abra os notebooks no VS Code ou no Jupyter e selecione o kernel da `.venv`.

- `datasus_pesq`, `regressao` e `visao_computacional_cnn` foram executados com Python 3.12; os demais, com 3.14 ou 3.15.
- `regressao`, `visao_computacional` e `yolo` instalam as próprias bibliotecas com `%pip`.
- `visao_computacional_cnn` usa Keras, scikit-learn, Matplotlib e Plotly, que não estão no `requirements.txt`, e lê `mnist.npz` por um caminho absoluto: ajuste-o para o arquivo da raiz.

## Fluxo de contribuição

1. Crie uma branch a partir de `main`.
2. Abra um pull request com o que mudou, por quê e como foi verificado.

O Dependabot propõe atualizações semanais de pacotes e actions. O PR-Agent comenta a revisão nos pull requests quando o secret `OPENAI_KEY` está cadastrado; quem tem acesso ao repositório pode pedir outra com o comentário `/review`.
