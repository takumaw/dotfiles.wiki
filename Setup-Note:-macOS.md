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

### Make sudo to ask password everytime

```bash
sudo visudo
```

```
Defaults        timestamp_timeout=0
```

### Install Xcode Command Line Tools

```bash
xcode-select --install
```

### Install Homebrew

See:

* <http://brew.sh/>

```bash
brew tap homebrew/services
brew tap homebrew/command-not-found
brew tap homebrew/cask
brew tap homebrew/cask-versions
```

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
  postgresql \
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

### Java-specific

```bash
brew install --cask temurin8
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

### Web & Email

 * Google Chrome
 * GPGTools
 * Mozilla Firefox
 * Mozilla Thunderbird
 * TorBrowser

### Office & Documents

 * LibreOffice
 * LyX
 * MacTeX
 * Mendeley Reference Manager
 * Microsoft Office
 * Microsoft OneNote
 * Microsoft To-Do
 * TextMate

### Creativity

 * Adobe Creative Cloud
 * Audacity
 * Blender
 * GarageBand
 * GIMP
 * HandBrake
 * Inkscape
 * Kid3
 * MuseScore

### Online Storage

 * Dropbox

### Utilities

 * Amphetamine
 * AppCleaner
 * balenaEtcher
 * Battery Monitor
 * DaisyDisk
 * MacUpdater
 * The Unarchiver
 * TripMode

### Development

 * Burp Suite
 * Cyberduck
 * DBeaver
 * Docker Desktop for Mac
 * Electron Fiddle
 * Emacs
 * iTerm2
 * JamWiFi
 * JetBrains DataGrip
 * JetBrains IntelliJ IDEA
 * JetBrains PyCharm
 * MacVim
 * Micsoroft Visual Studio
 * Micsoroft Visual Studio Code
 * MongoDB Compass
 * Sourcetree
 * VMware Fusion
 * WiFi Explorer
 * Wireshark
 * Xcode
 * XQuartz

### Scientific

 * Isabelle/HOL

Automater Snippets
------------------------------------------------------------------------

### Reset Launchpad Layout

```bash
/usr/bin/defaults write com.apple.dock ResetLaunchPad -bool true; /usr/bin/killall Dock
```
