# CSCI316 Machine Learning Project

Predicting expensive higher education programs in Dubai using PySpark and Logistic Regression with Bagging Ensemble.

## Prerequisites

- Docker Desktop for Windows

## Quick Start

1. **Install Docker Desktop** from [docker.com](https://www.docker.com/products/docker-desktop)

2. **Navigate to project directory:**
   ```bash
   cd "c:\Users\SWIFT 3\Downloads\CSCI316_project_files"
   ```

3. **Build and run:**
   ```bash
   docker-compose up --build
   ```

4. **Access Jupyter Lab:**
   - Open browser to `http://localhost:8888`
   - Open and run `main.ipynb`

5. **Stop container:**
   ```bash
   docker-compose down
   ```

## Ports

- `8888` - Jupyter Lab
- `4040` - Spark UI

## Project Details

- **Dataset**: `higher_education_programs_dubai.csv`
- **Model**: Logistic Regression with Bagging (7 models)
- **Metrics**: Accuracy, Precision, Recall, F1-Score