# 🏦 Credit Risk Modeling: Previsão de Inadimplência em Esteira de Crédito

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-orange?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Wrangling-green?logo=pandas&logoColor=white)](https://pandas.pydata.org/)

## 📌 O Problema de Negócio
A concessão de crédito é o motor de rentabilidade das instituições financeiras, mas carrega o risco intrínseco da inadimplência (Default). Erros na esteira de aprovação geram dois custos severos:
1. **Custo do Falso Positivo:** Negar crédito a um bom pagador (perda de receita com juros e atrito comercial).
2. **Custo do Falso Negativo:** Aprovar crédito para um mau pagador (perda do capital principal emprestado).

O objetivo deste projeto é desenvolver um modelo preditivo para avaliar o risco de crédito de solicitantes, estimando a probabilidade de inadimplência. Isso permite a automação segura da aprovação de perfis de baixo risco e o encaminhamento de perfis duvidosos para análise humana ou precificação ajustada.

## 📊 O Conjunto de Dados
O dataset simula o banco de dados de uma instituição financeira, contendo o histórico de empréstimos com as seguintes dimensões:
* **Perfil Demográfico e Profissional:** Idade, renda anual, tempo de emprego, posse de imóvel.
* **Características do Crédito:** Finalidade do empréstimo, montante solicitado, taxa de juros aplicada.
* **Histórico de Risco:** Comprometimento da renda (Loan Percent Income), histórico prévio de inadimplência.
* **Variável Alvo:** `loan_status` (0 = Pagador, 1 = Inadimplente).

## 🛠️ Arquitetura e Tecnologias Utilizadas
* **Linguagem:** Python
* **Manipulação e Limpeza:** Pandas, NumPy
* **Análise Visual e Estatística:** Matplotlib, Seaborn
* **Modelagem Preditiva:** Scikit-Learn (Random Forest Classifier com pesos balanceados)

## 🧠 Metodologia Aplicada
1. **Governança de Dados:** Tratamento de valores extremos (outliers irracionais em idade e tempo de emprego) e imputação de valores nulos utilizando a mediana estatística.
2. **Análise de Perfil de Risco (EDA):** Mapeamento do risco cruzando a taxa de inadimplência com o tipo de moradia, renda e finalidade do empréstimo.
3. **Engenharia de Atributos:** Transformação de variáveis categóricas para o formato binário (*One-Hot Encoding*) adaptado para algoritmos baseados em árvores.
4. **Machine Learning:** Treinamento de um algoritmo *Random Forest*. Foi aplicado o hiperparâmetro `class_weight='balanced'` para forçar o modelo a penalizar rigorosamente os erros na classe minoritária (inadimplentes).

## 📈 Resultados e Métricas de Negócio
No setor de crédito, o modelo não deve ser avaliado apenas pela acurácia global, mas pela sua capacidade de proteger o caixa do banco.

* **Foco no Recall (Revocação):** O modelo foi calibrado para priorizar a identificação de fraudadores/inadimplentes reais, minimizando a exposição do banco ao risco de perda de capital.
* **Explicabilidade (Feature Importance):** O algoritmo revelou que as duas alavancas matemáticas mais determinantes para o calote são o **Índice de Comprometimento de Renda** e o **Histórico Prévio de Default**.

## 💡 Recomendações e Políticas de Crédito
Com base nas probabilidades geradas pelo modelo, sugerem-se as seguintes regras de negócio para a esteira:
1. **Aprovação Automatizada (Low Risk):** Propostas com probabilidade de calote inferior a 15% podem ser aprovadas instantaneamente (via API), reduzindo o custo operacional (Backoffice).
2. **Precificação Baseada em Risco (Risk-Based Pricing):** Clientes com probabilidade de default na zona cinzenta (ex: 40% a 60%) não precisam ser negados. O banco pode aprovar o crédito aplicando uma taxa de juros maior (`loan_int_rate`) ou exigindo garantias (colaterais).

## 🚀 Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone [https://github.com/SeuUsuario/credit-risk-modeling.git](https://github.com/SeuUsuario/credit-risk-modeling.git)

2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   
3. Execute o notebook:
Abra e rode o arquivo Risco_Credito.ipynb para explorar as análises financeiras e os resultados do modelo.
