# Advent of Cyber 2026 – Day 8: Behind Every Door

## Overview

This exercise focused on web content discovery using Gobuster. The target was The Wareville Gazette web server. Directory enumeration was used to identify resources that were not immediately visible from the website's homepage.

## 1. Initial website

The investigation began with the Wareville Gazette homepage.

![The Wareville Gazette homepage](screenshots/01-wareville-gazette-homepage.jpg)

## 2. Gobuster directory enumeration

The first Gobuster scan used the common DirBuster wordlist to discover directories on the target:

```bash
gobuster dir -u http://10.112.156.174 -w /usr/share/wordlists/dirb/common.txt
```

The discovered path recorded for this scan was:

- `/admin/` — `http://10.112.156.174/admin/`

![Gobuster directory enumeration](screenshots/02-gobuster-directory-enumeration.jpg)

The `/admin/` path led to the Gazette staff login page.

![The Gazette staff login page](screenshots/03-staff-login-page.jpg)

## 3. Searching for environment files

A second Gobuster scan used the same wordlist and added the `.env` extension to the filename checks:

```bash
gobuster dir -u http://10.112.156.174 -w /usr/share/wordlists/dirb/common.txt -x env
```

The discovered path recorded for this scan was:

- `/config.env`

![Gobuster scan showing the environment-file discovery](screenshots/04-gobuster-config-env-discovery.jpg)

The page content of the discovered file is shown separately with its sensitive values redacted.

![Exposed configuration page with CMS credentials redacted](screenshots/05-config-env-redacted.jpg)

Environment files can contain application configuration and sensitive values. If exposed through a web server, they may disclose information that should remain private. The captured `/config.env` page exposed CMS configuration values, including a username and password. Those values have been fully redacted from the public screenshot. The task flag shown on the staff dashboard has also been redacted.

## 4. Staff dashboard

The supplied evidence also shows the Gazette staff dashboard after access to the staff area. The visible dashboard includes article statistics, pending draft articles and navigation entries such as Dashboard, Admin, Staff and Settings.

![The Wareville Gazette staff dashboard with task flag redacted](screenshots/06-staff-dashboard-flag-redacted.jpg)

The dashboard demonstrates why exposed administrative areas and poorly protected configuration files deserve attention during a web security assessment.

## Key lessons

- Gobuster can automate discovery of web directories and files by testing names from a wordlist.
- Adding an extension with `-x` helps search for files such as `.env`.
- A discovered path such as `/admin/` may expose an authentication interface even when it is not linked from the homepage.
- Environment/configuration files should not be publicly accessible because they may contain sensitive application settings or credentials.
- Discovery alone is not proof of a vulnerability's full impact, findings should be validated carefully and documented without exposing secrets.

## Commands used

```bash
gobuster dir -u http://10.112.156.174 -w /usr/share/wordlists/dirb/common.txt

gobuster dir -u http://10.112.156.174 -w /usr/share/wordlists/dirb/common.txt -x env
```

## Discovered paths

| Scan | Discovered path | Observation |
|---|---|---|
| First scan | `/admin/` | Gazette staff login page |
| Second scan | `/config.env` | Environment/configuration file path |

## Evidence and scope

The screenshots in `screenshots/` are taken from the exercise. CMS credential values and the task flag have been redacted from the public evidence. 
