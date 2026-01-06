# Archlinux configuration protonvpn

- Install [wireguard](https://wiki.archlinux.org/title/WireGuard) arch linux

```sh
sudo pacman -Sy wireguard-tools
```

- please review the [wireguard-linux](https://protonvpn.com/support/wireguard-linux)

- In your protonvpn account, find and download the configuration for wireguard. see the following example and comment out the DNS line for use in Arch Linux

```sh
cp /home/user/Download/fileProtonVpnDownloaded.conf /etc/wireguard/fileProtonVpnDownloaded.conf
```

- Example file.conf wireguard
```
[Interface]
# Key for profile
PrivateKey = KEY
Address = IP/32
#DNS = 8.8.8.8

[Peer]
PublicKey = KEY
AllowedIPs = 0.0.0.0/0, ::/0
Endpoint = IP:PORT
```

## Up wireguard vpn

```sh
sudo wg-quick up /etc/wireguard/fileProtonVpnDownloaded.conf
```

- verify vpn Interface

```sh
ip a
```

- Please check [what is my ip](https://whatismyipaddress.com/)

## Down wireguard vpn

```sh
sudo wg-quick down /etc/wireguard/fileProtonVpnDownloaded.conf
```

## Lisence

- This project is licensed under the **licencia MIT** 

![License: MIT](https://img.shields.io/badge/License-MIT-yellowhttps)
