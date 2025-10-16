
# AI Smart Profile - SMP Pusponegoro Paguyangan

This package contains a Streamlit application for Diagnostic Assessment & Learning Profile generation using simple AI integration.
It is prepared as an online-ready project for deployment on Streamlit Cloud.

## Files
- app.py : main Streamlit application
- requirements.txt : python dependencies
- README.md : this file
- logo.png : school logo (if provided)
- credentials.json : **NOT included** for security; you must create a Google Cloud Service Account and add its JSON to Streamlit Secrets

## Quick steps to deploy (summary)
1. Create Google Sheet with headers: Nama, Kelas, Nilai, Gaya Belajar, Profil AI, Timestamp
2. Create Google Cloud Project and Service Account, enable Sheets & Drive APIs; download JSON credentials
3. Add service account email as editor on your Google Sheet
4. Push this repository to GitHub
5. Deploy on Streamlit Cloud and set Secrets: OPENAI_API_KEY, SHEET_ID, gcp_service_account (paste JSON)
6. Replace sheet id placeholder if needed and redeploy

See full tutorial instructions in the chat if you need step-by-step guidance.
