macOS Setup Note
========================================================================

Initial Setup
------------------------------------------------------------------------

### System Preferences

 * Setup FileVault2
 * Setup Networks (Wi-Fis, VPNs, ...)
 * Setup Printers
 * Install Applications
 * Restore Home Directory (`~/Library`, ...)

### Enable Touch ID for sudo

```bash
sudo vim /etc/pam.d/sudo
```

```
auth       sufficient     pam_tid.so
```

or see:

* <https://github.com/artginzburg/sudo-touchid>

### Install Xcode Command Line Tools

```bash
xcode-select --install
```

### Install Homebrew

See:

* <https://brew.sh>

### Refresh Homebrew packages

```bash
brew update && brew upgrade
```

Console Applications
------------------------------------------------------------------------

### Essentials

```bash
brew install \
  fdupes \
  htop \
  p7zip \
  pstree \
  pv \
  rename \
  rsync \
  tmux \
  tree
```

```bash
brew install \
  brew-cask-completion \
  launchctl-completion \
  open-completion \
  zsh-completions
```

### Networking

```bash
brew install \
  corkscrew \
  iperf \
  mitmproxy \
  netcat \
  nmap \
  socat \
  telnet
```

### Text Processing

```bash
brew install \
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

### Graphcics Processing

```bash
brew install \
  graphicsmagick \
  graphviz \
  imagemagick
```

### Automation

```bash
brew install ansible
```

### Remote Management

```bash
brew install ipmitool
```

### Build Tools

```bash
brew install \
  autoconf \
  autogen \
  automake \
  cmake \
  libtool
```

### Source Code Management

```bash
brew install git
```

```bash
brew install subversion
```

```bash
brew install \
  cloc \
  sloccount
```

### Databases

```bash
brew install \
  mysql \
  postgresql@15 \
  sqlite
```

### Terminal-based

```bash
brew install \
  dialog
```

### Python-specific

```bash
brew install \
  python3
```

```bash
brew install \
  keyring \
  pipx
```

```bash
brew install \
  pip-completion
```

```bash
brew install \
  black \
  hatch \
  mypy \
  pipenv \
  poetry \
  ruff
```

### Ruby-specific

```bash
brew install \
  ruby-completion
```

### Java-specific

```bash
brew install --cask temurin17
```

```bash
brew install \
  ant \
  gradle \
  maven
```

```bash
brew install \
  gradle-completion \
  maven-completion
```

### Node-specific

```bash
brew install node 
```

### Rust-specific

```bash
brew install rust
```

```bash
brew install rustc-completion
```

See also:

* <https://www.rust-lang.org/tools/install>

### Go-specific

```bash
brew install go
```

See also:

* <https://go.dev/doc/install>

### Haskell-specific

```bash
brew install \
  cabal-install \
  ghc \
  haskell-stack
```

See also:

* <https://www.haskell.org/ghcup/>

### OCaml-specific

```bash
brew install\
  ocaml \
  opam
```

See also:

* <https://ocaml.org/install>

### Swift-specific

```bash
brew install \
  carthage \
  cocoapods \
  swiftlint
```

Graphical Applications
------------------------------------------------------------------------

### Office

 * Pages & Numbers & Keynotes
 * LibreOffice
 * GPGTools

### Creativity

 * Adobe Creative Cloud
 * GIMP
 * Inkscape
 * Blender
 * Audacity
 * MuseScore
 * GarageBand
 * iMovie

### Scientific

 * MacTeX
 * LyX
 * Mendeley
 * Coq
 * Isabelle/HOL

### Utilities

 * AppCleaner
 * MacUpdater
 * Amphetamine

### Development

 * Xcode
 * XQuartz
 * Google Chrome
 * Mozilla Firefox
 * Micsoroft Visual Studio Code
 * JetBrains DataGrip
 * JetBrains IntelliJ IDEA
 * Eclipse
 * DBeaver
 * Wireshark
 * Burp Suite


Automater Apps & Workflows
------------------------------------------------------------------------

### Reset Launchpad Layout

```bash
/usr/bin/defaults write com.apple.dock ResetLaunchPad -bool true; /usr/bin/killall Dock
```

### Launch Terminal

See:

* <https://dev.to/chanyayun/set-up-keyboard-shortcut-to-open-terminal-in-mac-47f5>

Troubleshooting
------------------------------------------------------------------------

## Homebrew

### Fix owner

```bash
sudo chown -R "$(whoami)":admin /opt/homebrew
chmod -R u+w /opt/homebrew
```
