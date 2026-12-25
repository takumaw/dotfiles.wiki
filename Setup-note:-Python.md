Python setup note
========================================================================

Python setup
------------------------------------------------------------------------

### System Python

```bash
# Debian-like: keep the metapackage, not just python3.X-venv, so that `python3 -m venv`
# keeps working after the default Python moves to a new minor version.
sudo apt install -y python3-venv
```

Use libraries with `uv run --with PKG` instead of installing them into the system Python.

### uv installation

See:

* <https://docs.astral.sh/uv/getting-started/installation/>

## Tool installation

```bash
uv tool install ruff
uv tool install keyring
uv tool install hatch
```

To update uv itself and every tool:

```bash
uv self update
uv tool upgrade --all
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

### uv system-wide configuration

For machines behind a TLS-intercepting proxy.
uv merges `/etc/uv/uv.toml` with the user's `~/.config/uv/uv.toml`; the user's file wins on conflicts.

```bash
sudo mkdir -p /etc/uv
sudo tee /etc/uv/uv.toml <<'EOF'
# Trust the OS certificate store, which holds the proxy's CA.
system-certs = true
# Fetch credentials for private indexes with the keyring CLI.
keyring-provider = "subprocess"
EOF
```

uv also honors `SSL_CERT_FILE` (above), but only in processes that inherit it from the shell.
The config file applies however uv is started.

### Global sitecustomize.py

```
PYTHONPATH=/usr/local/lib/python3.14
```

```bass
sudo tee -a /usr/local/lib/python3.14/sitecustomize.py <<'EOF'
# Local Python startup customizations, loaded via
#   PYTHONPATH=/usr/local/lib/python3.14   (set in /etc/environment)
#
# WHY THIS FILE EXISTS HERE
# Debian ships /usr/lib/python3.14/sitecustomize.py (the apport hook), which
# sits on sys.path ahead of every venv's site-packages, so a sitecustomize.py
# placed in a venv is always shadowed. Putting this directory on PYTHONPATH
# makes our copy win in *every* interpreter (base + venvs + pipx/uv tools),
# which is the only single-file way to cover them all.
#
# IMPORTANT — KEEP THIS DIRECTORY CLEAN
# Because PYTHONPATH puts this directory on sys.path, every *.py sitting
# DIRECTLY here claims a global top-level module name for every Python process
# on the machine (a stray "string.py"/"types.py" would shadow the stdlib
# everywhere, silently). So this file is the ONLY module that should live here.
# Put actual customizations as drop-ins in sitecustomize.d/ — they are exec'd,
# not imported, so their filenames can never collide with real modules.
#
# Failures here must never break interpreter startup, so everything is guarded.
# Drop-in errors are swallowed unless you run python with -v (PYTHONVERBOSE),
# which mirrors CPython's own "set PYTHONVERBOSE for traceback" behaviour.
import os
import sys

# Preserve Debian's original sitecustomize behaviour (apport crash handler),
# which this PYTHONPATH copy shadows.
try:
    import apport_python_hook
    apport_python_hook.install()
except Exception:
    pass

# Run sitecustomize.d/*.py in sorted order, each in its own namespace.
try:
    _dropin_dir = os.path.join(os.path.dirname(__file__), "sitecustomize.d")
    for _name in sorted(os.listdir(_dropin_dir)):
        if not _name.endswith(".py"):
            continue
        _path = os.path.join(_dropin_dir, _name)
        try:
            with open(_path, "rb") as _f:
                _code = compile(_f.read(), _path, "exec")
            exec(_code, {"__file__": _path, "__name__": "__sitecustomize_dropin__"})
        except Exception:
            if sys.flags.verbose:
                import traceback
                traceback.print_exc()
except OSError:
    pass  # sitecustomize.d/ missing — nothing to do.
EOF
```

```
sudo mkdir -p /usr/local/lib/python3.14/sitecustomize.d/
sudo tee -a /usr/local/lib/python3.14/sitecustomize.d/10-ssl-no-strict.py <<'EOF'
# Drop strict X.509 verification (VERIFY_X509_STRICT).
#
# Python 3.14 enables this flag by default in ssl.create_default_context().
# MITM proxies can still break Python's stdlib SSL even with their CA trusted,
# so clear just this flag while keeping regular verification intact.
import ssl

if hasattr(ssl, "VERIFY_X509_STRICT"):
    _orig_create_default_context = ssl.create_default_context

    def _create_default_context(*args, **kwargs):
        ctx = _orig_create_default_context(*args, **kwargs)
        ctx.verify_flags &= ~ssl.VERIFY_X509_STRICT
        return ctx

    ssl.create_default_context = _create_default_context
    ssl._create_default_https_context = _create_default_context
EOF
```

## User configuration
### uv user configuration

`install.sh` links `~/.config/uv/uv.toml` to `Python/uv.toml` in this repository.
uv has no include, so put machine-specific settings in `/etc/uv/uv.toml` instead (see above).
Declare private indexes per project (`[[tool.uv.index]]` with `explicit = true`) or per tool (`uv tool install --index`), not here: a non-explicit global index takes priority over PyPI in every project, and a project that needs an index should declare it so that everyone resolves the same way.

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
