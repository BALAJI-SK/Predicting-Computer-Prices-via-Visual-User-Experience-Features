# Predicting Computer Prices via Visual User-Experience Features

## 📋 Project Overview

This project implements a machine learning solution to predict computer prices based on visual user-experience features and technical specifications. The project combines traditional machine learning approaches with external data sources to create accurate price predictions for computers.

**Project Name:** The Visual Shopper  
**Course:** Machine Learning Project (Group 17)  
**Institution:** Dublin City University

## 🎯 Objectives

- Predict computer prices based on hardware specifications and user experience features
- Integrate external satisfaction scores (ACSI) to enhance prediction accuracy
- Compare multiple regression models to identify the best performer
- Provide insights into which features most significantly impact computer pricing

## 📊 Dataset

### Primary Dataset
- **Source:** `computer_prices_all.csv`
- **Features Include:**
  - Brand information
  - RAM capacity
  - Storage specifications
  - GPU details
  - Weight
  - Resolution
  - Price (target variable)

### External Data
- **ACSI Scores:** American Customer Satisfaction Index scores scraped from [theacsi.org](https://theacsi.org/industries/manufacturing/personal-computers/)
- **Purpose:** Incorporate brand satisfaction metrics to improve price predictions

## 🛠️ Technologies & Dependencies

### Core Libraries
```
pandas
numpy
seaborn
matplotlib
scikit-learn
xgboost
beautifulsoup4
requests
```

### Machine Learning Models
- **Ridge Regression:** Linear model with L2 regularization
- **Random Forest Regressor:** Ensemble learning method
- **XGBoost Regressor:** Gradient boosting framework

## 🚀 Installation & Setup

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Installation Steps

1. **Clone the repository:**
```bash
git clone https://gitlab.computing.dcu.ie/parthvijay.mhatre2/predicting-computer-prices-via-visual-user-experience-features.git
cd predicting-computer-prices-via-visual-user-experience-features
```

2. **Install required packages:**
```bash
pip install pandas numpy seaborn matplotlib scikit-learn xgboost beautifulsoup4 requests
```

3. **Launch Jupyter Notebook:**
```bash
jupyter notebook The_Visual_Shopper.ipynb
```

## 📖 Usage

### Running the Complete Pipeline

1. **Open the Jupyter Notebook:**
   - Launch `The_Visual_Shopper.ipynb` in Jupyter Notebook or Google Colab

2. **Execute cells sequentially:**
   - The notebook is organized into clear sections
   - Each section performs specific tasks in the ML pipeline

### Notebook Structure

#### 1. **Imports & Data Loading**
- Import necessary libraries
- Load the computer prices dataset
- Download dataset if not available locally

#### 2. **Data Cleaning (The Purge)**
- Remove outliers using quantile-based filtering
- Handle missing values
- Clean and standardize data formats

#### 3. **Feature Engineering**
- Scrape live ACSI satisfaction scores
- Map brand names to satisfaction scores
- Create derived features
- Encode categorical variables

#### 4. **Data Preparation**
- Split data into training and testing sets
- Prepare features and target variables
- Scale/normalize features as needed

#### 5. **Model Training & Evaluation**
- Train multiple regression models:
  - Ridge Regression
  - Random Forest Regressor
  - XGBoost Regressor
- Perform hyperparameter tuning using GridSearchCV
- Evaluate models using:
  - Mean Squared Error (MSE)
  - Mean Absolute Error (MAE)
  - R² Score

#### 6. **Hypothesis Testing**
- Statistical analysis of feature importance
- Validation of assumptions

#### 7. **Final Leaderboard**
- Compare model performance
- Select best performing model

#### 8. **Error Analysis & Visualization**
- Visualize prediction errors
- Analyze residuals
- Generate insights

## 📈 Key Features

### Data Processing
- **Automated Data Download:** Fetches dataset if not available locally
- **Web Scraping:** Real-time ACSI satisfaction scores
- **Outlier Removal:** Statistical filtering to improve model robustness
- **Feature Engineering:** Creation of meaningful derived features

### Model Training
- **Multiple Algorithms:** Comparison of Ridge, Random Forest, and XGBoost
- **Hyperparameter Tuning:** GridSearchCV for optimal parameters
- **Cross-Validation:** Robust model evaluation

### Visualization
- **Exploratory Data Analysis:** Distribution plots and correlation matrices
- **Model Performance:** Comparison charts and metrics
- **Error Analysis:** Residual plots and prediction vs actual visualizations

## 📊 Results

The project evaluates models based on:
- **R² Score:** Measure of variance explained
- **Mean Absolute Error (MAE):** Average prediction error
- **Mean Squared Error (MSE):** Penalized error metric

*Detailed results and model comparisons are available in the notebook outputs.*

## 📁 Project Structure

```
predicting-computer-prices-via-visual-user-experience-features/
│
├── README.md                          # This file
├── The_Visual_Shopper.ipynb          # Main Jupyter notebook
├── ml_project_group_17.pdf           # Project documentation
├── computer_prices_all.csv           # Dataset (auto-downloaded)
└── .git/                             # Git repository
```

## 🔍 Methodology

### 1. Data Collection
- Primary dataset: Computer specifications and prices
- External data: ACSI brand satisfaction scores via web scraping

### 2. Data Preprocessing
- Outlier detection and removal (95th percentile cap)
- Missing value handling
- Feature normalization

### 3. Feature Engineering
- Brand satisfaction score integration
- Categorical encoding
- Feature scaling

### 4. Model Development
- Baseline model establishment
- Multiple algorithm testing
- Hyperparameter optimization

### 5. Model Evaluation
- Train-test split validation
- Multiple performance metrics
- Error analysis

## 🤝 Contributing

This is an academic project for Machine Learning coursework. For questions or suggestions:

1. Open an issue in the GitLab repository
2. Contact the project team members

## 👥 Authors

**Group 17**  
Dublin City University  
Machine Learning Project

## 📄 License

This project is created for academic purposes as part of coursework at Dublin City University.

## 🙏 Acknowledgments

- **ACSI (American Customer Satisfaction Index):** For providing brand satisfaction data
- **Course Instructors:** For guidance and support
- **Dublin City University:** For providing resources and infrastructure

## 📚 References

- ACSI Personal Computers Industry Report: https://theacsi.org/industries/manufacturing/personal-computers/
- Scikit-learn Documentation: https://scikit-learn.org/
- XGBoost Documentation: https://xgboost.readthedocs.io/

## 🐛 Troubleshooting

### Common Issues

**Issue:** Dataset not downloading automatically  
**Solution:** Manually download `computer_prices_all.csv` and place it in the project directory

**Issue:** ACSI scraping fails  
**Solution:** The notebook includes fallback values; check internet connection

**Issue:** Missing dependencies  
**Solution:** Run `pip install -r requirements.txt` (create requirements.txt with all dependencies)

## 📞 Support

For technical issues or questions:
- Check the project documentation in `ml_project_group_17.pdf`
- Review the notebook comments and markdown cells
- Open an issue in the GitLab repository

---

**Last Updated:** November 2024  
**Version:** 1.0  
**Status:** Active Development
