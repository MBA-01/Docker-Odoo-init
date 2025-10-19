# Odoo 17 Example Project

This is an example Odoo 17 project using Python 3.12 and PostgreSQL 16.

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
   - Web interface: http://localhost:8070
   - Email testing (Mailhog): http://localhost:8026

**Note:** This project uses different ports than odoo16-example, allowing both to run simultaneously.

4. **View logs:**
   ```bash
   docker compose logs -f odoo
   ```

5. **Stop:**
   ```bash
   docker compose down
   ```

## Running Multiple Projects

You can run odoo16-example and odoo17-example at the same time since they use different ports:

```bash
# Terminal 1: Start Odoo 16
cd odoo16-example
docker compose up -d

# Terminal 2: Start Odoo 17
cd odoo17-example
docker compose up -d
```

Access:
- Odoo 16: http://localhost:8069
- Odoo 17: http://localhost:8070
