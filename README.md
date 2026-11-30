# LangBridge AI

**Breaking Language Barriers, Empowering Education**

A Class 11 physics prototype for students who understand science in a regional language and want practice expressing it in academic English. Its lesson engine gives separate feedback on conceptual understanding and the English visible in a confirmed transcript.

## Run with Docker

Install Docker and Docker Compose v2. If you have the download ZIP, extract it and open a terminal in the `LangBridge-AI` directory. If you are using a published repository, clone it first.

```bash
git clone <PUBLIC_REPOSITORY_URL>
cd LangBridge-AI
docker compose up --build
```

Open [http://localhost:3000](http://localhost:3000). The API health check is at [http://localhost:3000/api/health](http://localhost:3000/api/health). FastAPI serves the React application on the same port.

The default **Local Learning Mode** requires no API key or `.env` file. The app uses the included data and rules. `.env.example` documents optional, reserved model settings. This edition has no external language-model adapter, so setting an API key has no effect. Docker creates a named volume for SQLite.

## Learn with Wispr Flow

1. Open **Learn** and pick the explanation language. The workspace supports English, Tamil and Hindi explanations and common Tamil–English and Hindi–English inputs.
2. Focus the textarea. Use the installed Wispr Flow shortcut or mobile input method and let it insert text. Choose Tamil explicitly in Wispr Flow when needed. LangBridge’s explanation setting is independent of Wispr Flow’s dictation setting.
3. Choose **Review transcript**, edit any misheard wording, then choose **Confirm and send**. Ctrl/Command + Enter advances through both steps. You can type or paste the same inputs.
4. Use **Play explanation**, **Replay**, or **Read responses aloud** where a matching browser voice is available. The text stays available on every device.

- [Wispr Flow installation](https://wisprflow.ai/)
- [First dictation](https://docs.wisprflow.ai/articles/6409258247-starting-your-first-dictation)
- [Wispr Flow language settings](https://docs.wisprflow.ai/articles/3191899797)

## Hackathon walkthrough

Use the labelled sample buttons or dictate the same text. Both go through transcript review and the same backend.

| Step | Transcript | Expected result |
| --- | --- | --- |
| Tamil question | Newton’s third law எனக்கு புரியல, தமிழ்ல explain பண்ணுங்க. | Tamil explanation and a wall example question |
| Partial answer | Wall நம்மள opposite directionல push பண்ணும். | 25/100 concept, guidance on equal magnitude, English unassessed |
| Improved answer | Wall நம்மள equal force-ல opposite directionல push பண்ணும். | 50/100 concept and the English model for practice |
| Independent English attempt | When I push on a wall, the wall pushes back with an equal force in the opposite direction. The forces act on different objects. | 100/100 concept and a separately calculated English expression score |
| Progress | Open **Progress** | Saved scores, activities and revision guidance for the anonymous profile |

Try **Explain again**, **Give another example**, **Speak slowly**, **Ask me a question**, **Explain in Hindi**, **Show my progress**, or **Next topic** as confirmed transcripts. A suspected mishearing such as “a four” yields an editable suggestion before grading.

## Project structure

```text
frontend/              React, TypeScript, Vite, Tailwind CSS, Lucide and browser tests
backend/app/           FastAPI, Pydantic contracts, rubric engine and SQLite storage
backend/app/knowledge_base/
                       Nine Class 11 Laws of Motion topics with original notes and references
backend/tests/         Learning engine, API and persistence tests
docs/                  Screenshots and verification details
Dockerfile             Multi-stage build. FastAPI serves the compiled frontend.
docker-compose.yml     One service on port 3000 and a persistent SQLite volume
```

### Architecture

Wispr Flow or a keyboard inserts editable text. The React client sends only confirmed transcripts to the same-origin FastAPI API. The server matches grounded topics and commands, checks evidence and negation against explicit rubric weights, and keeps concept and English results separate. The database transaction saves a reply and its assessments together. Retry IDs prevent a repeated submission from saving duplicate attempts.

An anonymous cookie associates the browser with a learner profile. The app stores confirmed transcripts and scores in SQLite and can clear them through **Progress**. It stores no raw audio. Local storage is used for the unsent draft and a session pointer.

| Endpoint | Purpose |
| --- | --- |
| GET `/api/health` | Check application and SQLite availability |
| GET `/api/topics`, GET `/api/topics/{id}` | Read the curriculum catalogue, topic and rubric |
| POST `/api/session`, GET `/api/session/{id}` | Open or restore an anonymous session |
| POST `/api/learn` | Read an explanation or use a transcript command |
| POST `/api/assess` | Assess an answer against the selected topic |
| POST `/api/english-practice` | Evaluate English transcript features separately |
| GET, DELETE `/api/progress` | View or explicitly clear saved progress |

## Tests

```bash
docker compose config
docker compose up --build -d --wait
docker compose ps
docker compose logs --tail=100
curl -f http://localhost:3000/api/health
curl -f http://localhost:3000/
```

Install Python 3.12 and run the backend suite locally.

```bash
cd backend
python -m venv .venv
.venv/bin/python -m pip install -r requirements-test.txt
.venv/bin/python -m pytest -q
```

On Windows, substitute `.venv\Scripts\python.exe` for `.venv/bin/python`. From `frontend`, run `npm ci`, `npm run build`, and `npx playwright install chromium`, then `npm run test:browser` while the application is running. Chromium tests can use an installed browser via `CHROMIUM_PATH`. Set `CAPTURE_SCREENSHOTS=1` to save screenshots in `frontend/test-results`.

## Our vision and limitations

LangBridge aims to help learners share academic ideas regardless of the language they use at home. Proposed targets are 100–200 students across three to five pilot schools, then 10,000 students within two years through educational partnerships.

- The knowledge base is limited to nine Class 11 Laws of Motion topics. The matching rules support common formulations in the demonstration scope and ask for clarification when evidence is missing. Results are formative practice feedback.
- English expression measures visible vocabulary and sentence features. Pronunciation, accent and actual speaking fluency require different evidence.
- Audio depends on installed browser or system voices. Wispr Flow itself runs separately, under its own settings. Try a device with those tools installed before a live voice demonstration.
- The learner profile is anonymous and browser-specific. The Compose volume persists progress across container restarts. Removing the volume also removes stored data.

## GitHub submission

The download contains the complete versioned project source. The public URL placeholder is intentional. After creating an empty public repository you control, replace the placeholder with its real URL and run these commands in the extracted folder.

```bash
git init -b main
git add .
git commit -m "Build LangBridge AI hackathon prototype"
git remote add origin <PUBLIC_REPOSITORY_URL>
git push -u origin main
```

Source code is MIT licensed. Curriculum links point to the relevant sections of OpenStax.

## Screenshots

The following images were captured from the running Docker app.

![Landing screen with mint theme and voice-first learning intro](docs/landing.webp)

![Learning workspace with separate concept and English results](docs/learning.webp)

See [verification results](docs/verification.md) for the checks completed on this build.
