# Agentic avatar creator

Upload a picture, and this Flask app describes it, then draws a new image from that description. It uses two small agents, each with one job, built on Google Gemini.

## How it works

```
image ──▶ AnalyzerAgent ──description──▶ CreatorAgent ──▶ new image
                    └───── Orchestrator ─────┘
```

| Part | What it does | Model |
|---|---|---|
| `AnalyzerAgent` | Describes the uploaded image | `gemini-2.0-flash-exp` |
| `CreatorAgent` | Draws an image from text | `gemini-2.5-flash-image` |
| `Orchestrator` | Registers the agents and passes the result from one to the other | none |

You can also use each agent on its own: describe an image, or draw one from a prompt.

## Run it

You need Python 3.9 or later and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/AliiAssi/agentic-avatar-creator.git
cd agentic-avatar-creator
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
echo "GOOGLE_API_KEY=your_key" > .env
python run.py
```

Then open http://localhost:5000.

If a model is no longer available, change its name in `agents/analyzer.py` or `agents/creator.py`.

## API

| Endpoint | Method | Input | Result |
|---|---|---|---|
| `/api/analyze` | POST | `image` file, optional `caption` | A description |
| `/api/create` | POST | JSON with a `prompt` | An image, as base64 |
| `/api/process` | POST | `image` file, optional `caption` | Both, one after the other |
| `/api/agents` | GET | nothing | The registered agents |

```bash
curl -X POST -F "image=@photo.jpg" http://localhost:5000/api/process
```

Images can be PNG, JPG, GIF, BMP or WebP, up to 16 MB. The app deletes its own copy after each request, but the image is sent to Google to be analyzed.

## Add an agent

Write a class with a `get_name` method and an `analyze_image` or `create_image` method, then register it with the orchestrator in `app.py`.
