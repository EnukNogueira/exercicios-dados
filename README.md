# Exercícios com Pandas: preços de combustíveis no Brasil

Usei dois CSVs de preços de combustíveis para praticar análise de séries históricas. Em vez de começar com os dados já prontos, juntei os arquivos, tratei as datas e filtrei a gasolina comum antes de fazer as comparações.

## O que tem no notebook

- Preço médio de revenda por mês, com recortes como São Paulo em maio de 2014.
- Estados e meses com registros acima de R$ 5,00.
- Variação percentual anual do preço médio no Rio de Janeiro e comparação dessa variação entre estados em 2021.

As médias são calculadas sobre os registros disponíveis na base. No último exercício, comparei a variação anual por estado; a comparação entre o maior e o menor preço de cada período ficou como continuação.

## Como abrir

O [notebook](exercicios-pandas.ipynb) usa Python 3 e Pandas. Mantenha os dois CSVs na mesma pasta do notebook e execute as células na ordem.

```bash
python -m pip install pandas notebook
jupyter notebook exercicios-pandas.ipynb
```

Fonte: [Gas Prices in Brazil, no Kaggle](https://www.kaggle.com/datasets/matheusfreitag/gas-prices-in-brazil).
