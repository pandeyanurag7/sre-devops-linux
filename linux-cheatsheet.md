| #  | Command    | Purpose                  | Example                   | SRE/DevOps Notes            |                |
| -- | ---------- | ------------------------ | ------------------------- | --------------------------- | -------------- |
| 1  | pwd        | Show current directory   | `pwd`                     | Verify current working path |                |
| 2  | ls         | List files/directories   | `ls -la`                  | Check files, permissions    |                |
| 3  | cd         | Change directory         | `cd /var/log`             | Navigate file system        |                |
| 4  | mkdir      | Create directory         | `mkdir project`           | Create project folders      |                |
| 5  | rmdir      | Remove empty directory   | `rmdir test`              | Cleanup unused folders      |                |
| 6  | touch      | Create empty file        | `touch app.log`           | Create files/logs           |                |
| 7  | cp         | Copy files/directories   | `cp file1 file2`          | Backup configs              |                |
| 8  | mv         | Move/rename files        | `mv old new`              | Rename configs/logs         |                |
| 9  | rm         | Delete files/directories | `rm -rf temp`             | Cleanup resources           |                |
| 10 | cat        | Display file content     | `cat config.yaml`         | View configs                |                |
| 11 | less       | View large files         | `less app.log`            | Log analysis                |                |
| 12 | head       | Show first lines         | `head -20 file`           | Check file headers          |                |
| 13 | tail       | Show last lines          | `tail -f app.log`         | Monitor logs live           |                |
| 14 | grep       | Search text              | `grep ERROR app.log`      | Log troubleshooting         |                |
| 15 | find       | Find files               | `find / -name "*.log"`    | Locate logs/configs         |                |
| 16 | locate     | Fast file search         | `locate nginx.conf`       | Quick lookup                |                |
| 17 | which      | Show command path        | `which python`            | Verify binaries             |                |
| 18 | whereis    | Locate binary/source     | `whereis ssh`             | Package investigation       |                |
| 19 | echo       | Print text               | `echo "Hello"`            | Scripting                   |                |
| 20 | tee        | Write and display output | `ls                       | tee file.txt`               | Logging output |
| 21 | chmod      | Change permissions       | `chmod 755 script.sh`     | Security management         |                |
| 22 | chown      | Change ownership         | `chown user:file`         | Access management           |                |
| 23 | ln         | Create links             | `ln -s src dest`          | Symbolic links              |                |
| 24 | df         | Disk space usage         | `df -h`                   | Storage monitoring          |                |
| 25 | du         | Directory size           | `du -sh /var/log`         | Identify space usage        |                |
| 26 | free       | Memory usage             | `free -h`                 | Memory troubleshooting      |                |
| 27 | top        | Real-time processes      | `top`                     | Performance analysis        |                |
| 28 | htop       | Enhanced process viewer  | `htop`                    | Easier monitoring           |                |
| 29 | ps         | Process details          | `ps aux`                  | Process investigation       |                |
| 30 | kill       | Terminate process        | `kill PID`                | Stop hung processes         |                |
| 31 | killall    | Kill by name             | `killall java`            | Bulk process stop           |                |
| 32 | systemctl  | Manage services          | `systemctl status nginx`  | Service management          |                |
| 33 | service    | Manage services (legacy) | `service nginx restart`   | Older systems               |                |
| 34 | journalctl | View system logs         | `journalctl -xe`          | Troubleshooting             |                |
| 35 | uname      | System information       | `uname -a`                | OS verification             |                |
| 36 | hostname   | Show host name           | `hostname`                | Server identification       |                |
| 37 | ip         | Network configuration    | `ip addr`                 | Network troubleshooting     |                |
| 38 | ping       | Test connectivity        | `ping google.com`         | Network checks              |                |
| 39 | traceroute | Trace packet path        | `traceroute google.com`   | Network debugging           |                |
| 40 | netstat    | Network statistics       | `netstat -tulpn`          | Port analysis               |                |
| 41 | ss         | Socket statistics        | `ss -tulpn`               | Modern netstat replacement  |                |
| 42 | curl       | Transfer data            | `curl api.example.com`    | API testing                 |                |
| 43 | wget       | Download files           | `wget file.zip`           | Package downloads           |                |
| 44 | tar        | Archive files            | `tar -cvf backup.tar dir` | Backup creation             |                |
| 45 | gzip       | Compress files           | `gzip file.log`           | Save disk space             |                |
| 46 | zip        | Create ZIP archive       | `zip logs.zip *.log`      | Packaging files             |                |
| 47 | unzip      | Extract ZIP archive      | `unzip logs.zip`          | Restore files               |                |
| 48 | ssh        | Remote login             | `ssh user@server`         | Server administration       |                |
| 49 | scp        | Secure file copy         | `scp file user@host:/tmp` | File transfer               |                |
| 50 | rsync      | Sync files/directories   | `rsync -av src dest`      | Backup & deployment         |                |

### Most Important Commands for SRE (Learn First)

`ls`, `cd`, `pwd`, `cat`, `less`, `tail`, `grep`, `find`, `chmod`, `chown`, `df`, `du`, `free`, `top`, `ps`, `kill`, `systemctl`, `journalctl`, `ip`, `ping`, `ss`, `curl`, `ssh`, `scp`, `rsync`.

These 24 commands alone cover about **80% of daily Linux work performed by SREs, DevOps Engineers, and Cloud Engineers**.
