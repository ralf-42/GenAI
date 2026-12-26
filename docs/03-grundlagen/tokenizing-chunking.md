---
layout: default
title: Tokenizing & Chunking
parent: Grundlagen
nav_order: 2
description: "Text-Preprocessing für LLMs: Tokenization-Strategien und Chunking-Methoden für RAG"
has_toc: true
---

# Tokenizing & Chunking
{: .no_toc }

> **Text-Preprocessing für LLMs: Tokenization-Strategien und Chunking-Methoden für RAG**

---

# Inhaltsverzeichnis
{: .no_toc .text-delta }

1. TOC
{:toc}

---


Drei Entscheidungen prägen die Textverarbeitung in LLM-Systemen: welcher **Tokenizer** verwendet wird, wie groß die **Chunks** sind und nach welcher Logik sie gebildet werden. In RAG- oder Analyseaufgaben hängt davon oft ab, ob relevante Informationen überhaupt gefunden und korrekt verarbeitet werden.

Bei unpräzisen, unvollständigen oder instabilen Antworten gerät zunächst oft das Modell in Verdacht. Häufig liegt die Ursache früher in der Verarbeitungskette: Abschnitte sind zu klein, Grenzen fallen ungünstig oder Überlappungen erzeugen unnötiges Rauschen.

## Vom Text zu Chunks

<img src="https://raw.githubusercontent.com/ralf-42/GenAI/main/07_image/Pasted image 20250310180654.png" alt="Tokenizing & Chunking Prozess" width="700">
<p><small>KI-generiertes Bild</small></p>

Beim **Tokenizing** zerlegt ein Tokenizer den Text in kleine Einheiten, die Tokens. Das können ganze Wörter, Wortbestandteile, Satzzeichen oder einzelne Zeichen sein. Jedes Token wird in eine Zahl (ID) umgewandelt.

Beim **Chunking** werden die Tokens zu verarbeitbaren Abschnitten gruppiert, die für Suche, Embeddings oder weitere Schritte genutzt werden. Sind zum Beispiel maximal 4096 Tokens pro Anfrage erlaubt, muss ein längerer Text in mehrere Chunks aufgeteilt werden. Die Chunks werden nacheinander verarbeitet. Damit der Zusammenhang erhalten bleibt, überlappt jeder Chunk mit dem vorherigen, in der Abbildung um ein Token.

## Token, Kontextfenster und Kosten

Wie ein Text zerlegt wird, hängt vom jeweiligen Tokenizer ab. Das Wort *Hausboot* kann als ein Token verarbeitet oder in Bestandteile wie *Haus* und *boot* zerlegt werden. Deshalb ist die Tokenanzahl nicht identisch mit der Wortanzahl.

### Kontextfenster

Die **Kontextfenstergröße** gibt an, wie viele Tokens ein Modell in einem Aufruf gleichzeitig berücksichtigen kann. Dazu zählen typischerweise Systemprompt und Instruktionen, Nutzereingabe, bisheriger Gesprächsverlauf, eingefügte Dokumente oder RAG-Kontext und die erzeugte Antwort.

Ein größeres Kontextfenster erlaubt längere Dokumente, komplexere Dialoge und mehr Zusatzinformationen. Es garantiert aber keine bessere Antwort. Wenn der Kontext zu viel irrelevantes Material enthält, steigt das Risiko, dass wichtige Informationen untergehen.

### Tokenverbrauch und Kosten

Viele LLM-Anbieter berechnen Nutzungskosten nach verarbeiteten Tokens. Dabei zählen meist sowohl Eingabetokens als auch Ausgabetokens. Der Tokenverbrauch beeinflusst neben den Kosten auch Latenz und Stabilität: Lange Prompts erhöhen Kosten und Antwortzeit, zu große Chunks können relevante Informationen verdrängen, und zu kleine können Zusammenhänge zerstören. Wiederholte Kontextteile sollten vermieden oder gecacht werden.

Interaktive Hilfen:

- [Tokenizer & Kontextfenster](https://gpt-tokenizer.dev/)
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer)
- [Kontextfenster]({{ '/visualisierungen/kontextfenster/' | relative_url }}){:target="_blank" rel="noopener"}
- [Token-Verbrauch & Caching]({{ '/visualisierungen/token_verbrauch_caching/' | relative_url }}){:target="_blank" rel="noopener"}

## Tokenizer-Typen im Vergleich

Für lange, unstrukturierte Texte eignen sich SentencePiece und BPE, weil ihre feinen Subworteinheiten die semantische Bedeutung erhalten. WordPiece passt zu Texten, in denen technische und allgemeine Sprache gemischt vorkommen. In kurzen Texten oder Quellcode erhalten Whitespace-/Symbol-basierte oder speziell für Code angepasste Tokenizer die Struktur.

### Byte-Pair Encoding (BPE)

Byte-Pair Encoding fasst häufig auftretende Zeichenpaare iterativ zu einem Token zusammen. Das führt zu einem kompakten Vokabular und einem guten Umgang mit seltenen Wörtern — der Tokenizer kennt sie als Subwort-Kombination, auch wenn sie nie vollständig im Training vorkamen. Der Nachteil: BPE muss auf einem Korpus trainiert werden. Eingesetzt wird er vor allem in GPT-Modellen und anderen Transformer-Architekturen.

### WordPiece

WordPiece funktioniert ähnlich wie BPE, optimiert aber auf Wahrscheinlichkeitsmaximierung statt auf Häufigkeit. Das macht ihn besonders effizient für mehrsprachige Modelle, die auf unterschiedliche Sprachstrukturen generalisieren müssen. Die Implementierung ist etwas komplexer als bei BPE. Eingesetzt wird WordPiece vor allem in BERT und DistilBERT.

### SentencePiece

SentencePiece behandelt Text als rohe Bytefolge — ohne Annahmen über Leerzeichen oder Wortgrenzen. Das macht ihn language-agnostic: Er funktioniert für alle Sprachen, braucht keine Vorverarbeitung und eignet sich damit gut für mehrsprachige Systeme. Ein kleiner Nachteil ist die etwas geringere Geschwindigkeit. Typische Einsatzgebiete sind T5 und XLNet.

### Whitespace/Symbol-basierte Tokenizer

Das simpelste Verfahren trennt an Leerzeichen und Satzzeichen. Der Ansatz ist schnell, leicht verständlich und funktioniert besonders gut für Code, wo Struktur durch Symbole klar definiert ist. Als Schwäche ergibt sich ein großes Vokabular, und zusammengesetzte Wörter werden nicht aufgelöst. Typische Einsatzgebiete sind einfache Anwendungen und Code-Analyse.

<div style="page-break-after: always;"></div>

## Chunking-Strategien im Detail

### Zeichenbasiertes Chunking

Der Text wird nach einer festen Zeichenanzahl geteilt — ohne Rücksicht auf Wort- oder Satzgrenzen. Das kann dazu führen, dass Wörter oder Sätze mitten durchgeschnitten werden. Empfohlen wird dieser Ansatz kaum; er kommt nur für sehr einfache Fälle infrage, in denen Präzision keine Rolle spielt.

### Rekursives Zeichen-Chunking

Rekursives Chunking versucht erst, an Absatzgrenzen zu trennen, dann an Sätzen, schließlich an einzelnen Wörtern — je nachdem, was die Zielgröße erlaubt. Das erhält deutlich mehr strukturelle Integrität als das einfache Zeichen-Chunking. Es ist der Standard-Ansatz für die meisten Texttypen.

### Dokumentbasiertes Chunking

Hier nutzt der Chunker die dokumentspezifische Struktur — Markdown-Header, HTML-Tags oder ähnliche Marker — als natürliche Trennstellen. Die Grenzen sind semantisch sinnvoll und spiegeln den Aufbau des Dokuments wider. Besonders geeignet ist dieser Ansatz für strukturierte Dokumente und technische Dokumentation.

### Semantisches Chunking

Semantisches Chunking analysiert die inhaltliche Ähnlichkeit zwischen Sätzen und fasst zusammengehörige Passagen in einen Chunk zusammen. Das verhindert, dass thematisch zusammenhängende Inhalte auseinandergerissen werden. Der Nachteil ist der höhere Rechenaufwand; dieser Ansatz lohnt sich vor allem für hochwertige RAG-Systeme, in denen Retrieval-Qualität wichtiger ist als Geschwindigkeit.

### Embeddingbasiertes Chunking

Ähnlich wie semantisches Chunking, aber explizit auf Basis von Embeddings: Abschnitte mit ähnlichen Vektorrepräsentationen werden zusammengefasst. Das ermöglicht sehr genaue semantische Gruppierungen, kostet aber mehr Rechenleistung. Der Ansatz ist besonders für retrieval-optimierte Systeme geeignet.

### Agentisches Chunking

Ein KI-Agent analysiert den Text und trifft eigenständig Entscheidungen über Chunk-Grenzen — adaptiv und kontextabhängig. Das ist der flexibelste Ansatz, aber auch der aufwendigste: komplex in der Umsetzung und teuer im Betrieb. Sinnvoll ist er für hochspezialisierte Anwendungen, vor allem bei Code-Analyse.

### Strategie-Auswahl

Rekursives Chunking hilft auch bei Texten ohne klare sprachliche Grenzen und bei sehr strukturierten, kurzen Dokumenten. Agentisches Chunking berücksichtigt logische und syntaktische Zusammenhänge und eignet sich deshalb neben Code auch für technische Dokumente.

```mermaid
flowchart TD
    START([Text analysieren]) --> Q1{Ist der Text<br>strukturiert?}

    Q1 -->|JA| DOK[Dokumentbasiertes<br>Chunking]
    Q1 -->|NEIN| Q2{"Ist semantische Kohärenz<br>(inhaltlicher Zusammenhang)<br>wichtig?"}

    Q2 -->|NEIN| ZEICHEN[Einfaches<br>Zeichenbasiertes Chunking]
    Q2 -->|JA| Q3{Ist Rechenleistung<br>verfügbar?}

    Q3 -->|JA| EMBED[Embeddingbasiertes oder<br>Semantisches Chunking]
    Q3 -->|NEIN| REKURSIV[Rekursives<br>Zeichen-Chunking]

    START --> Q4{Ist es Code?}
    Q4 -->|JA| AGENT[Agentisches oder<br>AST-basiertes Chunking]

%% Funktionsfarben nach Mermaid_Best_Practices.md
classDef default fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e;
classDef input fill:#e0e7ff,stroke:#6366f1,stroke-width:2px,color:#1e1b4b;
classDef metric fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f;
classDef output fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d;
class START input;
class Q1,Q2,Q3,Q4 metric;
class DOK,ZEICHEN,EMBED,REKURSIV,AGENT output;
```

<div style="page-break-after: always;"></div>

## Chunk-Größe und Überlappung

Ein Chunk sollte jeweils eine komplette logische Einheit erfassen. Längere Texte brauchen dafür größere Chunks, bei kurzen Texten reichen kleinere, präzisere Segmente.

| Chunk-Größe | Wirkung | Risiko oder Einsatz |
|---|---|---|
| **Klein (128–256 Tokens)** | Präzises Retrieval, aber höhere Kosten durch mehr Chunks | Risiko: Kontextverlust |
| **Mittel (256–512 Tokens)** | Guter Kompromiss | Standard für die meisten Anwendungen |
| **Groß (512–1024 Tokens)** | Mehr Kontext, weniger Chunks | Risiko: irrelevante Informationen |

Die Überlappung bewahrt Kontext an den Rändern der Chunks. Präzise Fragebeantwortung profitiert von höherer Überlappung, bei Klassifikation genügt eine geringere.

| Überlappung | Geeignet für |
|---|---|
| **Keine (0 %)** | Völlig unabhängige Chunks |
| **Klein (5–10 %)** | Strukturierte Dokumente |
| **Moderat (10–20 %)** | Standard für RAG |
| **Hoch (30–50 %)** | Aufgaben, bei denen Kontext kritisch ist (Q&A) |

Beide Werte beeinflussen auch den Aufwand. Kleinere Chunks reduzieren den Speicherbedarf und beschleunigen die Verarbeitung, was vor allem bei großen Datenmengen zählt. Eine zu hohe Überlappung erzeugt Redundanz und erhöht Rechenaufwand und Kosten.

<div style="page-break-after: always;"></div>

## Auswahl nach Dokumenttyp und Aufgabe

Die folgenden Werte sind Startpunkte. Eine universell richtige Chunk-Größe gibt es selten: Gute Werte hängen stark davon ab, ob Absätze, Abschnitte, Funktionsblöcke oder stark strukturierte Datensätze verarbeitet werden.

### Dokumenttypen

Lange Fließtexte profitieren vor allem davon, dass semantische Zusammenhänge erhalten bleiben. Kurze Texte und technische Dokumente brauchen häufig stärker strukturorientierte Verfahren.

| Dokumenttyp                     | Tokenizer                                                    | Chunk-Größe                          | Überlappung                     | Chunking-Strategie                         | Begründung                                                                                                                                                                                      |
| ------------------------------- | ------------------------------------------------------------ | ------------------------------------ | ------------------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Lange Texte**                 | SentencePiece oder BPE                                       | 512–1024 Tokens                      | 20–30%                          | Semantisches & embeddingbasiertes Chunking | Diese Tokenizer zerlegen den Text in kleinere, semantisch sinnvolle Einheiten. Größere Chunks helfen, den Kontext beizubehalten und logische Einheiten in dichten Texten zu bewahren.           |
| **Mittel-lange Texte**          | WordPiece                                                    | 256–512 Tokens                       | 10–20%                          | Semantisches Chunking                      | WordPiece verarbeitet gemischte Sprache gut. Semantisches Chunking fasst narrative und strukturierte Abschnitte gut zusammen, ohne den Text zu stark zu fragmentieren.                      |
| **Kurze Texte**                 | Whitespace-/Symbol-basierte Tokenizer                        | 50–200 Tokens                        | 0–5%                            | Rekursives Zeichen-Chunking                | Kurze, oft stark strukturierte Texte profitieren von kleinen Chunks. Rekursives Zeichen-Chunking kann helfen, bei fehlenden klaren Grenzen die Struktur zu wahren.                              |
| **Code & Technische Dokumente** | Whitespace- oder benutzerdefinierte symbolbasierte Tokenizer | Ca. 256 Tokens (pro Funktion/Absatz) | Variabel (minimale Überlappung) | Agentisches Chunking                       | Die strukturelle Integrität ist entscheidend, um die Semantik des Codes zu erhalten. Agentisches Chunking berücksichtigt funktionale Zusammenhänge und stellt die Intaktheit der Blöcke sicher. |

<div style="page-break-after: always;"></div>

### Anwendungsszenarien

Bei Frage-Antwort-Systemen muss möglichst viel Kontext erhalten bleiben, bei Zusammenfassungen steht die inhaltliche Verdichtung im Vordergrund.

| Szenario                           | Ziel                                                      | Empfohlenes Chunking                                         | Strategie                                                               | Begründung                                                                                                                                                                                    |
| ---------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Antworten auf Fragen**           | Exakte Extraktion relevanter Passagen                     | 512 Tokens mit hoher Überlappung (30–50%)                    | Kombination aus semantischem und embeddingbasiertem Chunking            | Hohe Überlappung stellt sicher, dass der Kontext zwischen den Chunks nicht verloren geht. Semantische Grenzen und embeddingbasierte Analysen erfassen relevante Abschnitte präzise.           |
| **Zusammenfassungen**              | Verdichtung des Inhalts bei Beibehaltung der Kernaussagen | 256 Tokens mit moderater Überlappung (10–20%)                | Semantisches Chunking                                                   | Semantisches Chunking bewahrt komplette Sinnabschnitte, sodass die Kernaussagen klar extrahiert werden können, ohne den Kontext zu verlieren.                                                 |
| **Informationsretrieval (RAG)**    | Effiziente Auffindbarkeit relevanter Abschnitte           | 256–512 Tokens mit moderater Überlappung (10–20%)            | Embeddingbasiertes Chunking                                             | Embeddingbasiertes Chunking gruppiert semantisch verwandte Inhalte. So werden relevante Informationen leichter auffindbar.                        |
| **Named Entity Recognition (NER)** | Identifikation wichtiger Entitäten                        | Ca. 256 Tokens an Satzgrenzen, minimale Überlappung (5–15%)  | Semantisches Chunking (ggf. kombiniert mit embeddingbasierten Ansätzen) | Durch an Satzgrenzen ausgerichtete Chunks wird vermieden, dass Entitäten aufgespalten werden. Eine embeddingbasierte Analyse kann zusätzlich helfen, zusammengehörige Entitäten zu erfassen.  |
| **Textklassifikation**             | Zuweisung von Labels zu Dokumenten oder Abschnitten       | Ganze Dokumente oder 512 Tokens, wenig bis keine Überlappung | Semantisches Chunking (optional mit reduzierter Granularität, also gröberem Detailgrad)           | Gröbere Unterteilungen verhindern Rauschen, während semantische Einheiten erhalten bleiben, die für die Klassifikation relevant sind.                                                         |
| **Code-Kommentierung/Erklärung**   | Verständnis und Erklärung von Codeabschnitten             | Pro Funktion/Modul, Überlappung nur bei Bedarf               | Agentisches Chunking                                                    | Agentisches Chunking berücksichtigt syntaktische und semantische Aspekte des Codes. So bleiben logische Zusammenhänge, wie Funktionsdefinitionen, erhalten und lassen sich besser erklären. |

> [!NOTE] Mit echten Dokumenten testen<br>
> Vor einer konkreten Implementierung lohnt sich eine kurze Pilotphase mit echten Dokumenten statt mit Beispieltexten. Häufig zeigen schon zwei oder drei Varianten, ob ein Setup eher Kontext erhält oder eher Rauschen produziert. Relevant sind vor allem Abrufgenauigkeit, Antwortqualität und die Frage, ob wichtige Informationen an Chunk-Grenzen verloren gehen.

## Evaluation & Monitoring

### Metriken für Chunking-Qualität

| Metrik | Aussage |
|---|---|
| **Retrieval Precision** | Anteil relevanter Chunks in den Top-K-Ergebnissen |
| **Retrieval Recall** | Anteil gefundener relevanter Chunks |
| **Context Preservation** | Wird wichtiger Kontext über Chunk-Grenzen hinweg erhalten? |
| **Chunk Size Distribution** | Sind die Chunks gleichmäßig groß? |

### A/B Testing

Sinnvoll ist der Vergleich mehrerer Konfigurationen, zum Beispiel 256 gegen 512 Tokens Chunk-Größe, 10 % gegen 20 % Überlappung oder rekursives gegen semantisches Chunking. Gemessen werden Antwortqualität (manuell oder mit LLM-as-Judge), Retrieval-Geschwindigkeit und Kosten (API-Calls, Compute).

### Tools zum Vergleichen von Chunking-Strategien

Interaktive Demos: [RAG Chunking Explorer]({{ '/visualisierungen/rag_chunking_explorer/' | relative_url }}){:target="_blank" rel="noopener"} (Vergleich verschiedener Chunking-Strategien und Parameter) sowie [LLM-Inferenz (Tokenisierung & Pipeline)]({{ '/visualisierungen/llm_inferenz/' | relative_url }}){:target="_blank" rel="noopener"} (Subword-Tokenisierung in Token-IDs und Weiterverarbeitung in der Inferenz-Pipeline).

- [Chunkwise](https://chunkwise.github.io/) visualisiert Dokument-Chunks und vergleicht mehrere Workflows anhand von Chunk-Metriken und Retrieval-Evaluation. Für eigene Dokumente ist ein Ground-Truth-Datensatz hilfreich. Das Projekt ist Open Source und selbstverwaltet; die dokumentierte Bereitstellung richtet eine AWS-Infrastruktur ein. Die Projektseite bietet einen Walkthrough, aber keine frei nutzbare, gehostete interaktive Demo.
- [Open RAG Eval](https://github.com/vectara/open-rag-eval) ist ein Open-Source-Python-Toolkit zur Evaluation von RAG-Pipelines. Es unterstützt unter anderem LangChain- und LlamaIndex-Connectoren und kann mehrere Chunk-Größen und Überlappungen vergleichen. Die Evaluation wird lokal ausgeführt; je nach Metrik und Konfiguration werden API-Zugangsdaten oder zusätzliche Modelle benötigt.

Wer zunächst nur Chunk-Grenzen an Beispieldokumenten ansehen möchte, kann den [RAG Chunking Simulator](https://a2z.tools/rag-chunking-simulator) direkt im Browser verwenden. Er zeigt einfache Strategien wie rekursives, satz- und absatzbasiertes Chunking, bewertet aber nicht die Retrieval-Qualität. Für einen belastbaren Vergleich müssen repräsentative Fragen und relevante Zielpassagen in eine Evaluation einfließen.

Eine Übersicht weiterer kostenloser Browser-Tools für KI-Anwendungen bietet [apprun.icu AI-Tools](https://apprun.icu/ai-tools/); darunter ist auch der Chunking Strategy Comparator.

## Implementierungs-Beispiel

Das konkrete Framework kann sich ändern. Stabil bleibt die Pipeline: Dokument laden, passende Strategie wählen, Grenzen bestimmen, Chunks prüfen und erst danach indexieren.

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

dokument_text = "..."  # Eingabe-Text

# Rekursives Chunking — geeignet für Fließtext und Markdown
splitter = RecursiveCharacterTextSplitter(
    chunk_size=512,        # Zielgröße in Zeichen
    chunk_overlap=50,      # Überlappung zwischen benachbarten Chunks
    separators=["\n\n", "\n", ". ", " ", ""],  # Trennzeichen grob → fein
)

chunks = splitter.create_documents(
    texts=[dokument_text],
    metadatas=[{"source": "beispiel.pdf", "abschnitt": "Einleitung"}],
)

# Qualität prüfen: Chunk-Größen und Metadaten kontrollieren
for i, chunk in enumerate(chunks):
    print(f"Chunk {i}: {len(chunk.page_content)} Zeichen | {chunk.metadata}")
```

**Wichtig:** Die Einheit der Größe muss explizit sein. Manche Verfahren zählen Zeichen, andere Tokens. Für RAG ist entscheidend, dass die gewählte Einheit zur späteren Modell- und Embedding-Pipeline passt.

```python
from langchain_text_splitters import TokenTextSplitter, RecursiveCharacterTextSplitter

dokument_text = "..."  # Eingabe-Text

# Tokenbasiertes Chunking: Tokenizer des Zielmodells verwenden
token_splitter = TokenTextSplitter(
    chunk_size=256,                 # Limit in Tokens
    chunk_overlap=20,               # Überlappung in Tokens
    encoding_name="cl100k_base",    # OpenAI-kompatibler Tokenizer
)
token_chunks = token_splitter.create_documents([dokument_text])

# Zeichenbasiertes Chunking: schneller, keine Abhängigkeit vom Tokenizer
char_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=100,
)
char_chunks = char_splitter.create_documents([dokument_text])

print(f"Token-Chunks: {len(token_chunks)}, Char-Chunks: {len(char_chunks)}")
```

## Reihenfolge der Entscheidungen

Der Dokumenttyp bestimmt den Tokenizer, die Aufgabe bestimmt Chunk-Größe und Überlappung. Die Strategie richtet sich danach, ob Semantik oder Struktur wichtiger ist. Ob die Kombination passt, zeigen A/B-Tests mit echten Daten.

---

**Weiterführende Ressourcen:**
- [LangChain Text Splitters](https://python.langchain.com/docs/modules/data_connection/document_transformers/)
- [Chunking Strategies Vergleich](https://www.pinecone.io/learn/chunking-strategies/)
- [Token vs. Character Splitting](https://cookbook.openai.com/examples/how_to_count_tokens_with_tiktoken)


---

## Abgrenzung zu verwandten Dokumenten

| Dokument | Frage |
|---|---|
| [Embeddings](./embeddings.html) | Wie werden die vorbereiteten Textstücke später semantisch repräsentiert? |
| [RAG-Konzepte](../05-prompting-rag/rag-konzepte.html) | Wie wirken Chunking-Entscheidungen auf Retrieval und Antwortqualität? |
| [Large Language Models](./large-language-models.html) | Warum spielen Token überhaupt eine so zentrale Rolle für Sprachmodelle? |

---

**Version:**    1.2<br>
**Stand:** Dezember 2026<br>
**Kurs:** Generative KI. Verstehen. Anwenden. Gestalten.
