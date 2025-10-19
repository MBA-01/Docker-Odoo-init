# Modular Docker-Based Odoo Development Environment

A scalable, production-ready Docker setup for managing multiple Odoo projects with different versions (16, 17, 18, 19) on Ubuntu 22.04.

## 🎯 Features

- ✅ **Multi-Version Support**: Run Odoo 16, 17, 18, 19 simultaneously
- ✅ **Full Isolation**: Each project has dedicated PostgreSQL, Redis, Mailhog containers
- ✅ **Alpine-Based**: Minimal image sizes (~200MB vs ~2GB for Debian-based)
- ✅ **Live Development**: Source code changes reflect immediately
- ✅ **Shared Modules**: `common-addons/` directory for reusable modules
- ✅ **CI/CD Ready**: GitHub Actions workflow included
- ✅ **Security First**: Environment-based secrets, no hardcoded passwords
- ✅ **IDE Support**: Works with PyCharm, VS Code, Cursor
- ✅ **Testing Tools**: Integrated linting, formatting, unit testing

## 📋 Prerequisites

Before starting, ensure you have:

- **Ubuntu 22.04** (other Linux distros work with minor adjustments)
- **Docker** 20.10+ and **Docker Compose** 2.0+
- **Git** (for version control)
- At least **4GB RAM** (8GB+ recommended for multiple projects)
- At least **20GB free disk space**

## 🚀 Quick Start Installation (Ubuntu 22.04)

### Step 1: Verify Docker Installation

```bash
# Check Docker is installed and running
docker --version
docker compose version

# If Docker is not installed, install it:
# curl -fsSL https://get.docker.com -o get-docker.sh
# sudo sh get-docker.sh
# sudo usermod -aG docker $USER
# newgrp docker  # Or logout and login again
```

### Step 2: Clone or Download This Repository

```bash
# If you have this repository in Git:
cd /path/to/your/workspace
git clone <your-repo-url> odoo-dev
cd odoo-dev

# Or if you're already in this directory:
cd /path/to/docker-templ
```

### Step 3: Build Base Docker Images

**CRITICAL**: Build base images first before creating projects!

```bash
# Navigate to docker-base directory
cd docker-base

# Build Python 3.10 base image (for Odoo 16)
docker build -t odoo-base:py3.10 --build-arg PYTHON_VERSION=3.10 -f Dockerfile.base .

# Build Python 3.12 base image (for Odoo 17, 18, 19)
docker build -t odoo-base:py3.12 --build-arg PYTHON_VERSION=3.12 -f Dockerfile.base .

# Verify images were created
docker images | grep odoo-base
```

**Expected output:**
```
odoo-base    py3.12    <image-id>    X minutes ago    XXX MB
odoo-base    py3.10    <image-id>    X minutes ago    XXX MB
```

**Troubleshooting:**
- If build fails with network errors, try again (Alpine package servers may timeout)
- If build fails with "permission denied", ensure you're in `docker` group
- Build time: ~10-15 minutes per image (depending on internet speed)

### Step 4: Configure Your First Project (Odoo 17 Example)

```bash
# Navigate to example project
cd ../odoo17-example

# Copy environment template
cp .env.example .env

# Edit environment variables (CRITICAL: Change passwords!)
nano .env
```

**Required changes in `.env`:**
```env
# Change these passwords (use strong passwords!)
ADMIN_PASSWORD=your_strong_admin_password_here
POSTGRES_PASSWORD=your_strong_db_password_here

# Optional: Adjust ports if needed (defaults are fine for first project)
HOST_PORT_ODOO=8070
HOST_PORT_DB=5433
```

**Generate secure passwords:**
```bash
# Generate random password
openssl rand -base64 32
```

### Step 5: Build and Start Your First Project

```bash
# Build project-specific image (includes Odoo 17 source)
docker compose build

# Start all services (PostgreSQL, Redis, Mailhog, Odoo)
docker compose up -d

# Check container status
docker compose ps
```

**Expected output:**
```
NAME                         STATUS          PORTS
odoo17-example-db            Up (healthy)    0.0.0.0:5433->5432/tcp
odoo17-example-odoo          Up              0.0.0.0:8070->8069/tcp, 0.0.0.0:8073->8072/tcp
odoo17-example-redis         Up              6379/tcp
odoo17-example-mailhog       Up              0.0.0.0:8026->8025/tcp, 0.0.0.0:1026->1025/tcp
```

### Step 6: Access Odoo

Open your web browser and navigate to:

```
http://localhost:8070
```

**First-time setup:**
1. You'll see the database creation screen
2. Fill in:
   - **Master Password**: The `ADMIN_PASSWORD` from your `.env` file
   - **Database Name**: `odoo` (or any name you prefer)
   - **Email**: Your email address
   - **Password**: Your Odoo user password (different from master password!)
   - **Language**: Select your language
   - **Country**: Select your country
3. Click "Create Database"
4. Wait 2-3 minutes for initial setup
5. Welcome to Odoo!

**Access other services:**
- **Mailhog** (email testing): http://localhost:8026
- **PostgreSQL**: `localhost:5433` (use tool like pgAdmin or DBeaver)

### Step 7: View Logs and Troubleshoot

```bash
# View all logs
docker compose logs

# Follow Odoo logs in real-time
docker compose logs -f odoo

# Check database logs
docker compose logs db

# Check container resource usage
docker stats
```

**Common issues:**

| Problem | Solution |
|---------|----------|
| "Port already in use" | Change `HOST_PORT_ODOO` in `.env` to different port (e.g., 8071, 8072) |
| "Database connection failed" | Wait for database health check to pass (`docker compose ps` shows "healthy") |
| "Cannot connect to localhost:8070" | Check if containers are running (`docker compose ps`), check firewall |
| "Build failed: base image not found" | Build base images first (Step 3) |

### Step 8 (Optional): Set Up Second Project (Odoo 16)

```bash
# Navigate to Odoo 16 project
cd ../odoo16-example

# Copy and configure environment
cp .env.example .env
nano .env
# IMPORTANT: Change passwords AND ports (to avoid conflicts with odoo17-example)

# Build and start
docker compose build
docker compose up -d

# Access at http://localhost:8069 (different port than Odoo 17)
```

**Now you can run both Odoo 16 and Odoo 17 simultaneously!**

## 📁 Directory Structure

```
odoo-dev/
├── docker-base/                    # Shared base templates
│   ├── Dockerfile.base             # Reusable Alpine + Python + Odoo deps
│   └── requirements-dev.txt        # Optional dev tools (linting, testing)
│
├── common-addons/                  # Shared modules across all projects
│   └── (place reusable modules here)
│
├── odoo16-example/                 # Example: Odoo 16 project
│   ├── .env.example                # Environment template
│   ├── .env                        # Actual config (not committed to git)
│   ├── docker-compose.yml          # Service orchestration
│   ├── Dockerfile                  # Project-specific build
│   ├── addons/                     # Custom modules (mounted live)
│   ├── config/odoo.conf            # Odoo runtime configuration
│   ├── data/                       # PostgreSQL data (auto-created)
│   └── logs/                       # Odoo logs (auto-created)
│
├── odoo17-example/                 # Example: Odoo 17 project
│   └── (same structure as odoo16-example)
│
├── .github/workflows/
│   └── odoo-ci.yml                 # CI/CD pipeline
│
├── .gitignore                      # Prevents committing sensitive files
├── SECURITY.md                     # Security best practices
└── README.md                       # This file
```

## 🔧 Daily Development Workflow

### Starting Development

```bash
# Navigate to your project
cd odoo17-example

# Start all services
docker compose up -d

# Follow logs (Ctrl+C to stop following, containers keep running)
docker compose logs -f odoo
```

### Making Code Changes

1. **Add custom modules:**
   ```bash
   # Create new module in addons directory
   mkdir -p addons/my_custom_module

   # Add module files (__manifest__.py, __init__.py, etc.)
   # Changes reflect immediately if dev mode is enabled
   ```

2. **Install module:**
   ```bash
   # Via Odoo UI: Apps > Update Apps List > Search > Install

   # Or via command line:
   docker compose exec odoo /opt/odoo/odoo-server/odoo-bin \
     -c /etc/odoo/odoo.conf \
     -d odoo \
     -i my_custom_module \
     --stop-after-init

   # Restart Odoo after command-line installation
   docker compose restart odoo
   ```

3. **Update module after changes:**
   ```bash
   docker compose exec odoo /opt/odoo/odoo-server/odoo-bin \
     -c /etc/odoo/odoo.conf \
     -d odoo \
     -u my_custom_module \
     --stop-after-init

   docker compose restart odoo
   ```

### Debugging

```bash
# Enter Odoo container shell
docker compose exec odoo /bin/bash

# Inside container: Access Odoo shell
/opt/odoo/odoo-server/odoo-bin shell -c /etc/odoo/odoo.conf -d odoo

# Python debugging in your module code:
# Add: import ipdb; ipdb.set_trace()
# (requires ipdb installed in Dockerfile)
```

### Stopping Development

```bash
# Stop all services (data persists)
docker compose down

# Stop and remove all volumes (DESTROYS ALL DATA!)
docker compose down -v
```

## 🧪 Testing & Quality Assurance

### Running Linters

```bash
# If you installed dev tools (uncommented in Dockerfile):
docker compose exec odoo black --check /mnt/extra-addons
docker compose exec odoo flake8 /mnt/extra-addons --max-line-length=100
docker compose exec odoo pylint /mnt/extra-addons
```

### Running Unit Tests

```bash
# Test specific module
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin \
  -c /etc/odoo/odoo.conf \
  -d odoo \
  -i my_custom_module \
  --test-enable \
  --stop-after-init \
  --log-level=test

# Test all custom modules
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin \
  -c /etc/odoo/odoo.conf \
  -d odoo \
  --test-enable \
  --stop-after-init
```

## 💾 Database Management

### Backup Database

```bash
# Create backup
docker compose exec db pg_dump -U odoo odoo | gzip > backup_$(date +%Y%m%d).sql.gz

# Verify backup was created
ls -lh backup_*.sql.gz
```

### Restore Database

```bash
# Stop Odoo (keeps database running)
docker compose stop odoo

# Drop existing database (CAREFUL!)
docker compose exec db psql -U odoo -c "DROP DATABASE odoo;"

# Create new database
docker compose exec db psql -U odoo -c "CREATE DATABASE odoo;"

# Restore from backup
gunzip -c backup_20240101.sql.gz | docker compose exec -T db psql -U odoo -d odoo

# Restart Odoo
docker compose start odoo
```

### List All Databases

```bash
docker compose exec db psql -U odoo -l
```

## 🆕 Creating New Projects

### Option 1: Clone Existing Project

```bash
# Copy entire project directory
cp -r odoo17-example odoo18-myproject

# Navigate to new project
cd odoo18-myproject

# Update configuration
nano .env
```

**Required changes in `.env`:**
```env
PROJECT_NAME=odoo18-myproject     # MUST be unique
ODOO_VERSION=18.0                  # Change Odoo version
PYTHON_VERSION=3.12                # Odoo 18 uses Python 3.12
POSTGRES_VERSION=16                # Or 17, 18

# CRITICAL: Use different ports than other projects
HOST_PORT_ODOO=8071               # Was 8070 in odoo17-example
HOST_PORT_LONGPOLLING=8074
HOST_PORT_DB=5434                 # Was 5433
HOST_PORT_MAILHOG_WEB=8027
HOST_PORT_MAILHOG_SMTP=1027

# New passwords
ADMIN_PASSWORD=new_unique_password
POSTGRES_PASSWORD=new_unique_db_password
```

**Build and start:**
```bash
docker compose build
docker compose up -d
```

### Option 2: Create from Scratch

```bash
# Create project directory
mkdir odoo18-myproject
cd odoo18-myproject

# Create subdirectories
mkdir -p addons config data logs

# Copy files from existing project
cp ../odoo17-example/.env.example .
cp ../odoo17-example/docker-compose.yml .
cp ../odoo17-example/Dockerfile .
cp ../odoo17-example/config/odoo.conf config/

# Configure (see Option 1 for required changes)
cp .env.example .env
nano .env

# Build and start
docker compose build
docker compose up -d
```

## 🔐 Security Best Practices

**Before deploying to production, read [SECURITY.md](SECURITY.md) carefully!**

Key security checklist:
- ✅ Change all passwords in `.env` files
- ✅ Never commit `.env` files to version control
- ✅ Set `list_db = False` in production `odoo.conf`
- ✅ Use strong passwords (16+ characters, mixed case, numbers, symbols)
- ✅ Enable SSL/TLS with reverse proxy (Nginx/Traefik)
- ✅ Regular database backups
- ✅ Keep Docker images updated

## 🛠 IDE Integration

### PyCharm (Community Edition)

1. **Open project:**
   - File → Open → Select `odoo-dev/odoo17-example/addons`

2. **Configure Python interpreter:**
   - PyCharm Community doesn't support Docker interpreter directly
   - For code completion: Install Python 3.12 locally (doesn't need to match container exactly)
   - Code runs in Docker, local Python is just for IDE features

3. **Run/Debug:**
   - Use terminal commands (docker compose) for actual execution
   - Or configure remote debugging (advanced)

### VS Code / Cursor

1. **Install Docker extension:**
   - Install "Docker" extension by Microsoft

2. **Attach to container:**
   - Docker sidebar → Right-click running container → "Attach Visual Studio Code"
   - Or use Remote-Containers extension

3. **Configure Python interpreter:**
   - Select interpreter inside container: `/usr/local/bin/python`

4. **(Optional) DevContainer:**
   ```bash
   # Create .devcontainer/devcontainer.json in project root
   # (Template available on request)
   ```

## 📊 Monitoring & Maintenance

### Check Container Health

```bash
# View container status
docker compose ps

# Check resource usage
docker stats

# View logs
docker compose logs --tail=50 odoo
```

### Update Odoo to Latest Patch Version

```bash
# Enter Odoo container
docker compose exec odoo /bin/bash

# Update Odoo source code
cd /opt/odoo/odoo-server
git pull

# Exit and restart
exit
docker compose restart odoo
```

### Rebuild After Major Changes

```bash
# Rebuild without cache (forces fresh build)
docker compose build --no-cache

# Restart services
docker compose down
docker compose up -d
```

### Clean Up Unused Resources

```bash
# Remove stopped containers
docker container prune

# Remove unused images
docker image prune -a

# Remove unused volumes (CAREFUL: destroys data!)
docker volume prune

# Remove everything unused (VERY CAREFUL!)
docker system prune -a --volumes
```

## 🐛 Troubleshooting

### Container Won't Start

```bash
# Check logs for errors
docker compose logs odoo
docker compose logs db

# Check port conflicts
sudo netstat -tlnp | grep 8069

# Restart Docker service
sudo systemctl restart docker
```

### Database Connection Issues

```bash
# Verify database is healthy
docker compose ps db

# Check database connectivity
docker compose exec db psql -U odoo -d odoo -c "SELECT 1;"

# Reset database password (if forgotten)
docker compose exec db psql -U odoo -c "ALTER USER odoo WITH PASSWORD 'new_password';"
# Then update .env and restart
```

### Out of Disk Space

```bash
# Check Docker disk usage
docker system df

# Clean up (see "Clean Up Unused Resources" above)
docker system prune -a --volumes

# Check project-specific volumes
docker volume ls
docker volume rm <volume_name>  # If unused
```

### Module Not Loading

```bash
# Update module list
docker compose restart odoo
# Then in Odoo UI: Apps → Update Apps List

# Check addons path
docker compose exec odoo cat /etc/odoo/odoo.conf | grep addons_path

# Verify module structure
docker compose exec odoo ls -la /mnt/extra-addons/my_module
# Should have: __init__.py, __manifest__.py
```

## 📖 Additional Resources

- **Odoo Documentation**: https://www.odoo.com/documentation/
- **Docker Documentation**: https://docs.docker.com/
- **PostgreSQL Documentation**: https://www.postgresql.org/docs/
- **Alpine Linux Packages**: https://pkgs.alpinelinux.org/

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and linting
5. Submit a pull request

## 📜 License

This project is licensed under the MIT License. See LICENSE file for details.

## 🆘 Support

For issues and questions:
- Check [Troubleshooting](#-troubleshooting) section above
- Review [SECURITY.md](SECURITY.md) for security-related questions
- Create an issue on GitHub (if repository is on GitHub)
- Contact: your-email@example.com

---

**Made with ❤️ for Odoo developers using Docker on Ubuntu 22.04**
