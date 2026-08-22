# 🛰️ MultiGraph AI: Intelligent Multi-Source Entity Extraction and Knowledge Graph Based Conversational Assistant

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Neo4j](https://img.shields.io/badge/Neo4j-bolt%3A%2F%2F127.0.0.1%3A7687-008CC1.svg)](https://neo4j.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-mongodb%3A%2F%2Flocalhost%3A27017-47A248.svg)](https://www.mongodb.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App_UI-FF4B4B.svg)](https://streamlit.io/)
[![Ollama](https://img.shields.io/badge/Ollama-llama3.2%3A3b-black.svg)](https://ollama.ai/)
[![spaCy](https://img.shields.io/badge/spaCy-en__core__web__sm-09A3D5.svg)](https://spacy.io/)

> **Project Description**: Architected and developed an AI powered Multi Source Knowledge Graph Platform that automates web scraping, information extraction, entity resolution, relationship extraction, and knowledge graph construction using Python, Requests, BeautifulSoup, spaCy, Regular Expressions, MongoDB, and Neo4j. Built a GraphRAG based conversational assistant powered by Llama 3 through Ollama, Retrieval Augmented Generation, and Natural Language Processing to deliver semantic search, graph based retrieval, contextual question answering, and intelligent knowledge discovery across heterogeneous unstructured data sources.


---

## 📌 1. Title & Tech Stack Badges

- **Python 3.10+**: Core programming language for scraping, ETL processing, and GraphRAG backend.
- **Neo4j (`bolt://127.0.0.1:7687`)**: Graph Database storing nodes (`Mission`, `Organization`, `Person`, `Location`, `Date`, `Entity`) and relationships (`HAS_ORGANIZATION`, `HAS_PERSON`, `HAS_LOCATION`, `HAS_DATE`, `HAS_ENTITY`).
- **MongoDB (`mongodb://localhost:27017`)**: Document database storing raw scraped documents and unified JSON knowledge base (`graphmind_ai.website_entities`).
- **Streamlit & `streamlit-agraph`**: Web application frontend featuring dynamic 2D force-directed node-edge visualizer powered by PyVis.
- **Ollama (`llama3.2:3b`)**: Local Large Language Model runner powering intent classification, dynamic Cypher generation, and fact-checked response summarization.
- **spaCy (`en_core_web_sm`)**: NLP engine providing Named Entity Recognition (NER) for extracting organizations, dates, locations, and persons.

---

## 🚀 2. Project Overview & Key Features

GraphMind AI addresses the challenges of hallucinations, context loss, and unexplainable search in standard LLM RAG pipelines by converting multi-source space data into a structured knowledge graph and querying it via Cypher graph queries.

### Covered Space Entities & Ontologies
- **25+ Space Missions**: `Chandrayaan-1`, `Chandrayaan-2`, `Chandrayaan-3`, `Aditya-L1`, `Gaganyaan`, `SpaDeX`, `NISAR`, `Mangalyaan (MOM)`, `AstroSat`, `XPoSat`, `EOS`, `RISAT`, `Cartosat`, `Oceansat`, `Resourcesat`, `NavIC`, `Axiom-4`, `TV-D1..4`, `LUPEX`.
- **20 Entity Types**: `MISSION`, `ORGANIZATION`, `CENTRE`, `LAUNCH_VEHICLE`, `ROCKET_VARIANT`, `SATELLITE`, `SPACECRAFT`, `PAYLOAD`, `INSTRUMENT`, `ASTRONAUT`, `SCIENTIST`, `COUNTRY`, `STATE`, `CITY`, `SPACEPORT`, `FACILITY`, `LABORATORY`, `PROGRAM`, `TECHNOLOGY`, `CELESTIAL_BODY`.
- **9 Typed Relationships**: `MISSION`, `INVOLVES`, `USES`, `CARRIES`, `DEPLOYS`, `TRANSPORTS`, `DEVELOPED_BY`, `LAUNCHED_FROM`, `COLLABORATES_WITH`.

### Key Features
1. **Multi-Source Scraping & Crawling**:
   - **ISRO Web Scraper**: Crawls pages from `https://www.isro.gov.in` (e.g. `mission_SpaDeX.html`, `Mission_PSLV_C62.html`).
   - **Wikipedia Harvester**: Searches and extracts Wikipedia articles for ISRO missions (`scrapers/wikipedia_scraper.py`).
   - **PDF Extractor**: Extracts text and metadata from official launch brochures and technical reports (`scrapers/pdf_extractor.py`).
2. **Multi-Strategy NER & Entity Resolution**:
   - Combines exact ontology dictionary lookup, regex matching (`PSLV-C\d+`, `GSLV-F\d+`, `LVM3-M\d+`, `ChaSTE`, `VELC`), and spaCy `en_core_web_sm`.
   - Normalizes text (`normalize_name`), preserves rocket flight variants (`PSLV-C62`), performs fuzzy string matching (`difflib.get_close_matches` with `0.92` threshold), corrects cross-type entity misclassifications, and fuses alias duplicates.
3. **Knowledge Fusion Engine**:
   - Weighted scoring system in `processors/mission_builder.py` mapping unstructured documents to primary missions (Title Match: +120, URL Match: +80, Content Frequency: +3/occurrence, Document Type Bonus: up to +50).
4. **GraphRAG Conversational Engine**:
   - **Intent Classification**: Classifies queries into 12 intent categories (`mission`, `organization`, `person`, `location`, `date`, `comparison`, `list_missions`, `list_organizations`, `list_people`, `list_locations`, `list_dates`, `unknown`).
   - **LLM Cypher Generator**: Converts natural language to executable Cypher queries with safety rules (`toLower(m.name) CONTAINS toLower(...)`).
   - **Fact Triple Formatter**: Formats retrieved Neo4j records into fact triples `-[Mission]--(REL)-->[Type: Entity]` for grounded LLM answer synthesis.
5. **Interactive Streamlit Web Dashboard**:
   - Interactive 2D graph renderer with custom node colors (Mission = `#FF6B6B`, Organization = `#4ECDC4`, Person = `#FFD93D`, Location = `#6BCB77`, Date = `#A29BFE`).
   - Real-time expandable Cypher code inspector and raw Neo4j JSON response debugger.
   - JSON download button for full session conversation transcripts.

---

## 🏗️ 3. Architecture Diagram

```
                                 [ DATA SOURCES ]
            ( ISRO Web pages | Wikipedia Articles | PDF Documents )
                                        │
                                        ▼
                           [ CRAWLING & SCRAPING LAYER ]
           (crawler/data_collection_pipeline.py | wikipedia_main.py)
                                        │
                                        ▼
                        [ ENTITY & RELATION EXTRACTION ]
              (scrapers/entity_extractor.py | scrapers/domain_entities.py)
                                        │
                                        ▼
                         [ ENTITY RESOLUTION & FUSION ]
            (processors/entity_resolver.py | processors/entity_classifier.py)
                                        │
                                        ▼
                          [ KNOWLEDGE FUSION ENGINE ]
                       (processors/mission_builder.py)
                                        │
                                        ▼
                             [ DUAL-STORAGE SYSTEM ]
                     ┌──────────────────┴──────────────────┐
                     ▼                                     ▼
           [ MongoDB Loader ]                     [ Neo4j Graph Database ]
     (database/mongodb_loader.py)                (database/neo4j_loader.py)
    mongodb://localhost:27017/graphmind_ai       bolt://127.0.0.1:7687 (Neo4j)
                     │                                     │
                     └──────────────────┬──────────────────┘
                                        │
                                        ▼
                            [ GraphRAG CHATBOT ENGINE ]
            (chatbot/intent_classifier.py | chatbot/cypher_generator.py |
             chatbot/cypher_executor.py | chatbot/dynamic_response_generator.py)
                                        │
                                        ▼
                           [ STREAMLIT FRONTEND APP ]
                            (app/streamlit_app.py)
            (Interactive UI + PyVis 2D Graph Visualizer + Debugger)
```

---

## ⚙️ 4. Prerequisites & System Requirements

Ensure the following prerequisites are installed and running before starting:

1. **Python**: Version `3.10` or higher.
2. **MongoDB Community Server**:
   - URI: `mongodb://localhost:27017`
   - Database Name: `graphmind_ai`
   - Collection Name: `website_entities`
3. **Neo4j Graph Database (Desktop or Server)**:
   - URI: `bolt://127.0.0.1:7687`
   - Username: `neo4j`
   - Password: `graphmind123`
4. **Ollama Engine**:
   - Installed locally and running on default port `11434`.
   - Download the Llama 3.2 3B model:
     ```bash
     ollama pull llama3.2:3b
     ```

---

## 🛠️ 5. Step-by-Step Setup Guide

### 1. Clone Repository & Navigate to Workspace
```bash
git clone https://github.com/your-username/GraphMind_AI.git
cd GraphMind_AI
```

### 2. Create and Activate Virtual Environment
```bash
# Windows (PowerShell)
python -m venv venv
.\venv\Scripts\activate

# Linux / macOS
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Required Dependencies
```bash
pip install -r requirements.txt
```

### 4. Download spaCy English Language Model
```bash
python -m spacy download en_core_web_sm
```

---

## 📊 6. Data Pipeline Execution Steps (Ordered Execution)

Run these steps in order to crawl, clean, merge, and populate MongoDB & Neo4j:

### Step 1: Run Web Crawler Pipeline (ISRO Portal)
Crawls `https://www.isro.gov.in`, classifies URLs, bulk scrapes text, extracts entities, and outputs raw document JSONs:
```bash
python crawler/data_collection_pipeline.py
```

### Step 2: (Optional) Run Wikipedia Scraping Pipeline
Harvests Wikipedia pages for ISRO missions and saves extracted entities:
```bash
python wikipedia_main.py
```
*Outputs: `data/raw/wikipedia/wikipedia_pages.json` & `wikipedia_entities.json`*

### Step 3: Run Master ETL Pipeline
Merges ISRO website, Wikipedia, and PDF records, normalizes mission keys, resolves entities, deduplicates aliases, builds graph relationships, and exports the final knowledge base:
```bash
python main.py
```
*Outputs: `data/merged/final_knowledge_base.json`*

### Step 4: Load Data into MongoDB
Uploads `final_knowledge_base.json` into MongoDB collection `graphmind_ai.website_entities`:
```bash
python database/mongodb_loader.py
```

### Step 5: Build Graph Nodes & Relationships in Neo4j
Clears old Neo4j graph (`MATCH (n) DETACH DELETE n`), constructs `:Mission`, `:Organization`, `:Person`, `:Location`, `:Date`, and `:Entity` nodes and builds directed relationships:
```bash
python database/neo4j_loader.py
```

---

## 💬 7. Application Execution Commands

### Launch Interactive Streamlit Web Application (Recommended)
```bash
streamlit run app/streamlit_app.py
```
- Opens local dashboard at `http://localhost:8501`.
- Features: Live chat assistant, expandable Cypher query inspector, expandable raw Neo4j JSON viewer, physics-driven interactive 2D graph renderer (`streamlit-agraph`), and chat history JSON export.

### Launch CLI Chatbot Applications
```bash
# Dynamic LLM-Cypher CLI Chatbot
python chatbot/chatbot.py

# Dynamic Cypher Query Chatbot
python dynamic_chatbot.py

# Interactive Menu-Driven Neo4j Query Console
python graph_query.py
```

### Run Test Scripts
```bash
# Test Intent Classification
python test_intent.py

# Test Cypher Query Generation
python test_cypher_llm.py

# Test Complete GraphRAG Flow
python test_dynamic_graph.py
```

---

## 📂 8. Complete Directory & File Structure Breakdown

```
GraphMind_AI/
├── .gitignore                 # Git ignore configuration
├── config.py                 # Top-level seed configuration URLs (mission_SpaDeX.html, etc.)
├── requirements.txt           # Dependency manifest (requests, bs4, pandas, streamlit, neo4j, pymongo, ollama, spacy, networkx)
├── main.py                    # Master 7-stage ETL pipeline merging sources into final_knowledge_base.json
├── wikipedia_main.py          # Wikipedia harvesting & entity extraction pipeline
├── knowledge_base.py          # Static mission alias dictionary lookup table
├── mission_parser.py          # Question keyword parsing helper
├── dynamic_chatbot.py         # Dynamic LLM-Cypher CLI chatbot loop
├── dynamic_graph_search.py    # Helper script executing Cypher queries directly on Neo4j
├── graphmind_chatbot.py       # Intent-based CLI chatbot loop
├── graph_query.py             # Menu-driven CLI console for exploring Neo4j nodes and edges
├── test_cypher_llm.py         # CLI test script for verifying Cypher query prompt generation
├── test_dynamic_graph.py      # End-to-end CLI test script for complete GraphRAG pipeline
├── test_intent.py             # CLI test script for intent classifier engine
├── app/
│   ├── dashboard.py           # Executes Neo4j aggregation queries for Streamlit stats tab
│   └── streamlit_app.py       # Streamlit web UI, chat manager, and PyVis 2D graph renderer
├── chatbot/
│   ├── config.py              # Neo4j bolt URI (bolt://127.0.0.1:7687), username, and password
│   ├── llm_interface.py       # Low-level wrapper interface to local Ollama LLM (llama3.2:3b)
│   ├── intent_classifier.py   # Intent classification engine mapping queries to 12 intent categories
│   ├── cypher_generator.py    # Generates executable Cypher queries with safety prompt rules
│   ├── llm_cypher_generator.py# Detailed Cypher prompt schema engine
│   ├── cypher_executor.py     # Executes Cypher over Neo4j Bolt driver and parses Node/Relationship objects
│   ├── response_generator.py  # Fact-grounded answer generation engine
│   ├── dynamic_response_generator.py # Formats Neo4j records into fact triples for LLM context
│   ├── graph_search.py        # Static Cypher search templates based on intent
│   └── chatbot.py             # Main CLI entrypoint for testing GraphRAG conversation
├── database/
│   ├── mongodb_loader.py      # Clears and bulk-inserts records into MongoDB (graphmind_ai.website_entities)
│   └── neo4j_loader.py        # Resets Neo4j graph and creates nodes & directed edges
├── processors/
│   ├── entity_classifier.py   # Maps resolved entities to canonical domain ontology categories
│   ├── entity_resolver.py     # Text normalization, rocket variant preservation, fuzzy matching (difflib 0.92)
│   └── mission_builder.py     # Knowledge Fusion Engine scoring document-mission relevance
├── scrapers/
│   ├── domain_entities.py     # Complete space domain ontologies (Missions, Organizations, Payloads, Scientists, etc.)
│   ├── document_classifier.py # Categorizes documents into 13 document types (MISSION_PAGE, LAUNCH_CAMPAIGN, etc.)
│   ├── entity_extractor.py    # Multi-strategy NER (Dictionary + Regex + spaCy en_core_web_sm)
│   ├── mission_scraper.py     # HTML scraper for ISRO web pages
│   ├── pdf_extractor.py       # Text and metadata extractor for PDF documents
│   ├── relationship_builder.py# Graph relationship builder for MISSION, INVOLVES, USES, CARRIES, DEPLOYS, etc.
│   ├── url_loader.py          # Ingests and filters ISRO links
│   ├── wiki_loader.py         # Wikipedia search loader
│   ├── wikipedia_crawler.py   # Recursive Wikipedia article crawler
│   └── wikipedia_scraper.py   # Clean HTML scraper for Wikipedia articles
├── crawler/
│   └── data_collection_pipeline.py # 6-stage automated crawler (Crawl -> Classify -> Scrape -> Extract -> Build KB)
└── scripts/
    ├── build_mission_profiles.py # Script for generating mission profile JSONs
    ├── build_raw_documents.py   # Script for indexing raw scraped documents
    └── entity_statistics.py     # Script for calculating entity distribution metrics
```

---

## 👥 9. Authors & Credits

- **Project**: CDAC Big Data Analytics (BDA) Major Project
- **Team Members**: **Shashank**, **Bharadwaj**, **Prabhas**, **Shivam**
- **Domain**: Space Data Intelligence, Knowledge Graphs & GraphRAG AI Systems
#   M u l t i G r a p h _ A I  
 #   M u l t i G r a p h _ A I  
 #   M u l t i G r a p h _ A I  
 