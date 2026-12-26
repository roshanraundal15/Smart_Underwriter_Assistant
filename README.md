# Smart Underwriter Assistant

A prototype that helps an insurance underwriter review an applicant. Rules set the risk level, and Gemini explains it in plain language.

## What it does

| App | File | Port |
| --- | --- | --- |
| **Risk profile:** scores an applicant, explains the result, estimates a premium and exports a PDF report | `backend/app.py` | 8501 |
| **Recommendations:** suggests health and cover options for the profile | `backend/app1.py` | 8502 |
| **Underwriter chat:** answers insurance questions with Gemini | `backend/app2.py` | 8503 |

A React page in `frontend/` links to all three.

## How the risk level is set

| Factor | Points |
| --- | --- |
| Smoker | 2 |
| Diabetic | 2 |
| Age over 50 | 1 |
| BMI over 30 | 1 |

A total of 5 or more is high, 3 or 4 is medium, and less is low. The rules are in `backend/risk_engine.py`, so every result can be traced.

## Built with

Python, Streamlit, Gemini API, ReportLab, Matplotlib, React, TypeScript, Vite, Tailwind CSS

## Run it locally

You need Python, Node.js and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/roshanraundal15/Smart_Underwriter_Assistant.git
cd Smart_Underwriter_Assistant/backend
pip install -r requirements.txt matplotlib
```

Create `backend/.env`. Never commit it.

```text
GOOGLE_API_KEY=your_key
```

Start each app in its own terminal, from `backend/`:

```bash
streamlit run app.py  --server.port 8501
streamlit run app1.py --server.port 8502
streamlit run app2.py --server.port 8503
```

Then the front page:

```bash
cd frontend
npm install
npm run dev              # http://localhost:8080
```

## Known gaps

- The code asks for Gemini 2.0 Flash and 1.5 Flash. Google [shut down 2.0 Flash in June 2026](https://ai.google.dev/gemini-api/docs/deprecations), and 1.5 Flash is an older model still. Change the names in `llm_explainer.py` and `utils/gemini_chat_engine.py` to a current model, such as `gemini-3.6-flash`.
- The five-year risk trend is simulated for the demo. It is not based on real history.
- The scoring code also checks for low income, but its value does not match the form's options, so income does not affect the result yet.
- The premium is a simple estimate of 3% of income. Do not use this for real underwriting.
