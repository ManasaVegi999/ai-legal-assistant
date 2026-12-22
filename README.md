# AI Legal Assistant for Indian Law

An AI-powered web application that helps users understand Indian legal topics and uploaded legal documents through plain-English explanations. The project is intended for educational and informational use.

## Project overview

Users can ask questions about Indian law, upload supported documents or images for analysis, and review previous conversations. The assistant is prompted to keep responses focused on Indian legal matters and to organize legal explanations into clear sections.

## Features

- **Legal Q&A:** Ask questions about Indian laws, legal procedures, contracts, court cases, and related topics.
- **Document analysis:** Upload PDF, DOCX, or TXT files. The backend extracts text from supported documents before sending it to the AI model.
- **Image analysis:** Upload images for AI-assisted visual analysis.
- **Structured responses:** Legal answers are organized into Case Summary, Explanation, Risky Clauses, Important Terms, and Safe Clauses.
- **User authentication:** Register and log in with password hashing and JWT-based authentication.
- **Conversation history:** Create, view, and delete consultation sessions.
- **PDF export:** Export legal explanations from the chat interface.
- **Admin dashboard:** View user analytics and manage user accounts.

## Technology stack

### Frontend
- React 19
- JavaScript
- Vite
- React Router
- React Markdown and Remark GFM
- html2pdf.js
- HTML and CSS

### Backend
- Node.js (ES modules)
- Express 5
- MongoDB (MongoDB Node.js driver)
- JWT (jsonwebtoken)
- bcryptjs
- Multer for file uploads
- pdf-parse for PDF text extraction
- Mammoth for DOCX text extraction
- Sharp for image processing

### AI
- Ollama JavaScript client connected to Ollama Cloud
- **Text requests:** `gpt-oss:120b-cloud`
- **Image requests:** `qwen3-vl:235b-cloud`

## How the current AI workflow works

1. The user submits a legal question and, optionally, files.
2. The backend extracts text from supported PDF, DOCX, and TXT files. Images are resized and passed to the vision-capable model.
3. The backend sends the question, conversation history, and any extracted document text or images to the selected Ollama Cloud model.
4. The response is returned to the chat and saved in MongoDB.

**Implementation note:** The current code uses Ollama Cloud and MongoDB. The repository's current backend does not show a Gemini API or Pinecone integration, and the document workflow shown here does not implement a Pinecone-based RAG retrieval pipeline. The README describes the code currently present in this repository rather than planned or earlier architecture.

## Prerequisites

- Node.js and npm
- A MongoDB connection string
- An Ollama Cloud API key

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/ManasaVegi999/ai-legal-assistant.git
cd ai-legal-assistant
```

### 2. Configure and start the backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
OLLAMA_API_KEY=your_ollama_cloud_api_key
```

Start the backend:

```bash
npm run dev
```

The backend listens on port `5000`.

### 3. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite in your terminal. The current chat frontend calls the backend at `http://localhost:5000`.

## Security notes

- Keep your `.env` file private. Never commit API keys, database credentials, or JWT secrets.
- Use a strong, unique JWT secret.
- Review and change any seeded/default administrator credentials before deploying the application.
- Configure appropriate CORS, upload limits, and production authentication settings before public deployment.
- Do not upload confidential legal documents unless you understand and accept how your hosting and AI providers process them.

## Limitations and disclaimer

This project provides general educational information, not legal advice. It does not create a lawyer-client relationship and cannot replace advice from a qualified Indian legal professional. AI-generated explanations may be incomplete or inaccurate; verify important matters with authoritative legal sources or a lawyer. The current PDF text-extraction flow may not read scanned PDFs that contain images rather than selectable text.

## Developer

**Manasa Vegi**

GitHub: https://github.com/ManasaVegi999

Repository: https://github.com/ManasaVegi999/ai-legal-assistant


## Reusable AI agent skill

This repository also includes [SKILL.md](./SKILL.md), a reusable instruction set for compatible AI agents. It guides an agent through Indian legal question answering and document review, including jurisdiction checks, source verification, privacy safeguards, risk identification, and appropriate legal disclaimers.

The skill instructions are separate from the React web application's runtime code.
