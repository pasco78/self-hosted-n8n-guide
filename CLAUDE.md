# CLAUDE.md - AI Assistant Guide

> This document provides comprehensive guidance for AI assistants working with the Self-hosted AI Starter Kit codebase.

## Project Overview

The **Self-hosted AI Starter Kit** is a Docker Compose-based template designed to rapidly deploy a local AI and low-code development environment. It's curated by n8n.io and combines self-hosted n8n with compatible AI components for building self-hosted AI workflows.

### Core Purpose
- **Primary Goal**: Fastest path from zero to working AI workflows
- **Focus**: Learning and experimentation, NOT production deployment
- **Philosophy**: Simplicity over completeness, opinionated but extensible

## Technology Stack

### Core Services
1. **n8n** (Port 5678)
   - Low-code workflow automation platform
   - 400+ integrations with advanced AI nodes
   - Image: `n8nio/n8n:latest`

2. **Ollama** (Port 11434)
   - Cross-platform LLM inference platform
   - Runs local LLMs (default: llama3.2)
   - Supports CPU, Nvidia GPU, and AMD GPU profiles

3. **Qdrant** (Port 6333)
   - High-performance vector database
   - Used for embeddings and semantic search
   - Image: `qdrant/qdrant`

4. **PostgreSQL** (Port 5432, internal only)
   - Database backend for n8n
   - Stores workflows, credentials, execution history
   - Image: `postgres:16-alpine`

## Repository Structure

```
self-hosted-ai-starter-kit/
├── .env.example              # Environment variable template
├── .env                      # Local environment config (gitignored)
├── .gitignore               # Git ignore rules
├── docker-compose.yml       # Main orchestration file
├── start-n8n.ps1           # Windows PowerShell automation script
│
├── README.md               # Main documentation
├── CONTRIBUTING.md         # Contribution guidelines
├── MANUAL.md              # Korean user manual
├── LICENSE                # Apache 2.0 license
│
├── n8n/
│   └── demo-data/
│       ├── credentials/   # Pre-configured credentials (2 files)
│       │   ├── sFfERYppMeBnFNeA.json  # Qdrant credential
│       │   └── xHuYe0MDGOs9IpBW.json  # Ollama credential
│       └── workflows/     # Sample workflows
│           └── srOnR8PAY3u4RSwb.json  # Demo AI chat workflow
│
├── shared/               # Shared volume between host and containers
│                        # Accessible at /data/shared inside n8n
│
└── assets/              # Project resources (images, GIFs)
```

## Docker Compose Architecture

### Service Profiles
The compose file uses **profiles** to support different hardware configurations:
- `cpu` - CPU-only execution
- `gpu-nvidia` - Nvidia GPU acceleration
- `gpu-amd` - AMD GPU acceleration (uses `ollama/ollama:rocm`)

### Service Dependencies
```
postgres (healthcheck)
    ↓
n8n-import (runs once, imports demo data)
    ↓
n8n (main service)

ollama-{cpu|gpu|gpu-amd} (independent)
    ↓
ollama-pull-llama-{cpu|gpu|gpu-amd} (runs once, downloads llama3.2)
```

### Volume Mounts
- `n8n_storage` → `/home/node/.n8n` - n8n user data
- `postgres_storage` → `/var/lib/postgresql/data` - Database persistence
- `ollama_storage` → `/root/.ollama` - Downloaded LLM models
- `qdrant_storage` → `/qdrant/storage` - Vector database storage
- `./shared` → `/data/shared` - Host-container file sharing

### Network
All services communicate via a custom bridge network named `demo`.

## Environment Variables

### Critical Security Variables (MUST be changed in production)
```bash
POSTGRES_PASSWORD=password                    # Database password
N8N_ENCRYPTION_KEY=super-secret-key          # Encryption for credentials
N8N_USER_MANAGEMENT_JWT_SECRET=even-more-secret  # JWT authentication
```

### Configuration Variables
```bash
# PostgreSQL
POSTGRES_USER=root
POSTGRES_DB=n8n

# n8n External Access (for webhooks)
WEBHOOK_URL=                    # Public URL for webhooks (ngrok)
N8N_EDITOR_BASE_URL=           # Public URL for editor access

# Ollama Configuration
OLLAMA_HOST=http://ollama:11434  # Internal service name
# For Mac users running Ollama locally:
# OLLAMA_HOST=host.docker.internal:11434

# n8n Configuration
N8N_PROTOCOL=http
N8N_HOST=n8n
N8N_PORT=5678
GENERIC_TIMEZONE=Asia/Seoul
N8N_DEFAULT_BINARY_DATA_MODE=filesystem
N8N_DIAGNOSTICS_ENABLED=false
N8N_PERSONALIZATION_ENABLED=false
```

## Key Files and Their Purpose

### docker-compose.yml
- **YAML Anchors**: Uses `x-n8n` and `x-ollama` anchors for DRY configuration
- **Service Composition**: Ollama services are conditionally started based on profile
- **Init Containers**: `n8n-import` and `ollama-pull-llama-*` are one-time setup containers

**Important Notes**:
- Environment variables use `${VAR:-default}` syntax for defaults
- The file includes Korean comments for Korean-speaking users
- External modules are loaded via `N8N_EXTERNAL_MODULES` (e.g., `iconv-lite`)

### start-n8n.ps1 (Windows Automation)
**Purpose**: Automates ngrok setup and n8n deployment on Windows

**Workflow**:
1. Check if ngrok is running, start if not
2. Query ngrok API (http://127.0.0.1:4040/api/tunnels) for public URL
3. Update `.env` file with `WEBHOOK_URL` and `N8N_EDITOR_BASE_URL`
4. Restart Docker Compose with updated environment

**Configuration Variables**:
- `$composeDir` - Project directory path
- `$ngrokExe` - Path to ngrok executable
- `$localPort` - n8n port (default: 5678)
- `$profile` - Docker Compose profile to use

### CONTRIBUTING.md
**Core Principles**:
1. **Simplicity over completeness** - Do fewer things well
2. **Learning-focused, not production-ready** - Quick setup for experimentation
3. **Opinionated but extensible** - Reduce decision paralysis
4. **Privacy-first local development** - Works completely offline

**What DOESN'T belong**:
- Production infrastructure (reverse proxies, SSL, load balancers)
- Advanced networking or security hardening
- Alternative technology stacks
- Enterprise features (auth systems, multi-tenancy)

**PR Requirements**:
- Small PRs only (single feature/fix)
- Typo-only PRs will be rejected

## Development Workflows

### Initial Setup
```bash
# 1. Clone repository
git clone https://github.com/n8n-io/self-hosted-ai-starter-kit.git
cd self-hosted-ai-starter-kit

# 2. Copy environment file
cp .env.example .env

# 3. Edit .env and change security variables
# (POSTGRES_PASSWORD, N8N_ENCRYPTION_KEY, N8N_USER_MANAGEMENT_JWT_SECRET)

# 4. Start services
docker compose --profile cpu up -d        # CPU only
docker compose --profile gpu-nvidia up -d # Nvidia GPU
docker compose --profile gpu-amd up -d   # AMD GPU
```

### Accessing Services
- **n8n Editor**: http://localhost:5678
- **Demo Workflow**: http://localhost:5678/workflow/srOnR8PAY3u4RSwb
- **Ollama API**: http://localhost:11434
- **Qdrant Dashboard**: http://localhost:6333/dashboard
- **ngrok Inspector** (if running): http://localhost:4040

### Common Operations

#### Viewing Logs
```bash
docker compose logs -f n8n        # n8n logs
docker compose logs -f ollama     # Ollama logs
docker compose logs -f postgres   # Database logs
docker compose logs -f qdrant     # Qdrant logs
```

#### Restarting Services
```bash
# Restart all services
docker compose restart

# Restart specific service
docker compose restart n8n

# Stop and remove everything
docker compose down

# Remove everything including volumes (DESTRUCTIVE)
docker compose down -v
```

#### Upgrading Services
```bash
# For CPU profile
docker compose --profile cpu pull
docker compose create && docker compose --profile cpu up

# For Nvidia GPU
docker compose --profile gpu-nvidia pull
docker compose create && docker compose --profile gpu-nvidia up
```

#### Working with Ollama Models
```bash
# List installed models
docker exec ollama ollama list

# Pull additional models
docker exec ollama ollama pull mistral
docker exec ollama ollama pull codellama

# Remove a model
docker exec ollama ollama rm llama3.2
```

#### Backing Up Workflows
```bash
# Export all workflows
docker exec n8n n8n export:workflow --all --output=/demo-data/backup.json

# Export specific workflow
docker exec n8n n8n export:workflow --id=<workflow-id> --output=/demo-data/workflow.json

# Import workflows
docker exec n8n n8n import:workflow --input=/demo-data/backup.json
```

### Working with Shared Files

The `./shared` directory on the host is mounted to `/data/shared` inside the n8n container. This is the **ONLY** way for n8n workflows to access local files.

**Relevant n8n Nodes**:
- Read/Write Files from Disk
- Local File Trigger
- Execute Command

**Example Path**:
- Host: `./shared/documents/report.pdf`
- Container: `/data/shared/documents/report.pdf`

## Key Conventions

### File Naming
- Environment files: `.env` (gitignored), `.env.example` (tracked)
- Demo data uses n8n's internal ID format (e.g., `srOnR8PAY3u4RSwb.json`)

### Configuration Management
- All sensitive data goes in `.env`
- Default values use `${VAR:-default}` syntax
- No secrets in version control

### Documentation
- Main README in English
- MANUAL.md in Korean (한국어)
- CONTRIBUTING.md defines scope and vision
- Comments in docker-compose.yml are in Korean for Korean users

### Timezone
- Default timezone: `Asia/Seoul`
- Change via `GENERIC_TIMEZONE` environment variable

## AI Assistant Best Practices

### When Making Changes

1. **Respect the Vision**
   - Keep changes simple and focused on learning/experimentation
   - Avoid adding production-grade features
   - Don't introduce alternative tech stacks

2. **Testing Changes**
   - Always test with `docker compose --profile cpu` first
   - Verify services start correctly: `docker compose ps`
   - Check logs for errors: `docker compose logs`
   - Test the demo workflow at http://localhost:5678/workflow/srOnR8PAY3u4RSwb

3. **Environment Variables**
   - Add new variables to both `.env.example` AND `docker-compose.yml`
   - Provide sensible defaults where possible
   - Document in comments

4. **Documentation Updates**
   - Update README.md for user-facing changes
   - Update this CLAUDE.md for structural changes
   - Consider updating MANUAL.md if Korean users are affected

### Common Tasks for AI Assistants

#### Adding a New Service
1. Add service definition to `docker-compose.yml`
2. Add to `demo` network
3. Create volume if persistence needed
4. Add environment variables to `.env.example`
5. Update documentation (README.md, CLAUDE.md)
6. Consider health checks and dependencies

#### Modifying Environment Variables
1. Update `.env.example` with new variable and description
2. Reference in `docker-compose.yml` using `${VAR}` or `${VAR:-default}`
3. Document in README.md and MANUAL.md
4. If security-sensitive, add warning in documentation

#### Adding Demo Workflows/Credentials
1. Export from running n8n instance
2. Place JSON files in `n8n/demo-data/workflows/` or `n8n/demo-data/credentials/`
3. Test import works correctly on fresh installation
4. Document purpose in README.md

#### Debugging Issues

**Service won't start**:
1. Check logs: `docker compose logs <service-name>`
2. Verify environment variables: `docker compose config`
3. Check port conflicts: `docker compose ps`

**Database connection issues**:
1. Verify PostgreSQL is healthy: `docker compose ps postgres`
2. Check credentials in `.env`
3. Verify network connectivity: `docker compose exec n8n ping postgres`

**Ollama model download slow/stuck**:
1. Check init container logs: `docker compose logs ollama-pull-llama-cpu`
2. Monitor download progress (can take 10-30 minutes for llama3.2)
3. Verify internet connection and disk space

**n8n can't access local files**:
1. Verify `./shared` directory exists
2. Check volume mount in docker-compose.yml
3. Use `/data/shared/` prefix in n8n file paths

## Security Considerations

### Default Configuration
- Default passwords are WEAK and must be changed
- No SSL/TLS by default (HTTP only)
- No authentication beyond n8n's built-in user management
- All ports exposed to localhost only (except when using ngrok)

### For Learning/Development Use
- This is intentional - prioritizes ease of setup
- NOT suitable for production without hardening

### If Deploying Publicly
- Use strong passwords for all services
- Configure SSL/TLS (reverse proxy recommended)
- Restrict network access with firewall rules
- Use secrets management (Docker secrets, vault)
- Enable n8n authentication and encryption
- Regular security updates

## Troubleshooting Guide

### Issue: Can't access n8n at localhost:5678
**Solutions**:
- Check if service is running: `docker compose ps n8n`
- Check logs: `docker compose logs n8n`
- Verify port not in use: `lsof -i :5678` (Mac/Linux) or `netstat -ano | findstr :5678` (Windows)
- Try different browser or clear cache

### Issue: Ollama not responding
**Solutions**:
- Check which profile you started: `docker compose ps | grep ollama`
- Verify Ollama is running: `curl http://localhost:11434/api/tags`
- Check if model download completed: `docker compose logs ollama-pull-llama-cpu`
- For Mac users: Verify OLLAMA_HOST setting in .env

### Issue: Webhook not receiving data
**Solutions**:
- Verify ngrok is running and URL is correct in `.env`
- Check ngrok dashboard: http://localhost:4040
- Ensure WEBHOOK_URL and N8N_EDITOR_BASE_URL are set
- Restart n8n after changing environment: `docker compose restart n8n`

### Issue: Out of disk space
**Solutions**:
- Check Docker disk usage: `docker system df`
- Remove unused images: `docker image prune -a`
- Remove unused volumes: `docker volume prune` (WARNING: data loss)
- Ollama models are large (4-7GB each), remove unused ones

## Version Information

### Last Updated
This document reflects the repository state as of commit: `fa4af17` (Add ngrok auto-setup with PowerShell script)

### Component Versions
- n8n: `latest` (rolling)
- Ollama: `latest` / `rocm` (rolling)
- PostgreSQL: `16-alpine`
- Qdrant: `latest` (rolling)

### Compatibility Notes
- Requires Docker Compose V2 (uses profiles feature)
- Nvidia GPU requires NVIDIA Container Toolkit
- AMD GPU requires ROCm-compatible hardware (Linux only)
- Mac M1/M2 cannot expose GPU to Docker

## Resources and References

### Official Documentation
- [n8n Documentation](https://docs.n8n.io/)
- [n8n AI/LangChain Guide](https://docs.n8n.io/advanced-ai/langchain/langchain-n8n/)
- [Ollama Documentation](https://github.com/ollama/ollama)
- [Qdrant Documentation](https://qdrant.tech/documentation/)
- [Docker Compose Reference](https://docs.docker.com/compose/)

### Project Links
- [GitHub Repository](https://github.com/n8n-io/self-hosted-ai-starter-kit)
- [n8n Community Forum](https://community.n8n.io/)
- [n8n AI Templates Gallery](https://n8n.io/workflows/categories/ai/)
- [Blog Announcement](https://blog.n8n.io/self-hosted-ai/)

### Video Tutorials
- [Installing and using Local AI for n8n](https://www.youtube.com/watch?v=xz_X2N-hPg0)

## Quick Reference

### Essential Commands
```bash
# Start (choose one profile)
docker compose --profile cpu up -d
docker compose --profile gpu-nvidia up -d
docker compose --profile gpu-amd up -d

# Stop
docker compose down

# Restart
docker compose restart

# View logs
docker compose logs -f

# Update services
docker compose pull
docker compose up -d

# Execute commands in containers
docker compose exec n8n <command>
docker compose exec ollama <command>
```

### Essential Paths
```
Config:      /home/user/self-hosted-ai-starter-kit/.env
Compose:     /home/user/self-hosted-ai-starter-kit/docker-compose.yml
Demo Data:   /home/user/self-hosted-ai-starter-kit/n8n/demo-data/
Shared:      /home/user/self-hosted-ai-starter-kit/shared/ (host)
             /data/shared/ (container)
```

### Essential URLs
```
n8n:         http://localhost:5678
Demo Flow:   http://localhost:5678/workflow/srOnR8PAY3u4RSwb
Ollama:      http://localhost:11434
Qdrant:      http://localhost:6333/dashboard
ngrok:       http://localhost:4040 (if running)
```

---

**Remember**: This is a learning platform, not a production system. Prioritize simplicity, ease of use, and educational value in all changes.
