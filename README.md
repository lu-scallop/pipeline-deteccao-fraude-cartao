# Detecção de Fraudes em Transações 

![Badges](https://img.shields.io/badge/IFNMG-green)
![Badges](https://img.shields.io/badge/Python-purple)
![Badges](https://img.shields.io/badge/Projeto-Integrador-blue)

Projeto desenvolvido com o objetivo de analisar transações de cartão de crédito e construir um modelo de Machine Learning para identificação de possíveis fraudes.

O dataset utilizado contém aproximadamente **1,3 milhão de transações sintéticas**, com forte desbalanceamento entre operações legítimas e fraudulentas.

## Tecnologias utilizadas

* Python
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

## Etapas do projeto

* Análise e tratamento dos dados;
* Análise exploratória e visualização;
* Engenharia de variáveis, incluindo criação das features `hora` e `idade`;
* Preparação das variáveis categóricas;
* Separação dos dados entre treino e teste com estratificação;
* Treinamento de uma Árvore de Decisão com tratamento para dados desbalanceados;
* Avaliação utilizando matriz de confusão, precisão, recall e F1-score.

## Resultados

Para a classe de fraude, o modelo alcançou:

* **Precisão:** 84%
* **Recall:** 82%
* **F1-score:** 0,83

Devido ao forte desbalanceamento do dataset, a avaliação priorizou essas métricas em vez da acurácia geral.

## Dataset

Dataset público de detecção de fraudes disponível no Kaggle:

`Fraud Detection — kartik2112` (https://www.kaggle.com/datasets/kartik2112/fraud-detection)

## Notebook Colab

Você pode visualizar o notebook no google colab: https://colab.research.google.com/drive/1DqYgs5YJV05XqAd805KkrE_tOW7Cn2L-?authuser=1#scrollTo=y0yi4_IoKbTS
