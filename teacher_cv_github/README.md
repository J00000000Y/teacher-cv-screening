# Teacher CV Screening AI — Version 2 (Gemini edition)

AI-powered teacher CV review using the Google Gemini API. It returns criterion scores, CV evidence, strengths, concerns, interview questions, and an optional comparison of top candidates.

## Upgrade safely
1. Keep your working V1 and original V2 folders as backups.
2. Extract this ZIP into a new folder named `teacher_cv_screening_v2_gemini`.
3. Open that new folder in VS Code. Do not overwrite your working version until this one runs successfully.

## Install on Windows / VS Code
Open Terminal → New Terminal and run:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that terminal and activate again.

## Get a Gemini API key
1. Visit https://aistudio.google.com/apikey and sign in.
2. Create an API key. Keep it private; never paste it into chats or commit it to GitHub.
3. In VS Code, copy `.env.example` to a new file named `.env` in the same folder as `app.py`.
4. Replace `your_gemini_api_key_here` with your own key. Leave the model line as `GEMINI_MODEL=gemini-3.8-flash` initially.
5. Save `.env`. The `.gitignore` excludes it.

Gemini has free usage quotas for eligible models/accounts, but limits vary and can change. Check https://ai.google.dev/gemini-api/docs/pricing and the AI Studio usage page. Do not assume unlimited free use. Google states that data submitted on the free tier may be used to improve its products; review the current terms before submitting real applicants' CVs.

## Run

```powershell
python -m streamlit run app.py
```

Open http://localhost:8501 if the browser does not open automatically.

## Use
1. Enter the job title, subject, classes/level, qualifications, minimum experience and additional job criteria.
2. Upload multiple text-based PDF/DOCX CVs.
3. Verify/correct candidate names.
4. Click **Analyze CVs with AI**.
5. Review criterion scores, evidence, strengths, concerns and interview questions.
6. Optionally generate an AI comparison of the top candidates.
7. Download the CSV or Excel report.

## Troubleshooting
- **API key not found:** confirm the file is named exactly `.env`, not `.env.txt`, and is in the same folder as `app.py`. Restart Streamlit after changing it.
- **Model not found / unsupported:** confirm model access in Google AI Studio; update `GEMINI_MODEL` in `.env` to a currently available model. `gemini-3.8-flash` is the default stable model listed in Google's model documentation at the time this version was prepared.
- **Quota / 429 error:** wait for quota reset or review the project's usage limits; do not assume free usage is unlimited.
- **Scanned PDF:** this prototype extracts selectable text only; scanned/image-only PDFs need OCR first.
- **Other errors:** check internet access and the terminal traceback.

## Privacy and responsible hiring
When you click Analyze, extracted CV text is sent to Gemini for processing. Only upload CVs if your organization permits this and you have reviewed the applicable data terms. Use anonymized/sample CVs for initial testing. This is decision support, not a validated hiring system. Scores are estimates, not probabilities of job performance. Never automatically reject applicants based solely on scores; review original CVs, verify credentials, and apply consistent job-related criteria. Before production use, add authentication, access controls, secure storage, deletion/retention workflows, audit logs and evaluation for unfair outcomes.
