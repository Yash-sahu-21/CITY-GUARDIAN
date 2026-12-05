# CITY-GUARDIAN
Built using AI for the Best Use of Gemini hackathon. AI City Guardian is a Pan-India smart city platform powered by Google Gemini for bilingual civic issue reporting, GPS map pinpointing, AI triage, and photo-verified municipal resolution.
# 🛡️ City Guardian

**"See a Problem. Report It. Improve Your City."**

City Guardian is a civic issue reporting and management web application and installable Android Progressive Web App (PWA) powered by **Flask**, **SQLite**, **Leaflet.js / OpenStreetMap**, and the **Google Gemini API** (`google-genai` Python SDK).

---

## ✨ Key Features

### Citizen Experience
- **Compulsory Sign In (Name + Contact Number)**: Citizens sign in using their full name and 10-digit contact number before creating or tracking reports.
- **Photo Upload & Mobile Camera Capture**: Upload from gallery or capture directly on Android mobile (`capture="environment"`).
- **Google Gemini Multimodal Image Analysis**:
  - Identifies civic issue categories (*Garbage, Road damage, Potholes, Water leakage, Broken streetlights, Drainage problems, Other civic issues*).
  - **Honesty Safeguard**: If a photo is blurry, dark, or unrelated to a civic issue, Gemini asks the citizen to upload a clearer photo rather than inventing results.
  - Generates professional complaint descriptions in **English** and **Hindi** (editable before submission).
  - Suggests priority (*Low, Medium, High, Critical*) with a rationale for human review.
- **Jabalpur Street-Level Map & GPS Pinning**: Defaults to Jabalpur (`23.1815° N, 79.9864° E`) with Leaflet.js + OpenStreetMap and browser GPS support.
- **Duplicate Complaint Assistance**: Checks nearby/similar reports using Gemini to flag potential duplicates for human review.
- **Tracking, Proof Photos & Notifications**: Unique complaint IDs (`ACG-YYYY-XXXX`), status timeline, notifications, and visibility of **after-completion proof photos** uploaded by administrators.

### Administrator Console
- **2-Layer Admin Security**:
  - **Layer 1**: Official Admin ID + Password.
  - **Layer 2**: Department Security PIN (`ADMIN_LAYER2_CODE` in `.env`).
- **KPI Dashboard & Analytics**: Live counts for Total, Submitted, Under Review, In Progress, Resolved, and Rejected complaints with Chart.js visualizations and an interactive city map.
- **Verify, Progress & Completion Proof**: Search, filter, inspect photos and AI analysis, update status (`Submitted` → `Under Review` → `In Progress` → `Resolved` / `Rejected`), add remarks, and upload an **after-completion proof photo** when resolving a complaint.
- **Gemini AI City Insights**: Generates executive summaries, category trends, hotspot areas, and administrative recommendations from live database statistics.

### Progressive Web App (PWA)
- **Installable on Android**: Includes `manifest.json`, `service-worker.js`, app icons, and an install prompt.
- **Offline vs. Online**:
  - **Available Offline**: App shell (navigation, CSS, JS, icons) and the `/offline` page.
  - **Requires Internet**: Gemini image analysis, duplicate detection, AI City Insights, OpenStreetMap tiles, login, and complaint submission/sync.

> **Transparency Note**: City Guardian tracks civic reports locally in SQLite and provides AI-assisted priority and duplicate suggestions for human review. It does not automatically dispatch emergency services or submit tickets to external government portals.

---

## 📁 Project Structure

```text
AI-City-Guardian/
├── app.py                      # Main Flask application & REST APIs
├── config.py                   # Environment, map & security configuration
├── requirements.txt            # Python dependencies
├── .env.example                # Environment variable template
├── .gitignore
├── README.md
├── database/
│   └── schema.sql              # SQLite schema (users, complaints, images, history, remarks, notifications)
├── services/
│   ├── __init__.py
│   ├── db.py                   # SQLite connection, init_db(), demo seed data
│   └── gemini_service.py       # Official google-genai SDK integration
├── templates/
│   ├── base.html
│   ├── index.html              # Public landing page + map
│   ├── login.html              # Citizen (Name + Contact) & 2-Layer Admin login
│   ├── register.html
│   ├── citizen_dashboard.html
│   ├── report.html             # Photo upload + Gemini analysis + map picker
│   ├── complaint_details.html  # Timeline, remarks & after-completion photo
│   ├── admin.html              # Admin console + Chart.js + completion photo upload
│   └── offline.html
├── static/
│   ├── css/style.css
│   ├── js/
│   │   ├── script.js           # PWA & global UI
│   │   ├── report.js           # Report workflow
│   │   └── admin.js            # Admin charts, map, completion photo & insights
│   ├── icons/                  # PWA icons (192x192, 512x512, apple-touch-icon)
│   ├── manifest.json
│   └── service-worker.js
└── uploads/                    # Securely stored complaint & completion photos
```

---

## 🚀 Installation & Local Setup

### 1. Prerequisites
- Python **3.10+**
- A **Google Gemini API Key** from [Google AI Studio](https://www.google.com/search?q=https%3A%2F%2Faistudio.google.com%2Fapikey)

### 2. Create a Virtual Environment & Install Dependencies
```bash
cd AI-City-Guardian
python -m venv venv

# Windows:
venv\Scripts\activate
# macOS / Linux:
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure Environment Variables (`.env`)
Copy `.env.example` to `.env` and fill in your credentials:
```bash
cp .env.example .env
```
Edit `.env`:
```env
FLASK_SECRET_KEY=replace-with-a-random-64-char-string
FLASK_DEBUG=True
PORT=5000

GEMINI_API_KEY=AIzaSy...your-actual-key...
GEMINI_MODEL=gemini-2.5-flash
ADMIN_LAYER2_CODE=774422
```
> Never commit `.env` to GitHub. `.gitignore` already excludes it.

### 4. Initialize Database & Run Locally
`app.py` automatically creates `database/city_guardian.db` from `database/schema.sql` and seeds demo records on first run:
```bash
python app.py
```
Open **https://yash-sahu-21.github.io/CITY-GUARDIAN/** in your browser.

### 5. Demo Login Credentials
- **Citizen**: Name `Aarav Sharma` | Contact `9876543210`
- **Admin (2-Layer)**:
  - **Layer 1**: Official ID `JBP-ADM-001` | Password `Admin@123`
  - **Layer 2**: Security PIN `774422`

---

## 📱 Installing on Android (PWA)
1. Host the app over HTTPS (or test via `localhost` / port forwarding in Android Chrome).
2. Open the site in **Google Chrome for Android**.
3. Tap **Install App** in the navbar (or Chrome Menu `⋮` → **Add to Home screen / Install app**).

---

## 🛠️ Troubleshooting
- **`GEMINI_API_KEY is not configured`**: Make sure `.env` exists in the project root with a valid `GEMINI_API_KEY`, then restart `python app.py`.
- **`Unsupported file type` or upload error**: Upload PNG, JPG, JPEG, or WEBP under 8 MB (`MAX_CONTENT_LENGTH_MB` in `.env`).
- **Resetting the database**: Stop the server, delete `database/city_guardian.db`, and run `python app.py` again.
