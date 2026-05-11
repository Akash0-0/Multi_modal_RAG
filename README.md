# Multi Modal RAG

This repository is a multi-modal Retrieval-Augmented Generation (RAG) demo built around a notebook workflow. It processes PDF documents, extracts text, tables, and images, creates searchable embeddings, and uses an LLM for question answering.

## Project structure

- `multi_modal_rag.ipynb` - Main notebook that defines the RAG pipeline.
- `docs/` - Folder for PDF documents to process.
- `dbv1/`, `dbv2/` - Generated Chroma vector store directories.
- `requirements.txt` - Python dependencies for the project.
- `.env` - Optional environment file for API keys and configuration.

## Key features

- PDF parsing with `unstructured`
- Table and image extraction
- Chunking by document structure
- AI-enhanced summaries for mixed content
- Embeddings using `HuggingFaceEmbeddings`
- Vector store persistence with `Chroma`
- Final answer generation using LangChain + OpenAI-compatible model

## Setup

1. Create or activate your Python environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

3. Install system dependencies for document parsing:

- Tesseract OCR
- Poppler utilities
- libmagic / python-magic support

On Windows, install Tesseract and update the path in the notebook if needed.

## Configuration

Create a `.env` file in the repo root with values such as:

```env
OPENROUTER_API_KEY=your_api_key_here
```

If you use Windows, update the Tesseract path in the notebook:

```python
os.environ['TESSERACT_CMD'] = r'C:\Program Files\Tesseract-OCR\tesseract.exe'
pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'
```

## Usage

1. Put your PDF files inside `docs/`.
2. Open `multi_modal_rag.ipynb`.
3. Run the notebook cells in order.

The notebook workflow performs:

1. PDF partitioning
2. Chunk creation
3. AI-based summarization
4. Vector store creation
5. Retrieval and final answer generation

## Notes

- `dbv1/` and `dbv2/` are generated output directories for the Chroma vector store.
- Remove these folders if you want to rebuild the index from scratch.
- The notebook may require a valid OpenRouter or OpenAI-compatible API key for model calls.

## License

This project is provided as-is for experimentation and demo purposes.
