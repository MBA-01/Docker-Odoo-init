# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This repository contains a **modular, scalable Docker-based development environment** for managing multiple Odoo projects. It enables simultaneous development on different Odoo versions (16, 17, 18, 19) with isolated databases, Python environments, and PostgreSQL versions.

## Architecture Overview

### Multi-Project Structure

```
odoo-dev/
├── docker-base/                    # Shared base templates
│   ├── Dockerfile.base             # Reusable Alpine + Python + Odoo deps
│   └── requirements-dev.txt        # Optional dev tools (linting, testing)
│
├── common-addons/                  # Shared modules across all projects
│
└── [project-name]/                 # Individual project (e.g., odoo17-crm)
    ├── .env                        # Project configuration (versions, ports, passwords)
    ├── docker-compose.yml          # Multi-container orchestration
    ├── Dockerfile                  # Project-specific build (extends base)
    ├── addons/                     # Project-specific Odoo modules (mounted live)
    ├── config/odoo.conf            # Odoo runtime configuration
    ├── data/                       # PostgreSQL data (auto-created volume)
    └── logs/                       # Odoo logs (auto-created)
```

### Key Design Principles

1. **Base Image Reuse**: `docker-base/Dockerfile.base` creates versioned base images (`odoo-base:py3.10`, `odoo-base:py3.12`) that all projects extend
2. **Full Isolation**: Each project has its own PostgreSQL, Redis, Mailhog, and Odoo containers
3. **Live Development**: `addons/` directories are volume-mounted for immediate code reflection
4. **Dual Addon Paths**: Projects can use both project-specific (`addons/`) and shared (`common-addons/`) modules
5. **Alpine Everything**: All images based on Alpine Linux for minimal size
6. **Environment-Driven**: `.env` files control Python/Odoo/PostgreSQL versions and port mappings per project

### Container Architecture Per Project

Each project runs 4 services (defined in `docker-compose.yml`):
- **db**: PostgreSQL (versioned, e.g., `postgres:16-alpine`)
- **redis**: Optional caching layer (`redis:7-alpine`)
- **mailhog**: Email capture for testing (SMTP + web UI)
- **odoo**: Main application (built from project Dockerfile, extends base image)

### Version Compatibility Matrix

| Odoo Version | Python Version | PostgreSQL Version |
|--------------|----------------|-------------------|
| 16.0         | 3.10           | 16, 17, 18        |
| 17.0+        | 3.12           | 16, 17, 18        |
| 18.0         | 3.12           | 16, 17, 18        |
| 19.0         | 3.12           | 16, 17, 18        |

## Essential Commands

### Initial Setup (One-Time)

```bash
# Build base images for different Python versions
cd docker-base
docker build -t odoo-base:py3.10 --build-arg PYTHON_VERSION=3.10 -f Dockerfile.base .
docker build -t odoo-base:py3.12 --build-arg PYTHON_VERSION=3.12 -f Dockerfile.base .
```

### Creating a New Project

```bash
# 1. Copy existing project template or create from scratch
cp -r odoo17-example odoo18-newproject
cd odoo18-newproject

# 2. Edit .env file - MUST CHANGE:
#    - PROJECT_NAME (for unique container names)
#    - HOST_PORT_ODOO, HOST_PORT_DB (avoid conflicts)
#    - ODOO_VERSION, PYTHON_VERSION, POSTGRES_VERSION
#    - ADMIN_PASSWORD, POSTGRES_PASSWORD
nano .env

# 3. Ensure matching base image exists
cd ../docker-base
docker build -t odoo-base:py3.12 --build-arg PYTHON_VERSION=3.12 -f Dockerfile.base .

# 4. Build and start project
cd ../odoo18-newproject
docker compose build
docker compose up -d
```

### Daily Development Workflow

```bash
# Start project
docker compose up -d

# View logs (follow mode)
docker compose logs -f odoo

# Restart Odoo after code changes (if needed)
docker compose restart odoo

# Stop project
docker compose down

# Rebuild after Dockerfile/requirements changes
docker compose build --no-cache
docker compose up -d

# Access Odoo shell for debugging
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin shell -c /etc/odoo/odoo.conf -d [database_name]

# Run Odoo with specific database
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin -c /etc/odoo/odoo.conf -d [database_name] --dev=all

# Access PostgreSQL
docker compose exec db psql -U odoo -d odoo
```

### Module Development

```bash
# Install new module (from Odoo UI or CLI)
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin -c /etc/odoo/odoo.conf -d [database] -i [module_name] --stop-after-init

# Update module after changes
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin -c /etc/odoo/odoo.conf -d [database] -u [module_name] --stop-after-init

# Run tests for specific module
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin -c /etc/odoo/odoo.conf -d [database] -i [module_name] --test-enable --stop-after-init --log-level=test
```

### Testing & Quality

```bash
# Run linting (if dev tools installed in Dockerfile)
docker compose exec odoo black --check /mnt/extra-addons
docker compose exec odoo flake8 /mnt/extra-addons --max-line-length=100
docker compose exec odoo pylint /mnt/extra-addons

# Run pytest (if configured)
docker compose exec odoo pytest /mnt/extra-addons

# Format code
docker compose exec odoo black /mnt/extra-addons
docker compose exec odoo isort /mnt/extra-addons
```

### Database Management

```bash
# Backup database
docker compose exec db pg_dump -U odoo odoo | gzip > backup_$(date +%Y%m%d).sql.gz

# Restore database
gunzip -c backup_20240101.sql.gz | docker compose exec -T db psql -U odoo -d odoo

# List databases
docker compose exec db psql -U odoo -l

# Drop database (careful!)
docker compose exec db psql -U odoo -c "DROP DATABASE [database_name];"
```

### Troubleshooting

```bash
# View all container status
docker compose ps

# Check container resource usage
docker stats

# Inspect specific service logs
docker compose logs db
docker compose logs redis

# Enter container shell
docker compose exec odoo /bin/bash

# Remove all containers and volumes (DESTRUCTIVE)
docker compose down -v

# Rebuild base image from scratch
cd docker-base
docker build --no-cache -t odoo-base:py3.12 --build-arg PYTHON_VERSION=3.12 -f Dockerfile.base .
```

## Critical Configuration Files

### `.env` File Structure

Each project MUST have unique values for:
- `PROJECT_NAME` - Prevents container name conflicts
- `HOST_PORT_ODOO`, `HOST_PORT_DB` - Prevents port conflicts
- `ADMIN_PASSWORD` - Never use default passwords
- `POSTGRES_PASSWORD` - Never use default passwords

Environment variables are injected into `odoo.conf` at runtime using `${VARIABLE_NAME}` syntax.

### `odoo.conf` Key Settings

- `addons_path`: Order matters! Odoo searches left-to-right: `/opt/odoo/odoo-server/addons,/mnt/extra-addons,/mnt/common-addons`
- `admin_passwd`: Uses `${ADMIN_PASSWORD}` from `.env` for security
- `db_host = db`: Must match PostgreSQL service name in docker-compose.yml
- `workers = 0`: Single-threaded for development (easier debugging)
- Set `workers = (CPU cores * 2) + 1` for production
- `dev_mode = reload,xml,qweb,werkzeug`: Uncomment for auto-reload during development

### `docker-compose.yml` Dependencies

Services start in order due to `depends_on` with healthchecks:
1. PostgreSQL + Redis start first
2. Wait for `service_healthy` condition
3. Odoo starts only after database is ready

## Port Management

Default port scheme (customize per project via `.env`):
- `8069`: Odoo web interface
- `8072`: Odoo longpolling (WebSocket for chat/notifications)
- `5432`: PostgreSQL
- `8025`: Mailhog web UI
- `1025`: Mailhog SMTP

**For multiple projects, increment ports**: 8070, 8071, 8072, etc. for Odoo; 5433, 5434, etc. for PostgreSQL.

## IDE Integration

### PyCharm Community Edition
- Cannot use Docker interpreter directly (Pro feature)
- Use remote debugging with `pydevd-pycharm`
- Alternative: Develop in mounted `addons/` folder with local Python interpreter for IDE features only

### VS Code / Cursor
- Install Docker extension
- Use "Attach to Container" or configure `.devcontainer/devcontainer.json`
- Python extension will auto-detect interpreter in attached container

## CI/CD Integration

GitHub Actions workflow template provided in `.github/workflows/odoo-ci.yml`:
1. **Lint job**: Runs Black, Flake8, isort
2. **Test job**: Runs Odoo unit tests with PostgreSQL service
3. **Build job**: Builds Docker image (only if tests pass)

## Common Pitfalls

1. **Base image not built**: Projects will fail if `odoo-base:py3.X` doesn't exist. Build base images first.
2. **Port conflicts**: Check if ports are already in use with `netstat -ano | findstr :[PORT]` (Windows) or `lsof -i :[PORT]` (Linux/Mac)
3. **Volume permissions**: On Linux, ensure `data/` folder has correct permissions (user ID 999 for PostgreSQL)
4. **Environment variables not substituted**: Ensure `odoo.conf` uses `${VARIABLE}` syntax and variables are defined in `.env`
5. **Module not found**: Check `addons_path` in `odoo.conf` and verify module is in correct directory
6. **Database already exists**: Drop existing database or use different database name when creating new Odoo instance

## Security Notes

- `.env` files contain sensitive data - add to `.gitignore`
- Change `ADMIN_PASSWORD` and `POSTGRES_PASSWORD` from defaults
- In production: Set `list_db = False` in `odoo.conf`
- All containers run as non-root user `odoo` (UID auto-assigned)
- Use Docker secrets instead of environment variables for production deployments

## Extending the Setup

### Adding New Services

Edit `docker-compose.yml` to add services like:
- **Nginx**: Reverse proxy for multiple projects
- **Elasticsearch**: Full-text search
- **MinIO**: S3-compatible object storage
- **Grafana/Prometheus**: Monitoring

### Adding Development Tools to Base Image

Edit `docker-base/requirements-dev.txt` and uncomment the installation line in project Dockerfile:
```dockerfile
COPY --chown=odoo:odoo ../docker-base/requirements-dev.txt /tmp/
RUN pip install --no-cache-dir -r /tmp/requirements-dev.txt
```

### Sharing Modules Across Projects

Place reusable modules in `common-addons/` directory. They're automatically available to all projects via the `addons_path` configuration in `odoo.conf`.
