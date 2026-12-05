# 🍽 Restaurant Calculator

A bilingual (বাংলা / English) restaurant billing system with staff login, role-based access and an admin panel.
Built with **Flask** and **SQLite**. Runs on any Python host, including PythonAnywhere.

> রেস্টুরেন্টের জন্য বিলিং সফটওয়্যার: স্টাফ লগইন, অ্যাডমিন প্যানেল, কে কখন লগইন করল ও কে বিল করল, সব দেখা যায়।

## Features

- **Billing:** menu grid with search and categories, quantities, discount (amount or %), service charge, VAT, change calculation, printable receipts (80 mm, 58 mm, A4)
- **Languages:** বাংলা and English, switchable at any time, including receipts and default menu
- **Currencies:** BDT ৳, USD $, GBP £. Each bill stores its own currency
- **Two login pages:** staff login (`/login`) and a separate admin login (`/admin/login`)
- **Roles:**

  | Role | Can do |
  |---|---|
  | Employee | Create bills, view own bills |
  | Manager | Billing, edit menu and settings, view all reports, delete bills |
  | Admin | Everything above, plus user management and logs |

- **Admin panel:** all IDs (admin, managers, employees and who reports to whom), create / disable / delete users, reset passwords, sales per user, bill list with the creator of each bill, login / logout / failed-login log with IP
- **Reports:** date filters, top sellers, payment split, CSV export

## Security

- Passwords stored as salted hashes (Werkzeug)
- 30 minute idle session timeout; HttpOnly, SameSite and Secure cookies
- CSRF token on every state-changing request
- 5 wrong attempts lock the ID for 10 minutes
- Bill totals are recalculated on the server, so the browser cannot alter prices
- Security headers (CSP, X-Frame-Options, nosniff)
- No default password: the first admin is created by you on the command line

No software is perfectly secure. Use a strong admin password, keep HTTPS on, and back up the database.

## Project structure

```
app.py                 Flask app: routes, auth, API, admin
init_db.py             Creates the database and the first admin
schema.sql             SQLite tables (users, bills, activity, kv)
wsgi.py                WSGI entry for PythonAnywhere
requirements.txt
templates/
  app_shell.html       The restaurant calculator UI
  login.html           Staff and admin login
  admin.html           Admin panel
```

## Run locally

```bash
pip install -r requirements.txt
python init_db.py                      # create your admin account
INSECURE_COOKIES=1 python app.py       # local http only; open http://127.0.0.1:5000
```

On Windows PowerShell: `$env:INSECURE_COOKIES="1"; python app.py`

## Deploy on PythonAnywhere

1. Open a **Bash console** (Dashboard → Consoles → Bash) and run:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git restaurant-calculator-app
   cd restaurant-calculator-app
   mkvirtualenv rc --python=python3.11
   pip install -r requirements.txt
   python init_db.py
   ```
2. **Web** tab → *Add a new web app* → *Manual configuration* → Python 3.11
3. Set the virtualenv path to `/home/<USERNAME>/.virtualenvs/rc`
4. Open the WSGI configuration file and replace its contents with `wsgi.py` (change `USERNAME` and the folder name if different)
5. Turn on **Force HTTPS**, then click **Reload**
6. Staff login: `https://<USERNAME>.pythonanywhere.com/login`
   Admin login: `https://<USERNAME>.pythonanywhere.com/admin/login`

To update later: `git pull`, then Reload on the Web tab.

## First use

1. Log in at `/admin/login` with the admin ID you created
2. Create managers, then employees (assign each employee a manager)
3. Managers log in at `/login`, set restaurant name, currency, VAT and the menu in Settings and Menu
4. Staff start billing

Forgot the admin password? Run `python init_db.py reset`.

## Backup

All data is in `data/restaurant.db` and is excluded from Git. Download it regularly from the PythonAnywhere **Files** tab. Never commit the `data/` folder.

## Roadmap

- More new features, added step by step
- Remaining Bengali-only texts (help section, some messages) to be translated

## License

Add your license here (for example MIT), or keep the code private.


# Restaurant Calculator (Flask + SQLite)

Staff login (`/login`) for employees & managers; separate admin login (`/admin/login`, small "Admin" link under the staff login).
Admin panel: all IDs (admin, managers, employees, who reports to whom), login/logout/failed-login log, and which user created each bill.
Roles: **employee** = billing + own bills only; **manager** = billing, menu, settings, all reports, delete bills; **admin** = everything + users + logs.
Totals are recalculated on the server, so the browser cannot change prices. Passwords are hashed; sessions expire after 30 min idle; 5 wrong tries = 10 min lock.

## Deploy on PythonAnywhere
1. Bash console: `git clone <your-repo> restaurant-calculator-app && cd restaurant-calculator-app`
2. `mkvirtualenv rc --python=python3.11 && pip install -r requirements.txt`
3. `python init_db.py` creates the database and your admin (you choose ID + password; forgot it? `python init_db.py reset`)
4. Web tab -> Add a new web app -> Manual configuration -> Python 3.11; virtualenv `/home/USERNAME/.virtualenvs/rc`
5. Replace the WSGI file contents with `wsgi.py` (change USERNAME), enable "Force HTTPS", Reload.
6. Point your portfolio's admin button to `https://USERNAME.pythonanywhere.com/admin/login`.

Local test: `pip install -r requirements.txt && python init_db.py && INSECURE_COOKIES=1 python app.py`

## Backup
Everything lives in `data/restaurant.db` (git-ignored). Download it regularly. Never commit `data/`.
