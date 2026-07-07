# One2lvOS Interplanetary Disk

[![Docker](https://img.shields.io/badge/Docker-Ready-blue)](https://www.docker.com/)
[![Node.js](https://img.shields.io/badge/Node.js-18+-green)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

**One2lvOS Interplanetary Disk** is the secure Docker deployment stack for the One2lvOS ecosystem. It provides JWT-authenticated API access, nginx reverse proxying, an Alpine sandbox container, and a control plane UI.

## Architecture

```
┌────────────────────────────────────────────────────────────┐
│                      INTERPLANETARY DISK                   │
├────────────────────────────────────────────────────────────┤
│                                                            │
│   ┌─────────────┐       ┌──────────────┐    ┌───────────┐  │
│   │   Nginx     │──────▶│   API (8080) │───▶│  Sandbox  │  │
│   │  (80/443)   │       │   JWT Auth   │    │  (Alpine) │  │
│   └─────────────┘       └──────────────┘    └───────────┘  │
│         ▲                      │                            │
│         │                      ▼                            │
│   ┌─────────────┐       ┌──────────────┐                   │
│   │  Frontend   │       │    Logs      │                   │
│   │  (HTML/JS)  │       │  (./logs/)   │                   │
│   └─────────────┘       └──────────────┘                   │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

## Components

| Service | Port | Description |
|---------|------|-------------|
| `nginx` | 80, 443 | Reverse proxy & static frontend hosting |
| `api` | 8080 | Secure Node.js API with JWT authentication |
| `sandbox` | (internal) | Isolated Alpine container |

## Quick Start

### Prerequisites

- Docker 20+
- Docker Compose v2
- Linux/macOS/Windows 11 host

### Default Credentials

- **Username**: `admin`
- **Password**: `admin`
- Default JWT secret: `lumenis_0x73_secure_stack_dev`

### ⚠️ Production Warning

The default credentials and JWT secret are for **development only**. Before deploying to production, you MUST set the `JWT_SECRET` environment variable:

```bash
export JWT_SECRET=$(openssl rand -base64 48)
docker-compose up -d
```

### Deploy

```bash
# Clone the repository
git clone https://github.com/one2lv-com/Interplanetary-disk.git
cd Interplanetary-disk

# Option 1: Docker Compose
docker-compose up --build -d

# Option 2: Automated setup
chmod +x setup.sh
./setup.sh
```

Then access:
- **Frontend (Nginx)**: http://localhost
- **API (Direct)**: http://localhost:8080
- **Login**: admin / admin

## API Endpoints

### Public

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/status` | GET | Node status |
| `/api/login` | POST | JWT authentication |

### Protected (Bearer Token)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/deploy` | POST | Trigger deployment (logged) |

### Example Usage

```bash
# Get status
curl http://localhost:8080/api/status

# Login
TOKEN=$(curl -s -X POST http://localhost:8080/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}' | jq -r .token)

# Trigger deploy
curl -X POST http://localhost:8080/api/deploy \
  -H "Authorization: Bearer $TOKEN"
```

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `JWT_SECRET` | `lumenis_0x73_secure_stack_dev` | JWT signing key |

### Docker Compose Volumes

- `./logs:/app/logs` - Persistent logs

## File Structure

```
Interplanetary-disk/
├── api/                       # Node.js Express API
│   ├── server.js              # JWT auth + deploy endpoint
│   ├── package.json
│   └── Dockerfile
├── frontend/
│   └── index.html             # Control plane UI
├── nginx/
│   └── default.conf           # Reverse proxy config
├── sandbox/
│   └── Dockerfile             # Alpine isolated container
├── docker-compose.yml         # Multi-container orchestration
├── setup.sh                   # Auto-deployment script
└── README.md
```

## Development

```bash
# Run API standalone (without Docker)
cd api
npm install
npm start

# API will be on port 8080
```

## Security Notes

- JWT tokens expire after 1 hour
- Rate limiting: 100 requests/minute
- All deploy actions are logged to `./logs/deploy.log`
- Bcrypt password hashing (cost factor 10)

## License

MIT License - One2lvOS Project

---

**Lumenis_0x73 Node - Secured**