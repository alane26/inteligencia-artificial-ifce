
# Influência do Limiar de Decisão na Classificação de Tumores Mamários

### Comparação entre MLP e Regressão Logística

**Autora:** Alane Damasceno Moreno  
**Instituição:** Instituto Federal de Educação, Ciência e Tecnologia do Ceará (IFCE) — Campus Aracati  
**Curso:** Bacharelado em Ciência da Computação  
**Disciplina:** Inteligência Artificial  
**Professor:** Gabriel Jonas da Silva Duarte  
**Ano:** 2026

---

## 1. Sobre o projeto

Este projeto apresenta um estudo experimental sobre a influência do limiar de decisão na classificação supervisionada de tumores mamários, comparando dois algoritmos de aprendizado de máquina:

- Regressão Logística (Logistic Regression);
- Perceptron Multicamadas (Multilayer Perceptron — MLP).

A pesquisa investiga como diferentes limiares de decisão afetam o desempenho dos classificadores, especialmente em relação aos falsos negativos, falsos positivos, recall e F1-score.

O objetivo não é desenvolver um novo algoritmo, mas aplicar, comparar e discutir técnicas existentes sob um protocolo experimental comum.

> **Aviso:** este projeto possui finalidade exclusivamente acadêmica e experimental. Seus resultados não constituem validação para diagnóstico médico.

---

## 2. Problema de pesquisa

Como a variação do limiar de decisão influencia o recall, o F1-score e os falsos negativos da Regressão Logística e da MLP?

---

## 3. Objetivos

### Objetivo geral

Analisar os efeitos da variação do limiar de decisão sobre a identificação de tumores malignos por modelos de Regressão Logística e MLP.

### Objetivos específicos

- Comparar os classificadores sob o mesmo protocolo experimental.
- Avaliar limiares entre 0,1 e 0,9.
- Examinar falsos positivos e falsos negativos.
- Comparar precisão, recall e F1-score.
- Analisar matrizes de confusão e curvas ROC.
- Discutir as limitações dos resultados obtidos.

---

## 4. Base de dados

Foi utilizado o conjunto **Breast Cancer Wisconsin (Diagnostic)**, disponibilizado pela biblioteca scikit-learn.

| Característica | Descrição |
|---|---|
| Total de amostras | 569 |
| Atributos numéricos | 30 |
| Classes | Benigno e maligno |
| Treinamento | 80% — 455 amostras |
| Teste | 20% — 114 amostras |
| Semente aleatória | 42 |

A classe positiva foi definida como maligna.

**Documentação da base:**

https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html

---

## 5. Tecnologias utilizadas

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## 6. Metodologia

O experimento foi desenvolvido seguindo as etapas:

1. Carregamento do conjunto de dados.
2. Definição da classe maligna como positiva.
3. Divisão estratificada entre treinamento e teste.
4. Padronização com StandardScaler dentro de pipelines.
5. Treinamento dos classificadores.
6. Validação cruzada estratificada com cinco partições.
7. Obtenção de probabilidades fora da amostra no treinamento.
8. Avaliação dos limiares de 0,1 a 0,9.
9. Seleção do limiar com maior F1-score da classe maligna.
10. Avaliação final no conjunto de teste reservado.

A seleção dos limiares foi realizada sem utilizar os dados de teste.

### Modelos avaliados

**Regressão Logística**

Utilizada como modelo linear de referência para comparação.

**MLP — Perceptron Multicamadas**

Rede neural configurada com duas camadas ocultas de 16 neurônios, ativação ReLU e otimizador Adam.

---

## 7. Resultados

### 7.1 Regressão Logística

| Métrica | Limiar 0,5 | Limiar 0,3 |
|---|---:|---:|
| Falsos negativos | 3 | 1 |
| Falsos positivos | 1 | 1 |
| Recall | 92,86% | 97,62% |
| F1-score | 95,12% | 97,62% |

**ROC-AUC: 0,996**

A alteração do limiar de 0,5 para 0,3 reduziu os falsos negativos sem aumentar os falsos positivos, melhorando o recall e o F1-score.

### 7.2 Perceptron Multicamadas (MLP)

| Métrica | Limiar 0,5 | Limiar 0,2 |
|---|---:|---:|
| Falsos negativos | 2 | 2 |
| Falsos positivos | 1 | 3 |
| Recall | 95,24% | 95,24% |
| F1-score | 96,39% | 94,12% |

**ROC-AUC: 0,990**

Na MLP, a alteração do limiar não reduziu os falsos negativos. Houve aumento dos falsos positivos e diminuição do F1-score no conjunto de teste.

---

## 8. Discussão

Os resultados demonstraram que a alteração do limiar de decisão pode modificar a distribuição dos erros de classificação, mas não garante melhorias equivalentes entre diferentes algoritmos.

A Regressão Logística apresentou redução dos falsos negativos após o ajuste, enquanto a MLP não obteve o mesmo benefício.

Apesar dos valores elevados de ROC-AUC, os modelos apresentaram comportamentos distintos quando avaliados em limiares específicos.

Esses resultados reforçam a importância de considerar métricas complementares e a distribuição dos erros, evitando avaliações baseadas exclusivamente no desempenho global.

---

## 9. Limitações

O experimento apresenta as seguintes limitações:

- Utilização de uma única base pública.
- Amostra relativamente pequena.
- Uma única divisão estratificada entre treino e teste.
- Possível variabilidade na seleção dos limiares.
- Ausência de validação externa e clínica.

Os resultados não devem ser generalizados para aplicações médicas reais.

---

## 10. Trabalhos relacionados

### Srinivasu et al. (2024)

Investigaram uma abordagem que combina CatBoost e MLP para análise de câncer de mama, incluindo recursos de inteligência artificial explicável.

### Bamodu, Nezam e Chung (2026)

Abordaram a comparação de algoritmos de aprendizado de máquina para predição de câncer de mama, considerando desempenho preditivo e explicabilidade.

### Fawcett (2006)

Apresentou fundamentos da análise ROC, utilizados como base metodológica para a avaliação dos classificadores.

### Diferencial deste estudo

A pesquisa concentra-se especificamente nos efeitos dos limiares de decisão sobre os erros de classificação da Regressão Logística e da MLP.

---

## 11. Referências bibliográficas

BAMODU, O. A.; NEZAM, S.; CHUNG, C.-C. Explainable machine learning for breast cancer prediction in resource-constrained settings: a multi-algorithmic framework integrating SHAP-based transparency with clinical decision support. *PLOS Digital Health*, v. 5, n. 9, e0001706, 2026.  
DOI: https://doi.org/10.1371/journal.pdig.0001706

FAWCETT, T. An introduction to ROC analysis. *Pattern Recognition Letters*, v. 27, n. 8, p. 861–874, 2006.  
DOI: https://doi.org/10.1016/j.patrec.2005.10.010

PEDREGOSA, F. et al. Scikit-learn: machine learning in Python. *Journal of Machine Learning Research*, v. 12, p. 2825–2830, 2011.  
Disponível em: https://jmlr.org/papers/v12/pedregosa11a.html

SCIKIT-LEARN DEVELOPERS. *Breast cancer Wisconsin (diagnostic) dataset*.  
Disponível em: https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html

SRINIVASU, P. N. et al. XAI-driven CatBoost multi-layer perceptron neural network for analyzing breast cancer. *Scientific Reports*, v. 14, art. 28674, 2024.  
DOI: https://doi.org/10.1038/s41598-024-79620-8

---

## 12. Uso de inteligência artificial

Ferramentas de inteligência artificial foram utilizadas como apoio à localização e triagem inicial de referências, revisão linguística e organização textual do artigo.

As escolhas metodológicas, a interpretação dos resultados e as conclusões são de responsabilidade da autora.

---

## 13. Autoria

**Alane Damasceno Moreno**  
Bacharelado em Ciência da Computação  
IFCE — Campus Aracati  
2026

Este projeto foi desenvolvido como atividade acadêmica da disciplina de Inteligência Artificial.

---

**Projeto acadêmico — IFCE Campus Aracati | 2026**
