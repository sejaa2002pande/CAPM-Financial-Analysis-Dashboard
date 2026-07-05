# 📈 CAPM Financial Analysis Web Application

_Building an interactive financial analytics dashboard using **Python**, **Streamlit**, **Yahoo Finance**, and **Plotly** to estimate stock Beta and expected returns using the **Capital Asset Pricing Model (CAPM)**._

---

## 🌐 Live Demo

🚀 **Try the Application Here**

👉 https://capm-financial-analysis-dashboard.streamlit.app/

---

## 📌 Table of Contents

- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#features">Features</a>
- <a href="#application-pages">Application Pages</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#application-workflow">Application Workflow</a>
- <a href="#application-preview">Application Preview</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#future-improvements">Future Improvements</a>
- <a href="#author--contact">Author & Contact</a>

---

<h2><a class="anchor" id="overview"></a>Overview</h2>

This project is an interactive financial analysis web application built using **Python** and **Streamlit** that implements the **Capital Asset Pricing Model (CAPM)** to estimate expected stock returns based on market risk.

The application retrieves historical stock market data from **Yahoo Finance**, calculates **Beta values**, estimates **expected returns**, and visualizes stock performance through interactive dashboards.

This project demonstrates practical applications of:

- Financial Analytics
- Data Analysis
- Time Series Analysis
- Interactive Dashboard Development
- Python Web Applications

---

<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

Investors often need to determine whether a stock provides sufficient return relative to its level of market risk.

This project helps users:

- Analyze historical stock performance
- Compare multiple stocks simultaneously
- Calculate Beta values
- Estimate expected returns using CAPM
- Visualize historical and normalized stock prices
- Understand the relationship between stock performance and the S&P 500

---

<h2><a class="anchor" id="features"></a>Features</h2>

### 🏠 Home Dashboard

- Select up to four stocks
- Choose investment duration
- Download historical stock data
- Display stock price tables
- Compare stock performance

### 📊 Financial Visualization

- Historical Stock Price Comparison
- Normalized Stock Price Comparison
- Interactive Plotly Charts

### 📈 CAPM Analysis

- Calculate Beta Value
- Estimate Expected Return
- Compare against the S&P 500
- Scatter Plot with Regression Line

---

<h2><a class="anchor" id="application-pages"></a>Application Pages</h2>

### 🏠 CAPM Return

The main dashboard where users can:

- Select up to four stocks
- Choose the investment period
- View historical stock prices
- Compare normalized stock performance
- Calculate Beta values for multiple stocks
- Estimate expected returns using CAPM

---

### 📊 Calculate Beta

A dedicated page for analyzing an individual stock.

Features include:

- Select a single stock
- Calculate its Beta value
- Estimate expected return using CAPM
- Visualize the relationship between the selected stock and the S&P 500 using a regression plot

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- Python
- Streamlit
- Pandas
- NumPy
- Plotly
- yFinance
- Pandas DataReader
- Visual Studio Code
- Git & GitHub

---

<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```text
CAPM/
│
├── CAPM_Return.py
├── capm_functions.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── pages/
│   └── Calculate_Beta.py
│
├── images/
│   ├── home_page.png
│   ├── comparison_dashboard.png
│   ├── beta_results.png
│   └── beta_analysis.png
```

---

<h2><a class="anchor" id="application-workflow"></a>Application Workflow</h2>

1. Select up to four stocks.
2. Choose the investment duration.
3. Download historical market data using Yahoo Finance.
4. Compare historical stock prices.
5. Normalize stock prices for fair comparison.
6. Calculate Beta values for selected stocks.
7. Estimate expected returns using the CAPM formula.
8. Visualize the relationship between stock prices and the S&P 500.

---

<h2><a class="anchor" id="application-preview"></a>Application Preview</h2>

### 🏠 Home Dashboard

Interactive dashboard for selecting stocks, defining the investment period, and previewing historical stock data.

![Home Dashboard](images/home_page.png)

---

### 📊 Stock Comparison Dashboard

Compare historical stock prices and normalized performance against the S&P 500 using interactive Plotly visualizations.

![Comparison Dashboard](images/comparison_dashboard.png)

---

### 📈 CAPM Beta & Expected Return

Displays calculated Beta values and expected returns for the selected stocks using the Capital Asset Pricing Model.

![Beta Results](images/beta_results.png)

---

### 📉 Individual Stock Beta Analysis

Scatter plot illustrating the relationship between an individual stock and the S&P 500 with a regression line used for Beta estimation.

![Beta Analysis](images/beta_analysis.png)

---

<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

### Clone the Repository

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/CAPM-Financial-Analysis-Dashboard.git
```

### Navigate to the Project Folder

```bash
cd CAPM-Financial-Analysis-Dashboard
```

### Create a Virtual Environment

```bash
python -m venv venv
```

### Activate the Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

**macOS / Linux**

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Streamlit Application

```bash
streamlit run CAPM_Return.py
```

---

<h2><a class="anchor" id="future-improvements"></a>Future Improvements</h2>

This repository currently contains **Part 1** of the project.

Upcoming enhancements include:

- Portfolio Analysis Dashboard
- Portfolio Risk Analysis
- Portfolio Optimization
- Sharpe Ratio & Risk Metrics
- Efficient Frontier Visualization
- Additional Financial KPIs
- Streamlit Cloud Deployment

---

<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Sejal Pande**

**Aspiring Data Analyst | Python | SQL | Power BI | Financial Analytics**

📧 Email: **pandesejal06@gmail.com**

🔗 LinkedIn: **https://www.linkedin.com/in/sejal-pande**

🐙 GitHub: **https://github.com/sejaa2002pande**

---

## ⭐ Support

If you found this project helpful or interesting, please consider giving it a ⭐ on GitHub.

---

## 📄 License

This project is intended for educational and portfolio purposes.