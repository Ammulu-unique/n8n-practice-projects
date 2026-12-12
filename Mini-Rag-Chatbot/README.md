
# Automated PDF Ingestion Pipeline for RAG Chatbot | n8n + Pinecone

An automated document ingestion pipeline built using **n8n, Google Drive, OpenAI Embeddings, and Pinecone** to process PDF documents and prepare them for Retrieval-Augmented Generation (RAG) applications.

The workflow automatically monitors a Google Drive folder for newly uploaded PDF files, downloads and extracts their content, splits the extracted text into smaller chunks, generates vector embeddings using OpenAI, and stores them in a Pinecone vector database.

## 🏗️ Workflow Architecture

```text
       Google Drive
             |
             v
     Google Drive Trigger
             |
             v
        Download PDF
             |
             v
      Default Data Loader
             |
             v
 Recursive Character Text Splitter
             |
             v
      OpenAI Embeddings
             |
             v
     Pinecone Vector Store
             |
             v
       Stored Vectors
```

## ⚙️ Technologies Used

- **n8n:** Workflow automation and orchestration.
- **Google Drive:** Monitors and stores uploaded PDF documents.
- **OpenAI:** Generates vector embeddings using `text-embedding-3-small`.
- **Pinecone:** Stores and indexes document embeddings for semantic search.
- **LangChain:** Handles document loading, text splitting, and vector store integration.

## 🔄 Workflow Implementation

### 1. Google Drive Trigger
- Monitors a selected Google Drive folder.
- Detects newly created PDF files.
- Checks for new files every minute.

### 2. Download File
- Downloads the PDF using its Google Drive file ID.
- Passes the binary document to the next node.

### 3. Default Data Loader
- Extracts text content from the PDF using the PDF loader.
- Attaches source filename as document metadata.

### 4. Recursive Character Text Splitter
- Divides extracted text into smaller, manageable chunks.
- Uses a chunk size of 900 characters.
- Maintains a 50-character overlap between consecutive chunks to preserve context.

### 5. OpenAI Embeddings
- Converts each text chunk into a numerical vector representation.
- Uses the `text-embedding-3-small` model.
- Generates 1536-dimensional embeddings.

### 6. Pinecone Vector Store
- Stores the generated embeddings and associated metadata.
- Uses the `n8n-tesla-vectors` index.
- Stores vectors under the `n8ntest` namespace.
- Uses cosine similarity for vector comparison.

## 🔧 Configuration

| Setting | Value |
|---|---|
| Embedding Model | text-embedding-3-small |
| Embedding Dimensions | 1536 |
| Chunk Size | 900 |
| Chunk Overlap | 50 |
| Vector Database | Pinecone |
| Index Name | n8n-tesla-vectors |
| Namespace | n8ntest |
| Similarity Metric | Cosine |
| Trigger Interval | 1 Minute |

## 🎯 Project Outcome

Successfully implemented an automated PDF ingestion pipeline that:

- Detects newly uploaded PDF documents.
- Extracts and processes document content.
- Splits text into context-preserving chunks.
- Generates vector embeddings using OpenAI.
- Stores embeddings and metadata in Pinecone.

This pipeline establishes the document indexing component required for a RAG-based chatbot, where stored document vectors can be retrieved to provide context-aware answers.

## 👩‍💻 Author

**Ammulu Vastupula**
