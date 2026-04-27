#from from the date April 24, 2026

## Day 1 -Navigation

### Commands Learned
- passwd → change user password
- sudo passwd root → change root password
- sudo → run as administrator
- cd → change directory
- mkdir → create folder
- ls → list files and folders
- nano → text editor
- pwd → shows current directory location
- ls → list files in current folder
- ls -l → detailed list
- ls -a → show hidden files
- ls -la → detailed + hidden
- ls -lh → human readable sizes
- cd foldername → enter a folder
- cd .. → go back one level
- cd ~ → go to home directory
- cd / → go to root directory
- tree → visual folder structure

### Linux Filesystem
- / = root of everything
- /home/kali = my home folder
- /etc = config files
- /var = logs
- /bin = system commands
- /tmp = temporary files

## Day 2 -File Operations

- touch filename → create empty file
- touch f1 f2 f3 → create multiple files
- mkdir foldername → create folder
- mkdir -p a/b/c → create nested folders
- cp file destination → copy file
- cp -r folder destination → copy folder
- mv file destination → move file
- mv oldname newname → rename file
- rm filename → delete file
- rm -r folder → delete folder
- cat filename → view file content
- cat -n filename → view with line numbers


## Day 3 -File Viewing & Searching

- cat filename → view full file
- cat -n filename → view with line numbers
- less filename → scrollable view (q to quit)
- head -n 5 filename → first 5 lines
- tail -n 5 filename → last 5 lines
- tail -f filename → live file monitoring
- grep "word" file → search word in file
- grep -i → case insensitive
- grep -n → show line numbers
- grep -r → search in all files in folder
- grep -v → lines without the word
- wc -l → count lines
- wc -w → count words
- find . -name "*.txt" → find files by name
- find . -type d → find only directories


## Day 4 -File Permissions

### Permission Structure
- Format: -rwxrwxrwx (type, owner, group, others)
- r = read = 4
- w = write = 2
- x = execute = 1
- - = no permission = 0

### Commands
- chmod 755 file → rwxr-xr-x
- chmod 644 file → rw-r--r--
- chmod 777 file → full access everyone
- chmod 600 file → owner only
- chmod +x file → add execute permission
- chown user file → change file owner
- chgrp group file → change file group

### Common Permission Sets
- 755 → scripts and programs
- 644 → normal files
- 600 → private/sensitive files
- 777 → avoid in production!


## Day 5 - Users & Groups

### User Types
- root → superuser (can do everything)
- system users → created by software
- regular users → normal users like kali

### Commands
- whoami → show current username
- id → show uid, gid and groups
- who → show logged in users
- w → logged in users + activity
- last → login history

### User Management
- sudo useradd -m username → create user with home folder
- sudo passwd username → set user password
- sudo userdel -r username → delete user + home folder
- sudo usermod -aG group user → add user to group

### Group Management
- sudo groupadd groupname → create group
- sudo groupdel groupname → delete group
- groups → show my groups

### Important Files
- /etc/passwd → all users
- /etc/group → all groups
- /etc/shadow → encrypted passwords

### Switch Users
- su username → switch user
- sudo su → become root
- exit → go back to previous user


## Day 6 - Process Management

### What is a process?
- Every running program is a process
- Each has PID (Process ID)
- PPID = Parent Process ID

### Commands
- ps → show current processes
- ps aux → show ALL processes
- ps aux | grep name → find process
- top → live process monitor
- htop → better live monitor
- kill PID → stop process politely
- kill -9 PID → force stop process
- killall name → kill by name

### Background/Foreground
- command & → run in background
- jobs → list background jobs
- fg → bring to foreground
- Ctrl+Z → pause process
- Ctrl+C → stop process

### Kill Signals
- 15 (SIGTERM) → polite stop
- 9 (SIGKILL) → force stop
- 1 (SIGHUP) → restart

### Priority
- nice -n 10 command → lower priority
- Range: -20 (highest) to 19 (lowest)
