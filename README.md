# SantanderDIO
Curso Santander Dados com Python &amp; IA.
# SantanderDIO
Curso Santander Dados com Python &amp; IA.

# O problema, e por que o desbalanceamento muda a forma de avaliar
O principal problema observado, principalmente pós explicações da Expert foi que 
aproximadamente 0,17% das transações observadas são fraudes, então um modelo que simplesmente
"chuta" que todas são legítimas obtêm 99,83% de acurácia, sendo uma métrica irrelevante nesse cenário.

Por isso, utilizamos Recall (qntd de fraudes detectadas) combinado com Precisão (quais alertas eram corretos.)

# Preparação de dados
Importei através do pandas (pandas as pd) a database = https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv
Utilizei a ferramenta "StandardScaler" com uma variável Amount(Valor) para que os modelos não se confudam.
Isso garante que o teste mantenha a mesma proporção (0,17%) de fraides.

# Comparação de modelos
Regressão logística = Obteve cerca de 87% de precisão nos alertas, além de capturar 66% das fraudes
Random forest (com pesos) = Essa ferrametna subiu o nosso recall para 76%, enquanto manteve
84% de precisão (precision).
Sendo nosso modelo vencedor, o modelo avançado XGBoost, onde obteve 78% de recall e 94% de precisão.

# Limiar e SHAP
Ao alterarmos o threshold de 0.5 (50%) para 0.3, o modelo se tornou ainda mais preventivo. 
Em contrapartida, sua precisão caiu para 85%, enquanto pode detectar mais fraudes - de 66% para 71%
O SHAP nos mostrou o conjunto de variáveis mais críticas, como as latentes pelo PCA, sendo a V14 a nossa protagonista,
caso ela seja alterada, a percepção do modelo sobre o que é fraude ou não, é trocada.

# O que eu fiz de diferente?
Diminui o threshold de 0.5 para 0.2, obtendo este novo resultado:
  precision    recall  f1-score   support

           0       1.00      1.00      1.00     85295
           1       0.82      0.72      0.77       148

    accuracy                           1.00     85443
   macro avg       0.91      0.86      0.88     85443
weighted avg       1.00      1.00      1.00     85443

Impactando na prevenção, onde a detecção de fraude aumenta mas a precisão cai.

Alterei os pesos no Random Forest, de balanced para class_weight={0: 1, 1: 10}, onde caso um modelo erre uma fraude, isso lhe custará 10 mais caro do que errar uma transação real.
Isso nos permite ter um abordagem dinâmica com base no negócio que queremos encontrar.

Saída com class_weight={0: 1, 1: 10}
              precision    recall  f1-score   support

           0       1.00      1.00      1.00     85295
           1       0.93      0.74      0.82       148

    accuracy                           1.00     85443
   macro avg       0.97      0.87      0.91     85443
weighted avg       1.00      1.00      1.00     85443
