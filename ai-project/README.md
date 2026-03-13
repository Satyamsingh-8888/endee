# AI Knowledge Base (RAG Project)

## Project Overview

This project demonstrates a simple **Retrieval-Augmented Generation (RAG)** system built using Python.
The system converts text data into embeddings, stores them in a vector database, and retrieves the most relevant information to answer user queries.

The goal of this project is to create a **knowledge base assistant** where users can ask questions and get answers based on stored documents using vector search.

---

## Technologies Used

* **Python** – Core programming language
* **LangChain** – Used to build the RAG pipeline
* **ChromaDB / Endee Vector Database** – Used to store embeddings and perform vector search
* **Sentence Transformers** – Used to convert text into vector embeddings

---

## Features

* Converts text documents into embeddings
* Stores embeddings in a vector database
* Performs **semantic search** using vector similarity
* Retrieves the most relevant information from stored data
* Generates answers based on retrieved content

---

## System Design

The project follows a **Retrieval-Augmented Generation (RAG)** workflow.

### Workflow

Text Documents → Embedding Model → Vector Database → Semantic Search → Generated Answer

### Steps

1. Load text documents into the system
2. Convert documents into embeddings using **Sentence Transformers**
3. Store embeddings in the **Endee / ChromaDB vector database**
4. User submits a query
5. The system performs **semantic search** in the vector database
6. The most relevant documents are retrieved
7. The system generates an answer based on the retrieved information

---

## Endee Usage

The **Endee vector database** is used to efficiently store and retrieve document embeddings.

In this project Endee is used for:

* Storing text embeddings
* Performing vector similarity search
* Retrieving relevant documents for user queries
* Supporting the RAG pipeline to improve answer accuracy

---

## Setup Instructions

### 1. Clone the Repository

```
git clone https://github.com/your-username/your-repository.git
cd your-repository
```

### 2. Install Dependencies

```
pip install -r requirements.txt
```

### 3. Run the Application

```
python app.py
```

---

## Example Usage

Example query:

User: What is Artificial Intelligence?

System: Artificial Intelligence is the simulation of human intelligence in machines that are programmed to think and learn from data.

The system retrieves relevant documents from the vector database and generates an answer.

---

## GitHub Hosting

This project is fully hosted on GitHub.
The repository contains the complete source code along with this detailed README explaining the project overview, system design, Endee usage, and setup instructions so that anyone can easily run and understand the project.

---

## License

This project is created for educational and demonstration purposes.
