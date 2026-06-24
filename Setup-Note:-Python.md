Python Setup Note
========================================================================

Python Setup
------------------------------------------------------------------------

### uv Installation

See:

* <https://docs.astral.sh/uv/getting-started/installation/>

## Tool Installation

```bash
pipx install black
pipx install hatch
pipx install mypy
pipx install pipenv
pipx install poetry
pipx install ruff
pipx install uv
```

## Global Configuration
### Use host's CA bundle

Put these lines to shell env file:

```bash
# Debian-like
export REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt

# RHEL-like
export REQUESTS_CA_BUNDLE=/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem
```

## User Configuration
### Make IPython always apply local dotenv

Create `~/.ipython/profile_default/startup/10-dotenv.py` with following content:

```python
import dotenv
dotenv.load_dotenv(override=True)
```
