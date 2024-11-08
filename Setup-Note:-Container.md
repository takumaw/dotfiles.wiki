Container Setup Note
========================================================================

Podman Installation
------------------------------------------------------------------------

### Daemon Setup

```bash
sudo apt install -y podman podman-compose podman-remote podman-docker
```

```bash
vim /etc/containers/registries.conf.d/registries.conf
```

```toml
unqualified-search-registries = ["registry.access.redhat.com", "registry.redhat.io", "quay.io", "docker.io"]
```

See:

* <https://github.com/containers/image/blob/main/docs/containers-registries.conf.5.md>

Kubernetes Installation (Local)
------------------------------------------------------------------------

### Install Kubelet

See:

* <https://kubernetes.io/ja/docs/setup/production-environment/tools/kubeadm/install-kubeadm/>

### Install CRI-O

See:

* <https://cri-o.io/>
* <https://github.com/cri-o/packaging/blob/main/README.md>

### Install Minikube

See:

* <https://minikube.sigs.k8s.io/docs/start/?arch=%2Flinux%2Fx86-64%2Fstable%2Fdebian+package>

### Setup Kubernetes Cluster

```bash
minikube start --driver=podman --container-runtime=cri-o
```

See:

* <https://minikube.sigs.k8s.io/docs/drivers/podman/>

Docker Installation
------------------------------------------------------------------------

### Daemon Setup

See:

* <https://docs.docker.com/engine/install/>
* <https://kubernetes.io/ja/docs/setup/production-environment/tools/kubeadm/install-kubeadm/>

### Client Setup

For macOS, do:

```bash
brew install \
  docker-completion \
  docker-compose-completion \
  docker-machine-completion \
  packer-completion \
  vagrant-completion
```

Docker Configuration
------------------------------------------------------------------------

### Proxy Configuration

```bash
mkdir -p /etc/systemd/system/docker.service.d
vim /etc/systemd/system/docker.service.d/http-proxy.conf
```

```
[Service]
EnvironmentFile=/etc/environment
```

### Daemon Configuration

```bash
vim /etc/docker/daemon.json
```

```
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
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
    "http://DOCKER_REGISTRY_MIRROR/"
  ],
  "insecure-registries": [
    "http://DOCKER_REGISTRY_MIRROR/"
  ]
}
```

```bash
systemctl enable --now docker
systemctl daemon-reload
systemctl restart docker
```

See also:

 * https://docs.docker.com/config/daemon/systemd/
 * https://docs.docker.com/registry/recipes/mirror/
 * https://docs.docker.com/registry/insecure/
 * https://docs.docker.com/config/containers/logging/json-file/
 * https://docs.docker.com/engine/reference/commandline/dockerd/
 
### Client configuration

```bash
mkdir -p /root/.docker
vim /root/.docker/config.json
```

```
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

 * <https://docs.docker.com/network/proxy/>

### WSL2 Workarounds

Enable systemd.

* <https://learn.microsoft.com/ja-jp/windows/wsl/wsl-config>

Change `iptables` to classic iptables.
 
```bash
sudo update-alternatives --config iptables
# select 1
```

* <https://patrickwu.space/2021/03/09/wsl-solution-to-native-docker-daemon-not-starting/>
