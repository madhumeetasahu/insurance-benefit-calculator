Insurance Benefit Calculator

A full-stack web application that calculates year-by-year insurance policy illustrations, including premium schedules, bonus accrual, and maturity values.

Tech Stack

Backend: Python · FastAPI · · PostgreSQL
Frontend: React 
Project Structure

insurance-benefit-calculator/
├── app/
│   ├── main.py              # FastAPI app entry point, CORS config
│   ├── config.py            # Environment variable settings
│   ├── database.py          # SQLAlchemy engine & session
│   ├── models/
│   │   └── calculation.py   # SQLAlchemy ORM model
│   ├── schemas/
│   │   └── policy.py        # Pydantic request schema
│   ├── routes/
│   │   └── policy.py        # POST /calculate endpoint
│   ├── services/
│   │   └── calculation.py   # Illustration calculation logic
│   └── utils/
│       ├── age.py           # Age calculation from DOB
│       └── validation.py    # Business rule validation
├── .env                     # Environment variables (not committed)
└── frontend/
    ├── src/
    │   └── App.js           # React UI with form and results table
    └── package.json
Getting Started

Prerequisites

Python 3.9+
Node.js 18+
PostgreSQL
Backend Setup

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install fastapi uvicorn sqlalchemy psycopg2-binary python-dotenv

# Configure environment variables
cp .env.example .env  # then edit .env with your DB credentials
.env format:

DATABASE_URL=postgresql://<user>@localhost/insurance_db
SECRET_KEY=your_secret_key
ALGORITHM=HS256
# Create the database
createdb insurance_db

# Run the backend
uvicorn app.main:app --reload
The API will be available at http://127.0.0.1:8000.

Frontend Setup

cd frontend
npm install
npm start
The React app will open at http://localhost:3000.

API

POST /calculate

Calculates a year-by-year policy illustration.

Request body:

Field	Type	Description
dob	date	Date of birth (YYYY-MM-DD)
premium	float	Annual premium amount
sum_assured	float	Policy sum assured
policy_term	int	Duration of the policy in years
premium_term	int	Number of years premiums are paid
frequency	string	yearly, half-yearly, or monthly
Validation rules:

Age at entry: 23–56
Premium: ₹10,000–₹50,000
Premium term: 5–10 years
Policy term: 10–20 years
Policy term must be greater than premium term
Sum assured ≥ max(10× premium, ₹5,00,000)
Response:

{
  "age": 35,
  "illustration": [
    {
      "year": 1,
      "age": 36,
      "premium_paid": 20000,
      "total_premium": 20000,
      "bonus": 500.0,
      "total_bonus": 500.0,
      "maturity": 0.0
    },
    ...
  ]
}
The maturity field is non-zero only in the final policy year, where it equals sum_assured + total_bonus.

Bonus Rate Schedule

Policy Year	Annual Bonus Rate
1–5	2.5%
6–10	3.0%
11–15	3.5%
16+	4.0%
Bonus is calculated as sum_assured × rate per year and accumulates over the policy term.

Database

Each successful calculation is persisted to a calculations table with fields: premium, sum_assured, policy_term, premium_term, and frequency.
