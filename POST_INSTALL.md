# Post Install

Here is the post-install guide.

## 1. Installing TLP-RDW

For Debian 13 KDE. TLP replaces `power-profiles-daemon` (keep `upower`, KDE needs it).

```bash
sudo tee /etc/apt/sources.list.d/backports.sources > /dev/null <<EOF
Types: deb
URIs: http://deb.debian.org/debian
Suites: trixie-backports
Components: main
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
EOF

sudo apt update
sudo apt install -t trixie-backports tlp tlp-rdw tlp-pd
```

APT should remove `power-profiles-daemon` automatically.

```bash
sudo systemctl enable tlp.service tlp-pd.service NetworkManager-dispatcher.service
sudo systemctl mask systemd-rfkill.service systemd-rfkill.socket
reboot
```

Check that it works:

```bash
sudo tlp-stat -s
```

## 2. Updating the kernel

The installer is sometimes built on an old kernel. You can update it using the **Mise à jour Permux** program, or by opening a terminal and running **`sudo permux update`**.
