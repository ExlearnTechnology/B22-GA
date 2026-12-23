# B22-GA

## Python web app

The app is a small Flask service with a homepage at `/` and a JSON health
check at `/health`.

### Run locally

```powershell
python -m pip install -r requirements.txt
python app.py
```

Open `http://localhost:8000/` or `http://localhost:8000/health`.

### Run with Docker

```powershell
docker build -t b22-ga-web .
docker run --rm -p 8000:8000 b22-ga-web
```

### Run tests

```powershell
python -m unittest
```