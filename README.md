# Predição de Tendência do IBOVESPA

## Desafio de Negócio
Desenvolver um modelo preditivo para um fundo de investimentos que necessita antecipar a tendência (Alta/Baixa) do índice IBOVESPA no dia seguinte (D+1). O objetivo é fornecer um insumo quantitativo para suportar a tomada de decisão dos traders e analistas.

*Este projeto foi desenvolvido como parte do Tech Challenge da Pós-Graduação em Data Analytics da FIAP.*

## Tecnologias Utilizadas
O projeto foi desenvolvido em **Python** utilizando as seguintes bibliotecas:
* **Pandas** - manipulação e limpeza de dados.
* **Matplotlib & Seaborn** - visualização de dados.
* **Scikit-learn** - algoritmos de Machine Learning (Random Forest, KNN, Logistic Regression e XGBoost) e métricas.
* **Statsmodels & Prophet** - análises de séries temporais.
* **TA (Technical Analysis Library)** - criação de indicadores financeiros.
* **Feature-engine** - seleção de features.
  
## Metodologia e Pipeline

### 1. Limpeza e Tratamento dos Dados
Processamento de dados históricos brutos (OHLC) para garantir consistência: conversão de tipos (datetime), tratamento de strings financeiras (sufixos 'K', 'M', 'B') e verificação de integridade (nulos e duplicados).

### 2. Feature Engineering
Criação de variáveis estratégicas baseadas em Análise Técnica para capturar diferentes comportamentos do mercado:
* **Volatilidade:** Bandas de Bollinger, ATR.
* **Momentum:** RSI (Índice de Força Relativa), Variação %.
* **Tendência:** Médias Móveis (7 e 21 dias), MACD.
* **Defasagem (Lags):** Aplicação de janelas deslizantes para capturar a inércia do preço e volume dos dias anteriores.

### 3. Seleção de Features
Para reduzir a dimensionalidade e evitar *overfitting*, foram aplicadas técnicas avançadas de seleção:
* Análise de Correlação Linear.
* *Smart Correlated Selection* (remoção de colunas redundantes).
* *Recursive Feature Elimination* (RFE).
* *Feature Importance* via Random Forest.

### 4. Modelagem
Foram testadas diferentes abordagens matemáticas para resolver o problema de classificação binária:
* **Modelos Lineares:** Regressão Logística.
* **Modelos de Ensemble:** Random Forest, XGBoost.
* **Baseado em Distância:** KNN.
* **Séries Temporais:** Prophet (focado em sazonalidade).

## Resultados e Conclusões

Dentre as abordagens testadas, a **Regressão Logística** demonstrou ser a solução mais eficaz e robusta para o período analisado.

Apesar de ser um modelo matematicamente mais simples que os ensembles, ele ofereceu a melhor generalização. Com uma **Precisão de 85,7%**, o modelo atua como um "filtro conservador": ele prioriza a segurança, emitindo sinais de compra apenas quando a probabilidade de acerto é muito alta, minimizando falsos positivos (prejuízo).

### Métricas Finais (Dados de Teste)

<div align="center">

| Modelo | Precision | Recall | F1 Score | Accuracy |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression** | **0.8571** | **0.6667** | **0.7500** | **0.7333** |
| XGBoost | 0.7222 | 0.7222 | 0.7222 | 0.6667 |
| Random Forest | 0.7000 | 0.7778 | 0.7368 | 0.6667 |
| Prophet | 0.7692 | 0.5556 | 0.6452 | 0.6333 |
| KNN | 0.6316 | 0.6667 | 0.6486 | 0.5667 |

</div>

### Visualização de Performance
Abaixo, a Matriz de Confusão do modelo vencedor, destacando a baixa taxa de Falsos Positivos:

<div align="center">
  <img src="images/matriz_confusao_regressao_logistica.png" alt="Matriz de Confusão Regressão Logística" width="600"/>
</div>

## Como Executar

```bash
# Clone este repositório
git clone [https://github.com//YumiiOnoue/PredicaoIbovespa.git](https://github.com//YumiiOnoue/PredicaoIbovespa.git)

# Instale as dependências
pip install -r requirements.txt

# Execute o notebook principal
jupyter notebook predicao_ibovespa.ipynb

```

## Próximos Passos 
* Dados Macro: Incluir features externas (S&P 500, Commodities, Curva de Juros) para capturar o cenário global.
* NLP: Integrar análise de sentimento de notícias financeiras.
* Deep Learning: Testar arquiteturas LSTM para capturar dependências temporais de longo prazo.
