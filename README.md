# Predict Missing Column Names with OpenChat 3.5

This project uses OpenChat 3.5, a large language model, to infer column names for a CSV file that has no headers. The code is implemented in a Jupyter Notebook (or can be run in a Kaggle Notebook or Google Colab Notebook) and runs entirely on your local machine.

## Overview

Many datasets come without column names, making them difficult to interpret or use. This notebook solves that problem by using a large language model to analyze the first few rows of the dataset and predict meaningful column names.

## Files

- `headless_llm_columns.ipynb`: Main notebook to run the column name prediction
- `labeled_dataset.csv`: Output file created after running the notebook, containing the inferred headers

## How to Use

### 1. Clone the Repository

```bash
git clone https://github.com/TLDWTutorials/LLM_HeaderlessData_Prediction.git
cd LLM_HeaderlessData_Prediction
```

### 2. Install Dependencies

Install the required Python libraries using pip:

```bash
pip install transformers accelerate bitsandbytes einops pandas
```
If using Jupyter, Google Colab or Kaggle Notebook, install modules within script

```bash
!pip install -q transformers accelerate bitsandbytes einops pandas
```

### 3. Launch Notebook and Upload CSV File 

Inside the notebook, you will be prompted to upload a CSV file that does not have headers. For example:

```bash
123, John Smith, john@example.com, 25
456, Jane Doe, jane@example.com, 30
...
```

### 4. Generate Column Names

The notebook uses OpenChat 3.5 to analyze the first few rows of your dataset and predict what each column likely represents. If the number of predicted names matches the number of columns, the headers are automatically applied.

### About OpenChat 3.5

OpenChat 3.5 is an open-source large language model based on the LLaMA-2 architecture. It is fine-tuned to follow instructions and is well-suited for natural language reasoning tasks such as analyzing tabular data and predicting column names.

### License

This project is open source and free to use. 

