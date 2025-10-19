# Security Best Practices for Odoo Docker Environment

## Critical Security Checklist

### 🔴 Before First Use (MANDATORY)

- [ ] Change `ADMIN_PASSWORD` in every project's `.env` file
- [ ] Change `POSTGRES_PASSWORD` in every project's `.env` file
- [ ] Verify `.env` files are in `.gitignore` (never commit passwords!)
- [ ] Use strong passwords (minimum 16 characters, letters + numbers + special chars)
- [ ] Keep `.env.example` files up-to-date but WITHOUT real passwords

### 🟡 Before Production Deployment

- [ ] Set `list_db = False` in `odoo.conf` (hides database manager)
- [ ] Set `workers > 0` in `.env` for multi-process mode
- [ ] Enable `proxy_mode = True` in `odoo.conf` if behind reverse proxy
- [ ] Set `db_filter` in `odoo.conf` to restrict database access
- [ ] Disable dev mode: Set `DEV_MODE=` (empty) in `.env`
- [ ] Set `LOG_LEVEL=warn` or `LOG_LEVEL=error` in `.env`
- [ ] Use Docker secrets instead of `.env` for production
- [ ] Enable SSL/TLS (use Nginx/Traefik as reverse proxy)
- [ ] Set up firewall rules (only allow ports 80/443 externally)
- [ ] Regular backups of PostgreSQL data
- [ ] Monitor logs for suspicious activity

## Password Security

### Generating Strong Passwords

Use one of these methods to generate secure passwords:

```bash
# Method 1: Using OpenSSL
openssl rand -base64 32

# Method 2: Using /dev/urandom (Linux/Mac)
cat /dev/urandom | tr -dc 'a-zA-Z0-9!@#$%^&*' | fold -w 32 | head -n 1

# Method 3: Using Python
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

### Updating Passwords in .env Files

1. **Generate new password:**
   ```bash
   openssl rand -base64 32
   ```

2. **Edit .env file:**
   ```bash
   nano odoo16-example/.env
   ```

3. **Replace passwords:**
   ```env
   ADMIN_PASSWORD=YOUR_GENERATED_PASSWORD_HERE
   POSTGRES_PASSWORD=YOUR_OTHER_GENERATED_PASSWORD_HERE
   ```

4. **Verify .env is not tracked:**
   ```bash
   git status
   # .env should NOT appear in the list
   ```

## File Permissions

Ensure sensitive files have restricted permissions:

```bash
# Restrict .env files to owner only (read/write, no execute)
chmod 600 */.env
chmod 600 .env

# Verify permissions
ls -la */.env
# Should show: -rw------- (600)
```

## Database Security

### PostgreSQL Best Practices

1. **Never use default passwords:**
   - Default `POSTGRES_USER=odoo` is okay
   - MUST change `POSTGRES_PASSWORD`

2. **Restrict network access:**
   - In production, don't expose PostgreSQL port to host
   - Comment out `ports:` section in docker-compose.yml for `db` service

3. **Regular backups:**
   ```bash
   # Automated backup script
   docker compose exec db pg_dump -U odoo odoo | \
     gzip > "backup_$(date +%Y%m%d_%H%M%S).sql.gz"
   ```

4. **Encrypted backups:**
   ```bash
   # Backup with GPG encryption
   docker compose exec db pg_dump -U odoo odoo | \
     gzip | gpg -e -r your@email.com > backup_encrypted.sql.gz.gpg
   ```

## Odoo Master Password

The `ADMIN_PASSWORD` (Odoo master password) controls:
- Database creation/deletion
- Database backup/restore
- Server configuration changes

### Production Hardening

For maximum security in production, disable database manager entirely:

**Option 1: Remove master password (disables database manager UI)**
```conf
# In odoo.conf
admin_passwd = False
```

**Option 2: Use very strong master password + hide database selector**
```conf
# In odoo.conf
admin_passwd = ${ADMIN_PASSWORD}  # Very strong password
list_db = False                   # Hide database selector
```

Then manage databases only via command line:
```bash
# Create database
docker compose exec odoo /opt/odoo/odoo-server/odoo-bin \
  -c /etc/odoo/odoo.conf -d new_database --init=base --stop-after-init

# List databases
docker compose exec db psql -U odoo -l
```

## Network Security

### Development Environment

- Odoo exposed on localhost only (safe for development)
- Use `127.0.0.1` instead of `0.0.0.0` in production

### Production Environment

```yaml
# docker-compose.yml for production
services:
  odoo:
    # DON'T expose ports directly
    # ports:
    #   - "8069:8069"  # INSECURE for production

    # Instead, use internal network only
    networks:
      - odoo-network
    # Access via reverse proxy (Nginx/Traefik)
```

## Docker Security

### Container User Privileges

- All containers run as non-root user `odoo` (UID 101)
- Never run containers with `--privileged` flag
- Use `user: odoo` in docker-compose.yml

### Volume Security

```yaml
# Use named volumes (managed by Docker)
volumes:
  postgres-data:
    driver: local
    # Optional: restrict permissions
    driver_opts:
      type: none
      device: /secure/path/data
      o: bind,uid=999,gid=999
```

## SSL/TLS Configuration

For production, use reverse proxy with SSL:

### Example: Nginx with Let's Encrypt

```nginx
# /etc/nginx/sites-available/odoo
server {
    listen 443 ssl http2;
    server_name odoo.example.com;

    ssl_certificate /etc/letsencrypt/live/odoo.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/odoo.example.com/privkey.pem;

    location / {
        proxy_pass http://localhost:8069;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }

    location /longpolling {
        proxy_pass http://localhost:8072;
    }
}
```

Then in `odoo.conf`:
```conf
proxy_mode = True
```

## Secrets Management

### Development: .env files (current setup)
✅ Simple, good for development
❌ Not suitable for production

### Production: Docker Secrets

```yaml
# docker-compose-prod.yml
version: '3.8'

services:
  db:
    secrets:
      - postgres_password
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_password

secrets:
  postgres_password:
    file: ./secrets/postgres_password.txt
```

### Alternative: External Secret Management

For enterprise deployments:
- **HashiCorp Vault**: Industry-standard secret management
- **AWS Secrets Manager**: For AWS deployments
- **Azure Key Vault**: For Azure deployments
- **Google Secret Manager**: For GCP deployments

## Monitoring & Alerting

### Log Monitoring

Monitor logs for suspicious activity:
```bash
# Watch for failed login attempts
docker compose logs odoo | grep -i "authentication failed"

# Watch for database errors
docker compose logs db | grep -i "error"

# Monitor connection attempts
docker compose logs odoo | grep -i "connection"
```

### Automated Alerts

Set up log monitoring with:
- **ELK Stack** (Elasticsearch, Logstash, Kibana)
- **Grafana + Loki**
- **Datadog** (commercial)
- **Sentry** (error tracking)

## Security Updates

### Regular Maintenance

1. **Update base images monthly:**
   ```bash
   # Rebuild base images with latest Alpine
   cd docker-base
   docker build --no-cache --pull -t odoo-base:py3.12 \
     --build-arg PYTHON_VERSION=3.12 -f Dockerfile.base .
   ```

2. **Update Python packages:**
   ```bash
   # In project directory
   docker compose build --no-cache
   ```

3. **Update PostgreSQL:**
   ```bash
   # In .env file, update POSTGRES_VERSION
   # Then rebuild: docker compose up -d --build
   ```

4. **Update Odoo:**
   ```bash
   # Update to latest patch version
   docker compose exec odoo git pull
   docker compose restart odoo
   ```

## Incident Response

### If Passwords Are Compromised

1. **Immediately change passwords:**
   ```bash
   # Generate new passwords
   openssl rand -base64 32

   # Update .env files
   nano .env

   # Restart services
   docker compose down
   docker compose up -d
   ```

2. **Rotate database passwords:**
   ```bash
   # Connect to PostgreSQL
   docker compose exec db psql -U odoo

   # Change password
   ALTER USER odoo WITH PASSWORD 'new_secure_password';

   # Update .env
   nano .env  # Change POSTGRES_PASSWORD

   # Restart
   docker compose restart
   ```

3. **Review logs for unauthorized access:**
   ```bash
   docker compose logs --since 24h odoo | grep -i "login"
   docker compose logs --since 24h db | grep -i "authentication"
   ```

4. **Revoke access if needed:**
   - Reset all Odoo user passwords
   - Review user permissions
   - Check for unauthorized database modifications

## Compliance & Auditing

### GDPR Compliance

- Regular data backups
- Data encryption at rest (consider encrypted volumes)
- Data encryption in transit (SSL/TLS)
- User data deletion capabilities
- Access logging and monitoring

### Audit Trail

Enable Odoo's built-in audit logging:
```python
# In custom module
'depends': ['base', 'mail'],
'data': ['security/audit_rules.xml'],
```

## Questions?

If you discover a security vulnerability, please email: security@example.com

**Do NOT create public GitHub issues for security vulnerabilities!**
