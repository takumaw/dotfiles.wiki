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
sudo tee -a /etc/environment <<'EOF'
http_proxy="http://HOST:PORT"
https_proxy="http://HOST:PORT"
no_proxy="localhost,127.0.0.1"
EOF
```

### Prepare essential utils

```bash
sudo apt install -y vim zsh
```

```bash
sudo apt install -y apt-file apt-utils aptitude
```

### Enable Japanese language support (optional)

```bash
sudo apt install -y \
  language-pack-ja \
  manpages-ja \
  manpages-ja-dev
```

### Enable automatic updates

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

```bash
# Configure custom unattended-upgrades settings in a separate conf file
sudo tee /etc/apt/apt.conf.d/99local-unattended-upgrades <<'EOF'
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "true";
EOF
```

### Enable time syncing

```bash
# Set NTP server
sudo sed -i 's/#NTP=/NTP=YOUR_NTP_SERVER/' /etc/systemd/timesyncd.conf
grep NTP /etc/systemd/timesyncd.conf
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

### Disable phased updates

Ubuntu rolls some updates out to a growing share of machines over several days, and apt holds them back until then.
Take them right away:

```bash
sudo tee /etc/apt/apt.conf.d/99-phased-updates <<'EOF'
// Take phased updates right away instead of waiting for the rollout.
APT::Get::Always-Include-Phased-Updates "true";
Update-Manager::Always-Include-Phased-Updates "true";
EOF
```

See:

* <https://ubuntu.com/server/docs/explanation/software/about-apt-upgrade-and-phased-updates/>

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
  psmisc \
  pv \
  rsync \
  tealdeer \
  tmux \
  tree
```

### Text processing

```bash
sudo apt install -y \
  asciidoctor \
  doxygen \
  help2man \
  jq \
  pandoc \
  python3-sphinx \
  qpdf \
  yq
```

```bash
sudo apt install -y \
  fonts-ipafont \
  fonts-ipaexfont \
  fonts-morisawa-bizud-gothic \
  fonts-morisawa-bizud-mincho \
  fonts-noto \
  fonts-noto-cjk \
  fonts-noto-cjk-extra \
  texlive-full
```

```bash
# Configure TeX Live to use Noto fonts as default
# (fonts-noto-cjk provides the family as noto-otc; there is no plain noto family)
sudo kanji-config-updmap-sys noto-otc
```

### Media processing

```bash
sudo apt install -y \
  ffmpeg \
  imagemagick \
  inkscape \
  librsvg2-bin
```

For converting SVG, prefer `rsvg-convert` (librsvg2-bin) to Inkscape.

### Networking

```bash
sudo apt install -y \
  bind9-dnsutils \
  iperf3 \
  nmap \
  socat
```

### Remote management

```
sudo apt install -y \
  ipmitool
```

### Automation
 
```bash
sudo apt install -y ansible
```

See:

* <https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html#ubuntu-ansible>

### Version control

```bash
sudo add-apt-repository -y --update ppa:git-core/ppa
sudo apt install -y \
  git \
  git-delta \
  git-email \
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

### Containers

See:

* [[Setup note: Container]]

### Databases
 
```bash
sudo apt install -y \
  sqlite3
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
  libtool \
  pkg-config
```

### C/C++-specific

```bash
sudo apt install -y \
  clang-format \
  clangd \
  gdb \
  strace \
  valgrind
```

```bash
# Cross-compile small Windows helpers (e.g. shims that call into WSL)
sudo apt install -y gcc-mingw-w64-x86-64-win32
```

### Kernel-specific

```bash
sudo apt install -y \
  bpftrace \
  bpfcc-tools \
  crash \
  linux-tools-common \
  sysstat \
  systemtap \
  trace-cmd
```

```bash
# Build the kernel
sudo apt install -y \
  bc \
  bison \
  dwarves \
  flex \
  libelf-dev \
  libncurses-dev \
  libssl-dev \
  zstd
```

### Python-specific

See:

* [[Setup note: Python]]

### Node-specific

See:

* [[Setup note: Node.js]]

### Go-specific

```bash
sudo apt install -y golang
```

```bash
go install golang.org/x/tools/gopls@latest
go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@latest
```

See also:

* <https://go.dev/doc/install>

### Rust-specific

```bash
sudo apt install -y rustup
rustup default stable
```

rustup replaces Ubuntu's rustc and cargo packages if they are installed.

See:

* <https://www.rust-lang.org/tools/install>

### Java-specific

```bash
sudo apt install -y \
  gradle \
  maven
```

### R-specific

See:

* <https://cloud.r-project.org/bin/linux/ubuntu/>

### Haskell-specific

See:

* <https://www.haskell.org/ghcup/install/>

### OCaml-specific

See:

* <https://ocaml.org/install#linux_mac_bsd>
