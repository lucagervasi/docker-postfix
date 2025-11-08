# Secrets Management Guide

Questa guida descrive come configurare i secrets per il deployment su Kubernetes.

## GitHub Secrets

### 1. KUBE_CONFIG

Kubeconfig per accedere al cluster Kubernetes.

**Come configurarlo:**

```bash
# Codifica il tuo kubeconfig in base64
cat ~/.kube/config | base64 -w 0

# Copia l'output e aggiungilo come secret KUBE_CONFIG su GitHub
# Settings > Secrets and variables > Actions > New repository secret
```

**Formato richiesto:** Base64 encoded kubeconfig file

---

### 2. DKIM_PRIVATE_KEY

Chiave privata DKIM per la firma delle email.

**Come generarla:**

```bash
# Genera una nuova chiave DKIM
openssl genrsa -out dkim.private 2048

# Visualizza la chiave
cat dkim.private

# Copia il contenuto completo inclusi i delimitatori
# -----BEGIN RSA PRIVATE KEY-----
# ...
# -----END RSA PRIVATE KEY-----
```

**Formato richiesto:** PEM format (multi-line string)

**Nota:** Ricordati di configurare anche il DNS record TXT per il dominio:

```bash
# Genera la chiave pubblica
openssl rsa -in dkim.private -pubout -out dkim.public

# Crea il DNS TXT record
# Host: default._domainkey.example.com
# Value: v=DKIM1; k=rsa; p=<public-key-without-headers>
```

---

### 3. SASL_PASSWD

Credenziali SASL per l'autenticazione SMTP.

**Formato:**

```
username:password
```

**Esempio:**

```
smtp_user:MySecurePassword123!
```

**Come configurarlo:**

```bash
# Crea il file localmente (per test)
echo "smtp_user:password" > sasl_passwd

# Per production, aggiungi direttamente come GitHub Secret
# Settings > Secrets and variables > Actions > New repository secret
# Nome: SASL_PASSWD
# Valore: smtp_user:password
```

---

### 4. POSTFIX_SASL_PASSWORD

Password per relay SMTP esterni.

**Formato:**

```
[smtp.relay.example.com]:587 username:password
```

**Esempio:**

```
[smtp.gmail.com]:587 user@gmail.com:app-specific-password
```

**Come configurarlo per Gmail:**

```bash
# 1. Abilita 2FA su Gmail
# 2. Genera una password per app: https://myaccount.google.com/apppasswords
# 3. Aggiungi come secret:
# [smtp.gmail.com]:587 your-email@gmail.com:your-app-password
```

---

### 5. TLS_CERT

Certificato TLS/SSL per connessioni sicure.

**Come ottenerlo:**

```bash
# Opzione 1: Let's Encrypt (consigliato)
certbot certonly --standalone -d mail.example.com

# Il certificato sarà in: /etc/letsencrypt/live/mail.example.com/fullchain.pem

# Opzione 2: Certificato autofirmato (solo per test)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/C=IT/ST=State/L=City/O=Org/CN=mail.example.com"

# Copia il contenuto del certificato
cat fullchain.pem
# o
cat tls.crt
```

**Formato richiesto:** PEM format

---

### 6. TLS_KEY

Chiave privata TLS/SSL.

**Come ottenerla:**

```bash
# Se usi Let's Encrypt:
cat /etc/letsencrypt/live/mail.example.com/privkey.pem

# Se hai generato un certificato autofirmato:
cat tls.key
```

**Formato richiesto:** PEM format

**ATTENZIONE:** Non condividere MAI questa chiave pubblicamente!

---

## Configurazione Manuale dei Secrets su Kubernetes

Se preferisci configurare i secrets manualmente invece che tramite la pipeline:

```bash
# Crea il namespace
kubectl create namespace mail

# Crea il secret con tutti i valori
kubectl create secret generic postfix-secrets \
  --from-file=dkim-private-key=/path/to/dkim.private \
  --from-file=tls-cert=/path/to/fullchain.pem \
  --from-file=tls-key=/path/to/privkey.pem \
  --from-literal=sasl-passwd="username:password" \
  --from-literal=postfix-sasl-password="[smtp.relay.com]:587 user:pass" \
  --namespace=mail

# Verifica il secret
kubectl describe secret postfix-secrets -n mail
```

## Rotazione dei Secrets

Per aggiornare i secrets:

### Tramite GitHub Actions:

1. Aggiorna il secret su GitHub
2. Rilancia il workflow di deploy
3. I pods verranno ricreati automaticamente con i nuovi valori

### Manualmente:

```bash
# Elimina il vecchio secret
kubectl delete secret postfix-secrets -n mail

# Crea il nuovo secret
kubectl create secret generic postfix-secrets \
  --from-file=dkim-private-key=/path/to/new-dkim.private \
  --namespace=mail

# Ricrea i pods per applicare il nuovo secret
kubectl rollout restart deployment/postfix -n mail
```

## Best Practices

1. **Non committare mai i secrets nel repository**
   - I secrets devono essere configurati solo tramite GitHub Secrets o Kubernetes Secrets
   - Aggiungi `*.key`, `*.pem`, `*.crt` al `.gitignore`

2. **Usa secrets manager dedicati**
   - Per production, considera l'uso di:
     - HashiCorp Vault
     - AWS Secrets Manager
     - Azure Key Vault
     - Google Secret Manager

3. **Rotazione regolare**
   - Ruota le chiavi DKIM ogni 6-12 mesi
   - Ruota le password SASL ogni 3 mesi
   - Rinnova i certificati TLS prima della scadenza

4. **Backup sicuri**
   - Fai backup cifrati dei secrets critici
   - Conservali in un password manager sicuro
   - Documenta la procedura di recovery

5. **Accesso limitato**
   - Limita chi può accedere ai GitHub Secrets
   - Usa RBAC su Kubernetes per limitare l'accesso ai secrets
   - Abilita audit logging

## Verifica dei Secrets

Dopo aver configurato i secrets, verifica che siano stati applicati correttamente:

```bash
# Verifica che il secret esista
kubectl get secret postfix-secrets -n mail

# Controlla le chiavi presenti (senza vedere i valori)
kubectl get secret postfix-secrets -n mail -o jsonpath='{.data}' | jq 'keys'

# Verifica che il pod abbia montato i secrets
POD_NAME=$(kubectl get pods -n mail -l app=postfix -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n mail $POD_NAME -- ls -la /etc/postfix/secrets
kubectl exec -n mail $POD_NAME -- ls -la /etc/opendkim/keys

# Test DKIM (se configurato)
kubectl exec -n mail $POD_NAME -- opendkim-testkey -d example.com -s default -vvv
```

## Troubleshooting

### Secret non trovato

```bash
# Verifica che il namespace esista
kubectl get namespace mail

# Verifica che il secret esista nel namespace corretto
kubectl get secrets -n mail

# Ricrea il secret
kubectl apply -f k8s/secret.yaml
```

### Pod non si avvia per problemi con i secrets

```bash
# Controlla gli eventi del pod
kubectl describe pod -n mail -l app=postfix

# Verifica i mount dei volumi
kubectl get pod -n mail -l app=postfix -o yaml | grep -A 10 volumeMounts

# Controlla i logs
kubectl logs -n mail -l app=postfix
```

### Permessi errati sui file secrets

```bash
# I secrets sono sempre montati come read-only con permessi 0644
# Se necessiti di permessi diversi, usa initContainers:

kubectl exec -n mail $POD_NAME -- ls -la /etc/postfix/secrets
# Dovresti vedere: -r--r--r-- per tutti i file
```
