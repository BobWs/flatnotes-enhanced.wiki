# 🚀 Getting Started & Installation

Flatnotes-Enhanced can be deployed in two ways: **Docker** (recommended, easiest) or **manual installation** (for developers). This guide covers both options.

> **Note**: This is a community fork with **limited support**. For issues with the original Flatnotes, refer to the [original Flatnotes documentation](https://github.com/Dullage/flatnotes).

---

## Prerequisites

### For Docker (Recommended)
- Docker installed on your system
- Supports `linux/amd64` and `linux/arm64` (Raspberry Pi, Apple Silicon)
- About 500MB disk space for the image

### For Manual Installation
- **Python 3.11+**
- **Node.js 20+**
- Familiarity with command line
- About 2GB disk space

---

## 🐳 Quick Start with Docker (Easiest)

### Using Pre-built Image

The easiest way—pull the pre-built image from Docker Hub:

```bash
docker run -d \
  --name flatnotes-enhanced \
  -p 8080:8080 \
  -v ./data:/data \
  -e "FLATNOTES_AUTH_TYPE=password" \
  -e "FLATNOTES_USERNAME=user" \
  -e "FLATNOTES_PASSWORD=changeMe!" \
  dockerbobw/flatnotes-enhanced:latest
```

Then open your browser to: **http://localhost:8080**

**What this does:**
- `-p 8080:8080` - Exposes Flatnotes on port 8080
- `-v ./data:/data` - Stores all notes and settings in `./data` folder
- `-e` - Sets environment variables (username, password, auth type)

### Building Your Own Image

Prefer to build the image yourself?

```bash
# Clone the repository
git clone https://github.com/BobWs/flatnotes-enhanced.git
cd flatnotes-enhanced

# Build the image
docker build -t flatnotes-enhanced:latest .

# Run the container
docker run -d \
  --name flatnotes-enhanced \
  -p 8080:8080 \
  -v ./data:/data \
  -e "FLATNOTES_AUTH_TYPE=password" \
  -e "FLATNOTES_USERNAME=user" \
  -e "FLATNOTES_PASSWORD=changeMe!" \
  flatnotes-enhanced:latest
```

---

## 📦 Manual Installation

For developers or specific deployment needs.

### Step 1: Clone the Repository

```bash
git clone https://github.com/BobWs/flatnotes-enhanced.git
cd flatnotes-enhanced
```

### Step 2: Install Backend Dependencies

```bash
# Install pipenv if you don't have it
pip install pipenv

# Install Python dependencies
pipenv install
```

### Step 3: Install Frontend Dependencies

```bash
# Install Node.js dependencies
npm ci
```

### Step 4: Build the Frontend

```bash
npm run build
```

This creates optimized frontend files in `client/dist/`.

### Step 5: Run the Server

```bash
# Option 1: Using pipenv
pipenv run uvicorn server.main:app --host 0.0.0.0 --port 8080

# Option 2: Using Python directly (if dependencies installed globally)
python -m uvicorn server.main:app --host 0.0.0.0 --port 8080
```

The server starts on: **http://localhost:8080**

---

## 🌍 Environment Variables

Configure Flatnotes-Enhanced behavior with environment variables.

### Essential Variables

| Variable | Default | Description | Example |
|----------|---------|-------------|---------|
| `FLATNOTES_AUTH_TYPE` | `password` | Authentication method | `none`, `read_only`, `password`, `totp` |
| `FLATNOTES_USERNAME` | (required) | Login username | `user` |
| `FLATNOTES_PASSWORD` | (required) | Login password | `changeMe!` |
| `FLATNOTES_SECRET_KEY` | (required) | JWT token secret | `openssl rand -hex 32` |

### Optional Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `FLATNOTES_PATH` | `/data` | Where to store notes on disk |
| `FLATNOTES_HOST` | `0.0.0.0` | Server bind address |
| `FLATNOTES_PORT` | `8080` | Server port |
| `ENABLE_DATABASE` | `true` | Enable SQLite database for settings |
| `DATABASE_PATH` | `/data/.flatnotes/flatnotes.db` | SQLite database location |
| `LOGLEVEL` | `INFO` | Logging level: `DEBUG`, `INFO`, `WARNING`, `ERROR` |

### Authentication Types

**`none`** - No authentication. Anyone can access.
```bash
FLATNOTES_AUTH_TYPE=none
```

**`read_only`** - View-only access. Cannot create/edit notes.
```bash
FLATNOTES_AUTH_TYPE=read_only
FLATNOTES_USERNAME=user
FLATNOTES_PASSWORD=password
```

**`password`** - Standard username/password login (default).
```bash
FLATNOTES_AUTH_TYPE=password
FLATNOTES_USERNAME=user
FLATNOTES_PASSWORD=changeMe!
FLATNOTES_SECRET_KEY=your-secret-key-here
```

**`totp`** - Two-factor authentication with authenticator app (e.g., Google Authenticator).
```bash
FLATNOTES_AUTH_TYPE=totp
FLATNOTES_USERNAME=user
FLATNOTES_PASSWORD=password
FLATNOTES_SECRET_KEY=your-secret-key-here
FLATNOTES_TOTP_KEY=your-totp-key-here
```

Generate secure keys:
```bash
# Secret key
openssl rand -hex 32

# TOTP key
openssl rand -base64 32
```

---

## 🐳 Docker Compose Setup

Running Flatnotes-Enhanced with `docker-compose` for persistent configuration.

### Basic Configuration

Create a `docker-compose.yml` file:

```yaml
version: '3.8'

services:
  flatnotes:
    image: dockerbobw/flatnotes-enhanced:latest
    container_name: flatnotes-enhanced
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./data:/data
    environment:
      FLATNOTES_AUTH_TYPE: password
      FLATNOTES_USERNAME: user
      FLATNOTES_PASSWORD: changeMe!
      FLATNOTES_SECRET_KEY: your-secret-key-here
      ENABLE_DATABASE: "true"
```

Start the service:

```bash
docker-compose up -d
```

Stop the service:

```bash
docker-compose down
```

View logs:

```bash
docker-compose logs -f flatnotes
```

---

## Accessing Flatnotes-Enhanced

### Initial Login

1. Open **http://localhost:8080** (or your configured URL)
2. Enter the username and password from your environment variables
3. You're in! Create your first note.

### First Time Setup Tips

1. **Settings → Preferences** - Add your display name and avatar
2. **Settings → Callouts** - Customize callout types (optional)
3. **Settings → Appearance** - Configure header and highlight colors (optional)
4. Create a **_templates** folder for reusable note templates
5. Start organizing with **Folders** and **Tags**

---

## Data Persistence

Your notes are stored in the `/data` volume:

```
/data/
├── notes/                    # Your markdown notes
├── .flatnotes/
│   ├── flatnotes.db         # SQLite database (settings, metadata)
│   └── *.meta.json          # Note metadata (creation/modified dates)
└── attachments/             # File attachments (PDFs, documents, etc.)
```

**Docker**: Volume is mapped to `./data` on your host machine  
**Manual**: Volume is at `/data` (or `FLATNOTES_PATH` environment variable)

---

## 🔒 Security Recommendations

### Change Default Credentials

**Never use default usernames/passwords in production!**

```bash
FLATNOTES_USERNAME=your_secure_username
FLATNOTES_PASSWORD=your_strong_password_here
```

### Use HTTPS in Production

If exposing Flatnotes-Enhanced to the internet, use **HTTPS** via a reverse proxy:

- **Nginx** - Popular, free
- **Caddy** - Simple, auto-HTTPS
- **Nginx Proxy Manager** - GUI-based setup

### Enable Two-Factor Authentication (TOTP)

For enhanced security, use TOTP (two-factor):

```bash
FLATNOTES_AUTH_TYPE=totp
FLATNOTES_TOTP_KEY=generated-totp-key
```

Users scan a QR code with their authenticator app on login.

### Keep Backups

Regularly backup your `/data` volume:

```bash
# Backup
docker cp flatnotes-enhanced:/data ./backup-$(date +%Y%m%d)

# Restore
docker cp ./backup-20240101 flatnotes-enhanced:/data
```

---

## Reverse Proxy Setup (Optional)

To run Flatnotes-Enhanced behind a reverse proxy (e.g., behind Nginx).

### Nginx Example

```nginx
server {
    server_name notes.example.com;
    
    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Authorization $http_authorization;
    }
}
```

### Caddy Example

```caddy
notes.example.com {
    reverse_proxy localhost:8080
}
```

---

## Troubleshooting

### Container Won't Start

**Check the logs:**

```bash
docker logs flatnotes-enhanced
```

**Common causes:**
- Missing required environment variables (check `FLATNOTES_SECRET_KEY`)
- Port already in use (change `-p 8080:8080` to a different port)
- Volume permissions issue (ensure `/data` folder is writable)

### Can't Connect to http://localhost:8080

**Solution:**
- Check if the container is running: `docker ps`
- Check if port 8080 is in use: `lsof -i :8080` (macOS/Linux)
- Try a different port: `-p 8081:8080` and visit `http://localhost:8081`

### Login Not Working

**Check:**
- Username and password match your environment variables
- `FLATNOTES_SECRET_KEY` is set (required for password auth)
- If using TOTP, the code is correct and within 30-second window

### Notes Not Persisting

**Ensure:**
- Volume is mounted: `-v ./data:/data`
- `/data` folder exists and is writable
- Container is stopped gracefully (not killed)

### Upgrading to a Newer Version

```bash
# Pull the latest image
docker pull dockerbobw/flatnotes-enhanced:latest

# Stop the old container
docker stop flatnotes-enhanced

# Remove the old container
docker rm flatnotes-enhanced

# Run the new version (same docker run command as before)
docker run -d \
  --name flatnotes-enhanced \
  -p 8080:8080 \
  -v ./data:/data \
  -e "FLATNOTES_AUTH_TYPE=password" \
  -e "FLATNOTES_USERNAME=user" \
  -e "FLATNOTES_PASSWORD=changeMe!" \
  dockerbobw/flatnotes-enhanced:latest
```

**Your notes are safe** — they're stored in the `/data` volume and persist across upgrades.

---

## Multi-Instance Setup

Running two separate instances (e.g., work and personal notes) on the same server?

Flatnotes-Enhanced fully supports this. Each instance needs:
- Its own port or domain
- Its own `/data` volume
- Its own `FLATNOTES_SECRET_KEY`
- Its own `FLATNOTES_TOTP_KEY` (if using TOTP)

📖 **[Full multi-instance guide](Multi-Instance-Setup)**

---

## Getting Help

### Common Resources

- **Wiki** - Browse the Flatnotes-Enhanced wiki for feature guides
- **GitHub Issues** - Report bugs or request features
- **Original Flatnotes** - For compatibility questions, see the original project

### Limitations

This is a **community fork** with **limited support**. We do our best, but:
- Support is on a best-effort basis
- For original Flatnotes issues, refer to the original project
- Development resources are limited

---

## Next Steps

1. ✅ Flatnotes-Enhanced is running
2. 📚 Read the wiki pages: [Folders](Folders-&-Organization), [Tags](Tags-System), [Settings](Settings-&-Customization)
3. 🎨 Customize your experience in Settings
4. 📝 Start creating and organizing notes!

---

## See Also

- [Folders & Organization](Folders-&-Organization) - Managing notes
- [Tags System](Tags-System) - Organizing with tags
- [Note Management](Note-Management) - Trash, archive, templates
- [Settings & Customization](Settings-&-Customization) - Appearance and behavior
- [Multi-Instance Setup](Multi-Instance-Setup) - Running multiple instances