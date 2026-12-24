# Kursbibliothek GenAI

[![LangChain 1.3+](https://img.shields.io/badge/LangChain-1.3%2B-brightgreen)](https://python.langchain.com)
[![LangGraph 1.2+](https://img.shields.io/badge/LangGraph-1.2%2B-brightgreen)](https://langchain-ai.github.io/langgraph/)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue)](https://www.python.org/)
[![Install via GitHub](https://img.shields.io/badge/Install-via_GitHub-lightgrey)](https://github.com/ralf-42/GenAI)

Diese Bibliothek stellt Hilfsmittel und Funktionen für den Kurs **"Generative AI"** bereit. Sie erleichtert Teilnehmer:innen den Einstieg und die praktische Anwendung generativer KI-Technologien in Jupyter- und Google Colab-Umgebungen.

## 1. Installation

Die Bibliothek kann direkt aus GitHub installiert werden:

```bash
# Jupyter / lokal
pip install git+https://github.com/ralf-42/GenAI.git#subdirectory=04_modul

# Google Colab (mit uv)
!uv pip install -q git+https://github.com/ralf-42/GenAI.git#subdirectory=04_modul
```

Nach der Installation:

```python
from genai_lib.utilities import mprint, mermaid, setup_api_keys, check_environment
```

## 2. Architektur und Module

Die Bibliothek besteht aus modularen Hilfsdateien im `genai_lib/` Verzeichnis:

- **`utilities.py`** - Kernfunktionen: Markdown-Ausgabe, Mermaid-Diagramme, API-Key-Verwaltung, Model-Profile, Thinking-Parser, Prompt-Loader
- **`multimodal_rag.py`** - Multimodales RAG-System mit Bildsuche und Vision-LLM

## 3. Abhängigkeiten

Vollständige Liste in `requirements.txt`. Wichtigste Pakete:

- `langchain` (>=1.7.1), `langchain-openai`, `langchain-chroma`, `pypdf`
- `langgraph` (>=1.3.5)
- `langsmith` (>=0.18.2)
- `chromadb`

## 4. Funktionen (utilities.py)

### Notebook-Ausgabe

```python
from genai_lib.utilities import mprint, mermaid

mprint("# Überschrift\n**fett** und *kursiv*")   # Markdown rendern

mermaid('''
flowchart LR
    A[Start] --> B[LLM] --> C[Ende]
''')                                               # Mermaid-Diagramm rendern
```

- `mprint(text="")` - Rendert Markdown in Jupyter/Colab; ohne Argument und außerhalb von Jupyter sicher mit Text-Fallback
- `mermaid(code, width=None, height=None)` - Rendert Mermaid-Diagramme via CDN
- `check(condition, label, detail=None)` - Zeigt das Ergebnis einer Prüfung als ✅/❌ an, ohne den Lauf abzubrechen
- `show_class(cls)` - Zeigt eine Klasse samt eigener Basisklassen, damit geerbte Felder sichtbar werden

### Umgebung und API-Keys

```python
from genai_lib.utilities import check_environment, setup_api_keys

check_environment()                               # Python- und LangChain-Versionen anzeigen
setup_api_keys(["OPENAI_API_KEY"])               # API-Keys aus Colab userdata laden
```

- `check_environment()` - Zeigt Python-Version und installierte LangChain/LangGraph-Pakete
- `setup_api_keys(key_names, create_globals=True)` - Setzt API-Keys aus Google Colab `userdata` als Umgebungsvariablen
- `install_packages(packages)` - Installiert fehlende Pakete automatisch via `uv pip` (Colab)
- `get_ipinfo()` - Zeigt Geoinformationen zur aktuellen IP-Adresse

### Model-Profile

```python
from genai_lib.model_config import BASELINE
from genai_lib.utilities import get_model_profile

profile = get_model_profile(BASELINE)
```

- `get_model_profile(model, print_profile=True, **kwargs)` - Ruft Model-Capabilities von models.dev ab (Structured Output, Vision, Token-Limits, etc.)
- `genai_lib.model_config` - Zentrale Modellrollen wie `BASELINE`, `ROUTER`, `WORKER`, `CODING`, `JUDGE`, `PLANNER`, `WORKER_PREMIUM`, `FRONTIER`, `IMAGE_GENERATION` und `TRANSCRIPTION`

### Thinking-Parser

```python
from genai_lib.utilities import extract_thinking

thinking, answer = extract_thinking(response)
```

- `extract_thinking(response)` - Extrahiert Denkprozess und Antwort aus LLM-Responses (unterstützt Claude, Qwen3, DeepSeek R1)

### Prompt-Template Loader

```python
from genai_lib.utilities import load_prompt

# ChatPromptTemplate aus Markdown-Datei laden
template = load_prompt("05_prompt/mXX_mein_prompt.md")           # lokal
template = load_prompt("https://github.com/.../prompt.md")  # GitHub-URL

# Als reinen String laden
text = load_prompt("05_prompt/mXX_mein_prompt.md", mode="S")
```

- `load_prompt(path, mode="T")` - Lädt Markdown-Prompt-Templates (lokal oder GitHub-URL)
  - `mode="T"` (Standard): gibt `ChatPromptTemplate` zurück
  - `mode="S"`: gibt Inhalt als String zurück (Frontmatter wird entfernt)

**Prompt-Format:**

```markdown
---
name: beispiel_prompt
variables: [text]
---

## system

Du bist ein hilfreicher Assistent.

## human

Bitte verarbeite folgenden Text: {text}
```

## 5. Typische Verwendung

```python
# 1. Setup
from genai_lib.utilities import setup_api_keys, check_environment
setup_api_keys(["OPENAI_API_KEY"])
check_environment()

# 2. LLM initialisieren (LangChain 1.0+)
from langchain.chat_models import init_chat_model
from genai_lib.model_config import BASELINE

llm = init_chat_model(BASELINE)

# 3. Prompt laden und Chain ausführen
from genai_lib.utilities import load_prompt
from langchain_core.output_parsers import StrOutputParser

template = load_prompt("05_prompt/m02_text_zusammenfassung.md")
chain = template | llm | StrOutputParser()
result = chain.invoke({"text": "..."})

# 4. Ergebnis als Markdown anzeigen
from genai_lib.utilities import mprint
mprint(result)
```

## 6. Entwicklung

```bash
# Installation im Entwicklungsmodus
pip install -e .

# Utilities testen
python -m genai_lib.utilities
```

## 7. Dateiorganisation

```
04_modul/
├── genai_lib/
│   ├── __init__.py          # Package-Exports
│   ├── utilities.py         # Kernfunktionen (mprint, mermaid, setup_api_keys, ...)
│   └── multimodal_rag.py    # Multimodales RAG-System
├── README.md
├── requirements.txt
└── setup.py
```

## 8. Lizenz

MIT License - Copyright (c) 2025 Ralf
