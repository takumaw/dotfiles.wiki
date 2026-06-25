Container setup note
========================================================================

Docker setup
------------------------------------------------------------------------

### Docker installation

See:

* <https://docs.docker.com/engine/install/>

### Daemon configuration

```bash
sudo vim /etc/docker/daemon.json
```

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  },
  "live-restore": true,
  "bip": "10.0.0.1/24",
  "default-address-pools": [
    {
      "base": "10.0.0.0/16",
      "size": 24
    }
  ],
  "max-concurrent-downloads": 10,
  "max-concurrent-uploads": 10,
  "registry-mirrors": [
    "https://mirror.gcr.io"
  ],
  "proxies": {
    "http-proxy": "http://HOST:PORT",
    "https-proxy": "http://HOST:PORT",
    "no-proxy": "NO_PROXY_HOSTS"
  }
}
```

```bash
sudo systemctl enable --now docker
sudo systemctl restart docker
```

See also:

 * <https://docs.docker.com/engine/daemon/proxy/>
 * <https://docs.docker.com/docker-hub/mirror/>
 * <https://docs.docker.com/engine/logging/drivers/json-file/>
 * <https://docs.docker.com/reference/cli/dockerd/>
 
### Client configuration

```bash
mkdir -p ~/.docker
vim ~/.docker/config.json
```

```json
{
  "proxies": {
    "default": {
      "httpProxy": "http://HOST:PORT",
      "httpsProxy": "http://HOST:PORT",
      "ftpProxy": "http://HOST:PORT",
      "noProxy": "NO_PROXY_HOSTS"
    }
  }
}
```

See also:

 * <https://docs.docker.com/engine/cli/proxy/>

### WSL2 workarounds

Enable systemd:

```bash
sudo vim /etc/wsl.conf
```

```ini
[boot]
systemd=true
```

See:

* <https://learn.microsoft.com/ja-jp/windows/wsl/wsl-config>

Podman setup
------------------------------------------------------------------------

### Podman installation

```bash
sudo apt install -y \
  podman \
  podman-compose \
  podman-docker
```

### Podman configuration

```bash
sudo vim /etc/containers/registries.conf.d/registries.conf
```

```toml
unqualified-search-registries = ["registry.access.redhat.com", "registry.redhat.io", "quay.io", "docker.io"]
```

```bash
sudo vim /etc/containers/registries.conf.d/mirror.conf
```

```toml
[[registry]]
location = "docker.io"

[[registry.mirror]]
location = "mirror.gcr.io"
```

See:

* <https://github.com/containers/image/blob/main/docs/containers-registries.conf.5.md>

### WSL2 workarounds

Mount / as recursively shared:

```bash
sudo vim /etc/wsl.conf
```

```ini
[boot]
systemd=true
command=mount --make-rshared /
```

See:

* <https://github.com/microsoft/WSL/issues/7477>
* <https://github.com/microsoft/WSL/issues/8922>
* <https://learn.microsoft.com/ja-jp/windows/wsl/wsl-config>

Kubernetes installation
------------------------------------------------------------------------

### kubeadm installation

See:

* <https://kubernetes.io/ja/docs/setup/production-environment/tools/kubeadm/install-kubeadm/>

### k3s installation

See:

* <https://docs.k3s.io/ja/quick-start>

```bash
sudo tee /etc/systemd/system/k3s.service.env >/dev/null <<'EOF'
HTTP_PROXY=http://HOST:PORT
HTTPS_PROXY=http://HOST:PORT
NO_PROXY=127.0.0.0/8,10.42.0.0/16,10.43.0.0/16,.svc,.cluster.local
EOF
```

See:

* <https://docs.k3s.io/advanced#configuring-an-http-proxy>

```bash
sudo mkdir -p /etc/rancher/k3s
sudo tee /etc/rancher/k3s/registries.yaml >/dev/null <<'EOF'
mirrors:
  docker.io:
    endpoint:
      - "https://mirror.gcr.io"
EOF
```

See:

* <https://docs.k3s.io/installation/private-registry>

Apple container setup
------------------------------------------------------------------------

Optimized, native Swift-based runtime to run Linux containers on Apple Silicon Macs (macOS 15.0 or later).

### Apple container installation

See:

* <https://github.com/apple/container>

Download the latest signed `.pkg` installer from the GitHub Releases page and install it.

### Start the service

```bash
container system start
```

*(During the first startup, follow the prompt to download and install the default Linux kernel).
