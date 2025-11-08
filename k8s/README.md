# Kubernetes Deployment per Docker Postfix

Questa directory contiene i manifesti Kubernetes per il deploy dell'applicazione Postfix.

## Prerequisiti

- Cluster Kubernetes funzionante
- `kubectl` configurato
- Accesso al registry delle immagini Docker

## Struttura

```
k8s/
├── namespace.yaml        # Namespace 'mail' per l'applicazione
├── configmap.yaml        # Configurazioni non sensibili (supervisord, syslog)
├── secret.yaml           # Template per secrets (DKIM keys, credenziali SASL)
├── deployment.yaml       # Deployment dell'applicazione
├── service.yaml          # Service LoadBalancer per esporre porte SMTP
└── kustomization.yaml    # Kustomize configuration
```

## Configurazione Secrets

Prima del deploy, è necessario configurare i secrets:

### 1. Generare DKIM Keys

```bash
# Genera chiave DKIM
openssl genrsa -out /tmp/dkim.private 2048

# Crea il secret con la chiave DKIM
kubectl create secret generic postfix-secrets \
  --from-file=dkim-private-key=/tmp/dkim.private \
  --namespace=mail \
  --dry-run=client -o yaml | kubectl apply -f -

# Rimuovi file temporaneo
rm /tmp/dkim.private
```

### 2. Configurare credenziali SASL (opzionale)

```bash
# Crea file con credenziali SASL
echo "username:password" > /tmp/sasl-passwd

# Aggiorna il secret
kubectl create secret generic postfix-secrets \
  --from-file=sasl-passwd=/tmp/sasl-passwd \
  --namespace=mail \
  --dry-run=client -o yaml | kubectl apply -f -

rm /tmp/sasl-passwd
```

## Deploy Manuale

### Deploy con kubectl

```bash
# Crea il namespace
kubectl apply -f namespace.yaml

# Crea ConfigMap
kubectl apply -f configmap.yaml

# Crea/Aggiorna Secrets (vedi sezione precedente)
kubectl apply -f secret.yaml

# Deploy dell'applicazione
kubectl apply -f deployment.yaml

# Crea il Service
kubectl apply -f service.yaml
```

### Deploy con Kustomize

```bash
# Deploy di tutto lo stack
kubectl apply -k .

# Per specificare un'immagine diversa
kubectl kustomize . | sed 's|${DOCKER_IMAGE}:${IMAGE_TAG}|ghcr.io/lucagervasi/docker-postfix:v1.0.0|g' | kubectl apply -f -
```

## Deploy con CI/CD

Il deploy automatico viene gestito tramite GitHub Actions. Vedi `.github/workflows/deploy.yaml`.

### Secrets GitHub Actions richiesti:

- `KUBE_CONFIG`: Kubeconfig base64 encoded del cluster target
- `DOCKER_USERNAME`: Username per il registry Docker
- `DOCKER_PASSWORD`: Password/token per il registry Docker

## Verifica del Deploy

```bash
# Verifica stato pods
kubectl get pods -n mail

# Verifica logs
kubectl logs -n mail -l app=postfix -f

# Verifica service
kubectl get svc -n mail

# Test connessione SMTP
kubectl get svc postfix -n mail -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
telnet <EXTERNAL-IP> 25
```

## Configurazione Postfix

Le configurazioni di Postfix devono essere montate nel path `/etc/postfix`.

Per configurazioni personalizzate:

1. Crea un ConfigMap con i file di configurazione
2. Monta il ConfigMap nel deployment

Esempio:

```yaml
kubectl create configmap postfix-main-config \
  --from-file=main.cf=/path/to/main.cf \
  --from-file=master.cf=/path/to/master.cf \
  --namespace=mail
```

## Scaling

```bash
# Scale up/down
kubectl scale deployment postfix -n mail --replicas=2
```

## Troubleshooting

```bash
# Accedi al container
kubectl exec -it -n mail deployment/postfix -- /bin/sh

# Verifica configurazione supervisord
kubectl exec -it -n mail deployment/postfix -- supervisorctl status

# Controlla logs di postfix
kubectl logs -n mail -l app=postfix --tail=100

# Verifica eventi
kubectl get events -n mail --sort-by='.lastTimestamp'
```

## Rimozione

```bash
# Rimuovi tutto
kubectl delete -k .

# Oppure manualmente
kubectl delete namespace mail
```
