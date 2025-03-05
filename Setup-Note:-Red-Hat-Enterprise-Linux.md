Red Hat Enterprise Linux Setup Note
========================================================================

Initial Setup
------------------------------------------------------------------------

### Installer Selection

 * Language & Keyboard
   * Japanese
 * Software Selection
   * Server with GUI
   * Development Tools
   * Perfoemance Tools
   * Debugging Tools

```bash
sudo dnf group install "Server with GUI"
sudo dnf group install "Development"
sudo dnf group install "Performance"
sudo dnf group install "Debugging"
```

### Optional: Enable Proxy

```bash
sudo vim /etc/environment
# set *_proxy environmental variables
```

### Enable Subscription

```bash
sudo hostnamectl set-hostname HOSTNAME
sudo subscription-manager config --server.proxy_hostname=PROXY_HOST --server.proxy_port=PROXY_PORT
sudo subscription-manager register
sudo subscription-manager attach
```

### Prepare Essential Utils

```bash
sudo dnf install -y vim tmux zsh
```

```bash
sudo dnf install -y yum-utils
```

### Enable Automatic Update

```bash
sudo dnf install -y dnf-automatic
```

```bash
sudo vim /etc/dnf/automatic.conf
```

```bash
sudo systemctl enable --now dnf-automatic.timer
```

### Enable Time Syncing

```bash
sudo dnf install -y chrony
```

```bash
sudo vim /etc/chrony.conf
# => modify ntp server(s)
```

```bash
sudo systemctl enable chronyd.service
sudo systemctl restart chronyd.service
sudo chronyc -a makestep
```

Or,

```bash
sudo systemctl disable --now chronyd.service
```

### Optional: Install Root CA Certificates

Place certs under `/etc/pki/ca-trust/source/anchors/`.

Then,

```bash
sudo update-ca-trust extract
```

### Optional: Update Folder Names

```bash
LANG=C xdg-user-dirs-gtk-update
```

### Optional: Install Network Filesystems

```bash
sudo dnf install -y cifs-utils nfs-utils
```

### Optional: Enable Cockpit Web Console

```bash
sudo dnf install -y cockpit
sudo systemctl enable --now cockpit.socket
```

### Optional: Disable Graphical Boot

```bash
sudo grubby --update-kernel=ALL --remove-args="quiet rhgb"
```

### Optional: Disable SELinux

```bash
sudo grubby --update-kernel=ALL --args="selinux=0"
```

### Optional: Disable resource stat

```bash
sudo systemctl disable --now pmlogger_daily.timer
sudo systemctl disable --now pmlogger_daily_report.timer
sudo systemctl disable --now pmlogger_daily_report-poll.timer
sudo systemctl disable --now pmcd.service pmie.service pmlogger.service
sudo systemctl disable --now sysstat.service
```

```bash
cd /var/log/pcp/pmlogger
# delete hostname's folder

sudo rm -rf /var/log/sa/*
```

### Optional: Modify LVM

```bash
sudo swapoff --all
sudo lvresize --fs ignore -L {SIZE} /dev/mapper/{VG}-swap
sudo mkswap /dev/mapper/*-swap
sudo swapon --all
```

```bash
sudo lvextend -l +100%FREE {VG}/root
sudo xfs_growfs /
```

### Refresh dnf packages

```bash
sudo dnf update -y; sudo dnf autoremove -y
```

Console Applications
------------------------------------------------------------------------

See: [Ubuntu Setup Note](Ubuntu.md).
