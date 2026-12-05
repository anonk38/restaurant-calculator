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
