WIP

System Architecture

```mermaid
architecture-beta
    group frontend(cloud)[Frontend]
    group backend(cloud)[Backend]

    service user(internet)[User]
    service web(internet)[Website] in frontend
    service api(server)[Server] in backend
    service nats(database)[NATS] in backend
    service agent(server)[Agent]
    service target(service)[Service]

    user:R --> L:web
    web:R --> L:api
    web:T --> L:nats
    api:B <--> T:nats
    agent:L <--> R:nats
    agent:R --> L:target
```

Frontend Login Flow

```mermaid
sequenceDiagram
    Frontend ->>+ API Server: /auth/login
    API Server ->>+ NATS: Validate Credentials
    NATS ->>+ API Server: Hash
    API Server ->>+ Frontend: JWT
    Frontend ->>+ API Server: /api/config
    API Server ->>+ Frontend: NATS Websocket URL
    Frontend ->>+ NATS: Websocket Connection
```

Server Startup Flow

```mermaid
sequenceDiagram
    participant Server
    participant KV@{"type": "control"} as NATS KV
    participant Score
    participant Results@{"type": "queue"}
    participant Database@{ "type" : "database" }

    Server -> Server: Load Config

    Server ->> KV: Setup Listener
    activate KV
    KV -->> Server: Checks
    Server -> Server: Add to Cron
    deactivate KV

    Note Over Server: Startup Webserver

    loop Cron Trigger
        Server ->> Score: Trigger Scoring Subject
    end

    Results -->> Server: Scoring Result Published
    Server ->> Database: Write to DB
```

Agent Operations
```mermaid
sequenceDiagram
    participant Agent@{"type": "collections"}
    participant KV@{"type": "control"} as NATS KV
    participant Score@{"type": "queue"}
    Agent ->> KV: Setup Listener
    activate KV
    KV -->> Agent: Checks
    KV -->> Agent: Team Settings
    deactivate KV
    Score -->> Agent: Scoring Trigger
    Note Over Agent: Performs Scoring Operation
    Agent ->> Results: Publish Check Result
```
