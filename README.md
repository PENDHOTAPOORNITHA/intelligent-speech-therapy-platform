# Intelligent Speech Therapy Platform

A Flask backend for speech practice and pronunciation feedback. It accepts recordings of practice sentences, analyzes pronunciation at the phoneme and word levels, and stores assessment results so users can review their progress.

## Features

- User registration and login with JWT authentication
- Practice sentence management and recommendations
- Audio upload for speech assessment
- Phoneme-level and word-level pronunciation scores
- Fluency scoring and feedback on sounds that need more practice
- Assessment history backed by PostgreSQL

## How Speech Assessment Works

1. The assessment API receives a recording and a practice sentence ID.
2. Whisper, through `stable-ts`, transcribes the recording and returns word timestamps.
3. `g2p-en` converts each transcribed word into phonemes. The scoring pipeline estimates each phoneme's timing by dividing the word's duration into equal segments.
4. A pretrained Wav2Vec2 model extracts audio embeddings. The pipeline compares them with reference phoneme embeddings using cosine similarity.
5. The API returns estimated pronunciation and fluency scores and stores the assessment under the selected practice sentence.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Backend | Python, Flask, Flask-CORS |
| Database | PostgreSQL, SQLAlchemy, Flask-Migrate, Alembic |
| Authentication | Flask-JWT-Extended, bcrypt |
| Speech processing | Whisper, stable-ts, Wav2Vec2, PyTorch, TorchAudio, g2p-en |
| Audio and numerical processing | librosa, SoundFile, NumPy, SciPy, FFmpeg |

## Repository Structure

```text
app.py                  Flask application and route registration
config.py               Environment-based configuration
extensions.py           Database, authentication, and migration extensions
model_interface.py       Speech alignment and scoring pipeline
modules/                Auth, assessments, sentences, practice, and history
models/                 Reference embeddings and audio assets
data/reference_audio/    Reference phoneme recordings
migrations/             Database migration scripts
scripts/                Audio and embedding preparation utilities
requirements.txt        Python dependencies
```

## Local Development

The backend requires Python, PostgreSQL, and FFmpeg. Make sure `ffmpeg` and `ffprobe` are available on your `PATH`. The pinned dependencies in `requirements.txt` include Windows-specific packages and CPU builds of PyTorch and TorchAudio.

Create a `.env` file in the project root and supply your local values.

```dotenv
POSTGRESQL_URI=postgresql://YOUR_USER:YOUR_PASSWORD@localhost:5432/speech_therapy
SECRET_KEY=replace-with-a-local-secret
JWT_SECRET_KEY=replace-with-a-different-local-secret
OPENROUTER_API_KEY=
```

Set `OPENROUTER_API_KEY` if you use features that call OpenRouter. Keep `.env` out of version control.

The included migrations assume an existing base database schema. A fresh PostgreSQL database needs that schema initialized before the migrations can be applied. Once the dependencies and database are configured, start the development server with:

```bash
python app.py
```

The development API runs at `http://127.0.0.1:5000`. The frontend is maintained separately, and the backend is configured to accept requests from `http://localhost:5173` during local development.
