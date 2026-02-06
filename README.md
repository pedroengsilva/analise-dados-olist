# 📊 Análise de Dados: E-commerce Brasileiro (Olist)

## 📌 Visão Geral do Projeto
Este projeto apresenta uma análise exploratória de dados (*EDA - Exploratory Data Analysis*) focada em logística e faturamento de um e-commerce real. O objetivo foi aplicar princípios de **Engenharia de Dados** para transformar dados brutos em insights estratégicos de negócio, simulando um ambiente de tomada de decisão baseada em dados.

## 💼 O Problema de Negócio
A análise buscou responder às seguintes questões críticas:
1.  **Curva ABC de Produtos:** Quais categorias impulsionam a maior parte do faturamento?
2.  **Gargalos Logísticos:** Como o custo de frete e o tempo de entrega variam geograficamente no Brasil?
3.  **Performance Operacional:** Qual o *lead time* médio real (compra até entrega) por estado?

## 🛠️ Stack Tecnológico
* **Linguagem:** Python 3.10+
* **IDE:** PyCharm Professional
* **Processamento de Dados:** Pandas, NumPy (ETL e Manipulação)
* **Visualização:** Seaborn, Matplotlib (Storytelling visual)
* **Versionamento:** Git & GitHub

## ⚙️ Metodologia (Pipeline)
O projeto seguiu um fluxo estruturado:
1.  **Data Extraction:** Coleta de datasets relacionais (Orders, Items, Products, Customers).
2.  **Data Cleaning:** Tratamento de tipos de dados (conversão `datetime`), remoção de nulos e filtragem de status (`delivered`).
3.  **Data Modelling:** Fusão de tabelas (Merge/Join) para criação de um dataset analítico unificado.
4.  **Feature Engineering:** Criação de novas métricas, como `tempo_entrega_dias` (Data Entrega - Data Compra).

## 📈 Principais Insights
* **Faturamento:** Identificou-se que as categorias de *Cama, Mesa e Banho* e *Beleza* lideram a receita.
* **Logística:** Existe uma disparidade significativa no custo de frete para as regiões Norte e Nordeste, impactando a competitividade.
* **Eficiência:** O estado de SP possui o menor tempo de entrega, enquanto estados como RR e AP enfrentam os maiores prazos, sugerindo a necessidade de CDs regionais.

## 🚀 Como Executar este Projeto
1.  Clone o repositório:
    ```bash
    git clone [https://github.com/pedroengsilva/analise-dados-olist.git](https://github.com/pedroengsilva/analise-dados-olist.git)
    ```
2.  Instale as dependências:
    ```bash
    pip install -r requirements.txt
    ```
3.  Execute o Jupyter Notebook:
    Abra o arquivo `analise_olist.ipynb` no PyCharm ou VS Code.

---
*Desenvolvido por Pedro Gabriel - Estudante de Engenharia de Computação*