# ==============================================================================
# ODOO 16 PROJECT DOCKERFILE
# ==============================================================================
# This Dockerfile extends the base image and adds Odoo 16 specific configuration
# It's kept minimal because most dependencies are in the base image
# ==============================================================================

# Build argument: Python version (passed from docker-compose.yml)
ARG PYTHON_VERSION=3.10

# Start from the base image we created earlier
# This base image already contains all system dependencies and Python packages
FROM odoo-base:py${PYTHON_VERSION}

# Build arguments (received from docker-compose.yml)
ARG ODOO_VERSION=16.0

# Switch to root temporarily to install Odoo (we'll switch back to odoo user later)
USER root

# ==============================================================================
# INSTALL ODOO SOURCE CODE
# ==============================================================================
# Clone Odoo from official GitHub repository
# Using --depth 1 creates a "shallow clone" (only latest commit, saves time and space)
# Using --branch specifies which version to clone
RUN git clone --depth 1 --branch ${ODOO_VERSION} \
    https://github.com/odoo/odoo.git /opt/odoo/odoo-server

# Change ownership of Odoo directory to odoo user
# This is a security best practice (never run as root in production)
RUN chown -R odoo:odoo /opt/odoo/odoo-server

# ==============================================================================
# INSTALL ODOO PYTHON DEPENDENCIES
# ==============================================================================
# Install Python packages required by Odoo
# These are defined in Odoo's requirements.txt file
RUN pip install --no-cache-dir -r /opt/odoo/odoo-server/requirements.txt

# ==============================================================================
# OPTIONAL: INSTALL DEVELOPMENT TOOLS
# ==============================================================================
# Uncomment the lines below to include linting, testing, and formatting tools
# These are defined in docker-base/requirements-dev.txt
#
# COPY --chown=odoo:odoo ../docker-base/requirements-dev.txt /tmp/requirements-dev.txt
# RUN pip install --no-cache-dir -r /tmp/requirements-dev.txt && rm /tmp/requirements-dev.txt

# ==============================================================================
# CONFIGURE ODOO DIRECTORIES
# ==============================================================================
# Create directories for Odoo data with proper permissions
RUN mkdir -p \
    /var/lib/odoo \          # Odoo filestore (uploaded files)
    /var/log/odoo \          # Log files
    /mnt/extra-addons \      # Project-specific addons (mounted from host)
    /mnt/common-addons \     # Shared addons (mounted from host)
    && chown -R odoo:odoo \
        /var/lib/odoo \
        /var/log/odoo \
        /mnt/extra-addons \
        /mnt/common-addons

# ==============================================================================
# SET WORKING DIRECTORY AND USER
# ==============================================================================
# Set working directory to Odoo installation
WORKDIR /opt/odoo/odoo-server

# Switch back to odoo user for security
# All subsequent commands and the running container will use this user
USER odoo

# ==============================================================================
# EXPOSE PORTS
# ==============================================================================
# Document which ports this container uses
# 8069: Main HTTP port (Odoo web interface)
# 8072: Longpolling port (WebSocket for chat/notifications)
EXPOSE 8069 8072

# ==============================================================================
# DEFAULT COMMAND
# ==============================================================================
# This command will be executed when the container starts
# It can be overridden in docker-compose.yml (which we do)
#
# Default: Start Odoo with configuration file
CMD ["/opt/odoo/odoo-server/odoo-bin", "--config=/etc/odoo/odoo.conf"]
