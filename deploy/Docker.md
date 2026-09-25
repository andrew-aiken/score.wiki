```bash
# Pull the code locally
git clone https://github.com/andrew-aiken/score.git

# Initialize new certificates for user signing and nats server authentication
docker run --rm -it -v $(pwd)/scripts/:/scripts:ro -v $(pwd)/nsc:/nsc --entrypoint '/scripts/setup.sh' natsio/nats-box:latest

# Generate local TLS certificates
bash ./caddy/certs/generate.sh

# Launch the docker compose stack
docker compose up --build

# Open https://localhost
```
