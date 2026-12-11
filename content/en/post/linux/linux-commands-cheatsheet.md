---
title: Linux Command Cheatsheet
slug: linux-commands-cheatsheet
date: 2026-04-01
description: A categorized quick-reference covering common Linux commands, with the full name or abbreviation each one comes from — useful for daily reference and interview review.
tags:
  - cli
  - cheatsheet
categories:
  - linux
---

> This document covers common Linux commands, noting where each name or abbreviation comes from.
> A backtick `` ` `` in Bash means command substitution. If it is never closed, Bash drops into multi-line input mode, and `Ctrl + C` gets you out.
> For example:
>
> ```bash
> echo "Today is `date`"
> ```
>
> - When Bash sees `` `date` ``, it runs the `date` command first (which shows the current time).
> - It then substitutes the output of `date` (for example `Wed Apr 01 12:30:00 CST 2026`) into that spot.
> - The command that actually runs becomes: `echo "Today is Wed Apr 01 12:30:00 CST 2026"`
>   So what you see is: `Today is Wed Apr 01 12:30:00 CST 2026`

## Directory operations

| Command   | Expansion                           | Description                                    | Example                                                |
| --------- | ----------------------------------- | ---------------------------------------------- | ------------------------------------------------------ |
| `pwd`     | **P**rint **W**orking **D**irectory | Print the absolute path of the current directory | `pwd` → `/home/user` |
| `ls`      | **L**i**s**t                        | List directory contents                        | `ls -la` (hidden files + details) |
| `cd`      | **C**hange **D**irectory            | Change the working directory                   | `cd ~` (home directory), `cd -` (previous directory) |
| `mkdir`   | **M**a**k**e **Dir**ectory          | Create an empty directory                      | `mkdir -p a/b/c` (create recursively) |
| `rmdir`   | **R**e**m**ove **Dir**ectory        | Remove an empty directory                      | `rmdir empty_dir` |
| `tree`    | —                                   | Print directories as a tree                    | `tree -L 2` (only two levels) |
| `dirname` | **Dir**ectory **Name**              | Take the directory part of a path              | `dirname a/b/c` → `a/b` |

## File operations

| Command    | Expansion              | Description                                          | Example                                                    |
| ---------- | ---------------------- | ---------------------------------------------------- | ---------------------------------------------------------- |
| `touch`    | —                      | Create an empty file / update a file timestamp        | `touch newfile.txt` |
| `cp`       | **C**o**p**y           | Copy a file or directory                             | `cp -r src/ dst/` (copy a directory recursively) |
| `mv`       | **M**o**v**e           | Move or rename a file or directory                   | `mv old.txt new.txt` |
| `rm`       | **R**e**m**ove         | Delete a file or directory                           | `rm -rf dir/` (force recursive delete) |
| `cat`      | **Cat**enate           | Concatenate and display file contents                | `cat file1 file2` |
| `tac`      | **Tac** (cat written backwards) | Print file contents in reverse (last line first) | `tac file.txt` |
| `head`     | —                      | Print the start of a file (first 10 lines by default) | `head -n 20 file.txt` |
| `tail`     | —                      | Print the end of a file (last 10 lines by default)    | `tail -f log.txt` (follow in real time) |
| `less`     | —                      | Page through a file (scroll both ways)               | `less large.log` |
| `more`     | —                      | Page through a file (scroll forward only)            | `more file.txt` |
| `nl`       | **N**umber **L**ines   | Print a file with line numbers                       | `nl file.txt` |
| `file`     | —                      | Detect the file type                                 | `file secret.bin` → `ELF 64-bit` |
| `stat`     | **Stat**us             | Show file or directory metadata (size, permissions, time) | `stat file.txt` |
| `wc`       | **W**ord **C**ount     | Count lines, words, and characters                   | `wc -l file.txt` (line count only) |
| `sort`     | —                      | Sort file contents                                   | `sort -n numbers.txt` (sort numerically) |
| `uniq`     | **Uniq**ue             | Deduplicate (must be combined with sort)             | `sort file \| uniq -c` (count duplicates) |
| `cut`      | —                      | Extract text by field                                | `cut -d: -f1 /etc/passwd` |
| `diff`     | **Diff**erence         | Compare two files                                    | `diff -u file1 file2` (unified format) |
| `basename` | **Base** **Name**      | Take the file name part of a path                    | `basename a/b/c.txt` → `c.txt` |
| `realpath` | **Real** **Path**      | Resolve to an absolute path                          | `realpath ./file` |
| `readlink` | **Read** **Link**      | Print the target of a symbolic link                  | `readlink -f symlink` |

## Text search and processing

| Command  | Expansion                                       | Description                                        | Example                              |
| -------- | ----------------------------------------------- | -------------------------------------------------- | ------------------------------------ |
| `grep`   | **G**lobal **R**egular **E**xpression **P**rint | Search files for matching lines                    | `grep -r "error" /var/log/` |
| `egrep`  | **E**xtended **grep**                           | Supports extended regex (equivalent to `grep -E`) | `egrep "foo\|bar" file` |
| `fgrep`  | **F**ixed-string **grep**                       | Does not interpret regex (equivalent to `grep -F`) | `fgrep "$*." file` |
| `sed`    | **S**tream **Ed**itor                           | Edit text as a stream                              | `sed -i 's/old/new/g' file` |
| `awk`    | Named after its authors: Aho, Weinberger, **K**ernighan | Process text by column                       | `awk '{print $1}' file` |
| `tr`     | **Tr**anslate                                   | Replace or delete characters                       | `tr '[:lower:]' '[:upper:]'` |
| `tee`    | T-shaped pipe (a fork)                          | Write to a file and standard output at the same time | `echo hi \| tee log.txt` |
| `paste`  | —                                               | Merge several files column by column               | `paste file1 file2` |
| `join`   | —                                               | Join two files on a common field (like a SQL JOIN) | `join -t: file1 file2` |
| `comm`   | **Comm**on                                      | Compare the lines of two sorted files              | `comm file1 file2` |
| `xargs`  | —                                               | Turn standard input into command-line arguments     | `find . -name "*.log" \| xargs rm` |
| `sponge` | —                                               | Soak up standard input and then write it out (solves the pipe-overwrite problem) | `sort file \| sponge file` |

## Search

| Command   | Description                                                    | Example                          |
| --------- | -------------------------------------------------------------- | -------------------------------- |
| `find`    | Find files inside a directory tree                             | `find / -name "*.conf" -type f` |
| `locate`  | Find files quickly through a database                          | `locate myfile.txt` |
| `which`   | Find the executable path of a command                          | `which python3` |
| `whereis` | Find a command's binary, source, and manual page               | `whereis ls` |
| `type`    | Determine whether a command is a builtin, an alias, or an external program | `type cd` → `shell builtin` |

## Permissions and users

| Command    | Expansion                 | Description                                    | Example                 |
| ---------- | ------------------------- | ---------------------------------------------- | ----------------------- |
| `chmod`    | **Ch**ange **Mod**e       | Change file permissions                        | `chmod +x script.sh` |
| `chown`    | **Ch**ange **Own**er      | Change the file owner                          | `chown user:group file` |
| `chgrp`    | **Ch**ange **Gr**ou**p**  | Change the group a file belongs to             | `chgrp staff file` |
| `umask`    | **U**ser **Mask**         | Set the default permissions for new files and directories | `umask 022` |
| `whoami`   | **Who** **a**m **I**     | Print the current user name                    | `whoami` |
| `id`       | **ID**entify              | Print the current user and group information   | `id` |
| `who`      | —                         | Print the users currently logged in            | `who` |
| `w`        | —                         | Print the logged-in users and what they are doing | `w` |
| `users`    | —                         | List the user names currently logged in        | `users` |
| `last`     | —                         | Print recent login records                     | `last -n 10` |
| `sudo`     | **S**uper **U**ser **Do** | Run as the superuser or as another user        | `sudo apt update` |
| `su`       | **S**witch **U**ser       | Switch user identity                           | `su - user1` |
| `passwd`   | **Pass**wor**d**          | Change a user's password                       | `passwd` |
| `useradd`  | **User** **Add**          | Create a new user                              | `useradd -m newuser` |
| `usermod`  | **User** **Mod**ify       | Modify user attributes                         | `usermod -aG sudo user` |
| `userdel`  | **User** **Del**ete       | Delete a user                                  | `userdel -r user` |
| `groupadd` | **Group** **Add**         | Create a new group                             | `groupadd mygroup` |

## Process management

| Command      | Expansion                      | Description                                 | Example                    |
| ------------ | ------------------------------ | ------------------------------------------- | -------------------------- |
| `ps`         | **P**rocess **S**tatus         | Show a snapshot of current processes        | `ps aux` (all processes) |
| `top`        | **Top**                        | Show processes and resource usage in real time | `top` |
| `htop`       | **H**euristic **top**          | An enhanced top (colour, scrollable)        | `htop` |
| `kill`       | —                              | Send a signal to a process                  | `kill -9 PID` (force terminate) |
| `killall`    | **Kill** **All**               | Terminate every matching process by name    | `killall nginx` |
| `pkill`      | **P**rocess **kill**           | Terminate processes by name or pattern      | `pkill -f "python server"` |
| `nohup`      | **No** **H**ang **Up**         | Keep running after the terminal exits       | `nohup python script.py &` |
| `nice`       | —                              | Set the run priority of a process           | `nice -n 10 ./slow` |
| `renice`     | **Re**- **nice**               | Change the priority of a running process    | `renice -n 5 PID` |
| `bg`         | **B**ack**g**round             | Put a suspended process in the background   | `bg %1` |
| `fg`         | **F**ore**g**round             | Bring a background process back to the foreground | `fg %1` |
| `jobs`       | —                              | List this terminal's background jobs        | `jobs -l` |
| `wait`       | —                              | Wait for background processes to finish     | `wait %1` |
| `pgrep`      | **P**rocess **grep**           | Look up the PIDs of matching processes      | `pgrep -u root sshd` |
| `pidof`      | **PID** **of**                 | Find the PID of a given program             | `pidof nginx` |
| `crontab`    | **Cron** **Tab**le             | Manage scheduled tasks                      | `crontab -e` (edit) |
| `at`         | —                              | A one-off scheduled task                    | `at now + 5 minutes` |
| `systemctl`  | **System** **C**on**t**ro**l** | Manage systemd services                     | `systemctl start nginx` |
| `journalctl` | **Journal** **C**on**t**ro**l** | Read systemd logs                          | `journalctl -u nginx -f` |

## Disks and storage

| Command     | Expansion                        | Description                                     | Example                              |
| ----------- | -------------------------------- | ----------------------------------------------- | ------------------------------------ |
| `df`        | **D**isk **F**ree                | Show filesystem disk space                      | `df -h` (human-readable) |
| `du`        | **D**isk **U**sage               | Report the disk space a directory or file uses  | `du -sh *` (total size per entry) |
| `lsblk`     | **L**i**s**t **Bl**oc**k**       | List all block devices                          | `lsblk` |
| `blkid`     | **Bl**oc**k** **ID**             | Show a block device's UUID and filesystem type  | `blkid` |
| `fdisk`     | **F**ixed **Disk**               | Manage the partition table                      | `fdisk -l` |
| `mkfs`      | **M**a**k**e **F**ile**s**ystem  | Format a partition to create a filesystem       | `mkfs.ext4 /dev/sdb1` |
| `mount`     | —                                | Mount a filesystem                              | `mount /dev/sdb1 /mnt/data` |
| `umount`    | **U**n-**mount**                 | Unmount a filesystem                            | `umount /mnt/data` |
| `dd`        | **D**ata **D**uplicator          | Low-level copy (good for disk images)           | `dd if=/dev/sda of=backup.img bs=4M` |
| `sync`      | **Sync**hronize                  | Flush caches to disk                            | `sync` |
| `fsck`      | **F**ile**s**ystem **C**hec**k** | Check and repair a filesystem                   | `fsck /dev/sdb1` |
| `badblocks` | **Bad** **Blocks**               | Scan for bad sectors                            | `badblocks -v /dev/sdb` |
| `parted`    | **Part**ition **Ed**itor         | Advanced partitioning tool                      | `parted /dev/sda` |
| `eject`     | —                                | Eject an optical drive or removable media       | `eject /dev/cdrom` |
| `tmpwatch`  | **T**e**mp** **Watch**           | Delete temporary files that have gone unused for a long time | `tmpwatch 10 /tmp` |
| `fallocate` | **F**all**ocate**                | Preallocate file space quickly                  | `fallocate -l 1G bigfile` |

## Archiving and compression

| Command   | Expansion                         | Description                                    | Example                        |
| --------- | --------------------------------- | ---------------------------------------------- | ------------------------------ |
| `tar`     | **T**ape **AR**chive              | Pack or unpack files (usually with compression) | `tar -czf archive.tar.gz dir/` |
| `gzip`    | **G**NU **Zip**                   | Compress a single file (.gz)                   | `gzip file.txt` |
| `gunzip`  | **G**NU **Un**-**Zip**            | Decompress a .gz file                          | `gunzip file.txt.gz` |
| `bzip2`   | **B**zi**p** **2**                | A compressor with a higher ratio (.bz2)        | `bzip2 file.txt` |
| `bunzip2` | **B**zi**p** **Un**-**Zip** **2** | Decompress a .bz2 file                         | `bunzip2 file.txt.bz2` |
| `xz`      | —                                 | High-compression-ratio tool (.xz)              | `xz file.txt` |
| `unxz`    | **Un**- **xz**                    | Decompress a .xz file                          | `unxz file.txt.xz` |
| `zcat`    | **Z**ip **Cat**                   | Print the contents of a gz archive              | `zcat log.gz` |
| `zip`     | —                                 | Pack and compress into .zip format             | `zip -r archive.zip dir/` |
| `unzip`   | **Un**- **zip**                   | Decompress a .zip file                         | `unzip archive.zip` |
| `zstd`    | **Z**-**St**an**d**ard            | A high-performance compressor developed by Facebook | `zstd file.txt` |
| `unzstd`  | **Un**- **zstd**                  | Decompress a .zst file                         | `unzstd file.txt.zst` |
| `7z`      | **7**-**Z**ip                     | 7-Zip compression and decompression            | `7z a archive.7z dir/` |
| `ar`      | **Ar**chive                       | Create and manage .a static libraries          | `ar rcs libfoo.a a.o b.o` |

## Networking

| Command         | Expansion                                       | Description                      | Example                             |
| --------------- | ----------------------------------------------- | -------------------------------- | ----------------------------------- |
| `ping`          | Onomatopoeia of a sonar echo                    | Test network connectivity        | `ping -c 4 google.com` |
| `curl`          | **C**lient **URL**                              | Send HTTP/FTP and other network requests | `curl -I https://example.com` |
| `wget`          | **W**orld **W**ide **W**eb **G**et              | Download files                   | `wget https://example.com/file.zip` |
| `ssh`           | **S**ecure **Sh**ell                            | Log in to a remote server        | `ssh user@host` |
| `scp`           | **S**ecure **C**o**p**y                         | Copy files over SSH              | `scp file user@host:/path/` |
| `rsync`         | **R**emote **Sync**hronization                  | Efficient (incremental) file sync | `rsync -avz src/ user@host:dst/` |
| `nc` / `netcat` | **Net** **Cat**                           | The TCP/UDP Swiss Army knife     | `nc -zv host 80` (port scan) |
| `nslookup`      | **N**ame **S**erver **Lookup**                  | DNS domain lookup                | `nslookup google.com` |
| `dig`           | **D**omain **I**nformation **G**roper           | More powerful DNS queries        | `dig google.com ANY` |
| `host`          | —                                               | Simple DNS lookup                | `host google.com` |
| `traceroute`    | **Trace** **Route**                             | Trace the network path to a target | `traceroute google.com` |
| `mtr`           | **M**y **T**race**r**oute                       | ping and traceroute combined live | `mtr google.com` |
| `ip`            | **I**nternet **P**rotocol                       | Network configuration (replaces ifconfig) | `ip addr show` |
| `ifconfig`      | **I**nter**f**ace **Config**uration             | Show/configure network interfaces (obsolete) | `ifconfig` |
| `iwconfig`      | **I**nter**W**ireless **Config**uration         | Show/configure wireless interfaces | `iwconfig wlan0` |
| `ss`            | **S**ocket **S**tatistics                       | Show socket state (replaces netstat) | `ss -tuln` |
| `netstat`       | **Net**work **Stat**istics                      | Show network connections and ports (obsolete) | `netstat -tuln` |
| `route`         | —                                               | Show or change the routing table | `route -n` |
| `nmcli`         | **N**etwork**M**anager **Cl**ient **I**nterface | Manage network connections from the CLI | `nmcli dev wifi list` |
| `tcpdump`       | **TCP** **Dump**                                | Capture packets and analyse traffic | `tcpdump -i eth0 port 80` |
| `nmap`          | **N**etwork **Map**per                          | Network scanner                  | `nmap -sP 192.168.1.0/24` |
| `iptables`      | **IP** **Tables**                               | Manage Linux firewall rules      | `iptables -L` |
| `ufw`           | **U**ncomplicated **F**ire**W**all              | Simplified firewall              | `ufw enable` |
| `ethtool`       | **Eth**ernet **Tool**                           | Show/modify network card parameters | `ethtool eth0` |
| `telnet`        | **Tel**ecommunication **Net**work               | Remote login (plaintext, insecure) | `telnet host 80` |
| `hostnamectl`   | **Host**name **C**on**t**ro**l**                | Show/change the hostname         | `hostnamectl set-hostname myserver` |

## System information

| Command       | Expansion                             | Description                        | Example                              |
| ------------- | ------------------------------------- | ---------------------------------- | ------------------------------------ |
| `uname`       | **U**nix **Name**                     | Show kernel information            | `uname -a` |
| `hostname`    | **Host** **Name**                     | Show/set the hostname              | `hostname` |
| `uptime`      | **Up** **Time**                       | Show uptime and load average       | `uptime` |
| `dmesg`       | **D**iagnostic **Mes**sa**g**e        | Print the kernel ring buffer log   | `dmesg \| tail -20` |
| `lscpu`       | **L**i**s**t **CPU**                  | Show CPU information               | `lscpu` |
| `lsmem`       | **L**i**s**t **Mem**ory               | Show the memory layout             | `lsmem` |
| `free`        | —                                    | Show memory usage                  | `free -h` |
| `vmstat`      | **V**irtual **M**emory **Stat**istics | Show virtual memory, process, and CPU statistics | `vmstat 1` (refresh every second) |
| `iostat`      | **IO** **Stat**istics                 | Show I/O performance statistics    | `iostat -x 1` |
| `mpstat`      | **M**ulti**P**rocessor **Stat**istics | Show per-core CPU utilisation      | `mpstat -P ALL 1` |
| `sar`         | **S**ystem **A**ctivity **R**eport    | Collect and report system performance data | `sar -u 1 3` |
| `lsof`        | **L**i**s**t **O**pen **F**iles       | List the files currently open on the system | `lsof -i :80` (process listening on port 80) |
| `ldd`         | **L**ist **D**ynamic **D**ependencies | Show an ELF file's shared libraries | `ldd /bin/ls` |
| `ldconfig`    | **L**o**a**d **Config**uration        | Refresh the shared library cache   | `ldconfig -p` (list the cache) |
| `locale`      | **Loc**al**e**                        | Show/set the system locale         | `locale -a` (list them all) |
| `timedatectl` | **Time**/**Date** **C**on**t**ro**l** | Show/set system time and timezone  | `timedatectl list-timezones` |
| `cal`         | **Cal**endar                          | Print a calendar                   | `cal 2026` |
| `date`        | —                                     | Show/set the date and time         | `date +"%Y-%m-%d %H:%M"` |
| `hwclock`     | **H**ard**w**are **Clock**            | Show/set the hardware clock (BIOS time) | `hwclock --show` |
| `nproc`       | **N**umber of **Proc**essors          | Show the number of CPU cores       | `nproc` |
| `arch`        | **Arch**itecture                      | Show the system architecture       | `arch` → `x86_64` |

## Package management

### Debian/Ubuntu

| Command     | Expansion                                     | Description                    | Example                                    |
| ----------- | --------------------------------------------- | ------------------------------ | ------------------------------------------ |
| `apt`       | **A**dvanced **P**ackaging **T**ool           | Package management tool        | `apt update && apt upgrade` |
| `apt-get`   | **A**dvanced **P**ackaging **T**ool **get**   | Legacy package management command | `apt-get install nginx` |
| `apt-cache` | **A**dvanced **P**ackaging **T**ool **cache** | Search and query package information | `apt-cache search nginx` |
| `dpkg`      | **D**ebian **P**acka**g**e                    | Low-level Debian package manager | `dpkg -i package.deb` |
| `snap`      | —                                             | Canonical's containerised package manager | `snap install lxd` |
| `flatpak`   | **Flat** **P**ac**k**age                      | Universal sandboxed app manager for Linux | `flatpak install flathub org.videolan.VLC` |

### Red Hat / CentOS / Fedora

| Command | Expansion                                 | Description                     | Example                |
| ------- | ----------------------------------------- | ------------------------------- | ---------------------- |
| `yum` | **Y**ellowdog **U**pdater **M**odified    | Package management on RHEL/CentOS 7 and earlier | `yum install nginx` |
| `dnf` | **D**andified **YUM** (**N**o **F**ormal) | Next-generation package management on Fedora/RHEL 8+ | `dnf install nginx` |
| `rpm` | **R**PM **P**ackage **M**anager           | Low-level RPM package manager   | `rpm -ivh package.rpm` |

### Arch Linux

| Command  | Expansion                      | Description            | Example                |
| -------- | ------------------------------ | ---------------------- | ---------------------- |
| `pacman` | **Pac**kage **Man**ager        | Arch package management tool | `pacman -S nginx` |
| `yay`    | **Y**et **A**nother **Y**ogurt | AUR helper             | `yay -S google-chrome` |

## File transfer and remote copy

| Command  | Expansion                                  | Description                       | Example                                 |
| -------- | ------------------------------------------ | --------------------------------- | --------------------------------------- |
| `scp`    | **S**ecure **C**o**p**y                    | SSH-based remote copy             | `scp file user@host:/remote/path` |
| `rsync`  | **R**emote **Sync**hronization             | Incremental sync (remote or local) | `rsync -avz --progress src/ dst/` |
| `ftp`    | **F**ile **T**ransfer **P**rotocol         | Traditional file transfer         | `ftp ftp.example.com` |
| `sftp`   | **S**SH **F**ile **T**ransfer **P**rotocol | Secure file transfer over SSH     | `sftp user@host` |
| `lftp`   | —                                          | Enhanced command-line FTP client  | `lftp ftp.example.com` |
| `rclone` | **R**emote **Clone**                       | Cloud storage sync (Google Drive, S3, and so on) | `rclone sync local: remote:backup` |
| `curl`   | **C**lient **URL**                         | Transfer tool that speaks many protocols | `curl -O https://example.com/file.zip` |
| `wget`   | **W**orld **W**ide **W**eb **G**et         | Recursive download and resumable transfer | `wget -c https://example.com/large.iso` |

## Links and devices

| Command    | Expansion                     | Description                  | Example                            |
| ---------- | ----------------------------- | ---------------------------- | ---------------------------------- |
| `ln`       | **L**i**n**k                  | Create a hard or symbolic link | `ln -s target link_name` (symbolic link) |
| `readlink` | **Read** **Link**             | Read the target path of a symbolic link | `readlink -f /usr/bin/python3` |
| `mknod`    | **M**a**k**e **Nod**e        | Create a device file         | `mknod /dev/mydev c 240 0` |
| `udevadm`  | **U**ser **Dev**ice **Adm**in | Manage udev device rules     | `udevadm info -a -n /dev/sda` |

## Shell builtins and programming

| Command        | Expansion               | Description                       | Example                            |
| -------------- | ----------------------- | --------------------------------- | ---------------------------------- |
| `echo`         | —                       | Write a string to standard output | `echo "Hello, World!"` |
| `printf`       | **Print** **F**ormatted | Formatted output                  | `printf "%s %d\n" "count" 42` |
| `read`         | —                       | Read a line from standard input   | `read -p "Name: " name` |
| `alias`        | —                       | Create a command alias            | `alias ll='ls -la'` |
| `unalias`      | **Un**- **alias**       | Remove an alias                   | `unalias ll` |
| `export`       | —                       | Set an environment variable       | `export PATH=$PATH:/my/bin` |
| `source`       | —                       | Run a script in the current shell | `source ~/.bashrc` |
| `.`            | —                       | Same as source                    | `. ~/.bashrc` |
| `set`          | —                       | Set or view shell options and positional parameters | `set -e` (stop on error) |
| `unset`        | **Un**- **set**         | Delete a variable or function     | `unset MY_VAR` |
| `env`          | **Env**ironment         | View, or run a command with temporary environment variables | `env \| grep PATH` |
| `shift`        | —                       | Shift the positional parameters left | `shift 2` |
| `let`          | —                       | Shell arithmetic                  | `let a=5+3` |
| `exec`         | **Exec**ute             | Replace the current process with a command | `exec bash` (replace the current shell) |
| `eval`         | **Eval**uate            | Run a string as a command         | `eval "$cmd"` |
| `test` / `[ ]` | —                  | Conditional test                  | `test -f file.txt && echo exists` |
| `[[ ]]`       | —                       | Enhanced conditional test (Bash only) | `[[ $a > $b ]] && echo yes` |
| `(())`        | —                       | Arithmetic evaluation (Bash only) | `(( result = a + b ))` |
| `trap`         | —                       | Catch a signal and run your own action | `trap cleanup EXIT` |
| `exit`         | —                       | Exit the shell with a status code | `exit 1` |
| `return`       | —                       | Return from a function            | `return 42` |
| `break`        | —                       | Break out of a loop               | `break 2` (break two levels) |
| `continue`     | —                       | Skip the current loop iteration   | `continue` |
| `case`         | —                       | Pattern-matching branch statement | `case $x in a) ...;; esac` |
| `select`       | —                       | Build a menu for the user to choose from | `select opt in a b c; do ... done` |

## I/O redirection and pipes

| Symbol/command | Description                                            | Example                      |
| -------------- | ------------------------------------------------------ | ---------------------------- |
| `>`            | Redirect standard output (overwrite)                   | `echo hi > file.txt` |
| `>>`           | Redirect standard output (append)                      | `echo hi >> file.txt` |
| `<`            | Redirect standard input                                | `wc -l < file.txt` |
| `2>`           | Redirect standard error                                | `cmd 2> error.log` |
| `2>&1`         | Merge standard error into standard output              | `cmd > all.log 2>&1` |
| `&>`           | Redirect stdout and stderr at once                     | `cmd &> out.log` |
| `\|`          | **Pipe**: feed one command's output into the next command's input | `ls \| grep .txt` |
| `\| &`        | Pipe plus redirect stderr                              | `cmd \| & tee log` |
| `tee`          | Fork the output (write to a file and print to the terminal) | `ls \| tee files.txt` |
| `()`           | **Subshell**: run commands in a subshell               | `(cd /tmp && ls)` |
| `{}`           | **Current shell group**: group commands in the current shell | `{ echo a; echo b; }` |
| `$(...)`       | **Command substitution**: embed a command's result     | `echo "Today is $(date)"` |
| `` ` ``  | **Command substitution** (old syntax)               | ``echo "Today is `date`"`` |
| `$((...))`     | **Arithmetic expansion**                               | `echo $((5 + 3))` |
| `<(...)`       | **Process substitution**: pass a command's output as a file | `diff <(ls dir1) <(ls dir2)` |

## Signals

| Signal    | Number | Description                | Use                              |
| --------- | ------ | -------------------------- | -------------------------------- |
| `SIGHUP`  | 1      | Hang up (terminal closed)  | Have a daemon reload its config |
| `SIGINT`  | 2      | Interrupt (Ctrl + C)       | Terminate the foreground process |
| `SIGQUIT` | 3      | Quit (Ctrl + \)           | Terminate and produce a core dump |
| `SIGKILL` | 9      | Forced kill (cannot be caught) | Kill a stuck process by force |
| `SIGTERM` | 15     | Terminate (the default signal) | Ask a process to terminate gracefully |
| `SIGSTOP` | 19     | Stop (cannot be caught)    | Freeze process execution |
| `SIGCONT` | 18     | Resume a stopped process   | Let a paused process keep running |
| `SIGTSTP` | 20     | Terminal stop (Ctrl + Z)   | Suspend the foreground process into the background |
| `SIGUSR1` | 10     | User-defined signal 1      | Whatever the application defines |
| `SIGUSR2` | 12     | User-defined signal 2      | Whatever the application defines |

## Quick reference

### Shortcuts (Bash defaults)

| Shortcut   | Description                            |
| ---------- | -------------------------------------- |
| `Ctrl + C` | Cancel the current command        |
| `Ctrl + D` | Exit the shell / signal EOF       |
| `Ctrl + Z` | Suspend the process (send it to the background) |
| `Ctrl + L` | Clear the screen (same as `clear`) |
| `Ctrl + A` | Jump to the start of the line     |
| `Ctrl + E` | Jump to the end of the line       |
| `Ctrl + U` | Delete everything before the cursor |
| `Ctrl + K` | Delete everything after the cursor |
| `Ctrl + W` | Delete the word before the cursor |
| `Ctrl + R` | Reverse-search command history    |
| `Ctrl + Y` | Paste the deleted text (yank)     |
| `Alt + .`  | Paste the last argument of the previous command |
| `!!`       | Repeat the previous command       |
| `!$`       | Last argument of the previous command |
| `!?string` | Run the most recent command containing string |
| `↑ / ↓`    | Browse command history            |
| `Tab`      | Auto-complete (press twice to list every candidate) |

### Common exit codes

| Exit code | Meaning                                   |
| --------- | ----------------------------------------- |
| `0`       | Success                             |
| `1`       | General error                       |
| `2`       | Misuse of a shell builtin           |
| `126`     | Command cannot be executed          |
| `127`     | Command not found                   |
| `128`     | Invalid exit argument               |
| `128 + N` | Terminated by signal N (for example `130` = Ctrl+C) |
| `255`     | Exit code out of range              |

### Common environment variables

| Variable      | Description                     |
| ------------- | ------------------------------- |
| `$HOME` / `~` | The current user's home directory |
| `$PATH`       | Search path for executables     |
| `$PWD`        | The current working directory   |
| `$OLDPWD`     | The previous working directory (used by `cd -`) |
| `$SHELL`      | Path of the shell in use        |
| `$USER`       | The current user name           |
| `$HOSTNAME`   | The hostname                    |
| `$LANG`       | The system locale               |
| `$EDITOR`     | The default editor              |
| `$TERM`       | The terminal type               |
| `$PS1`        | The command prompt format       |
| `$?`          | Exit code of the previous command |

## Further reading

- [What rm -rf means and why it is risky](bash/rm-rf.md): the risk behind rm -rf
- [A complete guide to installing and using WSL2](wsl2.md): running this whole command set on Windows
