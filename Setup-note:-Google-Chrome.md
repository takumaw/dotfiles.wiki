Google Chrome setup note
========================================================================

Google Chrome setup
------------------------------------------------------------------------

### Trust local CAs (for TLS-intercepting proxies)

On Linux, Chrome ignores the system trust store and reads only its own root store and the user's NSS database (`~/.pki/nssdb`).
Behind a TLS-intercepting (MITM) proxy, after placing its CAs under `/usr/local/share/ca-certificates/` (see [[Setup note: Ubuntu]]), import them into the NSS database too.

```bash
sudo apt-get install -y libnss3-tools
```

```bash
mkdir -p "${HOME}/.local/bin"
tee "${HOME}/.local/bin/load-local-cas-into-nssdb.sh" << 'EOF' >/dev/null
#!/usr/bin/env bash
#
# Import every CA certificate under /usr/local/share/ca-certificates/ into the
# user's NSS database (~/.pki/nssdb) as a trust anchor.
#
# Chromium-based browsers (Chrome, etc.) do not consult the system trust store
# (/etc/ssl/certs); they only look at the NSS database and their built-in root
# store. MITM proxy CAs therefore have to be added here,
# otherwise requests fail with CERT_AUTHORITY_INVALID.
#
# Properties:
#   - Creates ~/.pki/nssdb with an empty password if absent; reuses it if present.
#   - Idempotent: each nickname is deleted before re-adding, so it is safe to
#     re-run without creating duplicates.
#   - Accepts both PEM and DER input.
#   - Splits bundle files that contain multiple certificates and imports each.

set -euo pipefail

CERT_DIR="${CERT_DIR:-/usr/local/share/ca-certificates}"
NSSDB="${NSSDB:-$HOME/.pki/nssdb}"
TRUST_FLAGS="C,,"   # trust anchor for server-cert validation (SSL CA)

die() { printf 'error: %s\n' "$*" >&2; exit 1; }

command -v certutil >/dev/null 2>&1 \
  || die "certutil not found. Install it first: sudo apt-get install -y libnss3-tools"
command -v openssl >/dev/null 2>&1 \
  || die "openssl not found."
[ -d "$CERT_DIR" ] || die "$CERT_DIR does not exist."

# Create the NSS DB if it is missing (empty password).
if [ ! -f "$NSSDB/cert9.db" ] && [ ! -f "$NSSDB/cert8.db" ]; then
  echo "Creating new NSS DB: $NSSDB"
  mkdir -p "$NSSDB"
  certutil -d "sql:$NSSDB" -N --empty-password
fi

tmpdir="$(mktemp -d)"
trap 'rm -rf "$tmpdir"' EXIT

added=0 skipped=0

# Emit the input file as PEM on stdout (DER is converted via openssl).
normalize_to_pem() {
  src="$1"
  if grep -q -- '-----BEGIN CERTIFICATE-----' "$src" 2>/dev/null; then
    cat "$src"                                   # already PEM (possibly a bundle)
  else
    openssl x509 -inform DER -in "$src" 2>/dev/null \
      || { echo "  ! not readable as PEM or DER: $src" >&2; return 1; }
  fi
}

shopt -s nullglob
for f in "$CERT_DIR"/*.crt "$CERT_DIR"/*.cer "$CERT_DIR"/*.pem; do
  [ -f "$f" ] || continue
  base="$(basename "$f")"
  base="${base%.*}"

  pem="$(normalize_to_pem "$f")" || { skipped=$((skipped+1)); continue; }

  # Split the bundle into individual certificates and import them one by one.
  idx=0
  printf '%s\n' "$pem" | awk '
    /-----BEGIN CERTIFICATE-----/ {c=1}
    c {print > ("'"$tmpdir"'/cert." n ".pem")}
    /-----END CERTIFICATE-----/   {c=0; n++}
  ' n=0

  for cert in "$tmpdir"/cert.*.pem; do
    [ -f "$cert" ] || continue
    cn="$(openssl x509 -in "$cert" -noout -subject 2>/dev/null \
          | sed -n 's/.*CN *= *//p' | head -n1)"
    if [ "$idx" -eq 0 ]; then
      nick="$base"
    else
      nick="$base #$idx"          # suffix extra certs from the same file to avoid clashes
    fi

    # Idempotency: delete the nickname before re-adding (ignore failure if absent).
    certutil -d "sql:$NSSDB" -D -n "$nick" >/dev/null 2>&1 || true
    if certutil -d "sql:$NSSDB" -A -n "$nick" -t "$TRUST_FLAGS" -i "$cert"; then
      echo "  + $nick  (CN=${cn:-?})"
      added=$((added+1))
    else
      echo "  ! failed to import: $nick ($f)" >&2
      skipped=$((skipped+1))
    fi
    idx=$((idx+1))
  done
  rm -f "$tmpdir"/cert.*.pem
done

echo
echo "Done: $added imported, $skipped skipped."
echo "Trust anchors currently in the NSS DB:"
certutil -d "sql:$NSSDB" -L
echo
echo "Fully quit Chrome (pkill chrome) and restart it for changes to take effect."
EOF
chmod +x "${HOME}/.local/bin/load-local-cas-into-nssdb.sh"
```

```bash
load-local-cas-into-nssdb.sh
```

Run it again whenever the CAs under `/usr/local/share/ca-certificates/` change.

Extensions
------------------------------------------------------------------------

 * ColorZilla <https://chromewebstore.google.com/detail/colorzilla/bhlhnicpbhignbdhedgjhgdocnmhomnp>
 * Cookie-Editor <https://chromewebstore.google.com/detail/cookie-editor/hlkenndednhfkekhgcdicdfddnkalmdm>
 * JSON Formatter <https://chromewebstore.google.com/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa>
 * Talend API Tester - Free Edition <https://chromewebstore.google.com/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm>
 * Wappalyzer <https://chrome.google.com/webstore/detail/wappalyzer-technology-pro/gppongmhjkpfnbhagpmjfkannfbllamg>
