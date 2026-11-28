# RAG Gemini Quickstart

Implementação prática de RAG (Retrieval-Augmented Generation) em Python usando LangChain, ChromaDB e Google Gemini para consultas em PDFs.

## Tecnologias
* **Python 3.10+**
* **LangChain** (Orquestração)
* **Google Gemini API** (LLM e Embeddings)
* **ChromaDB** (Banco de dados vetorial)

## Como rodar o projeto

1. **Clone o repositório:**
   ```bash
   git clone https://github.com
   cd SEU-REPOSITORIO
   ```

2. **Crie e ative um ambiente virtual (isolado, boa prática no Python):**
   ```bash
   python -m venv venv
   # No Linux/Mac:
   source venv/bin/activate
   # No Windows:
   venv\Scripts\activate
   ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure a API Key:**
   Defina a variável de ambiente `GOOGLE_API_KEY` com a chave gerada no Google AI Studio.

5. **Execute:**
   Adicione um arquivo `manual.pdf` na raiz do projeto e rode:
   ```bash
   python rag.py
   ```
