graph TD
    subgraph "Client/Application Layer"
        A[Client Application / API Call]
        G1[Client-side consumer/Event-Driven Microservice]
    end

    subgraph "Data Connectivity & Query Processing (e.g., CData Platform)"
        B[CData Connect Cloud / API Gateway]
        C[CData Query Engine]
        D[Kafka Producer Module]
    end

    subgraph "CData Connector"
        C1[CData Connector]
    end

    subgraph "Messaging Infrastructure"
        E[Kafka Cluster / Brokers]
        F[Kafka Topic: QueryResultsStream]
    end


    A -- API Query Request --> B
    B -- Validated Query --> C
    C -- Query Request --> C1
    C1 -- Query Response --> C
    C -- Query Results --> D
    D -- Produces Messages  --> E
    E -- Stores Messages in Topic --> F
    F -- Streams Data --> G1

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#ccf,stroke:#333,stroke-width:2px
    style C fill:#ccf,stroke:#333,stroke-width:2px
    style C1 fill:#ccf,stroke:#333,stroke-width:2px
    style D fill:#lightgreen,stroke:#333,stroke-width:2px
    style E fill:#orange,stroke:#333,stroke-width:2px
    style F fill:#orange,stroke:#333,stroke-width:2px
    style G1 fill:#f9f,stroke:#333,stroke-width:2px
    style A fill:#f9f,stroke:#333,stroke-width:2px