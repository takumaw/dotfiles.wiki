Microsoft Windows Setup Note
========================================================================

Initial Setup
------------------------------------------------------------------------

### Installer Selection

TBD

### System Configs

TBD

### Install PowerToys

See:

* <https://learn.microsoft.com/ja-jp/windows/powertoys/>

### Install Windows Terminal

See:

* <https://learn.microsoft.com/ja-jp/windows/terminal/>

### Install Windows Package Manager (winget)

See:

* <https://learn.microsoft.com/ja-jp/windows/package-manager/winget/>

### Enable Hyper-V

See:

* <https://learn.microsoft.com/ja-jp/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v>

### Enable WSL2

See:

* <https://learn.microsoft.com/ja-jp/windows/wsl/install>
* <https://learn.microsoft.com/ja-jp/windows/wsl/install-manual>

### Update WSL2

Run on PowerShell in Priviledged mode:

```powershell
wsl --update
```

This also enables WSLg.

* <https://github.com/microsoft/wslg>

If you are behind WSUS, see:

* <https://community.spiceworks.com/how_to/138033-wsus-bypass-to-windows-updates-online>

### Enable systemd

Seel

* <https://learn.microsoft.com/ja-jp/windows/wsl/systemd>

### Fix systemd units known to fail

```bash
sudo systemctl disable --now apparmor.service
sudo systemctl disable --now cloud-init.service
sudo systemctl disable --now multipathd.service
sudo systemctl disable --now ssh.service
```

```bash
sudo e2label $(findmnt --target / --output SOURCE --noheadings) cloudimg-rootfs
```

See:

* <https://github.com/arkane-systems/genie/wiki/Systemd-units-known-to-be-problematic-under-WSL>

### Install wslu

```bash
sudo add-apt-repository ppa:wslutilities/wslu
sudo apt update
sudo apt install -y wslu
```

See:

* <https://wslutiliti.es/wslu/install.html>

### Disabling newer kernel warning

Put `/etc/needrestart/conf.d/kernelhints.conf` on Ubuntu:

```
$nrconf{kernelhints} = -1;
```

See also:

* <https://serverfault.com/questions/743707/how-to-disable-the-newer-kernel-warning-in-debian-jessie>

### Enable Ubuntu Automatic Update

On the Task Scheduler, define a task to run the command below on PowerShell (in Priviledged mode):

```powershell
wsl --distribution Ubuntu --user root --cd ~ -- /bin/zsh -c " sudo apt update; sudo apt upgrade -y; sudo apt autoremove -y; sudo apt autoclean"
```

See also:

* <https://gist.github.com/takumaw/eaa751aa41a3ba5dbd941b45b659df6e>

### Enable WSL2-Hyper-V access

On the Task Scheduler, define a task to run the command below on PowerShell (in Priviledged mode):

```powershell
wsl --distribution Ubuntu --user root --cd ~ -- true
Get-NetIPInterface |
  where {$_.InterfaceAlias -eq 'vEthernet (WSL)' -or $_.InterfaceAlias -eq 'vEthernet (Default Switch)'} |
  Set-NetIPInterface -Forwarding Enabled
```

See also:

* <http://ogawa.s18.xrea.com/tdiary/20201208p01.html>
* <https://gist.github.com/takumaw/693f1e1071ed3b0f79d981c7c4ec7866>

### Allow firewall to access to the Internet from WSL

See:

* <https://learn.microsoft.com/en-my/windows/wsl/faq#why-do-i-not-have-internet-access-from-wsl->
* <https://knowledge.broadcom.com/external/article/250344/windows-subsystem-for-linux-v2-windows.html>

Console Applications
------------------------------------------------------------------------

Setup console applications inside WSL2.

See: [Ubuntu Setup Note](Ubuntu.md).

Graphical Applications
------------------------------------------------------------------------

### Web & Email

 * Google Chrome
 * Gpg4win
 * Microsoft Edge
 * Mozilla Firefox
 * Mozilla Thunderbird

### Office & Documents

 * Adobe Reader
 * LibreOffice
 * LyX
 * Mendeley Reference Manager
 * Microsoft Office
 * Microsoft OneNote
 * Microsoft Teams
 * Microsoft To-Do
 * Microsoft Whiteboard
 * Notepad++
 * TeX Live

### Creativity

 * Adobe Creative Cloud
 * Audacity
 * Blender
 * GIMP
 * Inkscape

### Online Storage

 * Microsoft OneDrive

### Utilities

 * 7-Zip
 * Caffeine
 * Everything
 * KC Softwares SUMo
 * KC Softwares DUMo

### Development

 * Burp Suite
 * Cyberduck
 * DBeaver
 * Docker Desktop for Windows
 * Electron Fiddle
 * Git for Windows
 * JetBrains Datagrip
 * JetBrains IntelliJ IDEA
 * JetBrains PyCharm
 * Micsoroft Visual Studio
 * Micsoroft Visual Studio Code
 * MongoDB Compass
 * PowerShell Core
 * Sourcetree
 * TigerVNC
 * WinSCP
 * Wireshark

### Scientific

 * Isabelle/HOL
