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
  
## Estrutura do projeto
1. **Limpeza e Tratamento dos Dados**

2. **Feature Engineering**

3. **Seleção das Features**


    * Correlação Linear
    * Smart Correlated Selection
    * Random Forest Feature Importance
    * Recursive Feature Elimination

4. **Modelos**

    
    * Logistic Regression
    * Random Forest
    * Prophet
    * KNN
    * XGBoost

5. **Validação**

## Resultados
O modelo de **Regressão Logística** obteve o melhor resultado:
* **Acurácia:** 73,3%
* **F1 Score:** 75%
* **Precisão:** 85,71%

<div align="center">

Model | Precision | Recall | F1 Score | Accuracy
----- | :-------: | :----: | :------: | :------:
Logistic Regression | 0.8571 | 0.6667 | 0.7500 | 0.7333
Random Forest | 0.7000 | 0.7778 | 0.7368 | 0.6667
Prophet | 0.7692 | 0.5556 | 0.6452 | 0.6333
KNN | 0.6316 | 0.6667 | 0.6486 | 0.5667
XGBoost | 0.7222 | 0.7222 | 0.7222 | 0.6667

</div>

Matriz de confusão do melhor modelo

<div align="center">
  <img src="images/matriz_confusao_regressao_logistica.png" alt="Matriz de Confusão Regressão Logística" width="500"/>
</div>

## Próximos Passos e Melhorias
* 
* 
