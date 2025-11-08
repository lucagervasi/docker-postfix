# docker-postfix

Postfix mail server running on Alpine Linux 3.20 with OpenDKIM, SPF, and Greylisting support.

## Features

- **Alpine Linux 3.20**: Lightweight and secure base image
- **Postfix**: Full-featured mail transfer agent
- **OpenDKIM**: DomainKeys Identified Mail support
- **SPF**: Sender Policy Framework validation
- **Postgrey**: Greylisting implementation
- **Supervisor**: Process management
- **Kubernetes Ready**: Complete K8s deployment manifests included
- **CI/CD Pipeline**: Automated build and deployment via GitHub Actions

## Quick Start

### Docker

Build and run locally:

```bash
docker build -t postfix:latest .

docker run -d \
  --name postfix \
  -p 25:25 \
  -p 587:587 \
  -v /path/to/postfix/config:/etc/postfix \
  -v /path/to/opendkim/config:/run/opendkim \
  postfix:latest
```

### Docker Compose

```yaml
version: '3.8'

services:
  postfix:
    image: ghcr.io/lucagervasi/docker-postfix:latest
    ports:
      - "25:25"
      - "587:587"
    volumes:
      - ./postfix:/etc/postfix
      - ./opendkim:/run/opendkim
    restart: unless-stopped
```

### Kubernetes

Complete Kubernetes deployment with secrets management:

```bash
# Deploy entire stack
kubectl apply -k k8s/

# Or step by step
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

For detailed Kubernetes deployment instructions, see [k8s/README.md](k8s/README.md).

## Configuration

### Postfix Configuration

Mount your Postfix configuration files to `/etc/postfix`:

```bash
docker run -v /path/to/main.cf:/etc/postfix/main.cf postfix:latest
```

### OpenDKIM Configuration

1. Generate DKIM keys:
```bash
opendkim-genkey -t -s default -d example.com
```

2. Mount the configuration:
```bash
docker run -v /path/to/opendkim.conf:/run/opendkim/opendkim.conf postfix:latest
```

### Environment Variables

- `TZ`: Timezone (default: Europe/Rome)

## CI/CD Pipeline

### GitHub Actions Workflows

#### 1. Build and Push (`build.yaml`)
- Triggers on push to main/master/develop branches
- Builds multi-platform images (amd64, arm64)
- Pushes to GitHub Container Registry (ghcr.io)
- Creates semantic version tags

#### 2. Deploy to Kubernetes (`deploy.yaml`)
- Automatically deploys after successful build
- Supports manual deployment via workflow_dispatch
- Manages Kubernetes secrets
- Performs smoke tests

### Required GitHub Secrets

Configure these secrets in your GitHub repository:

#### For Docker Registry:
- Automatically uses `GITHUB_TOKEN`

#### For Kubernetes Deployment:
- `KUBE_CONFIG`: Base64 encoded kubeconfig file
- `DKIM_PRIVATE_KEY`: DKIM private key (optional)
- `SASL_PASSWD`: SASL credentials (optional)
- `POSTFIX_SASL_PASSWORD`: Postfix SASL password (optional)
- `TLS_CERT`: TLS certificate (optional)
- `TLS_KEY`: TLS private key (optional)

#### Setting up KUBE_CONFIG:
```bash
cat ~/.kube/config | base64 -w 0
```

## Architecture

```
┌─────────────────────────────────────────┐
│         Supervisor (Process Manager)     │
├─────────────────────────────────────────┤
│  ┌─────────┐  ┌─────────┐  ┌─────────┐ │
│  │ Postfix │  │OpenDKIM │  │Postgrey │ │
│  └─────────┘  └─────────┘  └─────────┘ │
│  ┌─────────┐                            │
│  │ Syslog  │                            │
│  └─────────┘                            │
└─────────────────────────────────────────┘
```

## Services

- **Port 25**: SMTP (Mail Transfer)
- **Port 587**: Submission (Mail Submission with authentication)

## Volumes

- `/etc/postfix`: Postfix configuration
- `/run/opendkim`: OpenDKIM runtime data and configuration
- `/var/spool/postfix`: Mail queue

## Development

### Local Build

```bash
docker build -t postfix:dev .
```

### Testing

```bash
# Run container
docker run -d --name postfix-test postfix:dev

# Check services status
docker exec postfix-test supervisorctl status

# View logs
docker logs -f postfix-test

# Test SMTP connection
telnet localhost 25
```

## Monitoring

### Check Service Status

```bash
docker exec postfix supervisorctl status
```

### View Logs

```bash
# All logs
docker logs -f postfix

# Postfix logs only
docker exec postfix tail -f /var/log/mail.log

# Supervisor logs
docker exec postfix tail -f /var/log/supervisord.log
```

## Security

- Runs with minimal required capabilities
- Non-root where possible
- Secrets management via Kubernetes secrets
- TLS/SSL support for encrypted communication

## Troubleshooting

### Check if Postfix is running

```bash
docker exec postfix supervisorctl status postfix
```

### Test mail sending

```bash
echo "Test email" | docker exec -i postfix sendmail user@example.com
```

### Check queue

```bash
docker exec postfix mailq
```

### Flush queue

```bash
docker exec postfix postfix flush
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

See [LICENSE](LICENSE) file for details.

## Changelog

### v2.0.0 (2025-11-08)
- Upgraded from Alpine 3.7 to Alpine 3.20
- Added Kubernetes deployment manifests
- Implemented CI/CD pipeline with GitHub Actions
- Added secrets management for sensitive data
- Multi-platform Docker image support (amd64, arm64)
- Added comprehensive documentation

### v1.0.0
- Initial release with Alpine 3.7
- Basic Postfix, OpenDKIM, SPF, and Postgrey setup
