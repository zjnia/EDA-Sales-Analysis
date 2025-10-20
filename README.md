# EDA-Sales-Analysis
Exploratory Data Analysis on sales dataset using Python (Pandas, Seaborn)

pip install kaggle
kaggle datasets download -d <Aman Sharma>/<Sample Superstore Dataset>
unzip <dataset-name>.zip -d data/

import pandas as pd

# مسیر به فایل CSV
df = pd.read_csv('data/sales_data.csv', parse_dates=['Date'], dayfirst=True, low_memory=False)

# بررسی اولیه
print(df.shape)
display(df.head())
df.info()
df.describe()
df.to_csv('data/sales_data_cleaned.csv', index=False)
pip install pandas sqlalchemy sqlite3
import pandas as pd
from sqlalchemy import create_engine

df = pd.read_csv('data/sales_data.csv')
engine = create_engine('sqlite:///data/sales.db')
df.to_sql('sales', engine, if_exists='replace', index=False)


