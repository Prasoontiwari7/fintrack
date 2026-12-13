<div align="center">
  <img src="./docs/fintrack-visual.jpg" alt="FinTrack — AI Personal Finance & WhatsApp Automation" width="100%" />
</div>

<h1 align="center">FinTrack — AI Personal Finance &amp; WhatsApp Automation</h1>

<p align="center">
  <strong>Log expenses in natural Hinglish over WhatsApp/SMS — classified by a fine-tuned Google MuRIL Transformer, served via FastAPI, and visualized on a MERN analytics dashboard.</strong>
</p>

<p align="center">
  <a href="https://minor1-pearl.vercel.app">
    <img src="https://img.shields.io/badge/Live%20Demo-minor1--pearl.vercel.app-10B981?style=for-the-badge&logo=vercel&logoColor=white" alt="FinTrack Live Demo" />
  </a>
  <a href="https://github.com/Prasoontiwari7/fintrack">
    <img src="https://img.shields.io/badge/GitHub-Prasoontiwari7%2Ffintrack-181717?style=for-the-badge&logo=github&logoColor=white" alt="FinTrack Repo" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/MuRIL%20Transformer-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js%20%2F%20Express-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/React%2019%20%2B%20Vite-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Twilio%20WhatsApp-F22F46?style=flat-square&logo=twilio&logoColor=white" />
</p>

---

## Architecture

<div align="center">
  <img src="./docs/fintrack-architecture.svg" alt="FinTrack Hybrid AI & WhatsApp Pipeline" width="100%" />
</div>

### How the Hybrid NLP Pipeline Works
1. **Regex & Deterministic Rules (`backend/model-api/rules.py`):** Extracts monetary amounts (supporting currency symbols, decimals, and shorthand) and checks high-precision keyword patterns for common transactions.
2. **Fine-Tuned MuRIL Dual-Head Classifier (`backend/model-api/model.py`):** Built on `google/muril-base-cased` with a shared Transformer encoder and two linear heads predicting:
   - **Transaction Type:** `Income` vs `Expense`
   - **Category (15 classes):** `Apparel`, `Beauty`, `Education`, `Family`, `Festivals`, `Food`, `Gift`, `Health`, `Household`, `Investment`, `Leisure`, `Other`, `Salary`, `Subscription`, `Transportation`
3. **Confidence Gating:** Predictions below `0.85` confidence are flagged (`ready_to_save: false`) for user confirmation instead of silently logging noisy entries.
4. **Microservice Integration:** Python **FastAPI** exposes `/predict`, `/parse-transaction`, and `/health` protected by `X-API-Key`, consumed by the **Node.js / Express** backend and **Twilio WhatsApp/SMS** webhook (`/api/chatbot/webhook`).

---

## Key Features

- **Multilingual Hinglish WhatsApp/SMS Bot:** Send messages like `"250 ka pizza mangaya"`, `"balance"`, `"budget"`, `"recent"`, or `"link you@example.com"` directly from WhatsApp or SMS.
- **MERN Analytics Dashboard:** JWT authentication, monthly budget tracking, income vs. expense breakdowns, and interactive **Recharts** visualizations.
- **Exports & Media Support:** PDF (`pdfkit`) and Excel (`exceljs`) exports, email notifications (`Brevo`), and profile/receipt media via `Cloudinary`.
- **Production Hardening:** `helmet`, `express-rate-limit`, `express-validator`, and `X-API-Key` header verification between Node.js and FastAPI.

---

## Project Structure

```text
fintrack/
├── frontend/                 # React 19 + Vite + Tailwind CSS + Recharts dashboard
├── backend/
│   ├── src/                  # Express REST API, JWT auth, Mongoose models, controllers
│   ├── chatbot/              # Twilio WhatsApp/SMS webhook & command router
│   ├── model-api/            # FastAPI inference service + MuRIL dual-head model + rules
│   ├── .env.example
│   └── package.json
└── docs/                     # Visuals & architecture diagrams
```

---

## Local Setup

### Prerequisites
- **Node.js** v18+ & **npm**
- **Python** 3.10+
- **MongoDB** (local or MongoDB Atlas URI)
- **Model checkpoint:** Place the trained PyTorch checkpoint `muril_whatsapp_best.pt` inside `backend/model-api/` (or set `CHECKPOINT_PATH`) before starting the FastAPI service.

### 1. Start the MuRIL Inference Service (`backend/model-api`)
```bash
cd backend/model-api
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
set MODEL_API_KEY=your_secret_key   # export MODEL_API_KEY=... on macOS/Linux
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### 2. Start the Node.js Backend (`backend`)
```bash
cd backend
npm install
cp .env.example .env
# Fill MONGODB_URI, JWT_SECRET, MODEL_API_URL=http://localhost:8000, MODEL_API_KEY, and Twilio keys
npm run dev
```

### 3. Start the React Frontend (`frontend`)
```bash
cd frontend
npm install
cp .env.example .env
# Set VITE_API_URL=http://localhost:5000/api
npm run dev
```

---

## API & Chatbot Endpoints

| Service | Method & Path | Purpose |
| :--- | :--- | :--- |
| **Model API** | `GET /health` | Service status, device (`cpu`/`cuda`), and loaded checkpoint check |
| **Model API** | `POST /predict` | Returns `type`, `category`, `amount`, `confidence`, and `ready_to_save` |
| **Model API** | `POST /parse-transaction` | Structured transaction payload or `needs_review` prompt |
| **Backend** | `POST /api/chatbot/webhook` | Twilio WhatsApp & SMS incoming message webhook |
| **Backend** | `POST /api/chatbot/test` | Local JSON test endpoint (no Twilio setup required) |

> **Security note:** Always configure `MODEL_API_KEY` in both `backend/.env` and the FastAPI environment so `/predict` and `/parse-transaction` enforce strict `X-API-Key` validation.

---

<p align="center">Built by <a href="https://github.com/Prasoontiwari7">Prasoon Tiwari</a></p>
