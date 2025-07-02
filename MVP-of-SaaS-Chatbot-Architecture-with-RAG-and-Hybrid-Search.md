## 1. Hybrid Search Flow (with Elasticsearch)

```mermaid
flowchart TD
    U[User] -->|1\. Ask Question| W[Chat Widget]
    W -->|2\. Send Query| B[Backend API]
    B -->|3a\. Filter by Metadata| ES[(Elasticsearch)]
    B -->|3b\. Semantic Search| V[(Vector DB)]
    ES -->|4a\. Results| B
    V -->|4b\. Results| B
    B -->|5\. Combine Results| L[[LLM]]
    L -->|6\. Generate Answer| B
    B -->|7\. Return Response| W

    classDef node fill:#f5f5f5,stroke:#333,stroke-width:2px;
    class U,W,B,ES,V,L node;
```

## 2. Document Ingestion Flow
```mermaid
flowchart TD
    U[User] -->|1\. Upload Files| D[Dashboard UI]
    D -->|2\. Submit to API| I[Ingestion Service]
    I -->|3\. Extract & Clean| T[Text Parser]
    T -->|4\. Chunk Documents| C[Text Splitter]
    C -->|5a\. Generate Embeddings| E[Embedding Model]
    C -->|5b\. Extract Metadata| M[Metadata Parser]
    E -->|6\. Store Vectors| V[(Vector DB)]
    M -->|7\. Index Data| ES[(Elasticsearch)]

    classDef node fill:#f5f5f5,stroke:#333,stroke-width:2px;
    class U,D,I,T,C,E,M,V,ES node;
```