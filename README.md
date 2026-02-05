# Building-a-Natural-Language-to-SQL-Generator

## Overview

This project demonstrates the creation of a **Natural Language to SQL (NL2SQL) Generator** using prompt engineering techniques. It transforms everyday human language queries into Structured Query Language (SQL) commands, enabling non-technical users to interact with databases effortlessly. The system leverages advanced AI models, specifically Google's Generative AI (Gemini), to interpret user intent and generate accurate SQL queries.

The project is implemented as a Jupyter Notebook and includes sample datasets for testing and demonstration purposes.

## Features

- **Natural Language Processing**: Converts plain English questions into SQL queries.
- **AI-Powered Generation**: Utilizes Google's Gemini AI model for intelligent query interpretation.
- **Database Integration**: Works with SQLite databases for query execution.
- **Data Analysis**: Includes pre-processed datasets and analysis summaries.
- **Prompt Engineering**: Demonstrates advanced prompting techniques for better AI responses.
- **Interactive Notebook**: Step-by-step implementation in Jupyter Notebook format.

## Technologies Used

- **Python**: Core programming language
- **Google Generative AI (Gemini)**: For natural language processing and SQL generation
- **SQLite**: Database engine for query execution
- **Pandas**: Data manipulation and analysis
- **Jupyter Notebook**: Interactive development environment

### Prerequisites

- Python 3.7+
- Google Cloud account with Generative AI API access
- Jupyter Notebook or JupyterLab



### Example Query

**Natural Language Input**: "Show me the average salary of employees in the IT department"

**Generated SQL**: `SELECT AVG(salary) FROM employees WHERE department = 'IT'`

## Dataset

The project includes several sample datasets:

- `employee_dataset_1000_records.csv`: Primary employee data
- `employee_dataset_data_dictionary.csv`: Data dictionary for the employee dataset
- `employee_dataset_summary_statistics.csv`: Statistical summary of employee data
- `department_analysis_summary.csv`: Department-wise analysis

These datasets are used for demonstration and testing the NL2SQL generator.

## Project Structure

```
├── Talk_to_Your_Data_Building_a_Natural_Language_to_SQL_Generator.ipynb  # Main notebook
├── employee_dataset_1000_records.csv                                    # Sample employee data
├── employee_dataset_data_dictionary.csv                                # Data dictionary
├── employee_dataset_summary_statistics.csv                             # Summary statistics
├── department_analysis_summary.csv                                     # Department analysis
└── README.md                                                           # This file
```

## Key Components

### 1. Data Loading and Preparation
- Load CSV datasets into Pandas DataFrames
- Create SQLite database tables
- Perform initial data exploration

### 2. AI Model Integration
- Configure Google Generative AI client
- Implement prompt engineering for SQL generation

### 3. Query Processing
- Define functions to convert natural language to SQL
- Execute generated queries on the database
- Display results in user-friendly format

### 4. Prompt Engineering Techniques
- Few-shot learning examples
- Context-aware prompting
- Error handling and refinement



## Contact

**Email** rohanpaswan001782@gmail.com
