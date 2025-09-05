# Overview

PsychopompOS is a GNU/Linux distribution derived from Debian 13 (Trixie), engineered for server environments and cybersecurity operations.

## Key Features
- Debian 13 base with full repository compatibility.
- Preinstalled LAMP stack (Apache2, MariaDB, PHP with common modules).
- Secure mail server (Postfix, Dovecot, Roundcube with extra plugins).
- Security tools: UFW, Fail2ban, nmap, tcpdump, arp-scan, mtr, netcat-openbsd.
- Development tools: Python 3, OpenJDK 17, Node.js, npm, Git, build-essential.
- Bundled local `.deb` packages: phpMyAdmin, Webmin, tgpt CLI tool.
- Optimized defaults and branding.

## Intended Use Cases
- Web hosting and application deployment.
- Secure mail server hosting.
- Development and CI/CD environments.
- Cybersecurity labs and training.
- Network monitoring and management.
```

---

## 📄 **Wiki Page: Security**
```markdown
# Security Guidelines

PsychopompOS ships with a hardened baseline, but further configuration is recommended.

## Firewall (UFW)
- Default: deny incoming, allow outgoing.
- Allow only required ports.

## Fail2ban
- Enabled for SSH, Postfix, and Dovecot.
- Config file: `/etc/fail2ban/jail.local`

## SSH
- Disable root login.
- Use key-based authentication.
- Change default SSH port if desired.

## Updates
- Regularly run:
```bash
sudo apt update && sudo apt upgrade -y
```

## Monitoring
- Use `logwatch` for daily reports.
- Monitor network with `vnstat`, `iftop`, and `mtr`.
```

---

## 📄 **Wiki Page: Packages**
```markdown
# Package List

PsychopompOS includes all standard Debian 13 packages plus the following:

## Web Server & Database
- apache2, apache2-utils, libapache2-mod-php
- mariadb-server, mariadb-client
- php-cli, php-common, php-mysql, php-curl, php-gd, php-xml, php-mbstring, php-zip, php-intl, php-bcmath, php-imagick

## Mail Server & Webmail
- postfix
- dovecot-imapd, dovecot-pop3d, dovecot-lmtpd
- roundcube, roundcube-plugins-extra
- mailutils

## Development Tools
- python3, python3-pip, python3-venv, python3-dev
- openjdk-17-jdk
- nodejs, npm
- git, build-essential, make, cmake

## Networking & Security
- curl, wget, aria2
- net-tools, iproute2
- openssh-server, vsftpd, lftp, rsync
- htop, screen, tmux
- ufw, fail2ban
- nmap, traceroute, telnet, dnsutils, whois
- arp-scan, ethtool, tcpdump, iftop, vnstat, mtr, netcat-openbsd

## Compression & Archiving
- zip, unzip, p7zip-full, tar, xz-utils

## Editors & Utilities
- nano, vim, mc
- bash-completion, tree, ncdu
- man-db, manpages, mlocate

## Additional Tools
- gnupg, gnupg2
- logwatch, needrestart
- certbot, python3-certbot-apache
- software-properties-common, lsb-release, ca-certificates, openssl, apt-transport-https

## Bundled Local `.deb` Packages
- phpMyAdmin
- Webmin
- tgpt CLI tool
```

---

## 📄 **Wiki Page: Installation**
```markdown
# Installation Guide

## Requirements
- Architecture: amd64
- Minimum RAM: 1 GB (2 GB recommended)
- Minimum Storage: 20 GB
- Boot Modes: BIOS and UEFI supported
- Network: Required for package updates and remote administration

## Steps
1. Download the latest PsychopompOS ISO from the [Download page](Download).
2. Create a bootable USB drive using `dd`, Rufus, or BalenaEtcher.
3. Boot from the USB drive.
4. Follow the automated installer prompts.
5. Upon completion, log in with the default user and change the password immediately.

## Notes
- The installer runs in automated mode with predefined settings.
- All core services are enabled by default after installation.
```

---

## 📄 **Wiki Page: Post-install**
```markdown
# Post-Installation Guide

After installing PsychopompOS, perform the following steps:

## 1. Update the System
```bash
sudo apt update && sudo apt upgrade -y
```

## 2. Change Default Passwords
Change passwords for all system and service accounts.

## 3. Configure Firewall
```bash
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw enable
```

## 4. Access Web Interfaces
- phpMyAdmin: `http://<server-ip>/phpmyadmin`
- Webmin: `https://<server-ip>:10000`

## 5. Review Security Settings
See [[Security Guidelines](https://copilot.microsoft.com/chats/Security)](Security) for recommended hardening steps.
```

---

## 📄 **Wiki Page: Download**
```markdown
# Download PsychopompOS

The latest stable release of PsychopompOS is available on SourceForge.

[⬇️ Download PsychopompOS ISO](https://sourceforge.net/projects/psychopompos/files/latest/download)

Verify the integrity of the ISO after download:
```bash
sha256sum -c PsychopompOS.iso.sha256
```
```

---

## 🔗 Come linkare la Wiki dal README

Nel `README.md`, sotto la sezione **📂 Documentation**, aggiungi:

```markdown
## 📚 Wiki

For full documentation, visit the [PsychopompOS Wiki](../../wiki).

- [Overview](../../wiki/Overview)
- [Security](../../wiki/Security)
- [Packages](../../wiki/Packages)
- [Installation](../../wiki/Installation)
- [Post-install](../../wiki/Post-install)
- [Download](../../wiki/Download)
```

---
