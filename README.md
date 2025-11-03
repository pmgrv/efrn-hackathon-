# efrn-hackathon-
Call for Code 2025 POC
EFNR POC (Option A: Local)

Prereqs:
- Python 3.10+
- Node 16+ and npm
- From project root run backend then frontend.

Backend:
$ cd backend
$ python -m venv venv
$ venv\Scripts\activate  (Windows) OR source venv/bin/activate (mac/linux)
$ pip install -r requirements.txt
$ python app.py
Server runs at http://127.0.0.1:5000

Frontend:
$ cd frontend
$ npm install
$ npm start
Open http://localhost:3000

Notes:
- Default sample employees: EMP001, EMP002, EMP003, EMP999
- "Run Positive" uses selected employee and creates CLEARED transaction.
- "Run Negative" uses EMP999 (simulated risky) -> REJECTED.
- Use "Manual Override" button that appears after negative to override.
- Top bar has "Mark Visit" button which gives daily points.
- ITR notifications show upcoming country-level ITR due dates.

Good luck with your IBM Call for Code demo!
