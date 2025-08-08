Ubuntu Setup Note
========================================================================

Initial Setup
------------------------------------------------------------------------

### Installer Selection

 * Language & Keyboard
   * Japanese
 * Updates and other software
   * Server

### Optional: Enable Proxy

```bash
sudo vim /etc/environment
# set *_proxy environmental variables
```

### Prepare Essential Utils

```bash
sudo apt install -y vim zsh
```

```bash
sudo apt install -y apt-utils apt-file aptitude
```

### Enable Automatic Update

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

### Enable Time Syncing

```bash
sudo vim /etc/systemd/timesyncd.conf
# => modify ntp server(s)
```

```bash
sudo systemctl restart systemd-timesyncd
```

### Optional: Install Root CA Certificates

Place certs under `/usr/local/share/ca-certificates/`.

Then,

```bash
sudo update-ca-certificates -v
```

### Optional: Update Folder Names

```bash
LANG=C xdg-user-dirs-gtk-update
```

### Optional: Install Network Filesystems

```bash
sudo apt install -y cifs-utils nfs-common
```

### Optional: Enable Cockpit Web Console

```bash
sudo apt install -y cockpit
sudo systemctl enable --now cockpit
```

### Optional: Enable Basic Securities

```bash
sudo apt install -y logwatch fail2ban
```

### Refresh apt packages

```bash
sudo apt update; sudo apt upgrade -y; sudo apt autoremove -y; sudo apt autoclean
```

Console Applications
------------------------------------------------------------------------

### Shell Basics

```bash
sudo apt install -y \
  fdupes \
  htop \
  p7zip \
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
  corkscrew \
  iperf \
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

### Text Processing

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
  recode \
  sphinx-doc
```

```bash
sudo apt install -y \
  texlive \
  texlive-lang-cjk \
  texlive-fonts-recommended \
  texlive-fonts-extra \
  xdvik-ja
```

```bash
sudo apt install -y \
  fonts-noto
```

### Graphcics Processing

```bash
sudo apt install -y \
  graphicsmagick \
  graphviz \
  imagemagick
```

### Automation
 
```bash
sudo apt-add-repository -y --update ppa:ansible/ansible
sudo apt install -y ansible
```

See:

* <https://docs.ansible.com/ansible/2.9_ja/installation_guide/intro_installation.html#ubuntu-ansible>

### Remote Management

```
sudo apt install -y \
  ipmitool
```

### Build Tools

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

### Debugging Tools

```bash
sudu apt install -y \
  gdb \
  crash
```

### Source Code Management

```bash
sudo add-apt-repository -y --update ppa:git-core/ppa
sudo apt install -y git git-email
```

See:

* <https://git-scm.com/download/linux>

```bash
sudo apt install -y subversion
```

```bash
sudo apt install -y \
  cloc \
  sloccount
```

### Databases

See:

 * <https://dev.mysql.com/downloads/repo/apt/>
 * <https://www.postgresql.org/download/linux/ubuntu/>
 
```bash
sudo apt install -y \
  sqlite3
```

### Terminal accesories

```bash
sudo apt install -y \
  dialog
```

### Containers

See: [Container Setup Note](Setup-Note%3A-Container).

### Python-specific

```bash
sudo apt install -y \
  python3
```

```bash
sudo apt install -y \
  pipx \
  python3-keyring \
  python3-keyrings.alt \
  python3-pip \
  python3-venv
```

```bash
pipx install black
pipx install hatch
pipx install mypy
pipx install pipenv
pipx install poetry
pipx install ruff
```

### Java-specific

```bash
sudo apt install -y \
  ant \
  gradle \
  maven
```

### Node-specific

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
```

See:

* <https://github.com/nodesource/distributions/blob/master/README.md>

### Rust-specific

```bash
sudo apt install -y rust-all
```

See also:

* <https://www.rust-lang.org/tools/install>

### Go-specific

```bash
sudo apt install -y golang
```

* <https://go.dev/doc/install>

### Haskell-specific

```bash
sudo apt install -y \
  cabal-install \
  ghc \
  haskell-stack
```

See also:

* <https://www.haskell.org/ghcup/>

### OCaml-specific

```bash
sudo apt install -y \
  ocaml \
  opam
```

See also:

* <https://ocaml.org/install>
