# voicefo

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Groq](https://img.shields.io/badge/STT-Groq%20Whisper-F55036)](https://console.groq.com/)
[![Ollama](https://img.shields.io/badge/LLM-Ollama%20local-black)](https://ollama.ai/)

A voice-first AI agent that plans, validates, and safely executes local developer actions from spoken commands.

<img width="775" height="450" alt="voicefo screenshot" src="https://github.com/user-attachments/assets/f6ce0cbe-572a-4f5b-ab77-2720270026c1" />

**Demo video:** [youtu.be/lTxMUjATnuw](https://youtu.be/lTxMUjATnuw) · **Write-up:** [Beyond the Chatbot — Orchestrating a Safe Local Voice Agent](https://open.substack.com/pub/pranavenv/p/beyond-the-chatbot-orchestrating?r=37wmz5&utm_campaign=post&utm_medium=web&showWelcomeOnShare=true)

---

---

## What It Does

voicefo converts a spoken command into a structured execution plan, asks the user to review and edit it, then writes the output safely into a sandboxed `/output` directory.

```
Voice Command
      |
      v
Speech-to-Text (Groq Whisper / local faster-whisper)
      |
      v
LLM Planner  -->  JSON plan with confidence + reasoning
      |
      v
Safety Validator  -->  path sanitization, injection guard
      |
      v
Human-in-the-Loop  -->  review, edit, approve or cancel
      |
      v
Tool Executor  -->  writes files, code, folders to /output/
      |
      v
Artifact Viewer  -->  preview, download, file tree
```

---

## Key Features

- **Compound Commands**: Trigger multiple file operations with a single voice command.
- **Human-in-the-Loop**: No file is ever written without explicit user approval via an editable review stage.
- **Ambiguity Handling**: Proactively identifies vague commands and asks clarifying questions.
- **Transparency**: Highlighting confidence scores and reasoning bullets for every decision.
- **Safety**: Strict path-traversal protection and sandboxed execution in `/output`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| UI Framework | Streamlit |
| STT | Groq API (whisper-large-v3-turbo) |
| LLM | Ollama (llama3) |
| Tool Layer | Python standard libraries (os, pathlib) |
| Safety | Path sanitization + HITL validation |

---

## Setup & Configuration

1. **Clone and Install**:
   ```bash
   git clone https://github.com/pranavsinghpatil/voicefo.git
   cd voicefo
   pip install -r requirements.txt
   ```

2. **Configure Environment**:
   Copy `.env.sample` to `.env` and add your Groq API key (If using Cloud APIs):
   ```env
   GROQ_API_KEY=your-api-key-here
   USE_GROQ_API=true
   USE_API_LLM=true
   ```

3. **Run**:
   ```bash
   streamlit run app.py
   ```

---

## Project Structure

```
voicefo/
├── app.py                  # Streamlit UI & Pipeline Orchestration
├── utils/
│   ├── stt.py              # Speech-to-Text routing
│   ├── llm.py              # Intent planning & reasoning
│   └── tools.py            # Local tool execution
├── docs/                   # Documentation, flows, and scripts
├── output/                 # Sandboxed file output directory
├── requirements.txt        # Project dependencies
└── .env.sample             # Environment configuration template
```

---

## Safety & Security

- **Path Sanitization**: `os.path.basename()` on all user-supplied filenames to prevent directory traversal attacks.
- **Prompt Guard**: System-level directives to prevent prompt injection and unauthorized command execution.
- **Validation Gate**: Mandatory manual approval step for all file system mutations.

---

## Limitations

- Output is sandboxed to `/output` — it cannot modify arbitrary filesystem paths by design.
- Speech recognition accuracy depends on microphone quality and ambient noise; Groq Whisper performs better than the local fallback but requires network access.
- The LLM planner runs locally via Ollama, so plan quality scales with the model size you have available. The confidence scores are model-reported, not externally validated.
- No session persistence between runs — plan history and artifact state are in-memory only.
