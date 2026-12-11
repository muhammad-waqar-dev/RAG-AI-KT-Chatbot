<div align="center">

# 🤖 AI KT Assistant — v0.3.0 (Production Scaling)

### Your project's knowledge, one question away.

📦 **Current Release: Version 0.3.0** — *Documents Manager & Fragmentation Explorer*

**A Retrieval-Augmented Generation (RAG) platform that turns project documentation into chat-ready AI "Masters" for faster knowledge transfer.**

![Version](https://img.shields.io/badge/version-0.3.0-24fcb0?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![LangChain4j](https://img.shields.io/badge/LangChain4j-RAG-14123b?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-phi3-black?style=for-the-badge)

[✨ Features](#-features) •
[🆕 What's New](#-whats-new-in-v03) •
[🛠️ Tech Stack](#️-tech-stack) •
[🏗️ Architecture](#️-architecture) •
[🚀 Setup](#-installation--setup) •
[📡 API](#-api-reference) •
[👨‍💻 Author](#-author)

</div>

---

## 📖 Overview

**AI KT Assistant** helps software teams hand over project knowledge without endless meetings. You create a **Master**, which is a separate AI "brain" for one application or domain. You train it with PDFs, Word documents, text files or pasted notes. Then anyone on the team can chat with it and get answers based **only** on that project's documentation.

Everything runs **locally**: the language model, the embeddings, the vector database, file storage and the relational database. No project data leaves your machine.

> 💡 **Example:** A new developer joins the *Financials* team. Instead of reading 200 pages of KT docs, they open the **Financials Master** and ask *"How is the month-end reconciliation triggered?"*. They get a concise, formatted answer drawn from the team's own documents.

---

## 📱 App Gallery

| 💬 Chat Dashboard | 🧭 Sidebar & Masters |
|:---:|:---:|
| ![Chat dashboard](ai-chatbot-ui/public/page-1.png) | ![Sidebar with masters](ai-chatbot-ui/public/page-2.png) |
| *Streaming chat with the selected Master* | *Switch between project Masters* |

| ➕ Create a Master | 🧠 Training Ground |
|:---:|:---:|
| ![Create master modal](ai-chatbot-ui/public/page-3.png) | ![Training ground](ai-chatbot-ui/public/page-4.png) |
| *Create a separate brain per application* | *Paste notes or upload files to train* |

| ⚙️ Master Actions |
|:---:|
| ![Master actions menu](ai-chatbot-ui/public/page-5.png) |
| *Update, train, inspect or delete a Master* |

---

## ✨ Features

### 💬 Intelligent Chat
- ⚡ **Real-time streaming** answers token by token over Server-Sent Events (SSE).
- 🎯 **Grounded answers**: the assistant answers only from the Master's knowledge and says so when it doesn't know.
- 🧠 **Conversation memory** keeps the last *N* messages (configurable) for natural follow-up questions.
- 📝 **Markdown rendering** for headings, bold text, lists and code in answers.
- 🛡️ **Audit logging**: every prompt and response is saved to PostgreSQL.

### 🧩 Multi-Master Knowledge Management
- ➕ **Create, rename, activate/deactivate and delete** Masters, one per project or domain.
- 🖼️ **Custom Master icons** set by an icon URL. *(new in v0.3)*
- 🔒 **Knowledge isolation**: each Master searches only its own vectors, filtered by `master_name`.

### 📚 Document Training
- 📤 **Upload** PDF, Word (`.doc` / `.docx`), TXT, Markdown and HTML files.
- ✍️ **Paste raw text** directly into the Training Ground (up to 50,000 words by default).
- 🗄️ **Original files stored in MinIO** under the Master's folder with timestamped keys.
- ✂️ **Content-aware chunking**: chunk size adapts to KT docs, source code or business rules.

### 📂 Documents Manager *(new in v0.3)*
- 📋 **List every document** trained into a Master, with type and upload date.
- ⬇️ **Download** the original file straight from object storage.
- 🗑️ **Delete** documents from MinIO and the database.

### 🔬 Fragmentation Explorer *(new in v0.3)*
- 🧱 **Inspect the chunks** stored in Qdrant for each Master.
- 📊 See each chunk's **source file, upload date, size, vector dimension and full embedding**.
- 🔍 **Search** chunks by content.
- ☑️ **Select and bulk-delete** chunks to remove outdated or noisy knowledge.

### 🎨 Modern UX
- 🌙 Clean navy-and-mint interface with a collapsible sidebar.
- ✅ **Confirmation dialogs** for every destructive action. *(new in v0.3)*
- 🧹 Styles split into one CSS file per component. *(new in v0.3)*

---

## 🆕 What's New in v0.3

> 🚀 **Version 0.3** focuses on **knowledge transparency**. You can now see, download and clean up exactly what each Master has learned, from the original documents down to the individual vector chunks.

| Area | Change |
|:---|:---|
| 📂 **Documents Manager** | New screen and endpoints to list, download and delete trained documents |
| 🔬 **Fragmentation Explorer** | New screen to view, search and delete vector chunks and their embeddings |
| 🖼️ **Master Icons** | `iconUrl` field on Masters, editable when creating or updating |
| 🔑 **Reliable file keys** | `s3_key` stored with each document, and file names cleaned before upload |
| ⚙️ **Configuration** | Hard-coded values moved to `application.properties` (Qdrant port/TLS, CORS, SSE timeout, chat memory, defaults) |
| 🏷️ **Default Master** | The default Master is renamed from *Todo App* to **Fusion** |
| ✅ **Confirmation Modal** | Reusable modal replaces browser `confirm()` dialogs |
| 🎨 **UI refactor** | Sidebar, Header, Chat, Training and Create-Master screens rebuilt with dedicated stylesheets |

<details>
<summary>📜 <b>Earlier versions</b></summary>

**v0.2 — Scaling & Persistence**
- Qdrant vector database replaces in-memory storage.
- MinIO (S3-compatible) object storage for uploaded documents.
- PostgreSQL for Masters, document metadata and chat audit logs.
- Dynamic, content-aware chunking utility.

**v0.1 — Foundations**
- Core RAG chat with Ollama and LangChain4j.
- CRUD for Masters and SQL integration.

</details>

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|:---|:---|:---|
| 🎨 **Frontend** | React 18, Axios, Lucide React, React Markdown | Dashboard, chat UI, document and fragment management |
| ⚙️ **Backend** | Java 17, Spring Boot 3.2, Spring Web, Spring Data JPA, Lombok | REST API, SSE streaming, orchestration |
| 🦜 **AI Framework** | LangChain4j | RAG pipeline, AI services, chat memory, document parsing |
| 🧠 **LLM** | Ollama + `phi3` | Local chat model |
| 🔢 **Embeddings** | all-MiniLM-L6-v2 (quantized, in-process ONNX) | 384-dimensional text embeddings |
| 🗂️ **Vector DB** | Qdrant | Semantic search over document chunks |
| 🪣 **Object Storage** | MinIO (via AWS SDK v2 S3 client) | Original document storage |
| 🐘 **Relational DB** | PostgreSQL | Masters, document metadata, chat audit logs |
| 📄 **Parsers** | Apache PDFBox, Apache POI | PDF and Word text extraction |

---

## 🏗️ Architecture

```
┌──────────────────────┐        REST / SSE        ┌───────────────────────────────┐
│   React UI  :3000    │ ───────────────────────▶ │   Spring Boot Service  :8080  │
│  Chat • Training     │ ◀─────────────────────── │   LangChain4j RAG pipeline    │
│  Documents • Chunks  │                          └──────┬──────┬───────┬─────────┘
└──────────────────────┘                                 │      │       │
                                ┌────────────────────────┘      │       └─────────────────────┐
                                ▼                               ▼                             ▼
                    ┌──────────────────────┐       ┌──────────────────────┐      ┌──────────────────────┐
                    │ Ollama  :11434       │       │ Qdrant  :6333/:6334  │      │ MinIO  :9090         │
                    │ phi3 chat model      │       │ Vector chunks        │      │ Original documents   │
                    └──────────────────────┘       └──────────────────────┘      └──────────────────────┘
                                                                ▲
                                                   ┌──────────────────────┐
                                                   │ PostgreSQL  :5432    │
                                                   │ Masters • Docs • Logs│
                                                   └──────────────────────┘
```

### 🔄 How it works

**Training (ingestion)**
1. 📤 A file or text is sent to `POST /api/ingest` for a Master.
2. 🪣 The original file is uploaded to MinIO, and its metadata is saved in PostgreSQL.
3. 📄 PDFBox, POI or a plain-text parser extracts the text.
4. ✂️ `ChunkingUtils` splits it into overlapping chunks sized for the content type.
5. 🔢 Each chunk is embedded and stored in Qdrant with `master_name`, `doc_id` and `file_type` metadata.

**Chatting (retrieval)**
1. 💬 The user asks a question to a Master.
2. 🔍 Qdrant returns the most relevant chunks for that Master only.
3. 🧠 `phi3` generates an answer from those chunks and the recent conversation.
4. ⚡ Tokens stream back to the UI over SSE, and the exchange is written to the audit log.

---

## 🚀 Installation & Setup

### 🧱 Prerequisites

| Tool | Version |
|:---|:---|
| ☕ Java (OpenJDK / Amazon Corretto) | 17+ |
| 📦 Maven | 3.8+ |
| 🟩 Node.js & npm | 18+ |
| 🦙 Ollama | Latest |
| 🐳 Docker | Optional, the easiest way to run Qdrant |

### 1️⃣ Ollama (LLM)

Install Ollama from [ollama.com](https://ollama.com), then pull the chat model:

```bash
ollama pull phi3
```

Make sure it's running at `http://127.0.0.1:11434`.

> ℹ️ Embeddings are computed **inside the backend** with all-MiniLM-L6-v2, so you don't need a separate embedding model in Ollama.

### 2️⃣ Qdrant (Vector Database)

The backend uses **gRPC on 6334** and the **REST API on 6333** (the Fragmentation Explorer uses REST), so expose both:

```bash
docker run -p 6333:6333 -p 6334:6334 -v ./qdrant_storage:/qdrant/storage qdrant/qdrant
```

The collection `ai_kt_knowledge_v1_384_local_collection` (384 dimensions) is used by default.

### 3️⃣ MinIO (Object Storage)

Download MinIO from [min.io](https://min.io/download) and start it on the configured port:

```bash
minio server ./minio_data --address :9090 --console-address :9001
```

Open the console at `http://localhost:9001` (`minioadmin` / `minioadmin`) and create the bucket **`ai-kt-docs-versioning-bucket`**.

### 4️⃣ PostgreSQL (Metadata)

Create the database:

```sql
CREATE DATABASE "ai-kt-assistant-db";
```

Tables (`master`, `document_info`, `chat_audit_log`) are created and updated automatically by Hibernate (`ddl-auto=update`).

### 5️⃣ Backend (Spring Boot)

```bash
cd ai-chatbot-service
# Review src/main/resources/application.properties first (see Configuration below)
mvn spring-boot:run
```

✅ The API is available at `http://localhost:8080/api`.

### 6️⃣ Frontend (React)

```bash
cd ai-chatbot-ui
npm install
npm start
```

✅ The app opens at `http://localhost:3000`.

> 🔧 To point the UI at a different backend, set `REACT_APP_API_URL` before running `npm start`.

### 🎉 First run

1. Open `http://localhost:3000`. A default **Fusion** Master is created automatically.
2. Click **➕ New Master** to create one for your project.
3. Open the Master's menu, then **Update**, and upload your KT documents in the **Training Ground**.
4. Start asking questions! 🚀

---

## ⚙️ Configuration

All settings are in `ai-chatbot-service/src/main/resources/application.properties`.

<details open>
<summary>🔑 <b>Key properties</b></summary>

| Property | Default | Description |
|:---|:---|:---|
| `server.port` | `8080` | Backend port |
| `langchain4j.ollama.chat-model.model-name` | `phi3` | Ollama chat model |
| `spring.datasource.url` | `jdbc:postgresql://localhost:5432/ai-kt-assistant-db` | PostgreSQL connection |
| `chatbot.qdrant.url` | `http://localhost:6333` | Qdrant REST URL |
| `chatbot.qdrant.port` | `6334` | Qdrant gRPC port |
| `chatbot.qdrant.use-tls` | `false` | Turn on for Qdrant Cloud |
| `chatbot.qdrant.api-key` | *(empty)* | Qdrant API key, if needed |
| `chatbot.qdrant.collection-name` | `ai_kt_knowledge_v1_384_local_collection` | Vector collection |
| `chatbot.minio.endpoint` | `http://localhost:9090` | MinIO endpoint |
| `chatbot.minio.bucket-name` | `ai-kt-docs-versioning-bucket` | Document bucket |
| `chatbot.cors.allowed-origins` | `http://localhost:3000` | Allowed UI origin |
| `chatbot.rag.max-results` | `2` | Chunks retrieved per question |
| `chatbot.rag.min-score` | `0.5` | Minimum relevance score |
| `chatbot.chat-memory.max-messages` | `10` | Conversation memory window |
| `chatbot.sse.timeout` | `0` | SSE timeout in ms (`0` = no timeout) |
| `chatbot.default-master-name` | `Fusion` | Master created on first start |
| `text_area_ingesion_wordCount` | `50000` | Max words per ingestion |
| `spring.servlet.multipart.max-file-size` | `10MB` | Max upload size |

</details>

<details>
<summary>✂️ <b>Chunking strategy</b></summary>

Chunk sizes are in characters and chosen by file name:

| Content type | Detected by | Property | Default |
|:---|:---|:---|:---|
| 📘 KT documents | Any other file | `chatbot.chunking.kt-docs.size` | `400` |
| 💻 Source code | `.java`, `.js`, `.py` or "code" in name | `chatbot.chunking.code.size` | `300` |
| 📏 Business rules | "business" or "rules" in name | `chatbot.chunking.business-rules.size` | `250` |
| 🔗 Overlap | All | `chatbot.chunking.overlap` | `50` |

Smaller chunks run faster on CPU-only machines. Larger chunks give the model more context per match.

</details>

> ⚠️ **Security note:** The defaults (`postgres` / `123`, `minioadmin` / `minioadmin`) are for **local development only**. Change them, or supply them through environment variables, before running anywhere shared.

---

## 📡 API Reference

Base URL: `http://localhost:8080/api`

### 🧩 Masters
| Method | Endpoint | Description |
|:---:|:---|:---|
| `GET` | `/masters` | List all Masters |
| `POST` | `/masters` | Create a Master `{ name, iconUrl }` |
| `PUT` | `/masters/{oldName}` | Update a Master `{ name, isActive, iconUrl }` |
| `DELETE` | `/masters/{name}` | Delete a Master |

### 💬 Chat & Training
| Method | Endpoint | Description |
|:---:|:---|:---|
| `POST` | `/chat` | Stream an answer (SSE) `{ message, masterName }` |
| `POST` | `/ingest` | Train a Master (multipart: `file` **or** `text`, plus `masterName`) |

### 📂 Documents *(new)*
| Method | Endpoint | Description |
|:---:|:---|:---|
| `GET` | `/masters/{id}/documents` | List a Master's documents |
| `GET` | `/masters/{masterId}/documents/{docId}/download` | Download the original file |
| `DELETE` | `/masters/{masterId}/documents/{docId}` | Delete a document |

### 🔬 Fragments *(new)*
| Method | Endpoint | Description |
|:---:|:---|:---|
| `GET` | `/masters/{id}/fragmentation` | List a Master's chunks with embeddings |
| `DELETE` | `/fragments/{id}` | Delete one chunk |
| `DELETE` | `/fragments` | Delete several chunks (body: array of IDs) |

---

## 📁 Project Structure

```
ai-kt-assistant/
├── 📂 ai-chatbot-service/                # Spring Boot backend
│   └── src/main/java/com/ai/kt/chatbot/
│       ├── config/AiConfig.java          # LLM, embeddings, Qdrant, MinIO, memory beans
│       ├── controller/ChatController.java# REST + SSE endpoints
│       ├── model/                        # Master, DocumentInfo, ChatAuditLog
│       ├── repository/                   # Spring Data JPA repositories
│       ├── service/ChatService.java      # RAG, ingestion, documents, fragments
│       └── utils/ChunkingUtils.java      # Content-aware document splitting
├── 📂 ai-chatbot-ui/                     # React frontend
│   ├── public/                           # Static assets & screenshots
│   └── src/
│       ├── components/                   # ChatView, TrainingView, DocumentsView,
│       │                                 # FragmentationView, Sidebar, Header, modals
│       ├── services/api.js               # Axios API client + SSE stream reader
│       └── styles/                       # One stylesheet per component
└── 📂 AI-Chatbot-Ingesion-Resource/      # Sample training documents
```

---

## 🗺️ Roadmap

- [ ] 👥 **User Management**, with authentication and per-user access (the sidebar entry is a placeholder)
- [ ] ⚙️ **System Settings** screen to edit configuration from the UI
- [ ] 📜 **Database Logs** viewer for chat audit history
- [ ] 🧹 Remove a document's vector chunks when the document is deleted
- [ ] 📄 Paginate the Fragmentation Explorer for Masters with more than 100 chunks
- [ ] 🐳 Docker Compose for one-command setup

---

## 👨‍💻 Author

<div align="center">

**Muhammad Waqar**

[![GitHub](https://img.shields.io/badge/GitHub-muhammad--waqar--dev-181717?style=for-the-badge&logo=github)](https://github.com/muhammad-waqar-dev)

*Built to make knowledge transfer faster, smarter and less painful.* 💚

</div>

---

<div align="center">

**AI KT Assistant v0.3.0** · © 2026 **Muhammad Waqar**. All rights reserved.

⭐ *If this project helps you, consider giving it a star!*

</div>
