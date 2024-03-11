Container Setup Note
========================================================================

Installation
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
  ],ZZ
  "max-concurrent-downloads": 10,
  "max-concurrent-uploads": 10,
  "http-proxy": "http://MY_PROXY:8080",
  "https-proxy": "http://MY_PROXY:8080",
  "no-proxy": "MY_HOST1,MY_HOST2",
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

 * https://docs.docker.com/network/proxy/

Workarounds
------------------------------------------------------------------------

### WSL2

Enable systemd.

* <https://learn.microsoft.com/ja-jp/windows/wsl/wsl-config>

```bash
sudo update-alternatives --config iptables
# select 1
```

* https://patrickwu.space/2021/03/09/wsl-solution-to-native-docker-daemon-not-starting/
