Python setup note
========================================================================

Python setup
------------------------------------------------------------------------

### uv installation

See:

* <https://docs.astral.sh/uv/getting-started/installation/>

## Tool installation

```bash
uv tool install ruff
uv tool install keyring
uv tool install hatch
```

## Global configuration
### Use host's CA bundle

Put these lines to shell env file:

```bash
# Debian-like
export SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
export REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt

# RHEL-like
export SSL_CERT_FILE=/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem
export REQUESTS_CA_BUNDLE=/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem
```

## User configuration
### Make IPython always apply local dotenv

Create `~/.ipython/profile_default/startup/10-dotenv.py` with following content:

```python
import dotenv
dotenv.load_dotenv(override=True)
```

## Project configuration
### Make Hatch project use uv

Put these to `pyproject.toml`:

```
[tool.hatch.envs.default]
installer = "uv"
```
