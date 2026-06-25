Ubuntu setup note
========================================================================

Initial setup
------------------------------------------------------------------------

### Installer selection

 * Language & Keyboard
   * Japanese
 * Updates and other software
   * Server

### Enable proxy (optional)

```bash
sudo vim /etc/environment
# set *_proxy environmental variables
```

### Prepare essential utils

```bash
sudo apt install -y vim zsh
```

```bash
sudo apt install -y apt-file apt-utils aptitude
```

### Enable automatic updates

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

```bash
sudo vim /etc/apt/apt.conf.d/50unattended-upgrades
```

```
// Uncomment Unattended-Upgrade::Allowed-Origins
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "true";
```

### Enable time syncing

```bash
sudo vim /etc/systemd/timesyncd.conf
# => modify ntp server(s)
```

```bash
sudo systemctl restart systemd-timesyncd
```

### Install root CA certificates (optional)

Place certs under `/usr/local/share/ca-certificates/`.

Then,

```bash
sudo update-ca-certificates -v
```

### Update folder names (optional)

```bash
LANG=C xdg-user-dirs-gtk-update
```

### Install network filesystems (optional)

```bash
sudo apt install -y cifs-utils nfs-common
```

### Enable Cockpit web console (optional)

```bash
sudo apt install -y cockpit
sudo systemctl enable --now cockpit
```

### Enable basic security (optional)

```bash
sudo apt install -y fail2ban logwatch
```

### Refresh apt packages

```bash
sudo apt update; sudo apt upgrade -y; sudo apt autoremove -y; sudo apt autoclean
```

Console applications
------------------------------------------------------------------------

### Shell basics

```bash
sudo apt install -y \
  7zip \
  btop \
  jdupes \
  psmisc \
  pv \
  rename \
  rsync \
  tmux \
  tree
```

### Networking

```bash
sudo apt install -y \
  bind9-dnsutils \
  iperf3 \
  mitmproxy \
  nmap \
  socat \
  telnet
```

```bash
sudo apt install -y \
  termshark \
  tshark \
  wireshark
```

### Text processing

```bash
sudo apt install -y \
  asciidoc \
  docbook \
  dos2unix \
  doxygen \
  help2man \
  jq \
  nkf \
  pandoc \
  qpdf \
  sphinx-doc \
  yq
```

```bash
sudo apt install -y \
  texlive-full
```

```bash
sudo apt install -y \
  fonts-noto
```

### Graphics processing

```bash
sudo apt install -y \
  imagemagick
```

### Automation
 
```bash
sudo apt-add-repository -y --update ppa:ansible/ansible
sudo apt install -y ansible
```

See:

* <https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#ubuntu-ansible>

### Remote management

```
sudo apt install -y \
  ipmitool
```

### Build tools

```bash
sudo apt install -y build-essential
```

```bash
sudo apt install -y \
  autoconf \
  autogen \
  automake \
  cmake \
  libtool
```

### Debugging tools

```bash
sudo apt install -y \
  crash \
  gdb
```

### Source code management

```bash
sudo add-apt-repository -y --update ppa:git-core/ppa
sudo apt install -y \
  git \
  git-delta \
  git-extras \
  git-filter-repo \
  git-lfs \
  tig
```

See:

* <https://git-scm.com/download/linux>

```bash
sudo apt install -y subversion
```

### Databases
 
```bash
sudo apt install -y \
  sqlite3
```

### Containers

See:

* [[Setup note: Container]]

### Python-specific

See:

* [[Setup note: Python]]

### Node-specific

See:

* [[Setup note: Node.js]]

### Java-specific

```bash
sudo apt install -y \
  gradle \
  maven
```

### Rust-specific

See:

* <https://www.rust-lang.org/tools/install>

### Go-specific

```bash
sudo apt install -y golang
```

See also:

* <https://go.dev/doc/install>

### Haskell-specific

See:

* <https://www.haskell.org/ghcup/install/>

### OCaml-specific

See:

* <https://ocaml.org/install#linux_mac_bsd>
