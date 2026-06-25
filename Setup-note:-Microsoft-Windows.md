Microsoft Windows setup note
========================================================================

Initial setup
------------------------------------------------------------------------

### System configs

* Enable developer mode
* Enable sudo

### Install PowerToys

See:

* <https://learn.microsoft.com/ja-jp/windows/powertoys/>

### Install Windows Terminal

See:

* <https://learn.microsoft.com/ja-jp/windows/terminal/>

### Install Windows Package Manager (winget)

See:

* <https://learn.microsoft.com/ja-jp/windows/package-manager/winget/>
* <https://devolutions.net/unigetui/>

### Enable Hyper-V

See:

* <https://learn.microsoft.com/ja-jp/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v/>

### Enable WSL2

See:

* <https://learn.microsoft.com/ja-jp/windows/wsl/install>
* <https://learn.microsoft.com/ja-jp/windows/wsl/install-manual>

### Update WSL2

```powershell
wsl --update
```

### Install wslu

For Ubuntu:

```bash
# add ppa if needed
sudo add-apt-repository ppa:wslutilities/wslu
sudo apt install -y wslu
```

For RHELs:

```bash
sudo dnf copr enable wslutilities/wslu
sudo dnf install wslu
```

See:

* <https://wslutiliti.es/wslu/install.html>

### Enable WSL tweaks

For Ubuntu:

```bash
sudo apt purge -y \
  landscape-client \
  landscape-common \
  snapd \
  ubuntu-pro-client
```

```bash
sudo systemctl disable --now unattended-upgrades.service
sudo systemctl disable --now apt-daily.timer apt-daily-upgrade.timer
sudo systemctl mask apt-daily.service apt-daily-upgrade.service
sudo systemctl mask --now packagekit.service
sudo systemctl disable --now motd-news.timer motd-news.service
sudo systemctl disable --now apport.service apport-autoreport.timer
sudo systemctl mask e2scrub_reap.service e2scrub_all.timer
```

```bash
sudo tee /etc/environment.sh >/dev/null <<'EOF'
# Shared loader: export KEY=VALUE pairs from /etc/environment.
# Sourced by /etc/zsh/zshenv (all zsh) and /etc/profile.d/load-environment.sh
# (POSIX login shells). WSL2 launches shells via its relay path, bypassing
# PAM/pam_env, so /etc/environment is not auto-loaded there (unlike sudo/ssh,
# which go through PAM). PATH is skipped: WSL init already built it.
# Keep this POSIX sh so both interpreters can source it.
if [ -r /etc/environment ]; then
  while IFS= read -r _envline; do
    case $_envline in
      ''|'#'*|PATH=*) continue ;;
      *=*)
        _envkey=${_envline%%=*}
        _envval=${_envline#*=}
        case $_envval in
          '"'*'"') _envval=${_envval#\"}; _envval=${_envval%\"} ;;
        esac
        export "$_envkey=$_envval"
        ;;
    esac
  done < /etc/environment
  unset _envline _envkey _envval
fi
EOF
```

```bash
echo "[ -r /etc/environment.sh ] && emulate sh -c '. /etc/environment.sh'" | sudo tee -a /etc/zsh/zshenv >/dev/null
```

```bash
sudo tee /etc/profile.d/load-environment.sh >/dev/null <<'EOF'
[ -r /etc/environment.sh ] && . /etc/environment.sh
EOF
```

### Enable Ubuntu automatic updates

On the Task Scheduler, define a task to run the command below on PowerShell (in Privileged mode):

```powershell
wsl --distribution Ubuntu --user root --cd ~ -- /bin/zsh -c "sudo apt update; sudo apt upgrade -y; sudo apt autoremove -y; sudo apt autoclean"
```

See also:

* <https://gist.github.com/takumaw/eaa751aa41a3ba5dbd941b45b659df6e>

### Enable WSL2-Hyper-V access

On the Task Scheduler, define a task to run the command below on PowerShell (in Privileged mode):

```powershell
wsl --distribution Ubuntu --user root --cd ~ -- true
Get-NetIPInterface |
  where {$_.InterfaceAlias -eq 'vEthernet (WSL)' -or $_.InterfaceAlias -eq 'vEthernet (Default Switch)'} |
  Set-NetIPInterface -Forwarding Enabled
```

See also:

* <http://ogawa.s18.xrea.com/tdiary/20201208p01.html>
* <https://gist.github.com/takumaw/693f1e1071ed3b0f79d981c7c4ec7866>

### Allow internet access from WSL through firewall

See:

* <https://learn.microsoft.com/en-my/windows/wsl/faq#why-do-i-not-have-internet-access-from-wsl->
* <https://knowledge.broadcom.com/external/article/250344/windows-subsystem-for-linux-v2-windows.html>

### Tweak Explorer

See:
* [Add or Remove Folders in File Explorer Navigation Pane in Windows 11 | Windows 11 Forum](https://www.elevenforum.com/t/add-or-remove-folders-in-file-explorer-navigation-pane-in-windows-11.15704/)
* [Add or Remove Gallery in File Explorer Navigation Pane in Windows 11 | Windows 11 Forum](https://www.elevenforum.com/t/add-or-remove-gallery-in-file-explorer-navigation-pane-in-windows-11.14178/)
* [Add or Remove OneDrive in Navigation Pane of File Explorer in Windows 11 | Windows 11 Forum](https://www.elevenforum.com/t/add-or-remove-onedrive-in-navigation-pane-of-file-explorer-in-windows-11.2478/)

With [Winaero Tweaker](https://winaerotweaker.com/):

* Behavior
  * Ads and unwanted apps
    * Remove ads
* Context menu
  * Run as always visible
    * Add "Run as different user" to the Start Menu
* File Explorer
  * Customize "This PC" folders
    * Add cloud drives
  * Navigation pane - default items
    * Remove gallery

Console applications
------------------------------------------------------------------------

Setup console applications inside WSL2.

See: [[Setup note: Ubuntu]]

Graphical applications
------------------------------------------------------------------------

### Office

 * Microsoft Office
 * Microsoft OneNote
 * Microsoft To-Do
 * Microsoft Whiteboard
 * Adobe Reader
 * Gpg4win

### Creativity

 * Adobe Creative Cloud
 * Affinity
 * GIMP
 * Blender
 * Audacity
 * MuseScore

### Scientific

 * TeX Live
 * Mendeley
 * Positron
 * Isabelle/HOL

### Utilities

 * Microsoft PowerToys
 * Microsoft Power Automate

### Development

 * Git for Windows
 * Google Chrome
 * Mozilla Firefox
 * Microsoft Visual Studio Code
 * JetBrains DataGrip
 * JetBrains IntelliJ IDEA
 * Wireshark
 * Burp Suite
