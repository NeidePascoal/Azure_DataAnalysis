# Azure_DataAnalysis
O projeto teve início a partir de um arquivo de dados em formato CSV, armazenado na plataforma Microsoft Azure. Os dados foram processados por meio de um pipeline de ETL, responsável pela extração, transformação e carregamento das informações. Em seguida, foram analisados no ambiente de Big Data do Azure Synapse Analytics, utilizando o Apache Spark para modelagem, análise estatística e visualização dos resultados.

# 🍪 Análise de Vendas de Bolachas

Este projeto tem como objetivo realizar a **análise e visualização de dados de vendas de bolachas**, utilizando ferramentas de **Big Data** e **Data Analytics** na Azure. O foco está na extração, transformação, modelagem e visualização dos dados para apoiar decisões estratégicas.

---

## 🚀 Tecnologias Utilizadas

- **Linguagens:** Python (com **PySpark** e **Pandas**)  
- **Visualização:** Matplotlib  
- **Ambiente:** Azure Synapse Analytics  

---

## ⚙️ Como Executar

1. Certifique-se de que o ambiente possui as bibliotecas necessárias:  
   ```bash
   pip install pandas matplotlib

2. Carregue o arquivo .csv na sua fonte de dados (por exemplo, Azure Data Lake).

3. Abra e execute o notebook RelatorioBolachas13-1.ipynb célula por célula

📊 Etapas do Projeto
1. Extração dos Dados

Importação do arquivo BolachasFiltradas13.csv.

Verificação inicial do conjunto (700 linhas e 7 colunas).

2. Limpeza e Transformação

Renomeação das colunas para português (PedidoID, Produto, Vendas, etc.).

Arredondamento dos valores monetários para duas casas decimais.

3. Análise dos Dados

Criação das colunas Lucro e Lucro por Bolacha.

Cálculo de estatísticas básicas (média, máximo, mínimo) da coluna Vendas.

Agregação para obter vendas e custos totais por tipo de produto.

4. Visualização

Criação de gráficos de linha com Matplotlib para representar a evolução das vendas, custos e unidades vendidas.

👩‍💻 Autores

Neide Varela Pascoal —Data Analyst

CESAE
