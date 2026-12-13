# DirectR API Endpoints

Base URL: `http://localhost:8000` (configurable via `DIRECTR_API_PORT`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` or `/api/status` | Health check and service status (modules & NVIDIA Nemotron availability). |
| `POST` | `/api/narrative/generate` | Generate a narrative screenplay and character profiles from a project brief. |
| `POST` | `/api/narrative/npc` | Generate NPC dialogue/behavior for a character. |
| `POST` | `/api/visual/generate` | Generate visual art & design assets from a project brief/narrative. |
| `POST` | `/api/audio/arrange` | Arrange audio & soundscapes for the project. |
| `POST` | `/api/studio/run` | Run the full studio pipeline (Narrative → Visual Art → Audio). |
