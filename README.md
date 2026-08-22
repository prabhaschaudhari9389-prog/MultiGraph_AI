# 🛰️ MultiGraph AI

**MultiGraph AI** is an AI-powered knowledge graph and conversational assistant that collects information from multiple sources such as **ISRO websites, Wikipedia, and PDF documents**, extracts important entities and relationships, and stores them in a **Neo4j knowledge graph**.

The system uses **GraphRAG, NLP, and LLMs** to allow users to ask questions in natural language and receive answers based on structured knowledge stored in the graph.

## 🚀 Key Features

* 🌐 **Multi-source data collection** from websites, Wikipedia, and PDFs
* 🔍 **Entity extraction** using Python, Regular Expressions, and spaCy
* 🔗 **Entity resolution** to identify and merge duplicate entities
* 🧠 **Knowledge graph construction** using Neo4j
* 🗄️ **MongoDB** for storing processed documents and data
* 🤖 **GraphRAG conversational assistant** for natural-language questions
* 🦙 **Llama 3.2** through Ollama for LLM-based processing
* 💬 **Streamlit web interface** for interacting with the chatbot
* 📊 **Interactive knowledge graph visualization**
* 🔎 **Cypher query generation** from natural-language questions

## 🏗️ Project Architecture

```text
Data Sources
     ↓
Web / Wikipedia / PDF Scraping
     ↓
Entity Extraction
     ↓
Entity Resolution & Data Processing
     ↓
Knowledge Fusion
     ↓
MongoDB + Neo4j
     ↓
GraphRAG Chatbot
     ↓
Streamlit Web Application
```

## 🛠️ Technologies Used

* **Python**
* **Neo4j**
* **MongoDB**
* **Streamlit**
* **Ollama**
* **Llama 3.2**
* **spaCy**
* **BeautifulSoup**
* **Requests**
* **Regular Expressions**
* **Cypher**
* **GraphRAG**

## 💡 How It Works

1. Data is collected from different sources.
2. Relevant text and information are extracted.
3. Entities such as missions, organizations, people, locations, and dates are identified.
4. Duplicate or similar entities are resolved and normalized.
5. The processed information is stored in MongoDB and Neo4j.
6. User questions are classified and converted into Cypher queries.
7. Neo4j retrieves the relevant information from the knowledge graph.
8. The LLM generates a contextual answer using the retrieved information.
9. Results are displayed through the Streamlit interface.

## 📌 Example Questions

Users can ask questions such as:

* `Tell me about Chandrayaan-3`
* `Which organization developed Chandrayaan-3?`
* `Which missions were launched using PSLV?`
* `Show missions related to ISRO`
* `Who are the people associated with a particular mission?`

## ⚙️ Requirements

* Python 3.10+
* MongoDB
* Neo4j
* Ollama
* Llama 3.2 3B
* spaCy English model

## ▶️ Running the Project

Clone the repository:

```bash
git clone https://github.com/your-username/GraphMind_AI.git
cd GraphMind_AI
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
.\venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the Streamlit application:

```bash
streamlit run app/streamlit_app.py
```

The application will open at:

```text
http://localhost:8501
```

## 📂 Project Structure

```text
GraphMind_AI/
│
├── app/
│   └── streamlit_app.py
│
├── chatbot/
│   ├── intent_classifier.py
│   ├── cypher_generator.py
│   ├── cypher_executor.py
│   └── response_generator.py
│
├── database/
│   ├── mongodb_loader.py
│   └── neo4j_loader.py
│
├── processors/
│   ├── entity_resolver.py
│   ├── entity_classifier.py
│   └── mission_builder.py
│
├── scrapers/
│   ├── wikipedia_scraper.py
│   ├── pdf_extractor.py
│   └── entity_extractor.py
│
├── crawler/
│   └── data_collection_pipeline.py
│
├── main.py
├── requirements.txt
└── README.md
```

## 🎯 Project Goal

The main goal of MultiGraph AI is to combine **multi-source information, NLP, knowledge graphs, and LLMs** to create a more structured, explainable, and context-aware conversational AI system.

---

**Developed using Python, GraphRAG, Neo4j, MongoDB, spaCy, Ollama, and Streamlit.**
