## Create a Cluster

Deploy your cluster however you like, in this guide we'll use minikube for its simplicity

```bash
minikube start --kubernetes-version=1.36 --nodes=1

kubectl config use-context minikube

kubectl create namespace score
```

## Generate the Keys

```bash
git clone https://github.com/andrew-aiken/score.git

docker run --rm -it -v $(pwd)/scripts/:/scripts:ro -v $(pwd)/nsc:/nsc --entrypoint '/scripts/setup.sh' natsio/nats-box:latest
```

Can also be done locally with nsc, see the [[Systemd]] setup.

## Deploy the Chart

### Update the Templates

```sh
cp examples/kubernetes/score/values-nats-secrets.yaml.example \
   examples/kubernetes/score/values-nats-secrets.yaml
```

Edit `values-nats-secrets.yaml` and paste in the `system_account` public key and the two `resolver_preload` entries.
They can be copied from the pre-populated values in `nsc/nats.conf`.

### Bootstrap Secrets

```sh
kubectl create secret generic score-server-creds \
  --namespace score \
  --from-file=server.creds=./nsc/creds/score/score/server.creds

kubectl create secret generic score-config \
  --namespace score \
  --from-file=config.json=./nsc/config.json

kubectl create secret generic score-operator-jwt \
  --namespace score \
  --from-file=operator.jwt=./nsc/score/score.jwt

score server nats auth --config ./nsc/config.json --standalone > agent.creds

kubectl create secret generic score-agent-creds \
  --namespace score \
  --from-file=agent.creds=./agent.creds
```

Alternatively set `<name>.create=true` + `<name>.content=...` in values instead of pre-creating a Secret

### Install

```sh
helm dependency build examples/kubernetes/score

helm upgrade --install score examples/kubernetes/score --namespace score \
  -f examples/kubernetes/score/values-nats-secrets.yaml
```

### Initialize NATS

Port forward the NATS address

```bash
kubectl port-forward --namespace score svc/score-nats 4222:4222
```

Connect to the local forwarded nats and initialize the resources

```bash
score server --nats-creds ./nsc/creds/score/score/admin.creds nats init
```

### Verify

```bash
kubectl get -n score pods
kubectl logs -n score deploy/score-server
```

Web UI is ClusterIP-only by default (`kubectl port-forward -n score svc/score-server 3000:3000`) unless `server.ingress.enabled=true` is set.

## Ingress

This example continues to use minikube & Traefik but both can be switched out.

Enable the [DNS ingress addon](https://minikube.sigs.k8s.io/docs/handbook/addons/ingress-dns).
There are additional configurations for it that need to be setup to use its DNS server locally.

```bash
minikube addons enable ingress-dns
```

Add the Traefik Chart and install, uses hostports to support minikube.

```bash
helm repo add traefik https://traefik.github.io/charts

helm install traefik traefik/traefik \
  --namespace traefik --create-namespace \
  -f examples/kubernetes/traefik/values.yaml
```

Patch the score chart to enable ingresses.
By default this will use self signed Traefik certificates.
If you want to stay K8s native I recommend using [cert-manager](https://cert-manager.io/), but you can also generate them externally and import them to the cert secrets.

The chart settings `natsWebsocketIngress.tls` and `server.ingress.tls` need to be enabled to use custom certificates.

```bash
helm upgrade score examples/kubernetes/score --namespace score \
  -f examples/kubernetes/score/values-nats-secrets.yaml \
  --set server.ingress.enabled=true --set server.ingress.host=score.example.test --set server.ingress.className=traefik \
  --set natsWebsocketIngress.enabled=true --set natsWebsocketIngress.host=nats.example.test --set natsWebsocketIngress.className=traefik
```

Only necessary if you plan to have remote agents connecting to the cluster
```bash
kubectl apply -f examples/kubernetes/traefik/nats-tcp-ingress.yaml
```
