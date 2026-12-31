# deteccao-fraude-cartao
Detecção de fraude em cartão de crédito com Python e Machine Learning, usando Regressão Logística, Random Forest e SHAP.
# Detecção de fraude em cartão de crédito

## Contexto
Este é um projeto de estudo com uma base de transações reais de cartão de crédito. Cada transação é marcada como normal (0) ou fraude (1).

## Problema
As fraudes são muito raras, cerca de 0,17% das transações. Um modelo que dissesse que nada é fraude acertaria quase sempre, mas não serviria para nada. Por isso, olho principalmente quantas fraudes o modelo encontra e quantos alarmes falsos ele gera.

## Solução
1. Carreguei e explorei os dados.
2. Preparei o valor das transações e separei uma parte para treino e outra para teste.
3. Treinei uma Regressão Logística como modelo de base e comparei com um Random Forest, dando mais peso às fraudes.
4. Testei limiares de decisão para ver o efeito na detecção.
5. Usei o SHAP para entender o que pesou nas decisões da Regressão Logística.

## Ferramentas
- Python no Google Colab
- pandas e NumPy, para tratar os dados
- scikit-learn, para os modelos e as métricas
- Matplotlib e SHAP, para os gráficos e as explicações

## Próximos passos
Adicionar XGBoost, curvas ROC e Precisão-Recall e GridSearchCV.
