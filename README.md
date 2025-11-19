# fatima_labs

# Lab1 - End to End ML
In this lab, I learned how a complete machine-learning workflow is built and managed from start to finish. I understood how to properly use Git and GitHub for version control, how to organize a Python project, and how to set up the environment for development and production. I practiced downloading and preparing data from Kaggle, building preprocessing pipelines, and training a Random Forest model with hyperparameter tuning. I also learned how to save the trained model and run predictions on new data. One of the most important parts of the lab was understanding how to prepare a clean production environment and deploy the model using FastAPI on an Azure Virtual Machine. Overall, this lab helped me understand the real process of building, packaging, and deploying a machine-learning project in a professional, end-to-end workflow.

# Lab 2 – Data Ingestion in Azure

In this lab, I learned how to build a complete data-ingestion pipeline on Azure by moving real climate data (rainfall and temperature) from raw CSV files into an optimized, query-ready format. I started by creating a Data Lake using Azure Storage Accounts and organized it into raw, processed, and curated containers. Then I uploaded multiple yearly climate datasets and verified that the files existed using both the Azure Portal and the CLI. After that, I used Azure Synapse serverless SQL to register the data as an external table, which allowed me to query the CSV files directly without moving them. I also learned how to create credentials, external data sources, and external file formats to give Synapse secure access to my Data Lake. A major part of the lab was converting the CSV data into Parquet using CETAS, which made the data much faster and cheaper to query. I could clearly see the performance difference between CSV and Parquet by comparing execution times and scanned bytes in the Synapse Monitor. Finally, I extracted and saved two smaller time-series tables (precipitation and temperature) for a single station so they could be analyzed easily inside a Jupyter notebook in Azure Machine Learning. Overall, this lab helped me understand how data ingestion, storage organization, ETL steps, performance optimization, and cross-service integration work together in an end-to-end Azure analytics workflow.
# code for this lab uploaded as word file in d2l droupbox with all steps screenshoots 

# lab3 - NLP Feature Engineering Pipeline (Summary)
This lab focused on building a complete text-processing and feature-engineering
pipeline using Azure Databricks and Spark. The goal was to transform raw user
reviews into a rich, structured dataset that can be used later for analysis
and machine-learning tasks.

Throughout the lab, I learned how to:
- Connect Databricks to Azure Data Lake Storage (ADLS)
- Clean and preprocess raw text using regex and Spark UDFs
- Compute sentiment scores using NLTK’s VADER analyzer
- Extract TF-IDF features efficiently using scikit-learn
- Generate semantic embeddings using SentenceTransformer (BERT)
- Add advanced linguistic features such as readability, subjectivity,
  lexical diversity, and average word length
- Consolidate all engineered features into a final Delta table

By the end of the lab, I created a complete NLP feature-engineering workflow and
gained practical experience combining Spark, Python NLP libraries, and cloud
storage. This prepared the dataset for future machine-learning modeling.

# Lab4 - Text Feature Engineering in Azure
In this lab, I learned how to transform raw Goodreads review text into meaningful numerical features that can be used by machine-learning models. I started from the curated Gold dataset and applied different text-cleaning steps such as lowercasing, removing punctuation, filtering short reviews, and normalizing URLs and numbers. Then, I extracted multiple types of text features, including basic linguistic features like word and character counts, sentiment scores using VADER/TextBlob, and TF-IDF representations using scikit-learn. I also generated more advanced semantic embeddings using transformer-based models such as Sentence-BERT to capture the deeper meaning of each review. In addition, I created extra features like readability, subjectivity, lexical diversity, and average word length to better describe writing style and complexity. Finally, I combined all engineered features with metadata into a single, structured dataset and saved it into the Gold layer for downstream modeling. Overall, this lab helped me understand how text is converted into quantitative features, why preprocessing matters, and how different types of features capture sentiment, structure, and semantic meaning in natural language.

