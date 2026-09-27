This project is a distributed scoring system for defensive cyber security competitions.

It runs scheduled checks against competition teams' infrastructure, streams results in real time, and displays live scoreboards to teams.

## Deployment

### Methods

- [[Docker]]
- [[Systemd]]
- [[Kubernetes]]

The following ports need to be exposed for full functionallity

| Port | Description                                                           | Required |
| ---- | --------------------------------------------------------------------- | -------- |
| 80   | Exposes the scoring UI                                                | false    |
| 443  | Exposes the scoring UI                                                | true     |
| 4222 | Only necessary when running external agents                           | false    |
| 8080 | NATS websocket, can be combined with 443 if hosted on seperate domain | false    |

### Configuration

- [Score binary Install](CLI)
- [[Checks]]
- [[Users]]

## Scoring

The sqlite database can be [queried](Query) to get points over a timeframe

## [[Debugging]]
