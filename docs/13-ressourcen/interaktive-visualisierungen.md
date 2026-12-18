---
layout: default
title: Interaktive Visualisierungen
parent: Ressourcen
nav_order: 4
description: "Interaktive Web-Demos für GenAI-Konzepte: Transformer, Embeddings, Multimodal und Modellauswahl"
has_toc: true
---

# Interaktive Visualisierungen
{: .no_toc }

> [!NOTE] Web-Demos<br>
> Die Sammlung bündelt interaktive Visualisierungen zu Transformer-Architektur, Embeddings, Multimodalität, RAG und Modellauswahl.

---

# Inhaltsverzeichnis
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Grundlagen & Einordnung

Einordnung von KI-Systemen, Lernparadigmen und Anwendungsbereichen

| Thema                    | Beschreibung                                                                                          | Link                                                                              |
| ------------------------ | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| **Taxonomie AI-System**  | Mehrdimensionale Einordnung von KI-Systemen nach Lernparadigma, Funktion, Repräsentation und Anwendungsbereich | [Taxonomie AI-System]({{ '/visualisierungen/taxonomy_ai_system/' | relative_url }}){:target="_blank" rel="noopener"} |

---

## Transformer & Architektur

Transformer-Architektur, neuronale Netze und Modellvarianten

| Thema                     | Beschreibung                                           | Link                                                                                        |
| ------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| **Transformer**           | Interaktive Visualisierung der Transformer-Architektur | [Transformer]({{ '/visualisierungen/transformer/' | relative_url }}){:target="_blank" rel="noopener"}                        |
| **Transformer Explainer** | GPT-2 Transformer interaktiv erklärt (Georgia Tech)    | [Transformer Explainer](https://poloclub.github.io/transformer-explainer/)                  |
| **Self-Attention**        | Transformer Self-Attention Simulator                   | [Self-Attention Simulator]({{ '/visualisierungen/self_attention/' | relative_url }}){:target="_blank" rel="noopener"}          |
| **Architektur-Explainer** | Transformer-Architektur interaktiv erklärt             | [Architektur-Explainer]({{ '/visualisierungen/transformer_architecture/' | relative_url }}){:target="_blank" rel="noopener"}             |
| **Neuronales Netz**       | Training eines neuronalen Netzes                       | [NN - Training]({{ '/visualisierungen/nn_training_neu/' | relative_url }}){:target="_blank" rel="noopener"}                      |
| **Mixture of Experts**    | MoE-Architektur für effiziente LLM-Skalierung          | [Mixture of Experts]({{ '/visualisierungen/moe_demo/' | relative_url }}){:target="_blank" rel="noopener"}                 |
| **LLM-Inferenz**          | Tokenisierung, Continuous Batching, Prefill & KV-Cache, Decode-Loop sowie TTFT/ITL-Latenz interaktiv erklärt | [LLM-Inferenz]({{ '/visualisierungen/llm_inferenz/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Diffusion Model**       | Chat-Interface für Mercury – Diffusion Language Model  | [Inception Labs Chat](https://chat.inceptionlabs.ai/)                                       |

---

## Tokenizer & Kontext

Tokenisierung, Kontextfenster und Token-Kosten

| Thema                         | Beschreibung                                         | Link                                                                                        |
| ----------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Tokenizer**                 | OpenAI Tokenizer - Token-Visualisierung              | [OpenAI Tokenizer](https://platform.openai.com/tokenizer)                                   |
| **Tokenizer Playground**      | Token-Visualisierung mit Kontextfenster              | [GPT Tokenizer Playground – Visualize Tokens for OpenAI Models](https://gpt-tokenizer.dev/) |
| **Kontext-Management**        | Beispiel Kontext-Management                          | [Kontextfenster]({{ '/visualisierungen/kontextfenster/' | relative_url }}){:target="_blank" rel="noopener"}                     |
| **Token-Verbrauch & Caching** | Token-Kosten und Prompt Caching visualisiert         | [Token-Verbrauch & Caching]({{ '/visualisierungen/token_verbrauch_caching/' | relative_url }}){:target="_blank" rel="noopener"}          |
| **Caching**                   | LLM-Response-Caching (InMemory, SQLite) visualisiert | [Caching]({{ '/visualisierungen/caching/' | relative_url }}){:target="_blank" rel="noopener"}                            |

---

## Embeddings

Vektorräume und semantische Repräsentationen

| Thema             | Beschreibung                           | Link                                                                                 |
| ----------------- | -------------------------------------- | ------------------------------------------------------------------------------------ |
| **Embeddings 2D** | Fahrzeug-Beispiel für Vektorräume - 2D | [Embedding-Beispiel Fahrzeug]({{ '/visualisierungen/embedding_visual_2d/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Embeddings 3D** | Fahrzeug-Beispiel für Vektorräume - 3D | [Embedding_Visual_3D]({{ '/visualisierungen/embedding_visual_3d/' | relative_url }}){:target="_blank" rel="noopener"}         |

---

## Modellsteuerung & Parameter

Steuerung, Parametrierung und Anpassung von Sprachmodellen

| Thema                  | Beschreibung                                    | Link                                                                                 |
| ---------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------ |
| **Modellsteuerung**    | Möglichkeiten der Modellsteuerung               | [Modellsteuerung]({{ '/visualisierungen/modellsteuerung_optimierung/' | relative_url }}){:target="_blank" rel="noopener"}             |
| **Entscheidungshilfe** | Entscheidungshilfe Modellsteuerung              | [Modellsteuerung]({{ '/visualisierungen/modellsteuerung/' | relative_url }}){:target="_blank" rel="noopener"}             |
| **LLM Sampling Simulator** | Temperature, Top-p und Top-k interaktiv nachvollziehen | [LLM Sampling Simulator]({{ '/visualisierungen/llm_parameter/' | relative_url }}){:target="_blank" rel="noopener"}     |
| **Quantisierung LLM**  | Quantisierung von Sprachmodellen visualisiert   | [Quantisierung LLM]({{ '/visualisierungen/quantisierung_llm/' | relative_url }}){:target="_blank" rel="noopener"}           |
| **LLM-Training**       | Pre-Training, SFT, RL und Evaluation im Überblick | [LLM-Training]({{ '/visualisierungen/llm_training/' | relative_url }}){:target="_blank" rel="noopener"}               |
| **Fine Tuning**        | Fine-Tuning von Sprachmodellen visualisiert     | [Fine Tuning]({{ '/visualisierungen/fine_tune_sftconfig/' | relative_url }}){:target="_blank" rel="noopener"}                 |
| **Fine-Tuning LoRA**   | Low-Rank Adaptation für effizientes Fine-Tuning | [LoRA-Grundprinzip]({{ '/visualisierungen/lora_grundprinzip/' | relative_url }}){:target="_blank" rel="noopener"})          |
| **DSPy**               | Programmieren statt Prompten - DSPy als Kontrastfolie zu LangChain | [DSPy]({{ '/visualisierungen/prompt_dspy/' | relative_url }}){:target="_blank" rel="noopener"}               |


---

## KI-Agenten

Agentenbasierte KI-Systeme und deren Funktionsweise

| Thema         | Beschreibung                                  | Link                                                                            |
| ------------- | --------------------------------------------- | ------------------------------------------------------------------------------- |
| **KI-Agent**  | Visualisierung eines LLM-basierten KI-Agenten | [KI_Agenten]({{ '/visualisierungen/ki_agenten/' | relative_url }}){:target="_blank" rel="noopener"}             |
| **LangGraph** | Interaktiver Explainer zu LangGraph-Konzepten | [Interaktiver Explainer]({{ '/visualisierungen/langgraph_explainer/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Trimming und Summary** | Context-Management-Strategien (Trimming, Summary) für LangGraph Memory | [Trimming und Summary]({{ '/visualisierungen/trimming_summary/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Context Engineering** | Kontextfenster eines Agenten und vier Kontextfehler (Poisoning, Distraction, Confusion, Clash) mit passender Gegenmaßnahme | [Context Engineering]({{ '/visualisierungen/context_engineering/' | relative_url }}){:target="_blank" rel="noopener"} |

---

## Multimodal - Bild

Bildverarbeitung und Computer Vision

| Thema | Beschreibung | Link |
|-------|--------------|------|
| **Merkmals-Filter** | CNN-Filter und Kantendetektion | [Merkmals-Filter]({{ '/visualisierungen/cnn_filter/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Filter-Anwendung** | Convolutional Filter in Aktion | [Merkmals-Filter-Anwendung]({{ '/visualisierungen/cnn_demo/' | relative_url }}){:target="_blank" rel="noopener"} |
| **CNN Explainer** | Convolutional Neural Networks interaktiv erklärt (Georgia Tech) | [CNN Explainer](https://poloclub.github.io/cnn-explainer/) |

---

## Multimodal - Audio

Audioverarbeitung und Visualisierung

| Thema | Beschreibung | Link |
|-------|--------------|------|
| **Audio-Visualisierung** | Wellenformen und Spektrogramme | [Audio_Viz]({{ '/visualisierungen/audio_viz/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Quantisierung Audio** | Quantisierung von Audiosignalen visualisiert | [Quantisierung Audio]({{ '/visualisierungen/quantisierung_audio/' | relative_url }}){:target="_blank" rel="noopener"} |

---

## Modellauswahl

Entscheidungshilfen für die richtige Modellwahl

| Thema             | Beschreibung                   | Link                                                                   |
| ----------------- | ------------------------------ | ---------------------------------------------------------------------- |
| **Modellauswahl** | Interaktive Entscheidungshilfe | [Modellauswahl]({{ '/visualisierungen/llm_selector/' | relative_url }}){:target="_blank" rel="noopener"} |

---

## RAG (Retrieval Augmented Generation)

Retrieval Augmented Generation - Wissensabruf und Anreicherung

| Thema                    | Beschreibung                                           | Link                                                                                        |
| ------------------------ | ------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| **RAG-Pipeline**         | Visualisierung der RAG-Architektur                     | [RAG]({{ '/visualisierungen/rag_prozess_visualisierung/' | relative_url }}){:target="_blank" rel="noopener"}                                |
| **Embeddings 2D**        | Fahrzeug-Beispiel für Vektorräume - 2D                 | [Embedding-Beispiel Fahrzeug]({{ '/visualisierungen/embedding_visual_2d/' | relative_url }}){:target="_blank" rel="noopener"}        |
| **Embeddings 3D**        | Fahrzeug-Beispiel für Vektorräume - 3D                 | [Embedding_Visual_3D]({{ '/visualisierungen/embedding_visual_3d/' | relative_url }}){:target="_blank" rel="noopener"}                |
| **Embedding Projector**  | TensorFlow Embedding-Visualisierung (PCA, t-SNE, UMAP) | [TF Projector](https://projector.tensorflow.org/?hl=de)                                     |
| **Tokenizer**            | OpenAI Tokenizer - Token-Visualisierung                | [OpenAI Tokenizer](https://platform.openai.com/tokenizer)                                   |
| **Tokenizer Playground** | Token-Visualisierung mit Kontextfenster                | [GPT Tokenizer Playground – Visualize Tokens for OpenAI Models](https://gpt-tokenizer.dev/) |
| **RAG Chunking Explorer** | Chunking-Strategien für RAG im Vergleich | [RAG Chunking Explorer]({{ '/visualisierungen/rag_chunking_explorer/' | relative_url }}){:target="_blank" rel="noopener"} |
| **Retrieval & Reranking** | Vektorsuche, BM25 und hybride Suche vergleichen und den Einfluss von Reranking und MMR auf Precision@K und Recall@K testen | [RAG Retrieval & Reranking Explorer]({{ '/visualisierungen/rag_retrieval_reranking/' | relative_url }}){:target="_blank" rel="noopener"} |

---

## Prozesse & Automatisierung

Tools für KI-gestützte Prozessoptimierung und Entscheidungshilfen

| Thema                          | Beschreibung                                          | Link                                                                                |
| ------------------------------ | ----------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **Checkliste Automatisierung** | Checkliste als  Entscheidungshilfe                    | [Checkliste_Automatisierung]({{ '/visualisierungen/checkliste_automatisierung/' | relative_url }}){:target="_blank" rel="noopener"} |
| **KI-Delegation-Poker**        | Entscheidungshilfe: Welche Aufgaben eignen sich für KI-Delegation? | [KI-Delegation-Poker](https://ki-delegation-poker.ralf42-2025.chatgpt.site/teilnehmen) |
| **KI-Prozessoptimierung**      | KI-Prozessoptimierung - Schritt für Schritt Anleitung | [KI-Prozessoptimierung]({{ '/visualisierungen/ki_prozessoptimierung/' | relative_url }}){:target="_blank" rel="noopener"}      |

---

## Deployment & Produktion

Containerisierung und Betrieb von GenAI-Anwendungen

| Thema      | Beschreibung                                                              | Link                                                                |
| ---------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Docker** | Containerisierung einer Anwendung für reproduzierbares Deployment visualisiert | [Docker]({{ '/visualisierungen/docker/' | relative_url }}){:target="_blank" rel="noopener"} |

---

## Externe Bildungsressourcen

Weitere interaktive Visualisierungen von externen Anbietern

| Thema               | Beschreibung                                          | Link                                                  |
| ------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| **Imaginary**       | Interaktive Mathematik-Programme und Visualisierungen | [Imaginary](https://www.imaginary.org/de/programs)    |
| **DeepDive Audios GenAI** | Audio-Ressourcen zu Generativer KI | [DeepDive Audios GenAI](https://open.spotify.com/show/4nxwhKtK2tvNeDoHS91iY9?si=qLmrGhxmStu6NpZD6_DLZg&nd=1&dlsi=b1bfd4c659384aad) |



## Abgrenzung zu verwandten Dokumenten

| Dokument | Frage |
|---|---|
| [Zuerst lesen](../zuerst-lesen.html){:target="_blank" rel="noopener"} | Welche Dokumente sind vor dem ersten Kursprojekt am wichtigsten? |
| [Lesepfade](../lesepfade.html){:target="_blank" rel="noopener"} | Welche Reihenfolge passt zu Rolle, Ziel und Vorkenntnissen? |

---

**Version:** 1.4<br>
**Stand:** Juni 2026<br>
**Kurs:** Generative KI. Verstehen. Anwenden. Gestalten.
