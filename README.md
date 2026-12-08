<div align="center">

# 🖥️ Born2beroot

**Setting up a secure Debian server in a virtual machine, following strict system administration rules.**

![OS](https://img.shields.io/badge/OS-Debian-A81D33?style=flat-square&logo=debian&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-VM-183A61?style=flat-square&logo=virtualbox&logoColor=white)
![School](https://img.shields.io/badge/school-1337%20%7C%2042-black?style=flat-square)
![Bonus](https://img.shields.io/badge/bonus-WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white)

</div>

---

## 📖 About

Born2beroot is an introduction to system administration. You install **Debian** in VirtualBox **without a graphical interface**, then configure and secure it by hand: encrypted partitions, a firewall, SSH, a strict sudo policy, a password policy, and a script that reports on the system's health.

> The project is a virtual machine, not code, so this repository contains only `signature.txt`: the SHA-1 hash of the VM's disk (`.vdi`). It proves at evaluation time that the machine has not changed since it was submitted.

```bash
sha1sum Born2beroot.vdi    # must match signature.txt
```

The project covers:
- Installing a Linux server and partitioning its disk with **LVM** and **LUKS** encryption
- Managing users, groups and permissions
- Hardening a server: SSH, firewall, AppArmor, password and sudo policies
- Scheduling tasks with `cron` and writing Bash scripts
- Running a web stack: lighttpd, MariaDB, PHP and WordPress

---

## 🔐 What was configured

| Area | Configuration |
|---|---|
| **OS** | Debian (stable), no graphical interface |
| **Disk** | 2 or more encrypted partitions using **LVM** on top of **LUKS** |
| **AppArmor** | Enabled at startup |
| **Hostname** | `mel-badd42` |
| **Users and groups** | User `mel-badd`, member of the `user42` and `sudo` groups |
| **SSH** | Runs on port **4242** only; logging in as `root` is not allowed |
| **Firewall** | **UFW** enabled, with only port 4242 open (plus the ports the bonus needs) |

### 🔑 Password policy

| Rule | Value |
|---|---|
| Expiration | Every **30** days |
| Minimum days between changes | **2** |
| Warning before expiration | **7** days |
| Length | At least **10** characters |
| Content | At least one uppercase letter, one lowercase letter and one digit; no more than 3 identical characters in a row |
| Username | Must not appear in the password |
| Difference from the old password | At least **7** characters that were not in it (does not apply to `root`) |

Configured in `/etc/login.defs` and with `libpam-pwquality` in `/etc/pam.d/common-password`.

### 🛡️ Sudo policy

| Rule | Value |
|---|---|
| Wrong password attempts | **3** at most |
| Message after a wrong password | A custom message |
| Logging | Every command's input and output saved in `/var/log/sudo/` |
| TTY | Required |
| Allowed paths | Limited with `secure_path` |

---

## 📊 monitoring.sh

A Bash script that **cron** runs every **10 minutes**. It uses `wall` to show this information on every open terminal:

| Information | Command used |
|---|---|
| OS architecture and kernel version | `uname -a` |
| Physical CPUs and virtual CPUs | `/proc/cpuinfo`, `nproc` |
| RAM usage and percentage | `free` |
| Disk usage and percentage | `df` |
| CPU load | `top` / `vmstat` |
| Date and time of the last reboot | `who -b` |
| Whether LVM is in use | `lsblk` |
| Number of active TCP connections | `ss` |
| Number of logged-in users | `users` / `who` |
| IPv4 and MAC address | `hostname -I`, `ip link` |
| Number of commands run with sudo | `journalctl _COMM=sudo` |

```bash
sudo crontab -e
*/10 * * * * /usr/local/bin/monitoring.sh
```

---

## ⭐ Bonus: WordPress

A working WordPress site served from the VM:

| Service | Role |
|---|---|
| **lighttpd** | Web server |
| **MariaDB** | Database for WordPress |
| **PHP** (with `php-cgi` and `php-mysql`) | Runs WordPress |
| **WordPress** | The site |

Port **80** is opened in UFW, and forwarded from the host in VirtualBox's network settings.

---

## 🧪 Useful commands for the evaluation

```bash
lsblk                          # partitions, LVM and encryption
sudo ufw status numbered       # firewall rules
sudo systemctl status ssh      # SSH service
sudo aa-status                 # AppArmor
hostnamectl                    # hostname
getent group sudo user42       # group members
sudo adduser <name>            # create a user
sudo addgroup <group>          # create a group
sudo chage -l <user>           # password expiration settings
sudo crontab -l                # monitoring.sh schedule
ssh mel-badd@localhost -p 4242 # SSH from the host
```

---

## 🆚 Debian vs Rocky, AppArmor vs SELinux, UFW vs firewalld

| | Debian | Rocky |
|---|---|---|
| Base | Community project | Rebuild of Red Hat Enterprise Linux |
| Packages | `apt` / `.deb` | `dnf` / `.rpm` |
| Security module | **AppArmor**: rules per program path | **SELinux**: labels on every file and process |
| Firewall | **UFW**: a simple front end for netfilter | **firewalld**: zone-based |
| Choice | Easier to set up, and recommended for a first server | |

`apt` is the user-facing package tool, and `aptitude` is an alternative with a text interface and smarter dependency resolution.

---

<div align="center">

Made by **mel-badd** at **1337 Khouribga** 🇲🇦

</div>
