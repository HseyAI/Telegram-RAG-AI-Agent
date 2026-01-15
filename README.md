# 🤖 Telegram RAG AI Agent

This repository contains a sophisticated n8n workflow that transforms a Telegram bot into a powerful RAG (Retrieval-Augmented Generation) assistant. The system dynamically manages user-specific documentation and provides high-accuracy answers by prioritizing internal data before falling back to the web.

## 🚀 Key Features

- **User-Specific Indexing:** Automatically creates unique Google Drive folders based on Telegram Chat IDs to organize uploaded PDFs.
- **Dynamic Vector Storage:** Upserts document embeddings into a Pinecone vector database using user-specific namespaces.
- **Intelligent Routing:** A Switch node distinguishes between "Ask a Question" and "Upload a Document" intents.
- **Hierarchical AI Agent:** Uses GPT-4o to search internal records first (Basic RAG), then falls back to SerpApi for web search if no records are found.
- **Loop Prevention:** Configured with a "strict hierarchy" system prompt and iteration limits to prevent infinite tool loops.

## 🛠️ Workflow Architecture

1. **Telegram Trigger:** Captures user text and file uploads.
2. **Switch Logic:** Routes queries to the AI Agent and files to the indexing pipeline.
3. **Indexing Pipeline:** - Search/Create Drive Folder -> Download File -> Chunk Text -> Pinecone Upsert.
4. **RAG Pipeline:**
    - AI Agent retrieves user-specific context from Pinecone using `Chat_ID` filters.
    - Fallback to SerpApi if internal context is missing.

## 📋 Prerequisites

- **n8n** (Self-hosted or Cloud)
- **API Keys:** Telegram Bot, OpenAI, Pinecone, Google Drive (OAuth2), and SerpApi.
- **Data Table:** An n8n Data Table named `RAG Namespace` with columns: `Pinecone_Namespace`, `FileName`, and `Chat_ID`.

## ⚙️ Setup Instructions

1. **Import Workflow:** Download the `json` file and import it into your n8n instance.
2. **Configure Credentials:** Link your respective accounts to the OpenAI, Pinecone, Google Drive, and Telegram nodes.
3. **Set Drive Folder ID:** In the `Search files and folders` and `Create folder` nodes, update the `folderId` to your master "RAG Database" folder in Google Drive.
4. **Deploy:** Set the workflow to **Active**.

## 📝 Prompt Engineering
The model uses a strict system prompt to ensure transparency. If info is pulled from the web instead of your documents, it prefixes the message with:
`⚠️ Note: This information was not found in the official records.`
