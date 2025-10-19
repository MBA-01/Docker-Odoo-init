# ==============================================================================
# ODOO 17 PROJECT DOCKERFILE
# ==============================================================================
# Extends base image and adds Odoo 17 (with Python 3.12)
# ==============================================================================

ARG PYTHON_VERSION=3.12
FROM odoo-base:py${PYTHON_VERSION}

ARG ODOO_VERSION=17.0

USER root

# Clone Odoo 17 from official repository
RUN git clone --depth 1 --branch ${ODOO_VERSION} \
    https://github.com/odoo/odoo.git /opt/odoo/odoo-server && \
    chown -R odoo:odoo /opt/odoo/odoo-server

# Install Odoo Python dependencies
RUN pip install --no-cache-dir -r /opt/odoo/odoo-server/requirements.txt

# Optional: Install development tools (uncomment to enable)
# COPY --chown=odoo:odoo ../docker-base/requirements-dev.txt /tmp/requirements-dev.txt
# RUN pip install --no-cache-dir -r /tmp/requirements-dev.txt && rm /tmp/requirements-dev.txt

# Create Odoo directories
RUN mkdir -p \
    /var/lib/odoo \
    /var/log/odoo \
    /mnt/extra-addons \
    /mnt/common-addons \
    && chown -R odoo:odoo \
        /var/lib/odoo \
        /var/log/odoo \
        /mnt/extra-addons \
        /mnt/common-addons

WORKDIR /opt/odoo/odoo-server
USER odoo

EXPOSE 8069 8072

CMD ["/opt/odoo/odoo-server/odoo-bin", "--config=/etc/odoo/odoo.conf"]
