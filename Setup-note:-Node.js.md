Node.js setup note
========================================================================

Node.js Setup
------------------------------------------------------------------------

### Node.js Installation

See:

* <https://nodesource.com/products/distributions>

### Global Configuration

```bash
sudo touch /etc/npmrc
sudo chmod 644 /etc/npmrc
sudo mkdir /usr/etc
cd /usr/etc
sudo ln -s /etc/npmrc
sudo vim /etc/npmrc
```

```ini
prefix=/usr/local
cafile=/etc/ssl/certs/ca-certificates.crt
```

### Use host's CA bundle

Put these lines to shell env file:

```bash
# Debian-like
export NODE_EXTRA_CA_CERTS=/etc/ssl/certs/ca-certificates.crt

# RHEL-like
export NODE_EXTRA_CA_CERTS=/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem
```
