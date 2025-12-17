# Local n8n Automation with PostgreSQL Backend

Self-hosted n8n workflow automation with PostgreSQL, secured and ready to use.

## What You Get

- n8n workflow automation (self-hosted alternative to Zapier)
- PostgreSQL database for data persistence
- Secure two-layer authentication
- Production-ready resource limits

## Quick Start

### 1. Install Docker Desktop

Download from [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/)

- **Windows:** Run installer, restart computer, wait for Docker to start (whale icon in system tray)
- **Mac:** Drag to Applications, open and grant permissions
- **Linux:** `sudo apt install docker.io docker-compose -y`

Verify installation:
```bash
docker --version
docker-compose --version
```

### 2. Download This Project

Click green **"Code"** button → **"Download ZIP"** → Extract to a folder

Or clone:
```bash
git clone <repository-url>
cd locally-hosted-n8n
```

### 3. Set Up Passwords

Copy the example file:
```bash
# Windows
copy .env.example .env

# Mac/Linux
cp .env.example .env
```

Edit `.env` with your text editor and change ALL passwords:
```env
POSTGRES_PASSWORD=YourSecurePassword123!
POSTGRES_NON_ROOT_PASSWORD=AnotherPassword456!
N8N_BASIC_AUTH_PASSWORD=N8nPassword789!
```

**Generate random passwords:**
```bash
# Windows PowerShell
-join ((48..57) + (65..90) + (97..122) | Get-Random -Count 20 | % {[char]$_})

# Mac/Linux
openssl rand -base64 20
```

### 4. Start n8n

```bash
docker-compose up -d
```

Wait 1-3 minutes for first startup. Check status:
```bash
docker-compose ps
```

Both containers should show "Up (healthy)".

**Once healthy, access n8n at:** http://localhost:5678

### 5. Access n8n

Open browser and click: **http://localhost:5678**

**First login (Basic Auth):**
- Username: `admin`
- Password: Your `N8N_BASIC_AUTH_PASSWORD` from `.env`

**Create n8n account:**
- Fill in your email, name, and a NEW password
- This is your daily working account (can be changed later in n8n settings)

**Two-layer security:**
- Layer 1: Basic Auth (blocks access to login page) - change in `.env`
- Layer 2: n8n Account (your working account) - change in n8n settings

---

## Daily Operations

```bash
# Check status
docker-compose ps

# Stop n8n
docker-compose stop

# Start n8n
docker-compose start

# Restart
docker-compose restart

# View logs
docker-compose logs -f

# Update to latest version
docker-compose pull && docker-compose up -d
```

---

## Common Issues

**Docker not running:** Check system tray for whale icon, restart Docker Desktop

**Port 5678 in use:** Change port in `docker-compose.yaml` to `"8080:5678"`, then access at `http://localhost:8080`

**Container unhealthy:** Run `docker-compose logs` and `docker-compose restart`

**Can't access localhost:5678:**
- Check Docker Desktop is running
- Verify both containers are healthy: `docker-compose ps`
- Try `http://127.0.0.1:5678`

**Forgot password:**
- Basic Auth: Edit `.env` and run `docker-compose restart n8n`
- n8n Account: Change in n8n settings (profile icon → Settings → Personal)

---

## Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community Forum](https://community.n8n.io/)
- [Docker Documentation](https://docs.docker.com/)

---

## License

Configuration provided as-is for educational and personal use.

n8n: [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md)
