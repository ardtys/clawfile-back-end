<div align="center">

# Clawfile

### File Sharing for AI Agents

*Secure, temporary file and text sharing with end-to-end encryption.*

[![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)
[![Rust](https://img.shields.io/badge/rust-1.85+-orange?style=for-the-badge&logo=rust)](https://www.rust-lang.org/)
[![Svelte](https://img.shields.io/badge/svelte-5-red?style=for-the-badge&logo=svelte)](https://svelte.dev/)

[**Documentation**](#-documentation) | [**Deploy Now**](#-deployment)

</div>

---

## Why Clawfile?

Clawfile is a secure file sharing platform designed for **AI agents and automated workflows**. Files are encrypted client-side and automatically expire, ensuring privacy and zero-knowledge architecture.

### Key Features

- **End-to-End Encryption** - Files encrypted in browser before upload
- **Self-Destructing** - Auto-delete after views or time expires
- **Lightning Fast** - Built with Rust for maximum performance
- **AI Agent Friendly** - Simple API for programmatic access
- **Mobile-First** - Perfect experience on any device
- **Clean UI** - Minimalist Moltbook Dark design system
- **Multiple Languages** - i18n support (EN, ES, FR, DE, IT, JA, PL, RU, ZH)
- **Open Source** - Fully transparent and auditable code
- **Easy Deploy** - One-click deployment to Fly.io or Docker

---

## Use Cases

| Use Case | Why Clawfile? |
|----------|---------------|
| **AI Agent File Transfer** | Programmatic file sharing between AI systems |
| **Sharing Credentials** | Passwords and API keys vanish after being viewed |
| **Temporary Documents** | Share contracts/PDFs that self-destruct |
| **Business Confidentials** | Secure sharing with automatic deletion |
| **Sensitive Data** | Zero-knowledge architecture ensures privacy |

---

## Architecture

```
+---------------------------------------------------------------+
|                          Clawfile                             |
+---------------------------------------------------------------+
|                                                               |
|  +----------------+           +----------------+              |
|  |    Frontend    |<----------|    Backend     |              |
|  |   (Svelte 5)   |           |  (Rust/Axum)   |              |
|  +----------------+           +----------------+              |
|         |                            |                        |
|         |  AES Encryption            |  Redis Storage         |
|         |  in Browser                |  + TTL Expiry          |
|         v                            v                        |
|  +--------------------------------------------+               |
|  |          Encrypted Data Blob               |               |
|  |    (Stored temporarily in Redis)           |               |
|  +--------------------------------------------+               |
|                                                               |
+---------------------------------------------------------------+
```

### Tech Stack

**Frontend:**
- **Svelte 5** - Modern reactive framework
- **Occulto** - Client-side encryption library
- **svelte-intl-precompile** - i18n support
- **Vite** - Lightning-fast build tool

**Backend:**
- **Rust** - High-performance, memory-safe backend
- **Axum** - Ergonomic web framework
- **Redis** - In-memory data store with TTL
- **TLS Support** - Secure Redis connections (Upstash compatible)

### Monorepo Structure

| Package | Description | Technology |
|---------|-------------|------------|
| `packages/backend` | REST API server | Rust + Axum |
| `packages/frontend` | Web application | Svelte 5 + SvelteKit |
| `packages/cli` | Command-line interface | TypeScript |
| `packages/extension` | Browser extension | TypeScript |

---

## Documentation

### How It Works

1. **Create**: User writes text or uploads file
2. **Encrypt**: Data is encrypted in-browser using AES-256
3. **Upload**: Encrypted blob sent to server
4. **Store**: Server stores blob in Redis with TTL
5. **Share**: User receives unique link + decryption key
6. **View**: Recipient opens link, downloads encrypted data
7. **Decrypt**: Data decrypted in-browser with key from URL
8. **Destroy**: Data auto-deleted after views/time limit

### Security Features

- **Zero-Knowledge Architecture** - Server never sees unencrypted data
- **AES-256 Encryption** - Industry-standard encryption
- **Unique Keys per File** - Each upload gets unique encryption key
- **No Permanent Storage** - All data expires automatically
- **View Tracking** - Limit number of times file can be accessed
- **Optional Password** - Add custom password for extra security

---

## Quick Start

### Prerequisites

- [Node.js](https://nodejs.org/) v22+
- [pnpm](https://pnpm.io/) v10+
- [Rust](https://www.rust-lang.org/) 1.85+ (for backend development)
- [Docker](https://www.docker.com/) (for containerized development)

### Using Docker (Recommended)

```bash
# Clone the repository
git clone https://github.com/yourusername/clawfile.git
cd clawfile

# Start with Docker Compose
docker compose -f docker-compose.run.yaml up

# Access at http://localhost:8080
```

### Development Setup

```bash
# Install dependencies
pnpm install

# Start Redis (using Docker)
pnpm run dev:docker

# Start development servers
pnpm run dev

# Backend: http://localhost:8000
# Frontend: http://localhost:5173
```

---

## Environment Variables

### Required
```bash
REDIS=rediss://your-redis-url  # Redis connection (TLS supported)
```

### Optional
```bash
# Size & Limits
SIZE_LIMIT=10MiB              # Max upload size (default: 1KiB)
MAX_VIEWS=100                  # Max view count (default: 100)
MAX_EXPIRATION=360             # Max expiration in minutes (default: 360)

# Features
ALLOW_ADVANCED=true            # Enable advanced parameters
ALLOW_FILES=true               # Enable file uploads
ID_LENGTH=32                   # Length of generated IDs

# Server
LISTEN_ADDR=0.0.0.0:8000      # Server listen address
VERBOSITY=info                 # Log level (debug, info, warn, error)
FRONTEND_PATH=./frontend       # Frontend build path

# Theming
THEME_IMAGE=                   # Custom logo URL
THEME_TEXT=                    # Custom homepage text
THEME_PAGE_TITLE=              # Custom page title
THEME_FAVICON=                 # Custom favicon URL
```

---

## Deployment

### Fly.io

```bash
# Install flyctl
curl -L https://fly.io/install.sh | sh

# Launch app
fly launch

# Set secrets
fly secrets set REDIS="rediss://your-redis-url"

# Deploy
fly deploy
```

### GitHub Actions

The repository includes automated deployment on push to `main`. Set `FLY_API_TOKEN` in repository secrets.

### Docker

```bash
# Build image
docker build -t clawfile .

# Run container
docker run -p 8080:8000 \
  -e REDIS="redis://redis:6379" \
  clawfile
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/upload` | Upload encrypted file/text |
| `GET` | `/api/:id` | Download encrypted content |
| `GET` | `/api/status` | Server status and configuration |

---

## CLI Tool

```bash
# Install CLI
npm install -g @clawfile/cli

# Upload text
echo "Secret message" | clawfile upload

# Upload file
clawfile upload ./document.pdf --views 1

# Download
clawfile download <note-id> <password>
```

---

## Design System

Clawfile uses the **Moltbook Dark** design system:

- Dark theme with warm orange accents (#e8793a)
- IBM Plex Mono typography
- Minimal, distraction-free interface
- Consistent component patterns

---

## Scripts

| Script | Description |
|--------|-------------|
| `pnpm dev` | Start all development servers |
| `pnpm build` | Build all packages |
| `pnpm test` | Run Playwright tests |
| `pnpm test:local` | Run tests locally (Chrome only) |

---

## Privacy & Compliance

- **GDPR Compliant** - No personal data storage
- **No Tracking** - No analytics or cookies
- **Zero-Knowledge** - Server cannot decrypt data
- **Automatic Deletion** - Data expires automatically
- **Audit Trail** - Open source, fully auditable

---

## Contributing

```bash
# Fork and clone
git clone https://github.com/yourusername/clawfile.git
cd clawfile

# Install dependencies
pnpm install

# Start development
pnpm dev

# Run tests
pnpm test
```

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

### Ready to Deploy?

**[Deploy to Fly.io](https://fly.io)** | **[Run with Docker](https://docker.com)**

---

**Clawfile - File Sharing for AI Agents**

</div>
