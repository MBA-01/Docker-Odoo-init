# Quick Reference Cheat Sheet

Essential commands for daily Odoo Docker development.

## 🚀 Initial Setup (One-Time)

```bash
# Build base images
cd docker-base
docker build -t odoo-base:py3.10 --build-arg PYTHON_VERSION=3.10 -f Dockerfile.base .
docker build -t odoo-base:py3.12 --build-arg PYTHON_VERSION=3.12 -f Dockerfile.base .

# Configure project
cd ../odoo17-example
cp .env.example .env
nano .env  # Change passwords!

# Build and start
docker compose build
docker compose up -d
```

## 🔄 Daily Commands

```bash
# Start project
docker compose up -d

# Stop project
docker compose down

# Restart Odoo only
docker compose restart odoo

# View logs (follow mode)
docker compose logs -f odoo

# View all container status
docker compose ps

# Enter Odoo container shell
docker compose exec odoo /bin/bash
```

## 📦 Module Management

```bash
# Install module
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin \
  -c /etc/odoo/odoo.conf -d odoo -i module_name --stop-after-init
docker compose restart odoo

# Update module
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin \
  -c /etc/odoo/odoo.conf -d odoo -u module_name --stop-after-init
docker compose restart odoo

# Run tests
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin \
  -c /etc/odoo/odoo.conf -d odoo -i module_name \
  --test-enable --stop-after-init --log-level=test
```

## 💾 Database Operations

```bash
# Backup
docker compose exec db pg_dump -U odoo odoo | gzip > backup_$(date +%Y%m%d).sql.gz

# Restore
gunzip -c backup.sql.gz | docker compose exec -T db psql -U odoo -d odoo

# List databases
docker compose exec db psql -U odoo -l

# Drop database
docker compose exec db psql -U odoo -c "DROP DATABASE database_name;"

# Access PostgreSQL shell
docker compose exec db psql -U odoo -d odoo
```

## 🧪 Development & Testing

```bash
# Access Odoo shell
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin \
  shell -c /etc/odoo/odoo.conf -d odoo

# Run linting (if dev tools installed)
docker compose exec odoo black /mnt/extra-addons
docker compose exec odoo flake8 /mnt/extra-addons --max-line-length=100
docker compose exec odoo pylint /mnt/extra-addons

# Watch logs
docker compose logs -f --tail=100 odoo
```

## 🔧 Maintenance

```bash
# Rebuild after code changes
docker compose build --no-cache
docker compose up -d

# Update Odoo source
docker compose exec odoo /bin/bash
cd /opt/odoo/odoo-server && git pull
exit
docker compose restart odoo

# Check resource usage
docker stats

# Clean up unused resources
docker system prune -a
```

## 🆘 Troubleshooting

```bash
# View all logs
docker compose logs

# Check specific service
docker compose logs db
docker compose logs redis

# Restart all services
docker compose restart

# Full reset (destroys data!)
docker compose down -v
docker compose up -d

# Check port usage
sudo netstat -tlnp | grep 8069
```

## 🔐 Security

```bash
# Generate secure password
openssl rand -base64 32

# Set file permissions
chmod 600 .env

# Verify .env not tracked
git status  # Should not show .env
```

## 📊 Useful Info

| Service | Port | URL |
|---------|------|-----|
| Odoo 16 | 8069 | http://localhost:8069 |
| Odoo 17 | 8070 | http://localhost:8070 |
| Mailhog (16) | 8025 | http://localhost:8025 |
| Mailhog (17) | 8026 | http://localhost:8026 |
| PostgreSQL (16) | 5432 | localhost:5432 |
| PostgreSQL (17) | 5433 | localhost:5433 |

## 🎯 Common Workflows

### Create New Module

```bash
# Create module directory
mkdir -p addons/my_module

# Create __init__.py
cat > addons/my_module/__init__.py << 'EOF'
# -*- coding: utf-8 -*-
from . import models
EOF

# Create __manifest__.py
cat > addons/my_module/__manifest__.py << 'EOF'
# -*- coding: utf-8 -*-
{
    'name': 'My Module',
    'version': '17.0.1.0.0',
    'category': 'Custom',
    'summary': 'My custom module',
    'depends': ['base'],
    'data': [],
    'installable': True,
    'application': False,
}
EOF

# Install via Odoo UI or CLI
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin \
  -c /etc/odoo/odoo.conf -d odoo -i my_module --stop-after-init
docker compose restart odoo
```

### Create New Project

```bash
# Copy existing project
cp -r odoo17-example odoo18-newproject
cd odoo18-newproject

# Update .env (change PROJECT_NAME, ports, passwords)
nano .env

# Build and start
docker compose build
docker compose up -d
```

### Switch Between Projects

```bash
# Terminal 1: Odoo 16
cd odoo16-example
docker compose up -d
# Access: http://localhost:8069

# Terminal 2: Odoo 17
cd odoo17-example
docker compose up -d
# Access: http://localhost:8070

# Both run simultaneously!
```

## 💡 Pro Tips

- Always check `docker compose ps` to see container health
- Use `docker compose logs -f odoo` during development
- Keep `.env` files backed up securely (not in git!)
- Regular database backups before major changes
- Use different ports for each project to run simultaneously
- Clear browser cache if UI doesn't update

## 📚 File Locations

```
Inside Odoo container:
- Odoo source:      /opt/odoo/odoo-server/
- Your addons:      /mnt/extra-addons/
- Shared addons:    /mnt/common-addons/
- Configuration:    /etc/odoo/odoo.conf
- Filestore:        /var/lib/odoo/
- Logs:             /var/log/odoo/

On host machine:
- Your addons:      ./addons/
- Shared addons:    ../common-addons/
- Configuration:    ./config/odoo.conf
- PostgreSQL data:  Docker volume (managed)
- Logs:             ./logs/
```

---

**Bookmark this file for quick reference during development!**
