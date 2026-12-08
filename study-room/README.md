# Study Room
Upload selectable-text PDF, PPTX or UTF-8 TXT. Select the learner and subject, then choose a chapter by page range. Add more decks as the course progresses. OpenAI generation uses a personal API key with available API credit. Keyless recall practice is self-assessed. Image-only slides and scanned PDFs need OCR first. Learner profiles are organisational folders on one browser, not password-protected accounts. Clearing browser data removes saved materials and scores.

## Run
From study-room, run `pip install -r requirements.txt` and `python app.py`. Visit http://localhost:8000.

## GitHub Codespaces
Create a codespace on this repository. The included configuration installs dependencies and starts the app automatically. Open port 8000 in the Ports tab. For a manual start, run:
```sh
cd /workspaces/DevD/study-room
pip install -r requirements.txt
python app.py
```
Open port 8000 in the Ports tab. Keep the forwarded port private.

## Deploy
Use a Python or Docker web host with study-room as its root directory. Build with pip install -r requirements.txt and start with python app.py, or build the supplied Dockerfile. The app listens on PORT (default 8000). Use HTTPS before entering API credentials. The host processes uploads and forwards the selected chapter to OpenAI only when Generate lesson is pressed. The app does not write keys or decks to server disk. For a personal deployment restrict access using the host's authentication. Static GitHub Pages hosting cannot run this Python backend.
