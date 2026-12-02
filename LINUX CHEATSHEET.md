# Linux Commands Cheat Sheet

## Introduction

This cheat sheet contains 20 essential Linux commands that I practised using Kali Linux in Oracle VirtualBox as part of my internship.

## 1. File and Directory Commands

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `ls` | Lists files and folders | `ls` |
| `cd` | Changes directory | `cd Documents` |
| `pwd` | Shows current directory | `pwd` |
| `cat` | Displays file contents | `cat notes.txt` |
| `grep` | Searches for text in a file | `grep "Linux" sample.txt` |
| `find` | Finds files and folders | `find . -name "sample.txt"` |

## 2. File Permissions and Ownership

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `chmod` | Changes file permissions | `chmod 600 sample.txt` |
| `chown` | Changes file ownership | `sudo chown kali:kali sample.txt` |

## 3. Process Management Commands

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `ps` | Displays running processes | `ps` |
| `kill` | Stops a process using its PID | `kill PID` |
| `top` | Displays running processes and system usage | `top` |

## 4. Network Commands

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `ip` | Displays network information | `ip addr` |
| `ss` | Displays socket information | `ss -tuln` |
| `curl` | Transfers data from a URL | `curl -I https://example.com` |
| `wget` | Downloads files from the internet | `wget https://example.com` |

## 5. Archive and Editing Commands

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `tar` | Creates and extracts archives | `tar -czf backup.tar.gz sample.txt` |
| `nano` | Opens a text editor | `nano notes.txt` |

## 6. System and Help Commands

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `sudo` | Runs a command with administrator privileges | `sudo whoami` |
| `history` | Displays previously executed commands | `history` |
| `man` | Displays the manual for a command | `man ls` |

## Practical Work

- Created and viewed text files.
- Practised searching for text using `grep`.
- Practised finding files using `find`.
- Changed file permissions using `chmod`.
- Checked file ownership using `chown`.
- Viewed running processes.
- Checked network information using `ip` and `ss`.
- Practised downloading and checking website information.
- Created and extracted a TAR archive.
- Edited text files using `nano`.

## Conclusion

I successfully practised 20 essential Linux commands using Kali Linux in Oracle VirtualBox. This practical session helped me understand basic Linux file management, permissions, process management, networking, and system administration.
