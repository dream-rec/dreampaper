# Privacy Policy for DreamPaper

Last updated: 2026-12-17

DreamPaper (`dream-rec/dreampaper`) is a local-first desktop and web application for creating scientific paper illustrations and academic presentation slides. This Privacy Policy describes what data DreamPaper stores locally on your device, what data it transmits to external services, and how retention and deletion work.

## 1. No Developer Backend or Telemetry

DreamPaper does not run a developer-hosted backend, analytics pipeline, or crash-reporting service. The DreamPaper authors do not collect, store, or have access to your API keys, research materials, uploaded files, prompts, search queries, or generated outputs.

## 2. Locally Stored Data

Depending on how you run DreamPaper, application data is persisted locally on your device:

- **Web / Python local mode**: stored under `~/.dreampaper/` (or `$DREAMPAPER_HOME`), including `config.json`, `assets/`, and `jobs/`.
- **Desktop application**: stored in your OS application data directory (`%APPDATA%\com.dreampaper.app\` on Windows, `~/Library/Application Support/com.dreampaper.app/` on macOS, or `~/.local/share/com.dreampaper.app/` / `$XDG_DATA_HOME/com.dreampaper.app/` on Linux), including `dreampaper.sqlite`, `uploads/`, `outputs/`, `templates/`, `logs/`, `workbench/`, and `ocr/`.

Data stored locally on your device includes:
- **API keys and configuration**: model profiles, API keys, custom headers, endpoint URLs, and optional proxy settings.
- **Task history and logs**: job inputs, execution stages, design logs, search traces, and intermediate step-answer caches.
- **Case memory**: design summaries and optional task ratings (`good` / `fair` / `poor`) indexed locally in SQLite FTS5 for layout recall.
- **Templates and reference packs**: imported figure templates, master slide images, and template packs.
- **Uploads, Workbench projects, and outputs**: uploaded documents/images, Workbench image-repair projects/snapshots, and generated illustrations or slides.
- **UI preferences and offline OCR models**: interface preferences (such as theme, language, Simple Mode, and update-check preference) stored in local webview/browser storage, plus optional offline OCR model files downloaded to `ocr/`.

Once optional OCR models are downloaded in the desktop app, Workbench text recognition runs completely offline on your device—neither images nor recognized text leave your machine.

## 3. External Data Transmissions

DreamPaper uses a Bring-Your-Own-Key (BYOK) workflow. While configuration and generated artifacts remain on your device, generating figures or slides requires sending requests over the network directly from your device to external services:

- **User-configured AI and search services**: When you run generation or visual-grounding tasks, DreamPaper can transmit user-provided research material, documents, uploaded images, template/reference images, prompts, search queries, and derived content (such as extracted layout plans and visual appearance cues) to user-configured **OpenAI**, **Anthropic**, **Google Gemini**, **Tavily**, **Grok (xAI)**, or compatible third-party API endpoints, using the service credentials (API keys) you supply.
- **Default keyless search (`duckduckgo`)**: If you keep the default `duckduckgo` search profile active (rather than switching to Tavily, Grok search, or disabling search), visual-grounding text queries extracted from your input are sent to `https://html.duckduckgo.com/html`. Master slide screenshots are never sent to search endpoints.
- **Optional update checks (desktop)**: When update checking is enabled or manually triggered in the desktop app, DreamPaper sends a `GET` request to `https://github.com/dream-rec/dreampaper/releases/latest` (including a `DreamPaper/<version>` `User-Agent` header) to check whether a newer GitHub release tag exists. No user files, prompts, or API keys are transmitted.
- **Optional OCR model downloads (desktop)**: If you explicitly choose to download offline OCR models in Settings, DreamPaper downloads checksum-verified model files from PaddlePaddle / RapidAI repositories on ModelScope (`www.modelscope.cn`) with fallback to Hugging Face (`huggingface.co`).

If you configure a network proxy in Settings, outbound requests from DreamPaper are routed through that proxy.

## 4. Provider Responsibility, Retention, and Deletion

- **Third-party provider responsibility**: Requests to OpenAI, Anthropic, Gemini, Tavily, Grok, compatible API gateways, DuckDuckGo, GitHub, ModelScope, or Hugging Face are governed by each respective provider's privacy policy, terms of service, and data-handling practices. You are responsible for supplying appropriate credentials and reviewing the terms of any third-party endpoint you configure. The DreamPaper authors are not responsible for how external providers process, log, or retain data transmitted to them.
- **Retention**: All locally stored data stays on your device indefinitely until you delete it. (In desktop jobs, per-step answer caches are automatically cleared when a job succeeds, and retained on failed or stopped jobs to support resuming until the job is deleted.)
- **Local deletion**: You can delete individual jobs (which removes the job record, stage/design logs, outputs, logs, and the corresponding case-memory entry), delete imported templates, delete Workbench projects, clean unreferenced source snapshots, and remove downloaded OCR models from within the app. To erase all local data at once, delete `~/.dreampaper/` (Web/Python mode) or the `com.dreampaper.app` application data directory for your operating system and clear local webview/browser storage.
- **Third-party deletion**: To manage retention, disable provider logging, or request deletion of prompts, documents, images, or queries already transmitted to third-party AI or search services, contact or use the privacy controls of those respective providers.

## 5. Contact

If you have questions or requests regarding this Privacy Policy, please open an issue at:
https://github.com/dream-rec/dreampaper/issues
