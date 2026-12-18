# CST1510 Data App

The CST1510 Data App is a Python-based Streamlit application that allows users to manage, view and explore COVID-19 country statistics. 
It provides user registration and login, a data dashboard, record management and an AI assistant to help users understand the dataset.

*Data:* COVID-19 by country from disease.sh https://disease.sh/v3/covid-19/countries

## Run it


python -m pip install -r requirements.txt
python fetch_data.py        # get the data from the API
python load_data.py         # put it in the database
streamlit run main.py       # start the app


To use the Ask AI page, copy ⁠ .streamlit/secrets.toml.example ⁠ to ⁠ .streamlit/secrets.toml ⁠ and put your key in it (never upload that file).

## What is in it

| File | Job |
|---|---|
| ⁠ fetch_data.py ⁠ | gets the data from the API |
| ⁠ load_data.py ⁠ | copies it into the database |
| ⁠ main.py ⁠, ⁠ pages/ ⁠ | the Streamlit app |
| ⁠ app_model/ ⁠ | the code: database, users, data, login state, AI |