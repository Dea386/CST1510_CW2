
<div align="center">

# CST1510CW2 

This app is aimed for users who have an intrest in accessing earthquake data which stores the information in (`Row ID`, `ID`, `Magnitude`, `Place`, `Time`, `Magnitude type`, `Significance`, `Tsunami`, and `Status`).

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/built%20with-Streamlit-ff4b4b.svg)](https://streamlit.io/)

[Demo Video](CST1510CW2\CST1510CW2VID.mp4)

<img src="assets/Dashboard.png" alt="Dashboard screenshot" width="800">

</div>

---

## About

This app lets anyone explore recent earthquake activity without writing code: you can log in, search and chart the data, edit records, and ask an AI questions about it. It is for students and anyone curious about earthquakes, which is free and needs no key. [USGS Earthquake Catalog API](https://earthquake.usgs.gov/fdsnws/event/1/query).

* **Secure login** — registration and sign-in with `bcrypt`-hashed passwords
* **SQLite database** — full CRUD using parameterised queries
* **Data & Dashboard pages** — filters, metrics, and charts built with Streamlit
* **AI chat page** — natural-language questions about the data powered by Groq (`openai/gpt-oss-120b`)
* **External data** — fetched and loaded automatically from the USGS Earthquake API via `fetch_data.py`

## Tech Stack

| Area | Tools |
| :--- | :--- |
| **Language** | Python 3.11+ |
| **Web App** | Streamlit |
| **Database** | SQLite |
| **Security** | `bcrypt`, Streamlit secrets |
| **Data** | `pandas`, `requests` |
| **AI** | Groq |

## Getting Started 

**Prerequisites:** Python 3.11+ and Git.

```powershell
git clone [https://github.com/Dea386/CST1510_CW2.git](https://github.com/Dea386/CST1510_CW2.git)
cd CST1510_CW2
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python fetch_data.py
python load_data.py
streamlit run main.py

## Configuration

The Ask AI page needs an API key. Copy the example file, then open the new file and replace the placeholder with your key:

```powershell
copy .streamlit\secrets.toml.example .streamlit\secrets.toml
```

```toml
AI_API_KEY = "your-key-here"
```

**Never commit `secrets.toml`.** Without a key, the rest of the app still works and the Ask AI page shows instructions instead.



## Usage

1. Register a new account and log in.
2. Open Data to search and sort the records.
3. Open Dashboard to pick a column, filter it, and view the charts.
4. Open Manage to add, edit, or delete a record.
5. Open Ask AI to ask questions about the data.

<img src="assets/Login.png" alt="Login page" width="400"> 
<img src="assets/Ask_AI.png" alt="Ask AI page" width="400">



## Project Structure

CST1510_CW2/
├── main.py                     # Streamlit entry point (login / register / home)
├── pages/
│   ├── 1_Data.py               # View, search, and sort the data
│   ├── 2_Dashboard.py          # Metrics and charts
│   ├── 3_Manage.py             # Add, edit, and delete records
│   └── 4_Ask_AI.py             # AI chat about the data
├── app_model/
│   ├── __init__.py
│   ├── db.py                   # Database connection
│   └── schema.py               # Table definitions
├── tests/
│   └── test_project.py         # pytest unit tests
├── DATA/                       # raw.csv (app.db is created locally, not committed)
├── fetch_data.py               # Gets data from the USGS API and cleans it
├── load_data.py                # Loads raw.csv into SQLite
├── .streamlit/
│   └── secrets.toml.example
├── requirements.txt
├── .gitignore
└── README.md

## Security

* Passwords are hashed and salted with bcrypt; plain-text passwords are never stored.
* All SQL uses parameterised queries to prevent SQL injection.
* Protected pages call require_login() and halt execution for logged-out users.
* Protected pages check st.session_state and redirect logged-out users to the login page.

## Deployment

Deployed on Streamlit Community Cloud:

Live app: https://cst1510cw2-cqphufkrrunog157gfbnzr.streamlit.app/

The hosted copy starts with an empty database, so register a new account to try it.


## Author

Dea Kambo· MO1112916 · [GitHub](https://github.com/Dea386)
Built for **CST1510**, Middlesex University.

## Acknowledgements
[**Data:** * USGS Earthquake Catalog API] 
(https://earthquake.usgs.gov/fdsnws/event/1/query)
* **Libraries:** [requests](https://docs.python-requests.org/en/latest/index.html),  [Streamlit](https://docs.streamlit.io/), [bcrypt](https://pypi.org/project/bcrypt/), [pandas](https://pandas.pydata.org/) [Groq] (https://console.groq.com/home)
* **Generative AI:** [Claude] (https://claude.ai/new)