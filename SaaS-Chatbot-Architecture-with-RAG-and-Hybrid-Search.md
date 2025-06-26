```mermaid
---
title: SaaS Chatbot Architecture with RAG and Hybrid Search
config:
  theme: default
  layout: dagre
  look: handDrawn
---
flowchart LR
    subgraph ClientPlatform[Client Platform]
        A[Client Site / Portal] -->|Embed Chat Widget| B[Chat Widget]
        A -->|SSO Login| SSO[SSO Provider]
    end

    subgraph AuthFlow[Authentication & User Context]
        B -->|1\. Pass JWT Token| C[Auth Service]
        C -->|2a\. Validate Signature| SSO
        C -->|2b\. Check Client & User| D[(Postgres)]
        D -->|User Context| USERS[Users Table]
    end

    subgraph IngestionFlow[Data Ingestion & Indexing]
        H1[Client Dashboard:<br>Upload Docs, Notes, Text] -->|Upload| S3[(S3 Bucket)]
        H2[Client Dashboard:<br>Bookmark URLs] -->|Crawl| C4A[Crawl4AI Service]
        H3[User Dashboard:<br>Upload Docs, Notes, Text] -->|Upload| S3
        H4[User Dashboard:<br>Bookmark URLs] -->|Crawl| C4A

        S3 -->|Extract Text| I[Ingestion Service]
        C4A -->|Extract Text| I
        I -->|3a\. Store Text/Notes| ES[(Elasticsearch)]
        I -->|3b\. Store Embeddings| VDB[(Vector DB<br>Milvus/Pinecone)]
    end

    subgraph ChatQueryFlow[Query & Response]
        B -->|4\. User Query| E[Chat Backend]
        E -->|5\. Save Message| CM[chat_messages]
        E -->|6\. Hybrid Search| HS[Search Service]
        HS -->|6a\. Keyword & Metadata| ES
        HS -->|6b\. Semantic Similarity| VDB
        HS -->|7\. Combine Results| E
        E -->|8\. LLM Generation| G[LLM Model]
        G -->|9\. Final Answer| E
        E -->|10\. Save Response| CM
        E -->|11\. Return Answer| B
    end

    subgraph Postgres[PostgreSQL]
        CLIENTS[clients]
        USERS[users]
        CHAT_SESSIONS[chat_sessions]
        CHAT_MESSAGES[chat_messages]
    end

    classDef search fill:#f0f7ff,stroke:#1e88e5;
    classDef storage fill:#e8f5e9,stroke:#43a047;
    classDef processing fill:#fff3e0,stroke:#fb8c00;

    class ES,VDB,HS search
    class I,G,E processing
    class H1,H2,H3,H4,Postgres storage
```

## Brief Explanation

This SaaS Chatbot is designed for institutions (such as universities) and their end-users (such as students). Here’s how it works, step by step:

### 1. Single Sign‑On (SSO) Login

The Chat Widget is embedded in the Client’s site or portal. When a student or staff member uses it, it goes through the institution’s Single Sign‑On (SSO) service, confirming their identity. This way, the Chat Widget knows both which Client (institution) and which User (student or staff) are making requests.

### 2. User Context Verified

The Chat Widget sends a JWT (JSON Web Token) to the SaaS backend. The backend validates this token with the Client’s SSO service, confirming the user’s identity and extracting the necessary information (such as user ID and client ID).

### 3. Client and User Data Ingestion

Both the Client (e.g., university) and its Users (e.g., students) can add data via a Dashboard:
- They can upload documents, text, or notes, which are stored in an S3 Bucket.
- They can also bookmark URLs, which are automatically crawled by a service called Crawl4AI.

The system separates data so that:
- Client‑level data is available to all its Users.
- User‑level data is private and only available to that specific person.

### 4. Indexing & Storage

Data goes through an Ingestion Service that:
- Extracts text from files and URLs.
- Indexes text and metadata into Elasticsearch for quick keyword searches.
- Generates embeddings (vector representations) and stores them in a Vector DB (such as Milvus or Pinecone) for semantic searches.

### 5. User Queries the Chatbot

When a User enters a query:
- The Chat Backend saves the conversation.
- It then uses a Hybrid Search approach:
- First searches Elasticsearch for keywords.
- Simultaneously searches the Vector DB for semantically relevant information.
- Results from both searches are combined and passed to an LLM Model.

### 6. Generating Final Responses

The LLM Model uses the retrieved information to:
- Formulate a readable and relevant answer.
- Attach source links, timestamps, or references.

### 7. Storing Chat Session

Both the User’s questions and the Chatbot’s responses are stored in the database so that:
- The Client can review conversations (for support or analytics).
- The User can access their chat history later.
