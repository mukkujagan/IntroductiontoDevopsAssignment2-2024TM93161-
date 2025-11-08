# ACEest Fitness Tracker — Web Application (Assignment-ready README)

**Version:** 1.2.2 (Web conversion from Tkinter)

**Author:** (Your Name) — replace with your details for submission

**Overview**

ACEest Fitness Tracker is a lightweight Flask web application converted from an original Tkinter desktop GUI. The app helps users log workout sessions, view summaries and progress, and follow suggested workout plans and diet guidance. It is designed as a single-user educational application suitable for course assignments where the primary goals are: demonstrating web conversion of a desktop app, server-side plotting with Matplotlib, data persistence with JSON, and an introduction to Flask + Jinja templating.

This README explains the project structure, features, data model, setup steps, application flow, and evaluation notes tailored for an assignment submission.

---

## Table of Contents

1. Features (detailed)
2. Architecture & design decisions
3. Project structure and files
4. Data model (sample JSON)
5. Installation & quick start (detailed)
6. How to use the app (user flows)
7. Implementation notes (key functions & endpoints)
8. Progress charts and server-side rendering
9. Limitations & security considerations
10. Next improvements (grading-oriented enhancements)
11. Testing & how to verify requirements
12. Submission checklist for assignment
13. License & acknowledgements

---

## 1. Features (detailed)

* **Workout logging**

  * Log sessions with category: *Warm-up*, *Workout*, *Cool-down*.
  * Each entry contains: date, start time (optional), duration (minutes), category, and optional notes.
* **Weekly and session summaries**

  * Aggregates total minutes per week and per session type.
  * Shows a simple table and provides totals to evaluate weekly compliance.
* **Predefined workout plan suggestions**

  * Lightweight plan suggestions for common goals (e.g., weight loss, muscle gain, maintenance).
  * Plans are static JSON structures that can be extended.
* **Diet guidance**

  * Static diet tips and macronutrient goals mapped to fitness objectives (lose, maintain, build).
* **Progress page**

  * Server-side Matplotlib bar and pie charts showing time per category and distribution of workouts.
  * Charts are generated as PNG images and served by Flask endpoints.
* **Simple persistence**

  * All workout history stored in `data.json`. First-run creates the file automatically.
* **Minimal frontend**

  * Jinja2 templates for rendering pages; CSS for simple styling in `static/style.css`.

---

## 2. Architecture & design decisions

**Why Flask?**

* Lightweight microframework well suited for converting simple desktop apps to the web.
* Easy templating with Jinja2 and straightforward routing for small projects.

**Why JSON for persistence?**

* Simplicity for single-user assignments and fast prototyping.
* Low setup overhead for graders; no DB server needed.

**Server-side plotting**

* Matplotlib used to render charts on the server side because it mirrors the original desktop setup and avoids introducing frontend libraries. This keeps dependencies minimal for an assignment. For production, Chart.js or D3 on the client would be preferred.

**Single-user design**

* The current codebase intentionally targets a single user to keep the scope manageable for a coursework submission. Migration steps to SQLite/Postgres are outlined below.

---

## 3. Project structure and files

```
ACEest_Fitness/
├─ app.py                     # Flask app entrypoint
├─ ACEest_Fitness-V1.2.2.py   # Original Tkinter reference script
├─ requirements.txt           # Python dependencies
├─ data.json                  # Created automatically at runtime
├─ templates/
│  ├─ base.html
│  ├─ index.html
│  ├─ log_session.html
│  ├─ summary.html
│  ├─ progress.html
│  └─ plans.html
├─ static/
│  ├─ style.css
│  └─ images/                 # optional static assets
├─ README.md                  # This file
```

---

## 4. Data model (sample JSON)

`data.json` stores a top-level object with an array of `sessions` and optional `meta` information. Example:

```json
{
  "meta": {
    "created_at": "2025-11-08T09:00:00+05:30",
    "user": "student"
  },
  "sessions": [
    {
      "id": 1,
      "date": "2025-11-01",
      "start_time": "07:30",
      "duration_minutes": 20,
      "category": "Warm-up",
      "notes": "light jog"
    },
    {
      "id": 2,
      "date": "2025-11-01",
      "start_time": "07:50",
      "duration_minutes": 40,
      "category": "Workout",
      "notes": "upper-body strength"
    }
  ]
}
```

**Notes:**

* `id` is incremental for convenience.
* `date` is ISO `YYYY-MM-DD` for simple parsing and grouping.

---

## 5. Installation & quick start (detailed)

**Preconditions**: Python 3.9+ recommended.

1. Clone the repository (or unzip the project folder into your workspace).
2. Create and activate a virtual environment.

```bash
# macOS / Linux
python -m venv .venv
source .venv/bin/activate

# Windows (PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Run the Flask server

```bash
# default host 127.0.0.1 port 5000
python app.py
```

5. Open the app in a browser: `http://127.0.0.1:5000`

**Optional environment variables**

```bash
FLASK_HOST=0.0.0.0
FLASK_PORT=8000
FLASK_DEBUG=false
```

Set these before running the server to change host/port/debug behaviour.

---

## 6. How to use the app (user flows)

1. **Home page** — shows summary cards and navigation.
2. **Log session** — enter date, duration, category, and notes. Submit to append to `data.json`.
3. **View summary** — shows weekly totals and a session table.
4. **Progress** — displays bar chart (minutes per category) and pie chart (distribution across categories).
5. **Plans & Diet** — static pages with suggested plans and diet tips.

---

## 7. Implementation notes (key functions & endpoints)

* `load_data()` / `save_data()` — simple JSON read/write helpers in `app.py`.
* Routes (examples):

  * `GET /` — Home page
  * `GET /log` — Form to log a session
  * `POST /log` — Accepts form data and saves a session
  * `GET /summary` — Weekly and session summary
  * `GET /progress` — Renders progress page
  * `GET /charts/bar` — Returns PNG of bar chart
  * `GET /charts/pie` — Returns PNG of pie chart

**Important snippets**

* Save helper pseudocode:

```python
def save_data(data):
    with open('data.json', 'w') as f:
        json.dump(data, f, indent=2)
```

* Chart rendering (Matplotlib) pseudocode:

```python
@app.route('/charts/bar')
def bar_chart():
    fig, ax = plt.subplots()
    ax.bar(categories, minutes)
    buf = io.BytesIO()
    fig.savefig(buf, format='png')
    buf.seek(0)
    return send_file(buf, mimetype='image/png')
```

---

## 8. Progress charts and server-side rendering

* Matplotlib runs on the server to produce PNG images. This is simple for an assignment but has trade-offs: heavier CPU usage and no interactive charts.
* Charts produced:

  * **Bar chart** — total minutes per category for the selected period.
  * **Pie chart** — percentage distribution across categories.

**How to test charts**

* After logging multiple sessions, visit `/progress` and verify images load. If images are blank, ensure Matplotlib backend is correctly installed (it uses non-interactive Agg backend by default in this project).

---

## 9. Limitations & security considerations

* **Single-user**: `data.json` is not suitable for multiple users. Concurrent writes may corrupt the file.
* **No authentication**: anyone who can access the server can view and add sessions.
* **Input validation**: minimal validation exists. Validate dates, numeric durations and sanitize notes before production use.
* **Not production-ready**: no HTTPS, no containerization, and no input sanitization strong enough for production.

---

## 10. Next improvements (graded-enhancing suggestions)

To get a higher grade and show deeper understanding, implement one or more of the following:

1. **User authentication (Flask-Login)**

   * Add multi-user support and a `user_id` key to sessions. Secure pages per user.
2. **Database persistence**

   * Replace `data.json` with SQLite via SQLAlchemy. Provide migration script and models.
3. **Client-side charts**

   * Use Chart.js for interactive charts and move heavy plotting to the browser.
4. **API endpoints & AJAX**

   * Create a RESTful API (`/api/sessions`, `/api/summary`) and make the UI fetch data asynchronously.
5. **Export & import**

   * Allow CSV/JSON export of sessions and importing historical data.
6. **Unit & integration tests**

   * Add pytest tests for routes, data helpers, and chart functions.
7. **Dockerfile**

   * Provide a Dockerfile and `docker-compose.yml` for reproducible environment and easy grading.

---

## 11. Testing & how to verify requirements

**Manual checks for graders:**

* Start server and create at least 5 sessions across different dates and categories.
* Visit `/summary` to confirm aggregate totals match manual calculations.
* Visit `/progress` and verify bar/pie charts reflect logged data.

**Automated tests (recommended)**

* Write pytest tests for `load_data()`/`save_data()` and chart endpoints returning `200` with an image mimetype.

---

## 12. Submission checklist for assignment

* [ ] Include `app.py`, `templates/`, `static/`, `requirements.txt`, and `ACEest_Fitness-V1.2.2.py`.
* [ ] Ensure `README.md` (this file) is updated with your name and instructions used to run locally.
* [ ] Optional but recommended: include a short `demo.mp4` or GIF showing adding sessions and charts updating.
* [ ] If you implemented DB/auth changes, include migration scripts and sample credentials for testing.

---

## 13. License & acknowledgements

This project is currently marked **Internal / Unspecified**. Add a proper license file (for example, MIT) if you plan to publish or share the code.

---

If you want, I can also:

* Convert this README into a polished PDF for submission.
* Generate sample test data and a demo script to populate `data.json`.
* Provide a Dockerfile and `docker-compose.yml` to make grading frictionless.

**End of document**
