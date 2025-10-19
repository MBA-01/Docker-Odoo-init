# Odoo 16 Example Project

This is an example Odoo 16 project using Python 3.10 and PostgreSQL 16.

## Quick Start

1. **Copy environment file and configure:**
   ```bash
   cp .env.example .env
   nano .env  # Change ADMIN_PASSWORD and POSTGRES_PASSWORD!
   ```

2. **Build and start:**
   ```bash
   docker compose build
   docker compose up -d
   ```

3. **Access Odoo:**
   - Web interface: http://localhost:8069
   - Email testing (Mailhog): http://localhost:8025

4. **View logs:**
   ```bash
   docker compose logs -f odoo
   ```

5. **Stop:**
   ```bash
   docker compose down
   ```

## Project Structure

```
odoo16-example/
├── addons/              # Your custom modules (mounted to container)
├── config/odoo.conf     # Odoo configuration
├── data/                # PostgreSQL data (auto-created)
├── logs/                # Odoo logs (auto-created)
├── .env                 # Environment variables (DO NOT COMMIT)
├── .env.example         # Template for .env
├── docker-compose.yml   # Service orchestration
└── Dockerfile           # Odoo image definition
```

## Development Workflow

Add your custom modules to the `addons/` directory. Changes will be reflected immediately when dev mode is enabled.

For shared modules used across projects, place them in `../common-addons/`.
