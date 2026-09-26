## Installation

### [NATS](https://github.com/nats-io/nats-server)

Get the latest NATS [server release version](https://github.com/nats-io/nats-server/releases)

```bash
NATS_SERVER_VERSION=v2.15.0
wget -O /tmp/nats-server.deb https://github.com/nats-io/nats-server/releases/download/${NATS_SERVER_VERSION}/nats-server-${NATS_SERVER_VERSION}-amd64.deb

sudo apt install /tmp/nats-server.deb

rm /tmp/nats-server.deb
```

## [NATS CLI](https://github.com/nats-io/natscli)

```bash
NATS_CLI_VERSION=0.5.0
wget -O /tmp/nats-cli.deb https://github.com/nats-io/natscli/releases/download/v${NATS_CLI_VERSION}/nats-${NATS_CLI_VERSION}-amd64.deb

sudo apt install /tmp/nats-cli.deb

rm /tmp/nats-cli.deb
```

### [NSC](https://github.com/nats-io/nsc)

```bash
curl -sf https://binaries.nats.dev/nats-io/nsc/v2@latest | sh
sudo mv nsc /usr/local/bin/nsc
```

## Configuration

Create a dedicated user that will run the services

```bash
sudo useradd -s /bin/bash -d /home/nats/ -m nats
sudo mkdir /data
sudo chown nats:nats /data
```

### Generate NATS signing keys

```bash
sudo su - nats

nsc add operator -n score --sys --generate-signing-key

OPERATOR_SIGNING_KEY=$(nsc list keys --operator --json --show-seeds | jq -r '.[] | select(.signing == true).seed')

nsc edit operator --account-jwt-server-url nats://localhost:4222 -K ${OPERATOR_SIGNING_KEY}

nsc add account --name score -K ${OPERATOR_SIGNING_KEY}
nsc edit account score --sk generate -K ${OPERATOR_SIGNING_KEY}

ACCOUNT_SIGNING_KEY=$(nsc list keys --accounts --account score --json --show-seeds | jq -r '.[] | select(.signing == true).seed')

nsc edit account score \
    \
    --js-mem-storage 256Mb \
    --js-disk-storage 1Gb \
    --js-streams -1 \
    --js-consumer -1 \
    -K ${OPERATOR_SIGNING_KEY}

nsc add user --account score --name admin -K ${ACCOUNT_SIGNING_KEY}

nsc add user --account score --name server -K ${ACCOUNT_SIGNING_KEY}
```

Copy this template nats config into `/home/nats/nats-server.conf`

```conf
server_name: score
port: 4222

jetstream {
    store_dir: /data/jetstream
    max_memory_store: 268435456   # 256MB
    max_file_store: 1073741824    # 1GB
}

websocket {
    port: 8001
    no_tls: true
}

debug: false
trace: false
logtime: true

operator: /home/nats/.local/share/nats/nsc/stores/score/score.jwt
system_account: SYS_ACCOUNT_ID

resolver {
    type: cache
    dir: '/tmp/jwt'
    ttl: "1h"
    timeout: "1.9s"
}

resolver_preload: {
    SYS_ACCOUNT_ID: SYS_JWT,
    SCORE_ACCOUNT_ID: SCORE_JWT
}
```

```bash
SYS_ID=$(nsc list keys --accounts --account SYS --json | jq -r '.[] | select(.signing == false).pub')
SYS_JWT=$(nsc describe account SYS --raw | tr -d '\n')

ACCOUNT_PUBLIC_KEY=$(nsc list keys --accounts --account score --json --show-seeds | jq -r '.[] | select(.signing == false).pub')
SCORE_JWT=$(nsc describe account score --raw | tr -d '\n')

# Fill out the nats server configuration
sed -i "s/SYS_ACCOUNT_ID/$SYS_ID/" /home/nats/nats-server.conf
sed -i "s/SYS_JWT/$SYS_JWT/" /home/nats/nats-server.conf

sed -i "s/SCORE_ACCOUNT_ID/$ACCOUNT_PUBLIC_KEY/" /home/nats/nats-server.conf
sed -i "s/SCORE_JWT/$SCORE_JWT/" /home/nats/nats-server.conf
```

## Setup the Systemd service

Edit the file `/etc/systemd/system/nats.service` as root

```service
[Unit]
Description=NATS Server
After=network-online.target ntp.service

[Service]
PrivateTmp=true
Type=simple
ExecStart=/usr/local/bin/nats-server -c /home/nats/nats-server.conf
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s SIGINT $MAINPID
User=nats
Group=nats
KillSignal=SIGUSR2

[Install]
WantedBy=multi-user.target
```

```bash
systemctl enable nats
systemctl start nats

# Verify its functioning
systemctl status nats
```

## Server

Install the binary, see how its installed in [[CLI]]

```bash
wget -O /tmp/score.tar.gz https://github.com/andrew-aiken/score/releases/latest/download/score_$(uname)_$(uname -m).tar.gz

tar -zxvf /tmp/score.tar.gz -C /usr/local/bin/ score

rm /tmp/score.tar.gz
```

```bash
nats context add score --select --description="Score Server NATS" --creds /home/nats/.local/share/nats/nsc/keys/creds/score/score/admin.creds --server nats://localhost:4222

# Verify credentials are working
nats account info

export NATS_CREDS=/home/nats/.local/share/nats/nsc/keys/creds/score/score/admin.creds
score server nats init
```

Setup the authentication credentials

```bash
echo '{
  "account_public_key": "ACCOUNT_PUBLIC_KEY",
  "account_signing_seed": "ACCOUNT_SIGNING_SEED"
}' > /home/nats/config.json



ACCOUNT_SIGNING_KEY=$(nsc list keys --accounts --account score --json --show-seeds | jq -r '.[] | select(.signing == true).seed')
ACCOUNT_PUBLIC_KEY=$(nsc list keys --accounts --account score --json --show-seeds | jq -r '.[] | select(.signing == false).pub')
sed -i "s/ACCOUNT_PUBLIC_KEY/$ACCOUNT_PUBLIC_KEY/" /home/nats/config.json
sed -i "s/ACCOUNT_SIGNING_SEED/$ACCOUNT_SIGNING_KEY/" /home/nats/config.json
```

Edit the file `/etc/systemd/system/score.service`

```service
[Unit]
Description=Score Server
After=network-online.target ntp.service

[Service]
PrivateTmp=true
Type=simple
ExecStart=/usr/local/bin/score server --nats-creds /home/nats/.local/share/nats/nsc/keys/creds/score/score/server.creds start --config /home/nats/config.json --log-level info
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s SIGINT $MAINPID
User=nats
Group=nats
KillSignal=SIGUSR2

[Install]
WantedBy=multi-user.target
```

```bash
systemctl enable score
systemctl start score

# Verify its functioning
systemctl status score
```

## Caddy

Caddy is used as a reverse proxy for the Server & NATS websocket endpoints.
Installation documentation for other operating systems can be [found here](https://caddyserver.com/docs/install).

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo chmod o+r /usr/share/keyrings/caddy-stable-archive-keyring.gpg
sudo chmod o+r /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy
```

Replace the default Caddyfile (`/etc/caddy/Caddyfile`) with the following & update with your domain.

```caddy
score.neccdl.org {
  reverse_proxy localhost:3000
}

score.neccdl.org:8080 {
  reverse_proxy localhost:8001
}
```

## Agent

In this example its generating individual agent credential (team 0).
If your deploying in a centralizezd method `--standalone` can be used that will work for all teams.

```bash
export NATS_CREDS=/home/nats/.local/share/nats/nsc/keys/creds/score/score/admin.creds
export SCORE_CONFIG=/home/nats/config.json
score server nats auth --count 0 > /home/nats/agent.creds

# Verify the credentials work
score agent --nats-creds /home/nats/agent.creds --teams 0
```

If the agent is running on a remote system copy the output to that server.
You'll also need to specify the `--nats-address` since it default to localhost

Edit the file `/etc/systemd/system/agent.service`

```service
[Unit]
Description=Scoring Agent
After=network-online.target ntp.service

[Service]
PrivateTmp=true
Type=simple
ExecStart=/usr/local/bin/score agent --nats-creds /home/nats/agent.creds --teams 0 --log-level info
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s SIGINT $MAINPID
User=nats
Group=nats
KillSignal=SIGUSR2

[Install]
WantedBy=multi-user.target
```

```bash
systemctl enable agent
systemctl start agent
```

<br>
*This has only been tested on Ubuntu 26.04 LTS. Installation instructions are generally the same on other operating systems.
