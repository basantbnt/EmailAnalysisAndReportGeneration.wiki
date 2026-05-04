**Speaker Notes – 2-Agent Architecture (LangChain + LangGraph, Non-Azure)**

This system is an event-driven email processing pipeline built using an agent-based approach.

First, whenever a new email file in .eml format is added to a folder, it automatically triggers a pipeline. This ensures that the system works in real time without any manual intervention.

Once the pipeline is triggered, it sends a request to a FastAPI endpoint. Along with the request, it includes an API key in the header. This API key is stored securely using environment variables.

At the API level, we perform authentication by validating this API key. The system checks whether the incoming key matches the expected key. If the key is invalid, the request is immediately rejected with a 401 Unauthorized response. If the key is valid, the request moves forward for processing.

After successful authentication, the email file is passed to the first agent, which is the **Processing Agent**.

The Processing Agent is responsible for multiple tasks:

* First, it reads the .eml file and extracts the raw content
* Then, it cleans the content by removing unnecessary characters, HTML tags, and noise
* After cleaning, it generates a summary of the email using an LLM
* It also extracts key entities such as names, dates, organizations, and important keywords

So essentially, this agent handles all the heavy text processing work.

Once this is done, the processed information is passed to the second agent using a **handoff mechanism**. This means one agent completes its task and sends structured output to the next agent.

The second agent is the **Decision Agent**.

This agent is responsible for:

* Assigning a priority level to the email, such as high, medium, or low
* Applying business logic based on the content and extracted entities
* Structuring the final output into a clean JSON format

At this stage, we also enforce **guardrails** to ensure reliability and correctness:

* We validate that the input file is in the correct .eml format
* We ensure that the output follows a strict JSON schema
* We restrict the priority values to predefined categories
* If any step fails, the system can handle it gracefully, either by retrying or returning a controlled error

Finally, the Decision Agent sends the structured JSON output back to the API, which then returns it to the pipeline.

In simple terms, this system uses two intelligent agents:

* One for processing and understanding the email
* One for making decisions and generating structured output

This approach reduces complexity while still keeping the system modular, scalable, and easy to maintain.

Overall, the system securely processes incoming emails and converts them into meaningful, structured insights in JSON format.
-----------------
sequenceDiagram
    participant Folder
    participant Pipeline
    participant API as FastAPI
    participant Auth
    participant ProcessingAgent
    participant DecisionAgent

    Folder->>Pipeline: New .eml file added
    Pipeline->>API: POST /analyze-email (API Key)

    API->>Auth: Validate API Key
    Auth-->>API: Valid / Invalid

    alt Invalid Key
        API-->>Pipeline: 401 Unauthorized
    else Valid Key
        API->>ProcessingAgent: Send email file

        ProcessingAgent->>ProcessingAgent: Read & clean email
        ProcessingAgent->>ProcessingAgent: Generate summary
        ProcessingAgent->>ProcessingAgent: Extract entities

        ProcessingAgent-->>DecisionAgent: Pass structured data

        DecisionAgent->>DecisionAgent: Assign priority
        DecisionAgent->>DecisionAgent: Generate JSON output

        DecisionAgent-->>API: Final result
        API-->>Pipeline: Response
    end