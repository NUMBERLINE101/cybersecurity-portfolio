# Advent of Cyber 2026 — Day 4: /home Alone

## Overview

This write-up documents my work on TryHackMe Advent of Cyber 2026, Day 4, **/home Alone**. The exercise involved using the Linux command line to inspect the `ECTO1-WEB` machine, review basic host information and resources, inspect the running services, and navigate the web server directory to examine the challenge script.

The screenshots below are selected from my own lab notes. The challenge flag has been redacted wherever it appeared in the script screenshot.

## 1. Initial Linux reconnaissance

I began by establishing my current location and inspecting the home directory. I used commands including:

```bash
pwd
ls
ls -l
whoami
hostname
uptime
cat notes.txt
```

This established that I was working as `mcskidy` on the host `ECTO1-WEB`, and showed the files and notes available in the current directory.

![Initial Linux reconnaissance](screenshots/01-linux-reconnaissance.jpeg)

## 2. Operating system and resource information

I checked the operating system release and reviewed memory and filesystem usage:

```bash
lsb_release -a
free -h
df -h
```

These commands provide a quick overview of the Linux distribution, available memory and mounted filesystem capacity.

![System information and resources](screenshots/02-system-information-and-resources.jpeg)

## 3. Reviewing running services

I inspected the system's service state and process hierarchy. The captured output shows services including Apache (`apache2`), SSH (`ssh`), cron and other system services. This is useful for understanding which components are active on a host.

![Running services](screenshots/03-running-services.jpeg)

## 4. Navigating the web server directory

I moved into `/var/www/` and inspected the `ecto1` directory. The listing showed the challenge-related files, including `call-ecto1.sh`, `index.html` and `quotes.txt`.

```bash
cd /var/www
ls
cd ecto1
ls
```

![Web directory navigation](screenshots/04-web-directory-navigation.jpeg)

## 5. Inspecting the Bash script

I examined `call-ecto1.sh` to understand its structure and the input-handling logic used by the challenge. The script contains several response branches, including a flag-trigger condition. The flag value is intentionally obscured in this portfolio screenshot.

![Bash script inspection with flag redacted](screenshots/05-bash-script-inspection-redacted.jpeg)

## Key takeaways

- Linux command-line tools provide a quick way to establish host identity and inspect the filesystem.
- `lsb_release`, `free` and `df` help summarise operating system and resource information.
- Reviewing service status helps identify important running components on a machine.
- Web application directories may contain scripts and other files that are relevant to an investigation.
- Reading a Bash script helps reveal how it processes input and branches between different behaviours.

## Scope note

This entry focuses on the **official Day 4 exercise** and the evidence captured while completing it. 

## Evidence and redaction

All screenshots are from my own session. The challenge flag has been redacted and is not included in this repository.
