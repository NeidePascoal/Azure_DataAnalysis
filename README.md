 ## Data Analysis Project in Azure Ecosystem 
This project was developed within a cloud environment using the Microsoft Azure ecosystem, with the objective of demonstrating end-to-end data engineering and analytics capabilities, from data ingestion to visualization.

📌 Project Description

The project consisted of building a complete data pipeline, starting with file storage in an Azure Data Lake. The data was then processed through an ETL pipeline in Azure Data Factory, responsible for data extraction, transformation, and loading.
After processing, the data was analyzed in Azure Synapse Analytics, where statistical analysis and data exploration techniques were applied, followed by the visualization of results.

🎯 Objective
To develop an end-to-end data analytics solution capable of:
Automating data processing workflows
Extracting actionable insights from sales data
Demonstrating proficiency in cloud-based data tools

🛠️ Technologies Used
Programming Language: Python, pandas (data manipulation and analysis)
Data Visualization: Matplotlib
Platforms & Tools: Azure Data Factory (ETL orchestration), Azure Synapse Analytics (data querying and analysis) and Azure Data Studio

⚙️ How to Run the Project (VS Code)
✅ 1. Install Prerequisites
Make sure you have installed: Python (version 3.8 or higher) and Visual Studio Code
✅ 2. Install Required VS Code Extensions
In VS Code, install: Python (by Microsoft) \ Jupyter (by Microsoft)
✅ 3. Install Python Libraries
Open terminal in VS Code and run: pip install pandas matplotlib
✅ 4. Open the Project
Open VS Code
Click File → Open Folder
Select your project folder
✅ 5. Run the Notebook
Open file:
RelatorioBolachas13 (1).ipynb
Select Python kernel (top right in VS Code)
Run cells step-by-step:
Click Run ▶️ on each cell
Or use: Shift + Enter
✅ 6. Dataset Location
Make sure the file:
ficheiro_csv_BolachasFiltradas13.csv
Is in the same folder as the notebook OR Update the file path inside the notebook:
df = pd.read_csv("ficheiro_csv_BolachasFiltradas13.csv")

⚙️ Data Pipeline
1. Data Ingestion
Uploaded BolachasFiltradas13.csv to Azure Data Lake
2. Data Processing (ETL)
Orchestrated using Azure Data Factory
Data transformation and structuring
3. Storage & Querying
Integrated with Azure Synapse Analytics for analytical processing

📊 Analysis Steps
1. Data Extraction
Imported dataset (700 rows, 7 columns)
Performed initial data validation
2. Data Cleaning & Transformation
Standardized and renamed columns (e.g., OrderID, Product, Sales)
Adjusted formats and rounded monetary values
3. Exploratory Data Analysis
Created derived metrics:
Profit
Profit per unit
Calculated descriptive statistics (mean, minimum, maximum)
Aggregated sales and costs by product type
4. Data Visualization
Developed line charts to analyze trends in:
Sales
Costs
Units sold
💡 Results & Impact

The project enabled the identification of product performance patterns, analysis of sales trends, and evaluation of profitability, supporting data-driven decision-making.

The project enabled the identification of product performance patterns, analysis of sales trends, and evaluation of profitability, supporting data-driven decision-making.
