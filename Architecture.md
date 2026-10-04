WIP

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
    api:B --> T:nats
    agent:L --> R:nats
    agent:R --> L:target
```
