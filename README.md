# Local AI Email Auto-Responder

A fully local, private AI email auto-responder using n8n for workflow automation and Ollama for on-device LLM inference.

## Prerequisites
- Docker
- Docker Compose

## Setup Instructions

1. Start the services:
   ```bash
   docker-compose up -d
   ```

2. Once the services are up and healthy, pull the model for Ollama:
   ```bash
   docker exec -it ollama_responder ollama pull llama3:8b
   ```

3. Configure `.env`:
   - Rename `.env.example` to `.env` and fill in your IMAP and SMTP credentials.

4. Import `workflow.json` into n8n (http://localhost:5678) and configure the credentials for IMAP and SMTP nodes using the provided environment variables.

## Project Structure
- `docker-compose.yml`: Defines n8n and Ollama services.
- `workflow.json`: The n8n workflow for reading, processing, and sending emails.
- `.env.example`: Example environment variables for credentials.
- `submission.json`: Submission metadata.
