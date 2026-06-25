Red Hat Enterprise Linux setup note
========================================================================

Initial setup
------------------------------------------------------------------------

### Installer Selection

 * Language & Keyboard
   * Japanese
 * Software Selection
   * Server with GUI
   * Development Tools
   * Performance tools
   * Debugging Tools
   * Virtualization Host (Optional)
 * Partitioning
   * `/boot/efi`: 1GiB
   * `/boot`: 2 GiB
   * `swap`: 8-16 GiB
   * `/var/crash`: 8-16 GiB
   * rl (w/ LUKS)
     * `rl-root`: `/`: 200 GiB
     * `rl-log`: `/var/log`: 50 GiB
     * `rl-libvirt`: `/var/lib/libvirt`: 200 GiB -

```bash
sudo dnf group install -y "Server with GUI"
sudo dnf group install -y "Development"
sudo dnf group install -y "Performance"
sudo dnf group install -y "Debugging"
sudo dnf group install -y "Virtualization Host"
```

### Optional: install SSH keys

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
vim ~/.ssh/authorized_keys
```

### Optional: enable proxy

```bash
sudo vim /etc/environment
```

```bash
sudo vim /etc/yum.conf
```

### Optional: install root CA certificates

Place certs under `/etc/pki/ca-trust/source/anchors/`.

Then,

```bash
sudo update-ca-trust extract
```

### Enable Subscription

```bash
sudo hostnamectl set-hostname HOSTNAME
sudo subscription-manager register
sudo subscription-manager attach
```

### Prepare essential utils

```bash
sudo dnf install -y vim tmux zsh
```

```bash
sudo dnf install -y yum-utils
```

### Enable automatic updates

```bash
sudo dnf install -y dnf-automatic
```

```bash
sudo vim /etc/dnf/automatic.conf
```

```bash
sudo systemctl enable --now dnf-automatic.timer
```

### Enable time syncing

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

### Optional: disable firewalld

```bash
sudo systemctl disable --now firewalld.service
```

### Optional: disable SELinux

```bash
sudo grubby --update-kernel=ALL --args="selinux=0"
```

```
sudo vim /etc/selinux/config
```

### Optional: disable graphical boot

```bash
sudo grubby --update-kernel=ALL --remove-args="quiet rhgb"
```

### Optional: disable graphical environment

```bash
sudo systemctl set-default multi-user.target
sudo systemctl isolate multi-user.target
```

### Optional: enable serial console

```bash
for tty in /dev/ttyS*; do echo $tty > $tty; done
```

```bash
sudo grubby --update-kernel=ALL --args="console=ttyS*,115200 console=tty0"
```

### Optional: enable HugePage

```bash
sudo mkdir -p /etc/tuned/virtual-host-custom
sudo vim /etc/tuned/virtual-host-custom/tuned.conf
```

```ini
[main]
include=virtual-host

[bootloader]
cmdline="default_hugepagesz=1G hugepagesz=1G hugepages=..."
```

then,

```bash
sudo tuned-adm profile virtual-host-custom
```

### Enable SysRq key

```bash
sudo sysctl -w kernel.sysrq=1 | sudo tee /etc/sysctl.d/98-sysrq.conf
```

### Enable kdump

```bash
sudo kdumpctl estimate
```

```bash
sudo mkfs.xfs ...
sudo xfs_admin -u ...
```

```bash
sudo vim /etc/fstab
```

```bash
sudo vim /etc/kdump.conf
```

```text
xfs UUID=
path /
```

```bash
sudo systemctl enable --now kdump.service
sudo systemctl restart kdump.service
```

```bash
echo c > /proc/sysrq-trigger
```

### Optional: create bridge

```bash
sudo nmcli connection add type bridge con-name br0 ifname br0
sudo nmcli con modify br0 ipv6.method disabled
sudo nmcli con modify br0 ipv4.method disabled
IF_SLAVE_NAME=...
sudo nmcli con del ${IF_SLAVE_NAME}
sudo nmcli connection add type ethernet slave-type bridge con-name ${IF_SLAVE_NAME} ifname ${IF_SLAVE_NAME} master br0
sudo nmcli con up br0
```

```xml
<network>
  <name>br0</name>
  <forward mode='bridge'/>
  <bridge name='br0'/>
</network>
```

```bash
sudo virsh net-define br0.xml
sudo virsh net-autostart br0
sudo virsh net-start br0.xml
```

### Optional: define pool

```xml
<pool type='logical'>
  <name>rl</name>
  <source>
    <name>rl</name>
    <format type='lvm2'/>
  </source>
  <target>
    <path>/dev/rl</path>
  </target>
</pool>
```

```bash
sudo virsh pool-define rl.xml
sudo virsh pool-autostart rl
sudo virsh pool-start rl
```

```xml
<pool type='dir'>
  <name>default</name>
  <source>
  </source>
  <target>
    <path>/var/lib/libvirt/images</path>
    <permissions>
      <mode>0711</mode>
      <owner>0</owner>
      <group>0</group>
      <label>system_u:object_r:virt_image_t:s0</label>
    </permissions>
  </target>
</pool>
```

```bash
sudo virsh pool-define default.xml
sudo virsh pool-autostart default
sudo virsh pool-start default
```

### Optional: install network filesystems

```bash
sudo dnf install -y cifs-utils nfs-utils
```

### Optional: enable Cockpit web console

```bash
sudo dnf install -y cockpit
sudo systemctl enable --now cockpit.socket
```

```bash
sudo vim /etc/cockpit/disallowed-users
```

```bash
sudo dnf install -y cockpit-pcp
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

### Optional: Enable TPM-based unlocking

```bash
sudo dnf install clevis-luks
sudo clevis luks bind -d /dev/... tpm2 '{"hash":"sha256","key":"rsa"}'
sudo dnf install clevis-dracut
sudo clevis luks list -d /dev/...
sudo dracut -fv --regenerate-all
```

### Optional: modify LVM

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

### Optional: update folder names

```bash
LANG=C xdg-user-dirs-gtk-update
```

### Refresh dnf packages

```bash
sudo dnf update -y; sudo dnf autoremove -y
```

Console applications
------------------------------------------------------------------------

See: [[Setup note: Ubuntu]]
