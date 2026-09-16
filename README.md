# Hisafa (حِصافة) — Financial Intelligence Platform

A multi-user web platform that analyzes small business expenses and turns them into actionable insights for decision-making.

🔗 **Live Demo:** https://hisafa.onrender.com

## Features

- **Multi-user authentication** — secure registration, login, and session management with hashed passwords
- **Data isolation** — each account only sees its own expense data
- **Full expense management (CRUD)** — add, view, edit, and delete expenses directly from the dashboard
- **Interactive dashboard** showing:
  - Total expenses
  - Expenses grouped by category
  - Expenses grouped by month
  - Next month's spending forecast
- **Smart Insights** — automatic month-over-month trend analysis
- **Budget Alerts** — flags categories that exceed or approach preset spending limits
- **Recommendations** — rule-based suggestions when spending patterns look risky
- **"Ask Hisafa"** — a natural-language Q&A assistant that answers questions about your expenses (e.g. "how much did I spend this month?", "what's my top category?")
- **Modern responsive UI** — dark theme, custom logo, animations, mouse-tracking glow effect

## Tech Stack

- **Backend:** Python 3.12, Flask
- **Database:** SQLite
- **Security:** Werkzeug password hashing, parameterized SQL queries, Flask sessions
- **Frontend:** HTML, CSS (custom, no framework), vanilla JavaScript
- **Deployment:** Render
- **Version Control:** Git / GitHub

## Project Structure

hisafa/
├── app.py            # Flask routes: landing page, auth, dashboard, expense CRUD, Q&A assistant
├── db_helper.py       # All database logic (users, expenses, analytics, Q&A engine)
├── static/
│   └── logo.png        # App logo
├── requirements.txt
└── README.md

## Security

- Passwords are hashed with Werkzeug (generate_password_hash / check_password_hash) — never stored in plain text
- All SQL queries use parameterized statements to prevent SQL Injection
- Server-side input validation on all forms
- Session-based route protection (dashboard, add, edit, delete, and ask all require login)
- Each user's data is scoped by user_id at the database level, including edit/delete operations
- Secret key loaded from environment variable, not hardcoded

## How It Works

1. A business creates an account and logs in
2. They manage their expenses (add, edit, delete) through the dashboard
3. The dashboard aggregates this data using SQL (SUM, GROUP BY, strftime)
4. A simple forecasting model projects next month's spending based on recent growth rate
5. Rule-based logic flags budget overruns and generates written recommendations
6. Users can ask natural-language questions ("Ask Hisafa") and get answers generated from their real data using keyword-based intent matching

## Author

Ahmad Al Suliman — built as a hands-on learning project while transitioning toward Data/Network Engineering.