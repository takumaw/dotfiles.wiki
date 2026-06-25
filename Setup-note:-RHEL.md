RHEL setup note
========================================================================

Initial setup
------------------------------------------------------------------------

### Installer selection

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

### Install SSH keys (optional)

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
echo "ssh-ed25519 AAAAC3..." >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

### Enable proxy (optional)

```bash
sudo tee -a /etc/environment <<'EOF'
http_proxy="http://HOST:PORT"
https_proxy="http://HOST:PORT"
no_proxy="localhost,127.0.0.1"
EOF
```

```bash
echo "proxy=http://HOST:PORT" | sudo tee -a /etc/dnf/dnf.conf
```

### Install root CA certificates (optional)

Place certs under `/etc/pki/ca-trust/source/anchors/`.

Then,

```bash
sudo update-ca-trust extract
```

### Enable subscription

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
sudo sed -i 's/apply_updates = no/apply_updates = yes/' /etc/dnf/automatic.conf
grep apply_updates /etc/dnf/automatic.conf
```

```bash
sudo systemctl enable --now dnf-automatic.timer
```

### Enable time syncing

```bash
sudo dnf install -y chrony
```

```bash
# Comment out default pools and add custom server
sudo sed -i 's/^pool/# pool/' /etc/chrony.conf
echo "server YOUR_NTP_SERVER iburst" | sudo tee -a /etc/chrony.conf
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

### Disable firewalld (optional)

```bash
sudo systemctl disable --now firewalld.service
```

### Disable SELinux (optional)

```bash
sudo grubby --update-kernel=ALL --args="selinux=0"
```

```bash
sudo sed -i 's/SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config
grep SELINUX= /etc/selinux/config
```

### Disable graphical boot (optional)

```bash
sudo grubby --update-kernel=ALL --remove-args="quiet rhgb"
```

### Disable graphical environment (optional)

```bash
sudo systemctl set-default multi-user.target
sudo systemctl isolate multi-user.target
```

### Enable serial console (optional)

```bash
for tty in /dev/ttyS*; do echo $tty > $tty; done
```

```bash
sudo grubby --update-kernel=ALL --args="console=ttyS*,115200 console=tty0"
```

### Enable HugePage (optional)

```bash
sudo mkdir -p /etc/tuned/virtual-host-custom
sudo tee /etc/tuned/virtual-host-custom/tuned.conf <<'EOF'
[main]
include=virtual-host

[bootloader]
cmdline="default_hugepagesz=1G hugepagesz=1G hugepages=..."
EOF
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
# Add partition to /etc/fstab (e.g. for /var/crash)
echo "UUID=YOUR_UUID /var/crash xfs defaults 0 0" | sudo tee -a /etc/fstab
```

```bash
# Configure kdump.conf
sudo tee /etc/kdump.conf <<'EOF'
xfs UUID=YOUR_UUID
path /
EOF
```

```bash
sudo systemctl enable --now kdump.service
sudo systemctl restart kdump.service
```

```bash
echo c > /proc/sysrq-trigger
```

### Create bridge (optional)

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
sudo virsh net-start br0
```

### Define pool (optional)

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

### Install network filesystems (optional)

```bash
sudo dnf install -y cifs-utils nfs-utils
```

### Enable Cockpit web console (optional)

```bash
sudo dnf install -y cockpit
sudo systemctl enable --now cockpit.socket
```

```bash
# Allow root login to Cockpit if needed (comment out root)
sudo sed -i 's/^root$/#root/' /etc/cockpit/disallowed-users
cat /etc/cockpit/disallowed-users
```

```bash
sudo dnf install -y cockpit-pcp
```

### Disable resource stat (optional)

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

### Enable TPM-based unlocking (optional)

```bash
sudo dnf install clevis-luks
sudo clevis luks bind -d /dev/... tpm2 '{"hash":"sha256","key":"rsa"}'
sudo dnf install clevis-dracut
sudo clevis luks list -d /dev/...
sudo dracut -fv --regenerate-all
```

### Modify LVM (optional)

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

### Update folder names (optional)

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
