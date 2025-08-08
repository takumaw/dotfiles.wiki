Node.js Setup Note
========================================================================

Node.js Setup
------------------------------------------------------------------------

### Node.js Installation

See:

* <https://deb.nodesource.com/>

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
globalconfig=/etc/npmrc
cafile=/etc/ssl/certs/ca-certificates.crt
```
