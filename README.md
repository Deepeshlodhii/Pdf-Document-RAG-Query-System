# PDF Document RAG Query System

## Overview

This project builds a **Retrieval-Augmented Generation (RAG) pipeline** to answer questions from a collection of PDF files. It supports both **text-based and scanned PDFs**, extracting information using **OCR and table-detection models**. The extracted content is converted into embeddings, stored in a **vector database**, and queried using a **Large Language Model (LLM)** to generate context-aware answers.

The system can be used through:

* A **command-line interface (`main.py`)**
* An **interactive Streamlit application (`app.py`)**

---

## Key Features

### Document Processing

* Works with both digital and scanned PDF files
* Extracts text and structured table data
* Converts PDF pages into images when needed

### OCR Support

* Uses **EasyOCR** to read text from images and scanned pages
* Handles complex layouts and mixed content

### Vector Search

* Splits documents into smaller chunks
* Generates embeddings for each chunk
* Stores embeddings in a **FAISS vector index**
* Enables fast similarity-based retrieval

### Modular Architecture

The project is divided into independent modules for easier maintenance and extension.

### Configurable Setup

* Model names and paths can be changed easily
* API keys are stored securely using environment variables

### Multiple Interfaces

* **CLI Tool:** Process and query PDFs from terminal
* **Web App:** Interactive interface using Streamlit

### Performance Optimization

* Streamlit caching is used to avoid repeated model loading
* Faster responses for repeated queries

---

## Project Structure

The repository contains the following modules:

**config.py**
Stores configuration values such as model settings and API keys.

**pdf_parser.py**
Processes PDF files, converts pages to images, detects tables, and extracts text using OCR.

**vector_indexer.py**
Builds and manages the FAISS vector index from processed documents.

**retriever.py**
Searches the vector index and returns the most relevant document chunks.

**answer_generator.py**
Formats prompts and interacts with the language model to produce answers.

**main.py**
Command-line tool for running the full RAG workflow.

**app.py**
Streamlit interface for interactive querying.

**requirements.txt**
List of required Python libraries.

**.env (user-created)**
Stores private API keys.

---

## Requirements

* Python 3.8 or newer
* Hugging Face account with API token (`HF_TOKEN`)
* Poppler (required by pdf2image)

### Install Poppler (Linux)

```
sudo apt-get update
sudo apt-get install -y poppler-utils
```

For other operating systems, refer to the **pdf2image documentation**.

---

## Installation

### 1. Clone Repository

```
git clone <your-repository-url>
cd <your-repository-name>
```

### 2. Create Virtual Environment

```
python -m venv venv
```

Activate environment:

Windows:

```
venv\Scripts\activate
```

Linux/Mac:

```
source venv/bin/activate
```

### 3. Install Dependencies

```
pip install -r requirements.txt
```

### 4. Environment Variables

Create a `.env` file in the project folder:

```
HF_TOKEN="your_huggingface_token"
```

Optional:

```
NGROK_AUTH_TOKEN="your_ngrok_token"
```

---

## Running the Project

You can use either the **CLI version** or the **web interface**.

---

## Command Line Usage

The `main.py` script allows processing and querying PDFs directly from the terminal.

### Example Commands

Process PDFs and ask a question:

```
python main.py /path/to/pdf_folder --query "What is the main topic?"
```

Rebuild index from scratch:

```
python main.py /path/to/pdf_folder --reindex
```

Use a custom index directory:

```
python main.py /path/to/pdf_folder --query "Example question" --index_dir /custom/index
```

Show help options:

```
python main.py --help
```

---

## Streamlit Web Application

To launch the web interface:

```
streamlit run app.py
```

The app will open in your browser (usually **[http://localhost:8501](http://localhost:8501)**).

### Using the Web App

1. Enter the folder path containing PDF files
2. Click **Load and Process PDF Directory**
3. Enable **Force Re-index** if required
4. Enter your question
5. View generated answer and supporting document snippets

---

## Configuration

### Settings

Default parameters such as model names and paths can be modified in:

```
config.py
```

### API Keys

All sensitive keys must be stored in:

```
.env
```

Avoid placing API keys directly inside the code.

---

## Future Improvements

Possible enhancements include:

* Support for additional file formats (.docx, .txt)
* Improved document chunking strategies
* Better ranking of retrieved results
* Async processing for large document sets
* Model selection through the UI
* Improved error handling
* Database-backed storage
