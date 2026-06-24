# py-req-fastapi

`requirements.txt` containing **fastapi** → framework sniff should detect FastAPI.

## Expected on deploy
**Language=Python, Framework=FastAPI, resource = dz-dev.** The detector keys on
`requirements.txt` (→ Python) and sniffs its content for `fastapi` (→ FastAPI).
Start via the committed `Procfile` (uvicorn). Should build and serve.

## Run
```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python main.py    # or: uvicorn main:app --port 8000
```
