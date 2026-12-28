# Folioframe

**[Try Folioframe live](https://folioframe.streamlit.app/)**

This showcase contains a snapshot of Folioframe. The [development repository](https://github.com/aarushbansal01-beep/folioframe) contains the full commit history and remains the source of the live deployment.

Folioframe is a local-first image workspace for finding, editing, and revisiting photos. Search a collection in plain language, apply a preset or describe an edit, and compare the result with the original. Each edit is saved as a new version.

![Folioframe image library with search, filters, and a three-column gallery](docs/folioframe-library.jpg)

## Run it locally

Install Python 3.10 or newer, then clone the repository.

```bash
git clone https://github.com/aarushbansal01-beep/folioframe-showcase.git
cd folioframe-showcase
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS and Linux. Then install the dependencies and start the app.

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open [localhost:8501](http://localhost:8501). The repository includes a sample collection and its edit history. Start in **Library** and search for `mountain lake`, or open any image and apply **Golden Hour Warmth** in the editor. You can also upload a JPG, PNG, or WebP image.

## Workspace

| View | What you can do |
| --- | --- |
| **Library** | Search titles, captions, tags, and objects. Filter for edited images, sort the collection, and upload files with optional auto-captioning. |
| **Editor** | Apply one of seven presets or write a custom instruction. Compare the active version against the original and download the result. |
| **History** | See which version each edit came from, switch the active version, and export any saved revision. If you edit an older revision, the new version records it as the parent. |
| **Prompt Lab** | Preview the structured edit specification produced from a scene description and an instruction. |

## Processing engines

**Local processing** is available without an API key. Library search, local captions, prompt templates, and Pillow/NumPy edits run on your machine. Custom instructions map to supported effects such as color grading, lighting, and retouching.

Enter optional credentials under **Engine settings**, or copy [`.env.example`](.env.example) to `.env` and fill in the variables you use.

| Provider | Configuration | Capabilities |
| --- | --- | --- |
| OpenAI | `OPENAI_API_KEY` | Vision captions, prompt synthesis, and DALL·E 3 text-to-image generation where available. Generated images become new revisions. |
| Azure OpenAI or compatible endpoint | `OPENAI_API_BASE`, an API key, and a model or deployment name configured in `.env` | Vision captions and prompt synthesis through the configured endpoint. The image-generation path uses the public OpenAI endpoint and falls back to local processing if it fails. |
| Google Gemini | `GEMINI_API_KEY` | Vision captions and prompt synthesis, with local image edits. |

Cloud processing can send images or prompt context to the selected provider. Provider access and model availability depend on your account.

## Project layout

- [`app.py`](app.py) contains the four Streamlit views.
- [`assets/style.css`](assets/style.css) and [`.streamlit/config.toml`](.streamlit/config.toml) define the interface.
- [`backend/`](backend/) handles image processing, search, prompt synthesis, and version storage.
- [`data/`](data/) contains the catalog and image files. Uploads and edits are written here, so keep this directory if you want to preserve your library.
- [`docs/API_AND_PROMPTS.md`](docs/API_AND_PROMPTS.md) and [`notebooks/prompt_engineering.ipynb`](notebooks/prompt_engineering.ipynb) document the original prompt-engineering work.

## Credits

Folioframe’s interface redesign and deployment are maintained by [aarushbansal01-beep](https://github.com/aarushbansal01-beep). The project builds on [Nova AI Studio by Dev-007-Dev](https://github.com/Dev-007-Dev/nova-ai-studio).
