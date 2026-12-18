# CST1510 Data App

The CST1510 Data App is a Streamlit application which allows users to explore, search, sort and manage data through an interactive dashboard. It includes user registration and login, data visualisation, database management and an Ask AI feature to help users interact with the data.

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