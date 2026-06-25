Apple macOS setup note
========================================================================

Initial setup
------------------------------------------------------------------------

### System settings

 * Setup FileVault2
 * Setup networks (Wi-Fis, VPNs, ...)
 * Setup printers
 * Install applications
 * Restore home directory (`~/Library`, ...)

### Enable Touch ID for sudo
```bash
[ ! -f /etc/pam.d/sudo_local ] && sudo cp /etc/pam.d/sudo_local.template /etc/pam.d/sudo_local
echo "auth       sufficient     pam_tid.so" | sudo tee -a /etc/pam.d/sudo_local
```

### Install Xcode command line tools

```bash
xcode-select --install
```

### Install Homebrew

See:

* <https://brew.sh>

### Refresh Homebrew packages

```bash
brew update && brew upgrade && brew autoremove && brew cleanup
```

Console applications
------------------------------------------------------------------------

### Shell basics

```bash
brew install \
  7zip \
  pstree \
  pv \
  rsync \
  tealdeer \
  tmux \
  tree
```

```bash
brew install \
  zsh-completions
```

### Text processing

```bash
brew install \
  asciidoctor \
  doxygen \
  help2man \
  jq \
  pandoc \
  qpdf \
  sphinx-doc \
  yq
```

### Media processing

```bash
brew install \
  ffmpeg \
  imagemagick
```

### Networking

```bash
brew install \
  iperf3 \
  nmap \
  socat
```

### Remote management

```bash
brew install ipmitool
```

### Automation

```bash
brew install ansible
```

### Version control

```bash
brew install \
  git \
  git-delta \
  git-extras \
  git-filter-repo \
  git-lfs \
  tig
```

```bash
brew install subversion
```

### Containers

See:

* [[Setup note: Container]]

### Databases

```bash
brew install \
  sqlite
```

### Build tools

```bash
brew install \
  autoconf \
  autogen \
  automake \
  cmake \
  libtool \
  pkg-config
```

### C/C++-specific

```bash
brew install \
  clang-format
```

### Python-specific

```bash
brew install uv
```

See:

* [[Setup note: Python]]

### Node-specific

```bash
brew install node
```

See:

* [[Setup note: Node.js]]

### Go-specific

```bash
brew install go
```

See also:

* <https://go.dev/doc/install>

### Rust-specific

See:

* <https://www.rust-lang.org/tools/install>

```bash
brew install \
  rustc-completion
```

### Swift-specific

```bash
brew install \
  swiftlint
```

### Java-specific

```bash
brew install \
  gradle \
  maven
```

```bash
brew install \
  gradle-completion \
  maven-completion
```

### R-specific

```bash
brew install r
```

### Haskell-specific

See:

* <https://www.haskell.org/ghcup/install/>

### OCaml-specific

See:

* <https://ocaml.org/install#linux_mac_bsd>

Graphical applications
------------------------------------------------------------------------

### Office

 * Pages
 * Numbers
 * Keynote
 * ONLYOFFICE
 * GPGTools

### Creativity

 * Adobe Creative Cloud
 * Affinity
 * GIMP
 * Blender
 * GarageBand
 * iMovie
 * MuseScore

### Scientific

 * MacTeX
 * Mendeley
 * Positron
 * Isabelle/HOL

### Utilities

 * Updatest
 * AppCleaner
 * Amphetamine

### Development

 * Xcode
 * XQuartz
 * Google Chrome
 * Mozilla Firefox
 * Microsoft Visual Studio Code
 * JetBrains DataGrip
 * JetBrains IntelliJ IDEA
 * Burp Suite
