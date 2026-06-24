# 🤖 Voice Activated AI Email Agent

> An agentic AI system that converts voice commands into fully automated Gmail workflows from speech transcription to contextual reply drafting without manual input.

---

## 📌 What It Does

Instead of typing out email instructions, you speak them. The agent captures your voice, transcribes it to text, reasons over your inbox using an LLM, composes contextually relevant replies, and queues everything for your confirmation before anything gets sent. No accidental emails. Full control, zero friction.

---

## 🏗️ System Architecture

```
Voice Input
    ↓
Speech-to-Text Engine        ← converts spoken command to structured text
    ↓
LLM Reasoning Layer          ← interprets intent, reads inbox context
    ↓
Email Draft Generation       ← composes contextual reply per thread
    ↓
Confirmation Queue           ← holds drafts for user review
    ↓
Gmail Dispatch               ← sends only on explicit approval
```

The agent runs an **hourly monitoring cycle** scanning all Gmail folders, identifying threads that need attention, and generating drafts autonomously in the background.

---

## ⚙️ Key Capabilities

    | Capability |                                                        | Description |

|Voice Command Processing|                   |Captures and interprets spoken instructions as structured task inputs|
|Speech to Text Conversion|                  |Transcribes real-time audio into actionable text using speech recognition|
|LLM Powered Reasoning|                      |Routes intent through a language model to understand context and tone|
|Contextual Draft Generation|                |Composes email replies tailored to the specific thread and sender context |
|Inbox Automation Pipeline|                  |Monitors Gmail folders on an hourly cycle without manual triggering|
|Confirmation Before Dispatch|               |All drafts are queued for user review — nothing sends without approval|
|Tool Orchestrated Workflow|                 |Agent chains multiple tools in sequence: transcribe → reason → draft → queue|

---

## 🛠️ Technology Stack

```
Language          →  Python
AI Layer          →  LLM API Integration  |  Agentic Frameworks  |  Prompt Engineering
Speech            →  Speech Recognition   |  Speech-to-Text Pipeline
Email Integration →  Gmail API            |  Inbox Folder Management
Agent Design      →  Tool Orchestration   |  Multi-Step Reasoning  |  Confirmation Gating
```

---

## 🎯 Engineering Objectives

Manual email management is a solved problem. This project pushes further treating the inbox as an interface that an AI agent can operate on your behalf, with voice as the primary input modality.

The core engineering challenge was not just transcription or generation in isolation, but **chaining them reliably**: voice → intent → context-aware draft → safe dispatch. Every step needed to handle ambiguity without hallucinating intent or sending unreviewed content.

---

## 🔭 Roadmap

- Multi-language voice command support
- Calendar integration for scheduling via voice
- Meeting scheduling automation from email threads
- Sentiment-aware tone adjustment in draft generation
- Personalized communication style learning over time
- Priority-based inbox triage and flagging

---

## 👤 Author

Hassan Bin Moeed
Computer Engineering Student | Sir Syed University of Engineering and Technology

---

*Part of an active portfolio of AI systems, full stack web platforms, and IoT solutions — June 2026*
