Node.js setup note
========================================================================

Node.js setup
------------------------------------------------------------------------

### Node.js installation

See:

* <https://nodesource.com/products/distributions>

### Global configuration

```bash
sudo mkdir /usr/etc
cd /usr/etc
sudo ln -s /etc/npmrc
sudo tee /etc/npmrc >/dev/null <<'EOF'
prefix=/usr/local
cafile=/etc/ssl/certs/ca-certificates.crt
EOF
```

### Use host's CA bundle

Put these lines to shell env file:

```bash
# Debian-like
export NODE_EXTRA_CA_CERTS=/etc/ssl/certs/ca-certificates.crt

# RHEL-like
export NODE_EXTRA_CA_CERTS=/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem
```
