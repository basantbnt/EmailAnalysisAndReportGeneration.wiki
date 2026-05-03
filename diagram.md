**Speaker Notes – Agentic Architecture (LangChain + LangGraph, Non-Azure)**

This system is an event-driven email processing pipeline built using an agent-based approach.

First, whenever a new email file in .eml format is added to a folder, it automatically triggers a pipeline. This removes any manual intervention and ensures real-time processing.

The pipeline then calls a FastAPI endpoint, sending an API key for authentication. The API validates the key, and only if it is correct, the request is allowed to proceed.

Once authenticated, the system reads the email content from the file.

Now, instead of doing everything in one step, we use an **agentic approach** built using LangChain and LangGraph. Here, the processing is divided into multiple specialized agents, and each agent performs a specific task.

We define the following agents:

* A **Reader Agent** → reads and cleans the email content
* A **Summarization Agent** → generates a concise summary
* An **Entity Extraction Agent** → identifies key entities like names, dates, organizations
* A **Priority Agent** → classifies the email into priority levels (high, medium, low)
* A **Report Agent** → formats everything into structured output

Each agent uses specific tools. For example:

* Text parsing tools for email cleaning
* LLM tools for summarization and classification
* Structured output tools to generate JSON

We use **LangGraph** to define the workflow between agents. This allows us to control the sequence and logic of execution.

The system follows a **handoff mechanism**, where:

* Reader Agent → passes cleaned content to Summarization Agent
* Summarization Agent → passes summary to Entity Agent
* Entity Agent → passes data to Priority Agent
* Finally → everything is passed to Report Agent

This ensures modular and maintainable design.

We also implement **guardrails** to make the system reliable:

* Input validation (only .eml files allowed)
* Output validation (strict JSON schema)
* Content filtering (avoid unsafe or irrelevant outputs)
* Fallback handling (if one agent fails, system can retry or skip gracefully)

The final output is generated in **structured JSON format**, which includes:

* summary
* extracted entities
* priority level
* metadata

This JSON can later be converted into an HTML report or stored in a database.

In simple terms, this system uses multiple intelligent agents working together to securely process incoming emails and convert them into meaningful, structured insights.

sequenceDiagram
    participant Folder
    participant Pipeline
    participant API as FastAPI
    participant Auth
    participant ReaderAgent
    participant SummaryAgent
    participant EntityAgent
    participant PriorityAgent
    participant ReportAgent

    Folder->>Pipeline: New .eml file added
    Pipeline->>API: POST /analyze-email (X-API-Key)

    API->>Auth: Validate API Key
    Auth-->>API: Valid / Invalid

    alt Invalid Key
        API-->>Pipeline: 401 Unauthorized
    else Valid Key
        API->>ReaderAgent: Pass .eml file
        
        ReaderAgent->>ReaderAgent: Parse & clean email
        ReaderAgent-->>SummaryAgent: Clean text (handoff)

        SummaryAgent->>SummaryAgent: Generate summary (LLM)
        SummaryAgent-->>EntityAgent: Summary + text (handoff)

        EntityAgent->>EntityAgent: Extract entities
        EntityAgent-->>PriorityAgent: Entities + summary (handoff)

        PriorityAgent->>PriorityAgent: Classify priority
        PriorityAgent-->>ReportAgent: All results (handoff)

        ReportAgent->>ReportAgent: Format JSON output

        ReportAgent-->>API: Final JSON response
        API-->>Pipeline: Return structured output
    end
