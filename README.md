# MyStockPro

MyStockPro is a Django-based web application designed for stock price prediction and analysis. It features user authentication, company data management, fetching real-time historical stock data via an external API, and employing various machine learning models (Artificial Neural Network, SVR, Decision Tree, Linear Regression) for forecasting and analysis.

## Features

* **User Authentication:** Complete functionality for user registration, login, and profile updates.
* **Company Management:** Ability to view a list of companies and add new companies with their ticker symbols and images.
* **Historical Data Fetching:** Utilizes the Alpha Vantage API to retrieve daily historical stock data for any given ticker symbol.
* **Stock Price Prediction:** Predicts future stock prices using a Sequential Artificial Neural Network (ANN) model.
* **Stock Analysis & Visualization:** Analyzes and visualizes historical stock data (Open, High, Low, Close prices) using `matplotlib` and `pandas`.
* **Regression Modeling:** Demonstrates stock price forecasting using Support Vector Regression (SVR), Decision Tree Regression, and Linear Regression.

## Technologies Used

The project is built using the Django framework and several scientific/machine learning Python libraries.

* **Backend Framework:** Django (v4.0.3)
* **Database:**
    * Configured for **SQLite3** in `settings.py`
    * Code in `views.py` uses **MySQLdb** for database connectivity to a `stock_db`.
* **Data & ML Libraries:**
    * TensorFlow / Keras (for the main ANN prediction model)
    * Scikit-learn (`sklearn`)
    * Pandas (`pandas`)
    * NumPy (`numpy`)
    * Matplotlib (`matplotlib`)
* **APIs & External:**
    * Alpha Vantage (for historical stock data)
    * `requests`
    * `tweepy` and `textblob` (imported, suggesting potential for sentiment analysis)

## Setup and Installation

### 1. Prerequisites

You will need Python 3.x and access to a database.

* Python 3.x
* A MySQL server (recommended, based on `views.py` usage) OR default SQLite setup.

### 2. Clone the Repository

```bash
git clone <repository-url>
cd Mystockpro
3. Setup Python Environment and Dependencies
Create a virtual environment and install the required packages.

Bash

python -m venv venv
source venv/bin/activate  # On Linux/macOS
# .\venv\Scripts\activate # On Windows

# Install core dependencies (may need to adjust based on your specific OS/environment)
pip install django==4.0.3 pandas numpy matplotlib scikit-learn tensorflow keras requests MySQLdb textblob tweepy
Note on MySQLdb: The views.py file uses MySQLdb. You might need to install mysqlclient instead of or in addition to MySQLdb depending on your environment.

4. Database Configuration
The application expects a database connection for user and company data.

MySQL Setup (Recommended by views.py)
Start your MySQL server.

Create the database named stock_db.

The views.py connects with: MySQLdb.connect("localhost", "root", "", "stock_db"). You will need to ensure your MySQL credentials match this (or update the line in Mystockproapp/views.py).

The application expects at least two tables, as queried in views.py:

registration (columns implied: uname, email, password)

company (columns implied: name, symbol, image)

SQLite Setup (Based on settings.py)
The project is configured to use a default SQLite database file named db.sqlite3.

You would typically run migrations to create the required tables. Since models.py is empty, you would need to define the registration and company models if you want to use Django's ORM and migrations instead of the raw MySQLdb queries in views.py.

5. API Key Configuration
The application uses Alpha Vantage to fetch historical stock data.

The API key is currently hardcoded in Mystockproapp/views.py:

Python

# In Mystockproapp/views.py, inside gethistoricaldata(histo):
url = '[https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol='+histo+'&apikey=UO14NARJHGTEGBT4&datatype=csv](https://www.alphavantage.co/query?function=TIME_SERIES_DAILY&symbol='+histo+'&apikey=UO14NARJHGTEGBT4&datatype=csv)'
It is recommended to move this key (UO14NARJHGTEGBT4) to a secure environment variable or a dedicated settings file.

The views.py also contains hardcoded Twitter API keys (though unused in the provided code):

Python

ConsumerKey = "zS2ibMBtTpsDu8ekzIKJva8Mj"
ConsumerSecret = "EvsXL1zBLwFo78lHqRXI8Fv3N33uQq0w8620zyCxrE8WesFjVT"
AccessToken = "3041974901-ZRJqJQOUFzt4yiS3KGtd3CBnAocxh1NlUSNIC0x"
AccessTokenSecret = "zOOYb6u9OrWqz2mczVwOPnKAPvDfFappb2lR0VrrbzB1W"
6. Run the Application
Once dependencies are installed and the database is set up, you can start the Django server.

Bash

python manage.py runserver
The application should now be running at http://127.0.0.1:8000/
