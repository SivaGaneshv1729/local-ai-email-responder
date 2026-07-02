# Local AI Email Auto-Responder

Welcome to the fully local, private AI email auto-responder! This project leverages **n8n** for workflow automation and **Ollama** for on-device Large Language Model (LLM) inference. By combining these two powerful tools inside Docker, you can automatically read emails, intelligently process their intent, and generate human-like replies without your data ever leaving your local machine.

## Project Overview

This system acts as a smart email agent. Unlike basic "out-of-office" replies, it uses a local LLM to understand the context of an incoming email and generate a relevant response. 
- **Privacy First:** No third-party APIs (like OpenAI or Google) are used, ensuring absolute data privacy.
- **Cost-Effective:** Zero API costs, as all inference runs on your own hardware.
- **Offline Capable:** Doesn't rely on cloud LLM providers.

## Core Technologies

- **n8n (Automation Engine):** The central nervous system. It connects to your email via IMAP, runs logical conditions to prevent infinite loops, formats the prompt, and sends the AI-generated reply via SMTP.
- **Ollama (Local LLM Server):** Simplifies running state-of-the-art open-source LLMs (like `llama3:8b`). It exposes a local REST API endpoint (`/api/generate`) that n8n calls to get the generated response.
- **Docker & Docker Compose:** Packages the n8n and Ollama services into isolated, reproducible containers that communicate over a shared custom network.

## System Architecture

Below is the data flow and system architecture:

```mermaid
flowchart TD
    subgraph Email Server
        Inbox[New Email Arrives]
        Outbox[Send Reply Email]
    end

    subgraph n8n Container
        Trigger[IMAP Trigger Node]
        IF{IF Node: Loop Prevention}
        Format[Format Prompt]
        HTTP[HTTP Request Node]
        SMTP[SMTP Send Node]
        Stop[Stop Workflow]
    end

    subgraph Ollama Container
        LLM[Ollama LLM Inference]
    end

    Inbox -->|1. Email Read| Trigger
    Trigger -->|2. Check Sender/Subject| IF
    IF -->|Email is from self or a reply| Stop
    IF -->|3. Email is Valid| Format
    Format -->|4. Send Formatted Prompt| HTTP
    HTTP -->|5. POST to /api/generate| LLM
    LLM -->|6. LLM Generates JSON| HTTP
    HTTP -->|7. Parsed Response| SMTP
    SMTP -->|8. Send Reply| Outbox
```

### Detailed Data Flow

1. **Email Arrival:** A new unread email arrives at your connected IMAP inbox.
2. **IMAP Trigger:** n8n polls the inbox, detects the email, and starts the workflow.
3. **Loop Prevention:** An `IF` node checks if the sender matches your auto-responder's email address or if the subject starts with "Re: AI Auto-Reply:". If so, the workflow stops to prevent infinite looping.
4. **Prompt Formatting:** n8n dynamically constructs a prompt using the incoming email's sender, subject, and body.
5. **Ollama API Call:** n8n makes an HTTP POST request to `http://ollama:11434/api/generate` with the formatted prompt and the `llama3:8b` model parameter.
6. **LLM Inference:** Ollama processes the prompt locally and generates a response.
7. **Send Reply:** The SMTP Send Node extracts the generated text and sends the reply back to the original sender, injecting the original `Message-ID` into the `In-Reply-To` and `References` headers to maintain the conversation thread.

## Prerequisites

- **Docker** and **Docker Compose** installed on your system.
- An email account with **IMAP** and **SMTP** access enabled (e.g., App Passwords might be required for Gmail/Outlook).

## Setup Instructions

1. **Clone the Repository** and navigate to the project directory.

2. **Configure Credentials:**
   - Copy the `.env.example` file to `.env`:
     ```bash
     cp .env.example .env
     ```
   - Edit the `.env` file and insert your actual IMAP and SMTP server details, username, and password.

3. **Start the Docker Containers:**
   Launch the environment in the background:
   ```bash
   docker-compose up -d
   ```
   *Note: It may take a few minutes for the containers to fully start and report a "healthy" status.*

4. **Pull the LLM Model:**
   Once Ollama is running, pull the `llama3:8b` model into the container:
   ```bash
   docker exec -it ollama_responder ollama pull llama3:8b
   ```

5. **Import the Workflow:**
   - Open your browser and navigate to `http://localhost:5678` to access the n8n UI.
   - Click "Add Workflow" and choose "Import from file", then select the `workflow.json` included in this repository.
   - Configure the IMAP and SMTP nodes using the credentials you set up.
   - **Activate** the workflow using the toggle in the top right corner.

## Testing and Verification

1. Ensure the containers are running (`docker-compose ps`).
2. Send an email from a different account to the email address configured in the n8n IMAP trigger.
3. In the n8n UI, navigate to "Executions" to watch the workflow process the email.
4. Check your external email inbox—you should receive a contextually aware reply within a couple of minutes!
5. To test loop prevention, send an email from your auto-responder account to itself. The workflow will trigger but halt at the IF node.

## FAQ

**Q: My n8n container can't connect to the Ollama container. What's wrong?**
A: Ensure you are using the service name (`http://ollama:11434/api/generate`) in the HTTP Request node, not `localhost`. Both are connected to the `ai_responder_net` Docker network.

**Q: Ollama is running, but the API call fails with a model not found error.**
A: Ensure you have pulled the model using `docker exec -it ollama_responder ollama pull llama3:8b`. The model name in the n8n HTTP request body must match exactly.

**Q: The LLM response is not what I expected. How can I improve it?**
A: You can edit the Prompt string inside the HTTP Request node in n8n. Refine the instructions, adjust the persona, or explicitly tell it what formats to avoid.
