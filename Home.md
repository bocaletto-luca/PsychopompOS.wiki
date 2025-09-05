# PsychopompOS Wiki

## Overview
PsychopompOS is a GNU/Linux distribution derived from Debian 13 (Trixie), engineered for server environments and cybersecurity operations. It combines the stability and long-term support of Debian with an expanded, security-focused package set and preconfigured services for rapid deployment.

---

## Key Features
- **Debian 13 Base**: Fully compatible with Debian repositories and updates.
- **Security Hardened**: Firewall (UFW), intrusion prevention (Fail2ban), SSL/TLS automation (Certbot).
- **Service Ready**: Preinstalled LAMP stack, mail server, and administration tools.
- **Offline Capable**: Bundled `.deb` packages for critical tools, enabling installation without internet access.
- **Optimized Defaults**: System branding, tuned configurations, and essential services enabled by default.

---

## System Requirements
- **Architecture**: amd64
- **Minimum RAM**: 1 GB (2 GB recommended)
- **Minimum Storage**: 20 GB
- **Boot Modes**: BIOS and UEFI supported
- **Network**: Required for package updates and remote administration

---

## Package Set

### Additional Packages Compared to Debian 13 Standard Install

#### Web Server & Database
- apache2, apache2-utils, libapache2-mod-php
- mariadb-server, mariadb-client
- php and modules: php-cli, php-common, php-mysql, php-curl, php-gd, php-xml, php-mbstring, php-zip, php-intl, php-bcmath, php-imagick

#### Mail Server & Webmail
- postfix
- dovecot-imapd, dovecot-pop3d, dovecot-lmtpd
- roundcube, roundcube-plugins-extra
- mailutils

#### Programming & Build Tools
- python3, python3-pip, python3-venv, python3-dev
- openjdk-17-jdk
- nodejs, npm
- git, build-essential, make, cmake

#### Networking & Security
- curl, wget, aria2
- net-tools, iproute2
- openssh-server, vsftpd, lftp, rsync
- htop, screen, tmux
- ufw, fail2ban
- nmap, traceroute, telnet, dnsutils, whois
- arp-scan, ethtool, tcpdump, iftop, vnstat, mtr, netcat-openbsd

#### Compression & Archiving
- zip, unzip, p7zip-full, tar, xz-utils

#### Editors & Utilities
- nano, vim, mc
- bash-completion, tree, ncdu
- man-db, manpages, mlocate

#### Additional Tools
- gnupg, gnupg2
- logwatch, needrestart
- certbot, python3-certbot-apache
- software-properties-common, lsb-release, ca-certificates, openssl, apt-transport-https

---

## Bundled Local `.deb` Packages
- **phpMyAdmin** – Web interface for MariaDB/MySQL management.
- **Webmin** – Web-based system administration panel.
- **tgpt** – Command-line interface for GPT-based AI models.

These packages are installed automatically during system installation from the ISO.

---

## Intended Use Cases
- Web hosting and application deployment
- Secure mail server hosting
- Development and CI/CD environments
- Cybersecurity labs and training
- Network monitoring and management

---

## Installation
1. Boot from the PsychopompOS ISO (BIOS or UEFI).
2. The installer runs in automated mode with predefined settings.
3. Upon completion, the system is ready with all core services enabled.

---

## Post-Installation
- Default user: `psychopomp` (change password immediately in production)
- Services enabled by default: apache2, mariadb, postfix, dovecot, ssh, webmin
- Access phpMyAdmin via `http://<server-ip>/phpmyadmin`
- Access Webmin via `https://<server-ip>:10000`

---

## Security Recommendations
- Change all default passwords immediately.
- Configure UFW to allow only required ports.
- Enable automatic security updates if desired.
- Regularly monitor logs with `logwatch` and `fail2ban-client`.

---

## Download
The latest ISO image is hosted on SourceForge:  
[Download PsychopompOS ISO](https://sourceforge.net/projects/psychopompos/files/latest/download)

SHA‑256 checksum is provided alongside the ISO for integrity verification.

---

## License
PsychopompOS is released under the GNU General Public License v3.0.  
See the LICENSE file for full terms.

---

## Author
**Bocaletto Luca**  
GitHub: [bocaletto-luca](https://github.com/bocaletto-luca)  
Repository: [PsychopompOS](https://github.com/bocaletto-luca/PsychopompOS)
