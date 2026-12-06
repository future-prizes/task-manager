# Setup

1. use the build command: 

cd API && npm ci && npm run build && cd .. && pip install -r requirements.txt

2. use the start command:

cd API && flask --app app db-init && gunicorn app:app

if working directory is API already then omit cd API.

Note: if using windows, use waitress as a server instead