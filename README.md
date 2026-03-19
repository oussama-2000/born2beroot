<img src="https://media.licdn.com/dms/image/v2/D4D2DAQEGm5Br3C9Zsg/profile-treasury-image-shrink_160_160/B4DZrMmgNvGsAk-/0/1764369237339?e=1774537200&v=beta&t=g1djodUv669C-Oh2T9eKZKdf5KQd6ipQpdeWPPHZH8M" width="100%" />


# Born2beroot – Complete Concepts Summary

This document summarizes all major concepts required for the **Born2beroot** project. It also includes your **monitoring.sh** script at the end.

---

## 🖥️ Virtual Machine (VM)

A **virtual machine** is a simulated computer created inside a real machine. It behaves like a physical PC but runs using virtualized hardware.

---

## ⚙️ Virtualization

Virtualization is the technology that lets you create multiple isolated systems (VMs) on a single physical machine.

---

## 🧠 Hypervisor

A **hypervisor** is software that manages virtual machines. It gives them CPU, RAM, disk, and handles execution. Examples: VirtualBox, VMware.

---

## 🔐 LUKS (Linux Unified Key Setup)

LUKS is the standard for full‑disk encryption on Linux. It encrypts physical volumes so that data can only be accessed with a passphrase.

---

## 📦 LVM (Logical Volume Manager)

LVM allows flexible disk management:

* Resize partitions easily
* Create multiple logical volumes inside a physical disk
* Snapshot support

Used in Born2beroot for partitioning.

---

## 🐧 Debian

Debian is a stable, free, Linux‑based operating system used as the base system in Born2beroot.

---

## 📦 APT vs Aptitude

* **APT (Advanced Package Tool):** low-level package manager (`apt`, `apt-get`).
* **Aptitude:** high‑level interactive package manager with a text UI.

APT is more commonly used.

---

## 🔥 Firewall

A firewall controls network traffic and blocks unauthorized connections.

### UFW (Uncomplicated Firewall)

A simple firewall interface for managing iptables rules.

---

## 🔌 SSH (Secure Shell)

A secure protocol to remotely access the machine via terminal.

### SSH modes (Network Types)

* **NAT:** VM uses host’s IP. External devices cannot connect.
* **Bridge:** VM gets its own IP on the network. Other devices can access it.

---

## 🏷️ Hostname

The **hostname** is the name of the machine on the network.

---

## 🔑 su vs sudo

* **su:** switches to another user account (often root).
* **sudo:** executes a single command as root with permissions.

---

## ⏰ Crontab

A scheduler for running automatic tasks at specific times.
Example: running the monitoring script every 10 minutes.

---

## 💡 Lighttpd

A lightweight, fast web server used instead of Apache or Nginx.

---

## 🌐 WordPress

A PHP‑based content management system (CMS) used to host websites.
In Born2beroot, it must run on Lighttpd + PHP + MariaDB.

---

## 🧩 PHP

A scripting language executed on the server. WordPress is written in PHP.

---

## 🗄️ MariaDB

A relational database server used by WordPress for storing data.
It's an open‑source fork of MySQL.

---

## 🛡️ Fail2ban

A security tool that scans logs and bans IPs after multiple failed login attempts.
Used to protect SSH from brute‑force attacks.

---

# 📜 monitoring.sh Script

```bash
#!/bin/bash

# arch
arch=$(uname -a)

# physical cpu
ph_cpu=$(grep "physical id" /proc/cpuinfo | wc -l)

# virtual cpu
v_cpu=$(grep "processor" /proc/cpuinfo | wc -l)

# ram
total_ram=$(free --mega | awk '$1 == "Mem:" {print $2}')
used_ram=$(free --mega | awk '$1 == "Mem:" {print $3}')
precent_ram=$(free --mega | awk '$1 == "Mem:" {printf("%.2f"), ($3/$2)*100}')

# disk
total_disk=$(df -m | grep "^/dev/" | grep -v "/boot" | awk '{disk_t += $2} END {printf ("%.1fGb\n"), disk_t/1024}')
used_disk=$(df -m | grep "^/dev/" | grep -v "/boot" | awk '{disk_u += $3} END {print disk_u}')
precent_disk=$(df -m | grep "^/dev/" | grep -v "/boot" | awk '{disk_u += $3} {disk_t+= $2} END {printf("%d", (disk_u/disk_t)*100)}')

# cpu load
cpu_load=$(mpstat | grep "all" | awk '{printf("%.1f", 100 - $13)}')

# last boot
last_boot=$(who -b | awk '$1 == "system" {print $3 " " $4}')

# lvm use
lvm_use=$(lsblk | grep -q "LVM" && echo yes || echo no)

# tcp connection
tcp_c=$(ss -t | grep "ESTAB" | wc -l)

# user log
user_log=$(users | tr ' ' '/n' | sort -u | wc -l)

# network
ip=$(hostname -I)
mac=$(ip link | grep "link/ether" | awk '{print $2}')

# sudo
sudo_commands=$(journalctl _COMM=sudo | grep "COMMAND" | wc -l)

wall "	Architecture: $arch
	CPU physical: $ph_cpu
	vCPU: $v_cpu
	Memory Usage: $used_ram/${total_ram}MB ($precent_ram%)
	Disk Usage: $used_disk/${total_disk} ($precent_disk%)
	CPU load: $cpu_load%
	Last boot: $last_boot
	LVM use: $lvm_use
	Connections TCP: $tcp_c ESTABLISHED
	User log: $user_log
	Network: IP $ip ($mac)
	Sudo: $sudo_commands cmd
"
```

