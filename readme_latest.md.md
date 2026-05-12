flowchart TD

    A[Incoming Email] --> B[Email Listener Service]

    B --> C[Planner Agent]

    C --> D[Orchestrator Agent]

    D --> E[Enquiry Categorization Agent]

    E --> E1[Summary Task]
    E --> E2[Priority Labelling Task]
    E --> E3[Intent Classifier Task]
    E --> E4[Sentiment Analysis Task]

    E1 --> F{Decision by Orchestrator Agent}
    E2 --> F
    E3 --> F
    E4 --> F

    F -->|ID Card Change Request| G[ID Card Change Agent]

    F -->|Address Change Request| H[Address Change Agent]

    F -->|General Enquiry| I[General Enquiry Agent]

    F -->|Other Specialized Request| J[Other Specialized Agent]

    G --> K[Response Agent]
    H --> K
    I --> K
    J --> K

    K --> L[Generate Email Response]

    L --> M[SMTP / Outlook / Gmail Service]

    M --> N[Reply Sent to User]

    C -. Controls Entire Workflow .-> D

    D -. Calls Categorization Tasks .-> E

    D -. Decides Specialized Agent Routing .-> F

    C -. Transfers Final Context .-> K