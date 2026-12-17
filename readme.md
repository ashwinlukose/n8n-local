# Local RAG & AI Agent Workflow with n8n, Ollama, and Qdrant

A local, self-hosted Retrieval-Augmented Generation (RAG) and AI Agent stack running **n8n**, **Ollama**, and **Qdrant** via Docker Compose—keeping document indexing and inference local on your machine.

## Architecture

- **Document Ingestion Branch:** `Manual Trigger` $\rightarrow$ `Read/Write Files from Disk` (`/files/...`) $\rightarrow$ `Qdrant Vector Store` (`Insert Documents`) with `Default Data Loader` and `Embeddings Ollama` (`nomic-embed-text`).
- **Chat & Retrieval Agent Branch:** `When chat message received` $\rightarrow$ `AI Agent` powered by `Ollama Chat Model` with a `Qdrant Vector Store` retrieval tool (`Retrieve Documents (As Tool for AI Agent)`) and `Embeddings Ollama` (`nomic-embed-text`).
- **Private Docker Network (`n8n_net`):** Containers communicate internally by service name (`http://ollama:11434` and `http://qdrant:6333`), while `n8n` and `qdrant` are bound to `127.0.0.1` on the host.

## Project Structure

```text
n8n-local/
├── docker-compose.yml
├── local-files/
│   └── Student_Jobs_in_Germany_2026.pdf
└── README.md
```

## Prerequisites

- Docker and Docker Compose installed
- Place source documents inside `./local-files/` (mounted to `/files` in the `n8n` container)

## Setup Steps

### Step 1: Create the Project Directory and `docker-compose.yml`

Create a project folder (for example, `~/n8n-local`), add a `local-files/` subdirectory for your documents, and create `docker-compose.yml`:

```bash
mkdir -p ~/n8n-local/local-files && cd ~/n8n-local
```

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: n8n
    restart: unless-stopped
    depends_on:
      ollama:
        condition: service_started
      qdrant:
        condition: service_started
    ports:
      - "127.0.0.1:5678:5678"
    environment:
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - GENERIC_TIMEZONE=Europe/Berlin
      - TZ=Europe/Berlin
      - N8N_SECURE_COOKIE=false
      - N8N_RESTRICT_FILE_ACCESS_TO=/files
    volumes:
      - n8n_data:/home/node/.n8n
      - ./local-files:/files
    networks:
      - n8n_net

  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: unless-stopped
    volumes:
      - ollama_data:/root/.ollama
    networks:
      - n8n_net

  qdrant:
    image: qdrant/qdrant:latest
    container_name: qdrant
    restart: unless-stopped
    ports:
      - "127.0.0.1:6333:6333"
    volumes:
      - qdrant_data:/qdrant/storage
    networks:
      - n8n_net

volumes:
  n8n_data:
  ollama_data:
  qdrant_data:

networks:
  n8n_net:
```

### Step 2: Start the Containers and Pull Local Models

1. Start `n8n`, `ollama`, and `qdrant`:

   ```bash
   docker compose up -d
   ```

2. Pull an embedding model (`nomic-embed-text`) and a chat/tool-calling model (`qwen3:8b`, or another local model of your choice) inside Ollama:

   ```bash
   docker exec -it ollama ollama pull nomic-embed-text
   docker exec -it ollama ollama pull qwen3:8b
   ```

3. Verify the containers and Qdrant API are running:

   ```bash
   docker compose ps
   docker exec -it ollama ollama list
   curl -s http://localhost:6333/collections
   ```

### Step 3: Initialize n8n and Add Credentials

1. Open `http://localhost:5678` in your browser and create your owner account.
2. Create an **Ollama** credential with **Base URL** set to `http://ollama:11434`.
3. Create a **Qdrant API** credential with **URL** set to `http://qdrant:6333`.

### Step 4: Build the Document Ingestion Branch

1. Add a **Manual Trigger** $\rightarrow$ **Read/Write Files from Disk** (_Read File(s) From Disk_) and set **File(s) Selector** to `/files/Student_Jobs_in_Germany_2026.pdf`.
2. Connect **Read/Write Files from Disk** to a **Qdrant Vector Store** node:
   - **Credential:** Your Qdrant credential (`http://qdrant:6333`)
   - **Operation Mode:** `Insert Documents`
   - **Qdrant Collection:** Switch from `From list` to `By ID` and enter `student_jobs_germany`
3. Attach sub-nodes to **Qdrant Vector Store**:
   - **Embedding:** **Embeddings Ollama** using your Ollama credential and `nomic-embed-text`
   - **Document:** **Default Data Loader** with **Type of Data** set to **Binary** (optionally attach a **Recursive Character Text Splitter** to the loader)
4. Execute the ingestion branch to embed and upsert the document into Qdrant.

### Step 5: Build the AI Agent & Retrieval Tool Branch

1. Add a **When chat message received** (**Chat Trigger**) node connected to an **AI Agent** node.
2. Attach an **Ollama Chat Model** sub-node to **Chat Model** on **AI Agent** using your Ollama credential and chat/tool model (for example, `qwen3:8b`).
3. Attach a **Qdrant Vector Store** sub-node to **Tool** on **AI Agent**:
   - **Operation Mode:** Retrieve documents for AI Agent as Tool
   - **Name:** `search_student_jobs_pdf`
   - **Description:** Describe when to query the collection for student job rules and eligibility in Germany
   - **Qdrant Collection:** Switch to `By ID` and enter `student_jobs_germany`
   - **Embedding:** Attach **Embeddings Ollama** using `nomic-embed-text` (matching ingestion)
4. Test questions in the **Chat** panel, then **Publish** the workflow version.

## Notes

- Keep `127.0.0.1:5678:5678` and `127.0.0.1:6333:6333` bound to `127.0.0.1` for local-only access.
- If you add `N8N_RESTRICT_FILE_ACCESS_TO=/files` to an existing stack, recreate the container with `docker compose up -d --force-recreate n8n`.
- Avoid running `docker compose down -v` unless you intend to wipe persistent data in `n8n_data`, `ollama_data`, and `qdrant_data`.
