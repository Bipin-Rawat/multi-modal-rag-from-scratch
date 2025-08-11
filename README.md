# Multi-Modal Retrieval Augmented Generation (RAG) – Internship Exercise

This is my implementation of a **multi-modal Retrieval Augmented Generation (RAG)** system.  
The goal was to build everything from scratch using only a limited set of allowed libraries.

The task was based on the paper **"Attention is All You Need"**, so the system reads the paper, breaks it down into smaller pieces (both text and images), and then tries to answer natural language queries by retrieving the most relevant parts and generating an answer.

---
## My Approach

I broke the project into 5 main parts:

1. **Document ingestion** – I used PyMuPDF (`fitz`) to open the PDF and extract text + images.  
   - I decided to store each page separately, then split long text into overlapping chunks so the retrieval model works better.

2. **Creating embeddings** – The instructions mentioned `Jina-CLIP-V1`, But I used Hugging Face’s `openai/clip-vit-base-patch32` as a drop-in replacement.  
Advantage of Using openai/clip-vit-base-patch32 as a Substitute for Jina-CLIP-V1 The openai/clip-vit-base-patch32 model is readily available in the Hugging Face transformers library, making it easier to integrate without additional APIs or dependencies. It follows the same CLIP architecture concept as Jina-CLIP-V1, enabling joint image–text embeddings while ensuring compatibility with existing RAG pipelines. Its smaller size ensures faster downloads, lower memory usage, and better reproducibility in environments like Google Colab, while still maintaining strong performance for text–image retrieval tasks.

3. **Storing in a vector DB** – I used **ChromaDB** to store all my embeddings with metadata like page numbers, chunk IDs, and content type.

4. **Retrieval** – When the user asks something, I embed the query and search the vector DB for the closest matches.  
   - I limited it to top `k` results and also printed them in a readable way for debugging.

5. **Answer generation** – The assignment asked for PHI-3 Vision, but I swapped it with `t5-small` for the sake of keeping it runnable without private API access.  
   - The generation model takes the retrieved context and tries to form a concise answer.

---

## Why I Made These Substitutions

I wanted the notebook to be **runnable for anyone** without extra setup or API keys.  
So my choices were:
- Replace `Jina-CLIP-V1` → `openai/clip-vit-base-patch32`
- Replace `PHI-3 Vision` → `t5-small`

If you do have access to the official models, you can easily swap them in by changing the model names in the relevant cells.

---

## How to Run

1. Open `notebook.ipynb` in Google Colab.
2. Go to **Runtime → Change runtime type** and set it to **GPU**.
3. Run the first cell to install dependencies.
4. Run the cells in order — the pipeline will:
   - Download the paper  
   - Extract text and images  
   - Create embeddings  
   - Store them in Chroma  
   - Retrieve relevant chunks for a query  
   - Generate an answer

5. Try your own queries — for example:

## Example Output

**Query:** "What is the main idea behind the Attention mechanism?"  
**Top Retrieved Context:** Section describing how attention computes weighted combinations of all input tokens.  
**Generated Answer:** "It allows the model to focus on different parts of the input sequence depending on the current output step."

---

## Reflections

- The chunking step made a big difference in retrieval quality — without it, large sections of text were being skipped over.
- Using CLIP embeddings means I could potentially mix images and text in the same retrieval space, which opens up cool multimodal use cases.
- The hardest part was balancing simplicity (beginner-friendly) with following the assignment’s requirements.

---

## Files Included

- `notebook.ipynb` – main code
- `README.md` – this file
- `examples_outputs.json` – a few example queries and results
- `Source_paper.pdf` – the source document
---

This was a fun project — I learned a lot about the building blocks of RAG systems while keeping the code clear and understandable.
