*A prototype chatbot for domain-specific Q&A, currently limited to pre-approved test sites like nexustechglobal.com.*

## Key Constraints
🚧 During MVP development, we can only test on websites where we have:

1. **Direct HTML access** (e.g., our own nexustechglobal.com)

2. **Admin credentials** to manually add the embed script

*Future versions will support client self-service domain registration with a simple script.*
```js
<!-- Client just adds this line to their website -->
<script src="https://rava.nexustechglobal.com/embed.js?client_id=ABC123"></script>
```

## 1. Hybrid Search Flow
User Story:
*"As a prospective student, I want to ask questions like 'What are the CS faculty research areas?' and get instant answers instead of digging through department subpages."*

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
Key Features:
- Zero Login Required: Open to all website visitors.
- Instant Answers: Combines:
  - Metadata (e.g., "Show only admissions pages")
  - Semantic Understanding (e.g., "Find research on AI in biology")
- Source Transparency: Always links back to original website pages.

## 2. Automated Content Ingestion
How It Stays Updated:
*"The system auto-crawls the university website weekly to index new/updated content."*
```mermaid
flowchart TD
    U[User] -->|1\. Enter Domain Name| D[Dashboard UI]
    D -->|2\. Submit to API| I[Crawl & Ingestion Service]
    I -->|3\. Crawl Pages BFS/DFS via crawl4AI| C4AI[crawl4AI]
    C4AI -->|4\. Fetch HTML Content| H[HTML Extractor]
    H -->|5a\. Chunk HTML Text| S[Text Splitter]
    H -->|5b\. Extract Metadata| M[Metadata Parser]
    S -->|6\. Generate Embeddings| E[Embedding Model]
    E -->|7\. Store Vectors| V[(Vector DB)]
    M -->|8\. Index Data| ES[(Elasticsearch)]

    classDef node fill:#f5f5f5,stroke:#333,stroke-width:2px;
    class U,D,I,C4AI,H,S,E,M,V,ES node;
```
Key Advantages:
- Self-Service: No manual uploads – crawler handles everything.
- Smart Chunking: Preserves page structure (headers, sections).
- Auto-Refresh: Regularly checks for new/updated pages.

Example Queries:
- *"Where is the campus tour sign-up?"* → Links to visit.university.edu/tours
- *"Compare CS and EE degree requirements"* → Tabular summary + program links
- *"Show recent physics department news"* → 3 most recent articles + dates

## Why This Works for Universities
- Reduces Support Burden: Answers 80% of repetitive questions (deadlines, contacts, etc.).
- Improves Accessibility: Helps visitors who struggle with website navigation.
- Always Current: Syncs with live website content.