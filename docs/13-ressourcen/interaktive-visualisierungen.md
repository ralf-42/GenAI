---
layout: default
title: Interaktive Visualisierungen
parent: Ressourcen
nav_order: 4
description: "Interaktive Web-Demos für GenAI-Konzepte: Transformer, Kontext & Memory, RAG & Embeddings, Modellsteuerung, Agenten, Multimodalität und Betrieb"
has_toc: true
---

# Interaktive Visualisierungen
{: .no_toc }

> [!NOTE] Web-Demos<br>
> Die Sammlung bündelt interaktive Visualisierungen zu Transformer-Architektur, Kontext & Memory, RAG & Embeddings, Modellsteuerung, KI-Agenten, Multimodalität und Betrieb.

---

# Inhaltsverzeichnis
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Transformer & Architektur

Transformer-Architektur, neuronale Netze, Inferenz und Modellvarianten

| Thema | Beschreibung | Link |
|---|---|---|
| **Transformer** | Interaktive Visualisierung der Transformer-Architektur | [Transformer]({{ '/visualisierungen/transformer/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Transformer Explainer** | GPT-2 Transformer interaktiv erklärt – Georgia Tech *(extern)* | [Transformer Explainer](https://poloclub.github.io/transformer-explainer/) |
| **Self-Attention** | Transformer Self-Attention Simulator | [Self-Attention Simulator]({{ '/visualisierungen/self_attention/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Neuronales Netz** | Training eines neuronalen Netzes mit Forward & Backward Propagation | [Neuronales Netz – Training]({{ '/visualisierungen/nn_training_neu/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Mixture of Experts** | MoE-Architektur für effiziente LLM-Skalierung | [Mixture of Experts]({{ '/visualisierungen/moe_demo/' | relative_url }}){:target="_blank" rel="noopener"} |
| **LLM-Inferenz** | Tokenisierung, Continuous Batching, Prefill & KV-Cache, Decode-Loop sowie TTFT/ITL-Latenz interaktiv erklärt | [LLM-Inferenz]({{ '/visualisierungen/llm_inferenz/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Diffusion Model** | Chat-Interface für Mercury – Diffusion Language Model *(extern)* | [Inception Labs Chat](https://chat.inceptionlabs.ai/) |

---

## Kontext, Memory & Tokens

Kontextfenster, Memory-Strategien, Tokenisierung und Token-Kosten

| Thema | Beschreibung | Link |
|---|---|---|
| **Context Engineering** | Kontextfenster eines Agenten und vier Kontextfehler (Poisoning, Distraction, Confusion, Clash) mit passender Gegenmaßnahme | [Context Engineering]({{ '/visualisierungen/context_engineering/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Trimming und Summary** | Context-Management-Strategien (Trimming, Summary) für LangGraph Memory | [Trimming und Summary]({{ '/visualisierungen/trimming_summary/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Kontextfenster** | Demo zum Kontext-Verlust bei begrenzter Kontextkapazität | [Kontextfenster]({{ '/visualisierungen/kontextfenster/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Token-Verbrauch & Caching** | Token-Kosten und Prompt Caching visualisiert | [Token-Verbrauch & Caching]({{ '/visualisierungen/token_verbrauch_caching/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Tokenizer** | OpenAI Tokenizer – Token-Visualisierung *(extern)* | [OpenAI Tokenizer](https://platform.openai.com/tokenizer) |
| **Tokenizer Playground** | Token-Visualisierung mit Kontextfenster *(extern)* | [GPT Tokenizer Playground](https://gpt-tokenizer.dev/) |

---

## RAG & Embeddings

Retrieval Augmented Generation, Vektorräume und semantische Suche

| Thema | Beschreibung | Link |
|---|---|---|
| **RAG-Pipeline** | Visualisierung der RAG-Architektur (Indexierung & Inferenz) | [RAG-Pipeline]({{ '/visualisierungen/rag_prozess_visualisierung/' | relative_url }}){:target="_blank" rel="noopener"} |
| **RAG Chunking Explorer** | Chunking-Strategien für RAG im Vergleich (Recursive, Markdown, Token) | [RAG Chunking Explorer]({{ '/visualisierungen/rag_chunking_explorer/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Retrieval & Reranking** | Vektorsuche, BM25 und hybride Suche vergleichen sowie Einfluss von Reranking und MMR auf Precision@K und Recall@K testen | [RAG Retrieval & Reranking Explorer]({{ '/visualisierungen/rag_retrieval_reranking/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Embeddings 2D** | Fahrzeug-Beispiel für Vektorräume, Kosinus-Ähnlichkeit und L2²-Distanz (2D) | [Embeddings 2D]({{ '/visualisierungen/embedding_visual_2d/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Embeddings 3D** | Fahrzeug-Beispiel für Vektorräume, Kosinus-Ähnlichkeit und L2²-Distanz (3D) | [Embeddings 3D]({{ '/visualisierungen/embedding_visual_3d/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Embedding Projector** | TensorFlow Embedding-Visualisierung mit PCA, t-SNE und UMAP *(extern)* | [TF Projector](https://projector.tensorflow.org/?hl=de) |

---

## Modellauswahl, Steuerung & Anpassung

Entscheidungshilfen, Parametrierung, Optimierung und Training von Sprachmodellen

| Thema | Beschreibung | Link |
|---|---|---|
| **Modellauswahl** | Interaktive Entscheidungshilfe für die passende Modellwahl (LLM-Finder) | [Modellauswahl]({{ '/visualisierungen/llm_selector/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Entscheidungshilfe Modellsteuerung** | Decision Matrix für 15 bewährte Modellsteuerungs-Ansätze | [Modellsteuerung]({{ '/visualisierungen/modellsteuerung/' | relative_url }}){:target="_blank" rel="noopener"} |
| **LLM Sampling Simulator** | Temperature, Top-p und Top-k interaktiv nachvollziehen | [LLM Sampling Simulator]({{ '/visualisierungen/llm_parameter/' | relative_url }}){:target="_blank" rel="noopener"} |
| **DSPy** | Programmieren statt Prompten – DSPy als Kontrastfolie zu LangChain | [DSPy]({{ '/visualisierungen/prompt_dspy/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Quantisierung LLM** | Quantisierung von Sprachmodellen – Bit-Formate, VRAM & Qualitäts-Trade-off | [Quantisierung LLM]({{ '/visualisierungen/quantisierung_llm/' | relative_url }}){:target="_blank" rel="noopener"} |
| **LLM-Training** | Pre-Training, SFT, RL und Evaluation im Überblick | [LLM-Training]({{ '/visualisierungen/llm_training/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Fine-Tuning (SFTConfig)** | Supervised Fine-Tuning – Parameter-Explorer | [Fine-Tuning (SFTConfig)]({{ '/visualisierungen/fine_tune_sftconfig/' | relative_url }}){:target="_blank" rel="noopener"} |
| **LoRA – Fachliche Weiterbildung** | Einsteiger-Visualisierung zu LoRA: Weiterbildungs-Analogie, Adapter-Spezialisierungen, Parameter & Full FT vs. LoRA vs. QLoRA | [LoRA Weiterbildung]({{ '/visualisierungen/lora_weiterbildung/' | relative_url }}){:target="_blank" rel="noopener"} |

---

## KI-Agenten

Agentenbasierte KI-Systeme, Architektur und LangGraph

| Thema | Beschreibung | Link |
|---|---|---|
| **KI-Agent** | Visualisierung eines LLM-basierten KI-Agenten | [KI-Agenten]({{ '/visualisierungen/ki_agenten/' | relative_url }}){:target="_blank" rel="noopener"} |
| **KI-Agenten-Architektur** | Architektur eines LLM-Agenten mit Tool-Aufrufen und Schritt-für-Schritt-Simulation | [KI-Agenten-Architektur]({{ '/visualisierungen/ki_agent_architektur/' | relative_url }}){:target="_blank" rel="noopener"} |
| **LangGraph** | Interaktiver Explainer zu LangGraph-Konzepten (State, Nodes, Edges, Routing) | [Interaktiver Explainer]({{ '/visualisierungen/langgraph_explainer/' | relative_url }}){:target="_blank" rel="noopener"} |

---

## Multimodal (Bild & Audio)

Bildverarbeitung, Computer Vision und Audio-Visualisierung

| Thema | Beschreibung | Link |
|---|---|---|
| **Merkmals-Filter** | CNN-Filter und Kantendetektion (Kernels live testen) | [Merkmals-Filter]({{ '/visualisierungen/cnn_filter/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Filter-Anwendung** | Convolutional Filter in Aktion (Schritt für Schritt) | [Merkmals-Filter-Anwendung]({{ '/visualisierungen/cnn_demo/' | relative_url }}){:target="_blank" rel="noopener"} |
| **CNN Explainer** | Convolutional Neural Networks interaktiv erklärt – Georgia Tech *(extern)* | [CNN Explainer](https://poloclub.github.io/cnn-explainer/) |
| **Audio-Visualisierung** | Wellenformen und Frequenzspektren | [Audio-Visualisierung]({{ '/visualisierungen/audio_viz/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Quantisierung Audio** | Quantisierung von Audiosignalen – Bit-Tiefe & Quantisierungsfehler | [Quantisierung Audio]({{ '/visualisierungen/quantisierung_audio/' | relative_url }}){:target="_blank" rel="noopener"} |

---

## Prozesse, Automatisierung & Betrieb

Entscheidungshilfen für Prozesse, Delegation und reproduzierbares Deployment

| Thema | Beschreibung | Link |
|---|---|---|
| **Checkliste Automatisierung** | Schritt-für-Schritt-Bewertung eines Automatisierungsprojekts | [Checkliste Automatisierung]({{ '/visualisierungen/checkliste_automatisierung/' | relative_url }}){:target="_blank" rel="noopener"} |
| **KI-Delegation-Poker** | Entscheidungshilfe: Welche Aufgaben eignen sich für KI-Delegation? *(extern)* | [KI-Delegation-Poker](https://ki-delegation-poker.ralf42-2025.chatgpt.site/teilnehmen) |
| **KI-Prozessoptimierung** | Strukturiertes Framework von der Ideenfindung zur KI-Implementierung | [KI-Prozessoptimierung]({{ '/visualisierungen/ki_prozessoptimierung/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Docker** | Containerisierung einer Anwendung für reproduzierbares Deployment visualisiert | [Docker]({{ '/visualisierungen/docker/' | relative_url }}){:target="_blank" rel="noopener"} |

---

## Externe Bildungsressourcen

Weitere interaktive Visualisierungen und Medien von externen Anbietern

| Thema | Beschreibung | Link |
|---|---|---|
| **Imaginary** | Interaktive Mathematik-Programme und Visualisierungen *(extern)* | [Imaginary](https://www.imaginary.org/de/programs) |
| **DeepDive Audios GenAI** | Audio-Ressourcen zu Generativer KI *(extern)* | [DeepDive Audios GenAI](https://open.spotify.com/show/4nxwhKtK2tvNeDoHS91iY9?si=qLmrGhxmStu6NpZD6_DLZg&nd=1&dlsi=b1bfd4c659384aad) |

---

## Abgrenzung zu verwandten Dokumenten

| Dokument | Frage |
|---|---|
| [Zuerst lesen](../zuerst-lesen.html){:target="_blank" rel="noopener"} | Welche Dokumente sind vor dem ersten Kursprojekt am wichtigsten? |
| [Lesepfade](../lesepfade.html){:target="_blank" rel="noopener"} | Welche Reihenfolge passt zu Rolle, Ziel und Vorkenntnissen? |

---

**Version:** 1.5<br>
**Stand:** Dezember 2026<br>
**Kurs:** Generative KI. Verstehen. Anwenden. Gestalten.
