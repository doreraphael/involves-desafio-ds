# Estudo de Caso: Impacto da Ruptura no Sellout

Desafio técnico — Data AI Specialist (Involves).

A base `base_teste_ds.xlsx` não está no repositório: crie a pasta `data/raw/` e coloque a base nela antes de rodar os notebooks.

**Pergunta:** existe evidência de que a ruptura está relacionada ao sellout, e ela é suficiente para recomendar um programa de redução de ruptura?

## Resposta curta
- Sim: comparando cada loja com ela mesma (efeito fixo de loja + mês), +10 p.p. de ruptura reduzem o sellout em **~3%** (IC 95%: −4,1% a −1,9%), contra −38,6% da correlação bruta.
- O efeito é concentrado nos CANAIS E e F (~−10%) e nulo no CANAL D, que concentra a maior parte da ruptura.
- Recomendação: piloto focado, com grupo de controle, antes de um programa nacional.

## Estrutura
```
data/raw/            base original (cópia)
data/processed/      base tratada (gerada pelo notebook 01)
notebooks/01_qualidade_eda.ipynb       qualidade de dados, decisões de tratamento e EDA
notebooks/02_modelagem_impacto.ipynb   modelos de efeito fixo, robustez, causalidade reversa, heterogeneidade e impacto financeiro
reports/figs/        gráficos usados na apresentação
```

## Como reproduzir
```
pip install -r requirements.txt
```
Rode os notebooks na ordem (01 e depois 02), a partir da pasta `notebooks/`.
