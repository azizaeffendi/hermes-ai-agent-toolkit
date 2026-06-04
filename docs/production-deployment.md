# Production Deployment Guide

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## VPS Deployment (DigitalOcean / Hetzner)

This is the most cost-effective approach for personal or small-team use.
A $5–$6/month VPS (2 GB RAM, 1 vCPU) is sufficient for Hermes with moderate
session load.

### 1. Provision the Server

**DigitalOcean:** Create a Droplet — Ubuntu 22.04 LTS, Basic plan, 2 GB / 1 CPU.  
**Hetzner Cloud:** Create a Server — Ubuntu 22.04, CX11 (2 vCPU, 4 GB RAM, ~$4/month).

```bash
# SSH in as root (then immediately create a non-root user)
ssh root@<server-ip>

# Create a deploy user
adduser deploy
usermod -aG sudo deploy

# Copy your SSH key to the new user
rsync --archive --chown=deploy:deploy ~/.ssh /home/deploy/

# Log out and back in as deploy
exit
ssh deploy@<server-ip>
```

### 2. Install Hermes

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install dependencies
sudo apt install -y python3.11 python3.11-venv python3-pip git curl

# Install Hermes
curl -fsSL https://get.hermes.sh | bash

# Set API key
echo 'export ANTHROPIC_API_KEY="sk-ant-..."' >> ~/.bashrc
source ~/.bashrc

# Verify
hermes --version
```

### 3. Create a systemd Service

```bash
# Create the service file
sudo tee /etc/systemd/system/hermes-api.service > /dev/null <<'EOF'
[Unit]
Description=Hermes AI Agent API
After=network.target

[Service]
Type=simple
User=deploy
WorkingDirectory=/home/deploy
Environment=ANTHROPIC_API_KEY=sk-ant-...
Environment=HERMES_CONFIG=/home/deploy/.hermes/config.yaml
ExecStart=/usr/local/bin/hermes serve --port 7860 --host 0.0.0.0
Restart=on-failure
RestartSec=10
StandardOutput=journal
StandardError=journal
SyslogIdentifier=hermes

[Install]
WantedBy=multi-user.target
EOF

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable hermes-api
sudo systemctl start hermes-api
sudo systemctl status hermes-api
```

### 4. Configure Nginx as a Reverse Proxy (Optional but Recommended)

```bash
sudo apt install -y nginx certbot python3-certbot-nginx

# Create nginx config
sudo tee /etc/nginx/sites-available/hermes > /dev/null <<'EOF'
server {
    server_name hermes.example.com;

    location / {
        proxy_pass http://127.0.0.1:7860;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_cache_bypass $http_upgrade;
        proxy_read_timeout 300;
        proxy_send_timeout 300;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/hermes /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx

# Get TLS certificate
sudo certbot --nginx -d hermes.example.com
```

---

## Docker Deployment

Use Docker for reproducible deployments and easy upgrades.

### Dockerfile

```dockerfile
FROM python:3.11-slim AS base
WORKDIR /app

# Install Hermes
RUN curl -fsSL https://get.hermes.sh | bash -s -- --no-setup

# Copy config (never bake API keys into the image)
COPY config.yaml /root/.hermes/config.yaml

# Create non-root user
RUN addgroup --system hermes && adduser --system --ingroup hermes hermesuser
RUN chown -R hermesuser:hermes /root/.hermes

USER hermesuser

EXPOSE 7860
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -sf http://localhost:7860/health || exit 1

CMD ["hermes", "serve", "--port", "7860", "--host", "0.0.0.0"]
```

### docker-compose.yml

```yaml
version: "3.9"

services:
  hermes:
    build: .
    image: hermes-server:latest
    restart: unless-stopped
    ports:
      - "7860:7860"
    env_file: .env              # ANTHROPIC_API_KEY goes here, never in compose file
    volumes:
      - hermes_data:/root/.hermes/data    # SQLite DB and conversation history
      - ./config.yaml:/root/.hermes/config.yaml:ro  # read-only config mount
      - ./SOUL.md:/root/.hermes/SOUL.md:ro
    healthcheck:
      test: ["CMD", "curl", "-sf", "http://localhost:7860/health"]
      interval: 30s
      timeout: 5s
      retries: 3

volumes:
  hermes_data:
    driver: local
```

### .env (never commit this file)

```bash
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...          # optional second provider
HERMES_LOG_LEVEL=INFO
```

### Deploy and Manage

```bash
# First deploy
docker compose up -d --build

# Upgrade Hermes
docker compose pull
docker compose up -d --build --no-deps hermes

# View logs
docker compose logs -f hermes

# Check health
curl http://localhost:7860/health
```

---

## Modal Serverless

Modal provides on-demand serverless compute with GPUs. Hermes runs as a
function that scales to zero when idle — ideal for low-frequency automation.

### Setup

```bash
# Install Modal client
pip install modal

# Authenticate
modal token new

# Install Hermes Modal plugin
hermes plugin install modal

# Link your Modal workspace
hermes modal setup --workspace my-workspace
```

### Deploy

```bash
# Deploy Hermes as a Modal app
hermes modal deploy

# Run a one-off task on Modal
hermes modal run "Audit the authentication module" --context "@src/auth/"

# View deployed functions
modal app list

# View logs
modal app logs hermes-agent
```

### Cost Considerations

Modal charges per compute second with no idle cost. For occasional automation
(a few runs per day), Modal is significantly cheaper than a dedicated VPS.

| Scenario | VPS ($5/mo) | Modal (estimated) |
|----------|-------------|-------------------|
| 10 runs/day, 30s each | $5/mo fixed | ~$0.30/mo |
| 100 runs/day, 60s each | $5/mo fixed | ~$3/mo |
| Always-on API server | $5/mo fixed | Not suitable |

**Cold start time:** ~3–8 seconds on Modal (container startup). For
interactive use, a VPS with warm containers is better.

---

## Daytona Deployment

Daytona provides managed, standardized development environments. Use it
for team-shared Hermes instances or ephemeral agent sandboxes.

```bash
# Install Daytona CLI
curl -sfL https://download.daytona.io/install.sh | bash

# Create a Hermes workspace from the toolkit template
daytona create --template azizaeffendi/hermes-ai-agent-toolkit

# Connect to the workspace
daytona code hermes-workspace

# Inside the workspace, start Hermes
hermes serve --port 7860
```

---

## Security Hardening

### Firewall (UFW)

```bash
# Enable UFW with minimal ports
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh       # or 22/tcp
sudo ufw allow 80/tcp    # HTTP (nginx redirect to HTTPS)
sudo ufw allow 443/tcp   # HTTPS
# Do NOT expose port 7860 publicly — let nginx handle it
sudo ufw enable

# Verify
sudo ufw status verbose
```

### SSH Hardening

```bash
# Edit SSH daemon config
sudo tee -a /etc/ssh/sshd_config > /dev/null <<'EOF'
# Disable password authentication (SSH keys only)
PasswordAuthentication no
PermitRootLogin no
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
EOF

sudo systemctl reload sshd

# Install fail2ban to block brute-force SSH attempts
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
```

### Non-Root Process

The systemd service defined above already runs as `deploy` (non-root).
For Docker, the Dockerfile above switches to `hermesuser`.

Verify at runtime:
```bash
ps aux | grep hermes        # should show "deploy" or "hermesuser"
docker exec hermes-server whoami   # should print "hermesuser"
```

### API Key Protection

```bash
# Never store API keys in the source repository
# Use environment variables injected at runtime:

# systemd: set in the service file Environment= or EnvironmentFile=
# Docker: use env_file with a .env that is in .gitignore
# Modal: use modal.Secret
modal secret create hermes-secrets \
  ANTHROPIC_API_KEY=sk-ant-... \
  OPENAI_API_KEY=sk-...
```

---

## Backup Strategy for Hermes Data

Hermes stores all persistent data in `~/.hermes/`:

```
~/.hermes/
├── config.yaml          # configuration (back up, not secret)
├── SOUL.md              # personality file (back up)
├── hermes.db            # SQLite: conversations + memories (CRITICAL)
├── sessions/            # session export files
└── plugins/             # installed plugins
```

### Automated Daily Backup

```bash
# /etc/cron.d/hermes-backup
0 3 * * * deploy rsync -az /home/deploy/.hermes/ backup-server:/backups/hermes/$(date +\%Y\%m\%d)/
```

### S3 Backup Script

```bash
#!/usr/bin/env bash
# scripts/backup-hermes.sh
set -euo pipefail

TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="hermes_${TIMESTAMP}.tar.gz"

# Create archive
tar -czf "/tmp/${BACKUP_FILE}" \
  ~/.hermes/hermes.db \
  ~/.hermes/config.yaml \
  ~/.hermes/SOUL.md

# Upload to S3
aws s3 cp "/tmp/${BACKUP_FILE}" "s3://my-backups/hermes/${BACKUP_FILE}"

# Clean up local
rm "/tmp/${BACKUP_FILE}"

echo "Backup complete: s3://my-backups/hermes/${BACKUP_FILE}"
```

### Restore

```bash
# Download latest backup
aws s3 ls s3://my-backups/hermes/ | sort | tail -1
aws s3 cp s3://my-backups/hermes/hermes_<timestamp>.tar.gz /tmp/

# Restore
cd ~
tar -xzf /tmp/hermes_<timestamp>.tar.gz

# Verify
hermes memory list --limit 5
hermes --version
```
