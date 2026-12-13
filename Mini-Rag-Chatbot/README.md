
# End-to-End RAG Chatbot & Automated PDF Ingestion Pipeline | n8n + Pinecone

An end-to-end Retrieval-Augmented Generation (RAG) system built using **n8n, Google Drive, OpenAI, and Pinecone**. The system automatically indexes PDF financial reports and powers an interactive AI chatbot named **Nathan**, which answers domain-specific questions using information retrieved from the documents.

The project consists of two interconnected n8n workflows:

1. **Automated PDF Ingestion Pipeline (`Rag chatbot pipeline`):** Monitors a Google Drive folder for newly uploaded PDFs, extracts and splits their text, generates embeddings, and stores them in Pinecone.
2. **RAG Conversational AI Chatbot (`Rag-bot-Tesla`):** Accepts user queries through an n8n chat interface, retrieves relevant information from Pinecone, maintains conversation context, and generates grounded responses using an AI Agent.

---

## 🏗️ System Architecture

### Workflow 1: Automated PDF Ingestion Pipeline

```text
       Google Drive
             |
             v
  Google Drive Trigger
    (Every 1 Minute)
             |
             v
       Download File
             |
             v
     Default Data Loader
             |
             v
 Recursive Character
    Text Splitter
             |
             v
     Embeddings OpenAI
             |
             v
    Pinecone Vector Store
          (Insert)
             |
             v
      Stored Vectors
        (n8ntest)
```

### Workflow 2: RAG Conversational AI Chatbot

```text
   When Chat Message Received
          (Chat Trigger)
                |
                v
             AI Agent
            /        \
           v          v
    OpenAI Chat    Simple Memory
       Model       (Session Context)
                      

             AI Agent
                |
                v
       Pinecone Vector Store
       (tesla_financials Tool)
                |
                v
         Embeddings OpenAI
                |
                v
        Retrieved Documents
```

---

## ⚙️ Technologies Used

- **n8n:** Workflow automation, orchestration, and chat interface.
- **Google Drive:** Monitors and stores uploaded PDF documents.
- **OpenAI:** Generates text embeddings using `text-embedding-3-small` and powers conversational responses using GPT-4o.
- **Pinecone:** Vector database for storing document embeddings and performing semantic similarity searches.
- **LangChain:** Handles document loading, text splitting, embeddings, vector retrieval, memory, and AI agent execution.

---

## 🔄 Workflow Implementation

### Part 1: Automated PDF Ingestion Pipeline (`Rag chatbot pipeline`)

1. **Google Drive Trigger:** Monitors the selected Google Drive folder for newly created PDF files using a 1-minute polling interval.
2. **Download File:** Downloads the PDF using its Google Drive file ID.
3. **Default Data Loader:** Extracts text from PDF documents and attaches relevant metadata.
4. **Recursive Character Text Splitter:** Divides extracted text into 900-character chunks with a 50-character overlap to preserve context.
5. **Embeddings OpenAI:** Converts each text chunk into a 1536-dimensional vector using `text-embedding-3-small`.
6. **Pinecone Vector Store:** Stores the generated embeddings and metadata in the `n8n-tesla-vectors` index under the `n8ntest` namespace.

### Part 2: RAG Conversational AI Chatbot (`Rag-bot-Tesla`)

1. **When Chat Message Received:** Provides a conversational interface through the n8n Chat Trigger with a custom welcome message:

   > Hi there! 👋 My name is Nathan. How can I assist you today?

2. **AI Agent:** Processes user queries, retrieves relevant document information, and generates concise, context-grounded responses.
3. **OpenAI Chat Model:** Uses GPT-4o for natural language understanding and response generation.
4. **Simple Memory:** Maintains conversation history using session-based memory, supporting follow-up questions.
5. **Pinecone Vector Store (`tesla_financials`):** Connects Pinecone directly to the AI Agent as a retrieval tool and fetches relevant document chunks.
6. **Embeddings OpenAI:** Converts incoming search queries into vectors to retrieve semantically relevant information from Pinecone.

---

## 🔧 Configuration

| Component | Setting | Value |
|---|---|---|
| Ingestion | Trigger Interval | 1 Minute |
| Ingestion | File Type | PDF |
| Text Splitting | Chunk Size | 900 Characters |
| Text Splitting | Chunk Overlap | 50 Characters |
| Embeddings | Model | `text-embedding-3-small` |
| Embeddings | Dimensions | 1536 |
| Vector Database | Pinecone Index | `n8n-tesla-vectors` |
| Vector Database | Namespace | `n8ntest` |
| Vector Database | Similarity Metric | Cosine |
| Chatbot | Language Model | GPT-4o |
| Chatbot | Retrieval Mode | Retrieve as Tool |
| Chatbot | Retrieval Limit | Top 12 Chunks |
| Chatbot | Conversation Memory | Simple Memory (10 Messages) |

---

## 💬 Sample Chat Interaction

**Bot:**
Hi there! 👋 My name is Nathan. How can I assist you today?

**User:** hi

**Bot:** Hello! How can I assist you with Tesla's financial reports today?

**User:** What is the total revenue of Q3 2024?

**Bot:** The total revenue for Q3 2024 was $25,182 million.

**User:** What are the total automotive revenues of Q4 2024?

**Bot:** The total automotive revenues for Q4 2024 were $19,798 million.

---

## 🎯 Project Outcome

Successfully built an end-to-end RAG system that:

- Automatically detects newly uploaded PDF reports from Google Drive.
- Extracts and splits document content into smaller text chunks.
- Generates vector embeddings using OpenAI.
- Stores document vectors and metadata in Pinecone.
- Connects a conversational AI Agent directly to Pinecone for information retrieval.
- Maintains conversation context to support follow-up questions.
- Provides domain-specific answers grounded in retrieved financial documents.

## 👩‍💻 Author

**Ammulu Vastupula**
