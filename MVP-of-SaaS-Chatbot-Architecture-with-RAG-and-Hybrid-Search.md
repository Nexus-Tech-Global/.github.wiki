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
    U[User] -->|1\. Enter Domain Name| D[Dashboard UI]
    D -->|2\. Submit to API| I[Crawl & Ingestion Service]
    I -->|3\. Crawl Pages (BFS/DFS via crawl4AI)| C4AI[crawl4AI]
    C4AI -->|4\. Fetch HTML Content| H[HTML Extractor]
    H -->|5a\. Chunk HTML Text| S[Text Splitter]
    H -->|5b\. Extract Metadata| M[Metadata Parser]
    S -->|6\. Generate Embeddings| E[Embedding Model]
    E -->|7\. Store Vectors| V[(Vector DB)]
    M -->|8\. Index Data| ES[(Elasticsearch)]

    classDef node fill:#f5f5f5,stroke:#333,stroke-width:2px;
    class U,D,I,C4AI,H,S,E,M,V,ES node;
```