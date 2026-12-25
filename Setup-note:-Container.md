Container setup note
========================================================================

Docker setup
------------------------------------------------------------------------

### Docker installation

See:

* <https://docs.docker.com/engine/install/>

### Daemon configuration

```bash
sudo tee /etc/docker/daemon.json <<'EOF'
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
EOF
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
tee ~/.docker/config.json <<'EOF'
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
EOF
```

See also:

 * <https://docs.docker.com/engine/cli/proxy/>

### WSL2 workarounds

Docker Engine needs systemd. The default WSL2 setup in [[Setup note: Microsoft Windows]] keeps it off, so turn it on only when running Docker Engine:

```bash
sudo tee /etc/wsl.conf <<'EOF'
[boot]
systemd=true
EOF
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
sudo mkdir -p /etc/containers/registries.conf.d
sudo tee /etc/containers/registries.conf.d/registries.conf <<'EOF'
unqualified-search-registries = ["registry.access.redhat.com", "registry.redhat.io", "quay.io", "docker.io"]
EOF
```

```bash
sudo tee /etc/containers/registries.conf.d/mirror.conf <<'EOF'
[[registry]]
location = "docker.io"

[[registry.mirror]]
location = "mirror.gcr.io"
EOF
```

See:

* <https://github.com/containers/image/blob/main/docs/containers-registries.conf.5.md>

### WSL2 workarounds

Podman runs without systemd (cgroupfs, events in a file), but needs `/` mounted as recursively shared.
The `/etc/wsl.conf` in [[Setup note: Microsoft Windows]] already does this:

```ini
[boot]
systemd=false
command=mount --make-rshared /
```

A storage created while systemd was on remembers `/run/user/<uid>` as its run root, and podman then fails with `mkdir /run/user/<uid>: permission denied`.
Reset it (this deletes all images, containers and volumes); `podman system reset` needs the old directory to open its database:

```bash
sudo install -d -o "$(id -u)" -g "$(id -g)" -m 700 "/run/user/$(id -u)"
podman system reset --force
sudo rm -rf "/run/user/$(id -u)"
```

The new storage keeps its run root under `$XDG_RUNTIME_DIR`, which WSLg provides.

See:

* <https://github.com/microsoft/WSL/issues/7477>
* <https://github.com/microsoft/WSL/issues/8922>
* <https://learn.microsoft.com/ja-jp/windows/wsl/wsl-config>

Apple container setup
------------------------------------------------------------------------

### Apple container installation

```bash
brew install container
```

See:

* <https://github.com/apple/container>

### Start the service

```bash
container system start
```

Kubernetes installation
------------------------------------------------------------------------

### kubeadm installation

See:

* <https://kubernetes.io/ja/docs/setup/production-environment/tools/kubeadm/install-kubeadm/>

### k3s installation

See:

* <https://docs.k3s.io/ja/quick-start>

```bash
sudo tee /etc/systemd/system/k3s.service.env <<'EOF'
HTTP_PROXY=http://HOST:PORT
HTTPS_PROXY=http://HOST:PORT
NO_PROXY=127.0.0.0/8,10.42.0.0/16,10.43.0.0/16,.svc,.cluster.local
EOF
```

See:

* <https://docs.k3s.io/advanced#configuring-an-http-proxy>

```bash
sudo mkdir -p /etc/rancher/k3s
sudo tee /etc/rancher/k3s/registries.yaml <<'EOF'
mirrors:
  docker.io:
    endpoint:
      - "https://mirror.gcr.io"
EOF
```

See:

* <https://docs.k3s.io/installation/private-registry>
