The Docker deployment menthod is the simplest way to get started

```bash
# Pull the code locally
git clone https://github.com/andrew-aiken/score.git

# Initialize new certificates for user signing and nats server authentication
docker run --rm -it -v $(pwd)/scripts/:/scripts:ro -v $(pwd)/nsc:/nsc --entrypoint '/scripts/setup.sh' natsio/nats-box:latest

# Generate local TLS certificates
# If using a domain update caddy/Caddyfile
bash ./caddy/certs/generate.sh

# Launch the docker compose stack
docker compose up --build

# Open https://localhost
```

By default docker compose will create test users and checks.
If you want to create them manually comment out the `setup` service in the docker-compose.yaml file.

```bash
# Set the nats credentials path
export NATS_CREDS=/home/root/score/nsc/creds/score/score/admin.creds
score server checks list
```
