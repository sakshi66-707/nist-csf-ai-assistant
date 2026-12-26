# NIST CSF 2.0 AI Assistant

An AI-powered cybersecurity question-answering assistant built using Retrieval-Augmented Generation (RAG), semantic search, and large language models to make the NIST Cybersecurity Framework (CSF) 2.0 easier to understand and navigate.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-Vector_Search-blue)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-Transformers-yellow)
![Gradio](https://img.shields.io/badge/Gradio-Interface-orange)

## Project Overview

Cybersecurity frameworks contain extensive technical documentation that can be difficult to navigate manually. This project explores how artificial intelligence and information retrieval can improve access to cybersecurity guidance.

The assistant retrieves relevant information from the official NIST CSF 2.0 document and generates explanations using a lightweight language model. It supports both specific framework identifier lookups and natural-language questions.

## Key Features

- **Exact-ID Retrieval:** Retrieves official NIST subcategory statements using identifiers such as RC.CO-03 and RS.MI-01.
- **Semantic Search:** Uses vector embeddings and FAISS to retrieve relevant cybersecurity information.
- **Retrieval-Augmented Generation:** Supplies retrieved NIST evidence to Qwen before generating answers.
- **Source Transparency:** Displays PDF page references and retrieved evidence.
- **Multiple Identifier Support:** Retrieves and explains multiple CSF identifiers within a single query.
- **Unsupported Identifier Handling:** Reports when matching evidence cannot be found.
- **Interactive Chatbot:** Provides a user-friendly Gradio interface.
- **GPU-Accelerated Inference:** Uses PyTorch and CUDA for model inference.

## System Architecture

| Stage | Component | Function |
|---|---|---|
| 1 | NIST CSF 2.0 PDF | Knowledge source |
| 2 | Text Processing | Document extraction and chunking |
| 3 | MiniLM | Generates semantic embeddings |
| 4 | FAISS | Stores and retrieves vector embeddings |
| 5 | Query Router | Selects exact-ID or semantic retrieval |
| 6 | Qwen 2.5 | Generates evidence-grounded responses |
| 7 | Gradio | Interactive chatbot interface |

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| PyTorch | Model inference and GPU acceleration |
| Sentence Transformers | Text embedding generation |
| all-MiniLM-L6-v2 | 384-dimensional sentence embeddings |
| FAISS | Vector indexing and similarity search |
| Qwen 2.5 1.5B Instruct | Natural-language answer generation |
| Hugging Face Transformers | Language model integration |
| NumPy | Numerical operations |
| Regular Expressions | CSF identifier and statement extraction |
| Gradio | Interactive chatbot interface |
| Google Colab | Development and GPU execution |

## Data Processing

The official NIST CSF 2.0 PDF was processed into text chunks and converted into dense vector embeddings.

| Metric | Value |
|---|---:|
| PDF pages processed | 32 |
| Total text chunks | 64 |
| Stored FAISS vectors | 64 |
| Embedding dimensions | 384 |
| CSF-tagged semantic search chunks | 18 |
| Default retrieved chunks | 3 |
| Language model parameters | 1.5 billion |

The semantic retrieval pipeline uses normalized embeddings, inner-product similarity search, and a lightweight function-based relevance adjustment.

## How It Works

### 1. Exact-Identifier Retrieval

When a query contains a CSF identifier, the assistant searches the extracted document text using whitespace-tolerant regular expressions.

The response includes:

- Official NIST statement
- AI-generated paraphrase
- Source PDF page

This separates retrieved framework content from generated explanations.

### 2. Natural-Language Retrieval

For general cybersecurity questions, the assistant:

1. Processes the input query.
2. Generates a semantic embedding.
3. Retrieves relevant chunks using FAISS.
4. Adjusts relevance scores using cybersecurity function keywords.
5. Supplies retrieved evidence to the language model.
6. Generates an answer and displays retrieved source references.
   
## Application Demo

### 1. Interactive Chatbot Interface

The Gradio interface provides an interactive environment for exploring NIST CSF 2.0 through natural-language questions and specific framework identifiers.

![Chatbot Interface](screenshots/chatbot_interface.png)

### 2. Exact-ID Retrieval

Retrieves the official NIST statement, generates a simplified AI explanation, and provides the corresponding PDF page reference.

![Exact ID Search](screenshots/exact_id_search.png)

### 3. Semantic Search and RAG

Uses FAISS-based semantic retrieval and Qwen 2.5 to generate context-aware answers with retrieved source references.

![Semantic Search](screenshots/semantic_search.png)


## Example Queries

- Explain RC.CO-03.
- Compare RS.MI-01 and RS.MI-02.
- How should an organization respond to a cybersecurity incident?
- What does NIST recommend for asset management?

## Example Output

**Query:** Explain RC.CO-03

**Official NIST statement:**

Recovery activities and progress in restoring operational capabilities are communicated to designated internal and external stakeholders.

**AI explanation:**

Recovery efforts and updates on restoring operational functions are shared with relevant internal and external parties.

**Source:** NIST CSF 2.0, PDF page 28.

## Testing and Validation

The prototype was executed successfully in Google Colab using an NVIDIA T4 GPU.

| Test | Result |
|---|---|
| Dependency installation | Passed |
| Saved data and FAISS index loading | Passed |
| Embedding and language model loading | Passed |
| Exact-ID extraction for four known identifiers | 4/4 found |
| Unsupported identifier handling | Passed |
| Natural-language retrieval smoke test | Passed |
| Gradio interface launch | Passed |
| Exact-ID chatbot response | Passed |
| Natural-language chatbot response | Passed |

These results represent functional smoke testing rather than comprehensive accuracy or benchmark evaluation.

## Installation and Usage

### Prerequisites

- Google Colab
- GPU runtime (NVIDIA T4 recommended)
- Internet access for downloading models and project assets

### Running the Notebook

1. Download `CSF_Assistant_GitHub.ipynb`.
2. Open the notebook in Google Colab.
3. Navigate to **Runtime → Change runtime type**.
4. Select a T4 GPU runtime.
5. Run all notebook cells sequentially.
6. Open the generated Gradio URL and enter a cybersecurity question.

The notebook installs missing dependencies automatically.

### Automatic Data Loading

The notebook automatically downloads the preprocessed NIST CSF 2.0 text chunks and FAISS vector index directly from GitHub.

- No Google Drive access required.
- No manual data downloads required.
- No API key required for the public models.

### Project Data Directory

```text
data/
└── processed/
    ├── pages.json
    ├── chunks.json
    └── index.faiss
```

### Reproducibility

The repository includes 64 text chunks and a precomputed FAISS index containing 64 vectors with 384 dimensions.

Both exact-ID retrieval and natural-language question answering have been functionally tested.

The notebook loads existing project assets rather than rebuilding the index. A standalone preprocessing pipeline remains a future improvement.

The Gradio interface generates a temporary public URL and requires an active Colab runtime.

## Current Limitations

- The knowledge base is limited to the NIST CSF 2.0 document.
- Semantic retrieval currently searches a filtered subset of 18 CSF-tagged chunks.
- PDF extraction artifacts may affect statement boundaries.
- Not all framework identifiers have been comprehensively tested.
- AI-generated explanations may contain inaccuracies or unsupported claims.
- Retrieved source references are not independently verified claim-level citations.
- The current implementation is designed for Google Colab with a GPU-enabled runtime, but no longer requires Google Drive. Permanent deployment remains a future improvement.
- The Gradio interface is a prototype rather than a permanently hosted application.

## Future Improvements

- Develop an automated document preprocessing and index-building pipeline.
- Expand retrieval coverage across the entire framework.
- Evaluate retrieval using Recall@K, MRR, and additional test queries.
- Implement claim-level citation verification.
- Improve answer grounding and hallucination detection.
- Introduce conversational context management.
- Deploy a standalone web application.

## Skills Demonstrated

- Retrieval-Augmented Generation (RAG)
- Natural Language Processing (NLP)
- Large Language Model Integration
- Semantic Search and Vector Databases
- Document Processing
- Prompt Engineering
- Information Retrieval
- Python Programming
- GPU-Accelerated Model Inference
- AI Application Development
- Functional Testing
- Cybersecurity Framework Analysis

## Reference

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0*. NIST CSWP 29.

[Official NIST CSF 2.0 Document](https://doi.org/10.6028/NIST.CSWP.29)

## Author

**Sakshi Damawale**

Master of Science in Data Science  
University of Alabama at Birmingham

## Disclaimer

This project is an independent educational and portfolio prototype. It is not affiliated with or endorsed by NIST. AI-generated responses should be verified against official documentation before being used for cybersecurity or compliance decisions.
