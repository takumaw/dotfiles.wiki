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

### Configure WSL2

On Windows, `%USERPROFILE%\.wslconfig`:

```ini
[wsl2]
autoProxy=false

[experimental]
sparseVhd=true
hostAddressLoopback=true
```

`hostAddressLoopback` only takes effect in mirrored networking mode; it is kept so that switching to mirrored mode needs no further change.

In the distribution, `/etc/wsl.conf` (systemd is off; mounting `/` as recursively shared is for Podman):

```bash
sudo tee /etc/wsl.conf <<'EOF'
[boot]
systemd=false
command=mount --make-rshared /

[automount]
options="umask=022"
EOF
```

Then run `wsl --shutdown` on Windows to apply both.

See:

* <https://learn.microsoft.com/ja-jp/windows/wsl/wsl-config>

### Enable WSL tweaks

For Ubuntu:

```bash
# unattended-upgrades never runs without systemd; upgrade by hand instead
sudo apt purge -y \
  landscape-client \
  landscape-common \
  snapd \
  ubuntu-pro-client \
  unattended-upgrades
```

Only if systemd is enabled:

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
sudo tee /etc/environment.sh <<'EOF'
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
echo "[ -r /etc/environment.sh ] && emulate sh -c '. /etc/environment.sh'" | sudo tee -a /etc/zsh/zshenv
```

```bash
sudo tee /etc/profile.d/load-environment.sh <<'EOF'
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

### Enable SSH agent relay (Windows OpenSSH agent → WSL2)

wsl2-ssh-agent exposes the Windows OpenSSH agent to WSL2 as a UNIX socket.
The relay does not care how keys get into the agent: load them with KeePassXC or with `ssh-add` (below).

On PowerShell (in Privileged mode):

```powershell
Set-Service ssh-agent -StartupType Automatic
Start-Service ssh-agent
```

Load keys into the agent, either:

* With KeePassXC, which adds the keys while the database is unlocked:
  * Settings → SSH Agent
    * Enable SSH Agent integration
    * Use OpenSSH (not Pageant)
  * For each key entry: SSH Agent → Add key to agent when database is opened/unlocked
* With `ssh-add` on Windows (not in Privileged mode). The agent keeps the keys in the registry (`HKCU\Software\OpenSSH\Agent\Keys`) across reboots:

  ```powershell
  ssh-add $env:USERPROFILE\.ssh\<key>
  ```

On WSL2:

```bash
curl -fsSLO https://github.com/mame/wsl2-ssh-agent/releases/download/v0.9.7/wsl2-ssh-agent
curl -fsSLO https://github.com/mame/wsl2-ssh-agent/releases/download/v0.9.7/checksums.txt
grep ' wsl2-ssh-agent$' checksums.txt | sha256sum -c -
sudo install -m 755 wsl2-ssh-agent /usr/local/bin/wsl2-ssh-agent
```

Put it in `/etc/zsh/zshenv`, not `zshrc`, so that non-interactive shells (e.g. `wsl --shell-type login <<'EOF'` from Windows, `wsl -e zsh -c ...`) also get `SSH_AUTH_SOCK`.
Skip root (zshenv is read by root shells too, e.g. scheduled `wsl --user root ...` jobs) and keep an inherited `SSH_AUTH_SOCK` (e.g. a forwarded agent).

```bash
sudo tee -a /etc/zsh/zshenv <<'EOF'

# wsl2-ssh-agent: bridge to Windows OpenSSH agent
if [[ $EUID -ne 0 && -z "$SSH_AUTH_SOCK" && -x /usr/local/bin/wsl2-ssh-agent ]]; then
  eval "$(/usr/local/bin/wsl2-ssh-agent)"
fi
EOF
```

Check on a new shell:

```bash
ssh-add -l
```

See:

* <https://github.com/mame/wsl2-ssh-agent>
* <https://keepassxc.org/docs/KeePassXC_UserGuide#_ssh_agent>

### Enable Secret Service backed by Windows Credential Manager (credrelay)

WSL2 has no PAM login, so gnome-keyring's login keyring is never unlocked and apps (Chrome, gh, glab, Python keyring) either prompt for a new keyring password or fall back to plaintext.
credrelay serves `org.freedesktop.secrets` on the session bus and stores every secret in the Windows Credential Manager, which Windows unlocks at logon.

Notes:

* systemd is not required. The D-Bus activation file starts credrelay on demand and again after it exits. The file in `/usr/local/share` takes precedence over gnome-keyring's in `/usr/share`.
* Chrome and Python keyring only honor `DBUS_SESSION_BUS_ADDRESS`, so `/etc/zsh/zshenv` exports the address of the session bus that WSLg autolaunches via X11. Chrome started without it can't decrypt cookies encrypted with the keyring key (`v11`).
* Credential names: gh and glab use the go-keyring format (`gh:github.com:<user>`, `glab:<host>:token:`), shared with their Windows builds. Others are `credrelay:<attributes>`.

On WSL2:

```bash
v=v0.1.2
for f in credrelay-client-linux-amd64 credrelay-server-windows-amd64.exe SHA256SUMS; do
  curl -fsSLO "https://github.com/SvarogLab/credrelay/releases/download/$v/$f"
done
grep -E ' credrelay-(client-linux-amd64|server-windows-amd64\.exe)$' SHA256SUMS | sha256sum -c -
sudo install -m 755 credrelay-client-linux-amd64 /usr/local/bin/credrelay-client
sudo install -m 755 credrelay-server-windows-amd64.exe /usr/local/bin/credrelay-server.exe
```

```bash
sudo install -d -m 755 /usr/local/share/dbus-1/services
sudo tee /usr/local/share/dbus-1/services/org.freedesktop.secrets.service <<'EOF'
[D-BUS Service]
Name=org.freedesktop.secrets
Exec=/usr/local/bin/credrelay-client --server-exe /usr/local/bin/credrelay-server.exe
EOF
```

```bash
sudo tee -a /etc/zsh/zshenv <<'EOF'

# Export the session bus that WSLg autolaunches via X11, for clients that
# only honor DBUS_SESSION_BUS_ADDRESS (e.g. Chrome, Python keyring).
# First drop an inherited address whose bus is gone: shells that outlive a WSL
# restart keep the old one. Connect to it rather than test for the file, since
# dead socket files stay in /tmp across restarts.
if [[ "$DBUS_SESSION_BUS_ADDRESS" == unix:path=* ]] && zmodload zsh/net/socket 2>/dev/null; then
  () {
    local REPLY
    if zsocket "${${DBUS_SESSION_BUS_ADDRESS#unix:path=}%%,*}" 2>/dev/null; then
      exec {REPLY}>&-
    else
      unset DBUS_SESSION_BUS_ADDRESS
    fi
  }
fi
if [[ -z "$DBUS_SESSION_BUS_ADDRESS" && -n "$DISPLAY" && -x /usr/bin/dbus-launch ]]; then
  eval "$(dbus-launch --autolaunch="$(</etc/machine-id)" --sh-syntax --close-stderr 2>/dev/null)"
fi
EOF
```

Restart WSL2 so that gnome-keyring, if already activated, releases the bus name:

```powershell
wsl --shutdown
```

Move tokens into the keyring (on a new shell):

```bash
gh auth login
glab auth login --hostname <host> --stdin --use-keyring < <file-containing-PAT>
```

Check:

```bash
gh auth status   # shows "(keyring)"
cmd.exe /c 'cmdkey /list:gh:* & cmdkey /list:glab:* & cmdkey /list:credrelay*'
```

Rollback: remove the activation file and stop `credrelay-client`; gnome-keyring is activated again on the next request. Chrome cookies written as `v11` become unreadable, so log in again.

See:

* <https://github.com/SvarogLab/credrelay>
* <https://github.com/microsoft/WSL/issues/4254>

### Use Git Credential Manager from WSL2

Let Git on WSL2 use Git Credential Manager from Git for Windows, so that HTTPS credentials are stored in the Windows Credential Manager and shared with Git on Windows.
Requires Git for Windows.

On WSL2:

```bash
sudo git config --system credential.helper '/mnt/c/Program\ Files/Git/ucrt64/bin/git-credential-manager.exe'
```

The path depends on the Git for Windows layout.
Recent releases (confirmed with 2.56.1) ship GCM under `ucrt64`; older ones used `mingw64`.
When Git for Windows switches layouts, the old path stops existing and HTTPS authentication on WSL2 fails with `git-credential-manager.exe: not found`, so update the path after upgrading Git for Windows.

GCM runs as a Windows application, so it reads its own settings (such as `credential.provider`) from the Git for Windows configuration (`%USERPROFILE%\.gitconfig`), not from the WSL2 one.

Check:

```bash
git config --show-origin --get-all credential.helper
sh -c "$(git config --system --get credential.helper) --version"
```

See:

* <https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/wsl.md>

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
