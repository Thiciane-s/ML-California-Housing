# Modelos de Machine Learning aplicados ao California-Housing

**Objetivo:** Avaliar o impacto do pré-processamento de dados no desempenho de diferentes algoritmos de aprendizado de máquina para regressão.

---

##  Sobre o Dataset

O **California Housing** é um conjunto de dados amplamente utilizado para problemas de regressão, cujo objetivo é prever o **valor médio de casas** em distritos da Califórnia com base em variáveis socioeconômicas e geográficas, como:

- Renda média da população  
- Número médio de quartos e dormitórios  
- População e número de domicílios  
- Latitude e longitude  

---

## Metodologia

Foram realizados dois experimentos principais:

1. **Sem pré-processamento**
   - Dados utilizados em seu formato bruto.
   - Apenas separação em conjuntos de treino e teste.

2. **Com pré-processamento**
   - Normalização / padronização das variáveis numéricas.
   - Tratamento de valores ausentes.
   - Eventual remoção de outliers e escalonamento de features.

Os mesmos modelos foram treinados em ambos os cenários para avaliar o impacto do pré-processamento.

---

##  Modelos Avaliados

- Regressão Linear  
- Árvore de Decisão  
- Random Forest  
- SVM com kernel RBF  
- Rede Neural Artificial (Backpropagation)  
- KNN  
- K-Means (adaptado para regressão)  
- Aprendizado Semi-supervisionado  
- Aprendizado por Reforço  

---

##  Métricas Utilizadas

- **RMSE (Root Mean Squared Error):** mede o erro médio do modelo. Quanto menor, melhor.  
- **R² (%):** coeficiente de determinação em porcentagem. Mede o quanto da variância dos dados é explicada pelo modelo.

---

## Resultados

| Modelo                | Dados Pré-processados | RMSE | R² (%) |
|----------------------|-----------------------|------|--------|
| Regressão Linear     | Não                   | 0.72 | 59.57  |
| Regressão Linear     | Sim                   | 0.72 | 59.86  |
| Árvore de Decisão    | Não                   | 0.73 | 59.77  |
| Árvore de Decisão    | Sim                   | 0.84 | 46.58  |
| Random Forest        | Não                   | 0.50 | 80.45  |
| Random Forest        | Sim                   | 0.60 | 72.57  |
| SVM (RBF)            | Não                   | 0.56 | 75.74  |
| SVM (RBF)            | Sim                   | 0.62 | 70.68  |
| RNA (Backpropagation)| Não                   | 0.52 | 79.17  |
| RNA (Backpropagation)| Sim                   | 0.60 | 72.49  |
| KNN                  | Não                   | 0.60 | 72.48  |
| KNN                  | Sim                   | 0.62 | 70.44  |
| K-Means              | Não                   | 0.50 | 80.44  |
| K-Means              | Sim                   | 0.60 | 72.49  |
| Semi-supervisionado  | Não                   | 0.56 | 75.43  |
| Semi-supervisionado  | Sim                   | 0.62 | 69.95  |
| Reforço              | Não                   | 0.62 | 70.25  |
| Reforço              | Sim                   | 0.69 | 63.48  |

---

##  Análise dos Resultados

- **Random Forest e K-Means (sem pré-processamento)** obtiveram os melhores desempenhos, com **RMSE ≈ 0.50** e **R² ≈ 80%**, indicando excelente capacidade preditiva.
- Em praticamente todos os modelos, o **pré-processamento reduziu o desempenho**, aumentando o RMSE e diminuindo o R².
- A **Regressão Linear** apresentou desempenho estável, pouco sensível ao pré-processamento.
- Modelos mais complexos, como **RNA, SVM e Random Forest**, mostraram-se mais eficazes quando treinados com os dados brutos.
- A **Árvore de Decisão** foi a mais impactada negativamente pelo pré-processamento.

---

##  Conclusão

Neste estudo, foram avaliados diferentes modelos de aprendizado de máquina para a predição do valor médio dos imóveis utilizando o dataset California Housing. A partir dos resultados obtidos, foi possível observar que o modelo Random Forest apresentou o melhor desempenho preditivo entre todos os algoritmos analisados, tanto para os dados com pré-processamento básico quanto completo. Enquanto a Árvore de Decisão foi o modelo que obteve o menor desempenho nos dois níveis de pré-processamento.

A análise do impacto do pré-processamento mostrou que a aplicação de tratamento de outliers e remoção de colinearidade entre as variáveis, não resultou na melhora do desempenho dos modelos. Em grande parte dos modelos, houve uma queda significativa nas métricas de avaliação, indicando que essas etapas podem ter removido informações importantes para a generalização do modelo.

Em relação aos tipos de aprendizado de máquina, os modelos supervisionados apresentaram, de forma geral, melhores resultados quando comparados ao modelo não supervisionado, semi-supervisionado e por reforço. O modelo semi-supervisionado e o não supervisionado obtiveram resultados próximos ao do modelo supervisionado, enquanto o aprendizado por reforço obteve desempenho inferior a maioria dos modelos supervisionados, o que era esperado devido à natureza estática e não sequencial do dataset.

Por fim, os resultados obtidos reforçam que a escolha do algoritmo mais adequado ao problema e as características dos dados é fundamental para um bom desempenho preditivo. Além disso, este estudo evidencia que nem sempre estratégias de pré-processamento mais complexas resultam em melhorias no desempenho dos modelos.


---
