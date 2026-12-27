# Day 21 – Top of the Stairs

## Overview

In this Advent of Cyber exercise, I investigated the Linux host `techo-relay` from the unprivileged `bandit-hunter` account. I identified the installed sudo version, examined the supplied exploit source, and verified the resulting root shell.

The exercise demonstrates **CVE-2025-32463**, a sudo vulnerability involving the `--chroot` (`-R`) option.

## 1. Initial enumeration

I used `whoami` and `id` to identify the current account and its group membership. The output showed `bandit-hunter` with UID/GID `1001`.

I checked the installed version with `sudo --version`, the host reported **sudo 1.9.15p5**. I then ran `sudo -l`. The system denied the account permission to run sudo commands on `techo-relay`.

![Initial account and sudo enumeration](screenshots/01-initial-enumeration.jpg)

## 2. Reviewing the supplied exploit

I inspected `exploit.sh` and its companion `library.c`.

The script:
- Creates a temporary staging directory.
- Builds a directory structure for a chroot environment, including an `etc` directory and an NSS library directory.
- Copies `/etc/group` into the staged environment.
- Writes a custom `nsswitch.conf` that references the `woot1337` password database.
- Compiles `library.c` as the shared object `libnss_/woot1337.so.2`.
- Invokes `sudo -R woot woot`, using sudo's chroot option.

The C source defines a constructor function named `woot`. When the shared library is loaded, the constructor calls `setreuid(0,0)` and `setregid(0,0)`, changes to `/`, and launches `/bin/bash`.

This sequence illustrates the CVE-2025-32463 attack path, vulnerable sudo chroot handling can cause attacker-controlled NSS configuration and a malicious NSS shared library to be loaded in a privileged context.

![Exploit script and companion shared-library source](screenshots/02-exploit-script-and-library-source.jpg)

## 3. Verifying root access

I executed the supplied `./exploit.sh`. The terminal opened a root shell. I verified the result with `id` and `whoami`; the output confirmed UID 0 and the `root` account.

The screenshot also shows access to `/root/flag.txt`. The flag itself is redacted in this public portfolio copy.

![Root shell verification with flag redacted](screenshots/03-root-access-redacted.jpg)

## Key takeaways

- A user may be blocked from ordinary sudo commands and still be exposed to a separate vulnerability in sudo itself.
- Version enumeration is useful, but the exploit source and system behaviour provide important context beyond the version string.
- CVE-2025-32463 involves sudo's chroot option and unsafe loading of NSS configuration and libraries from the chroot environment.
- I verified the privilege change using both `id` and `whoami`.

## Security recommendations

- Upgrade to a sudo release containing the fix for CVE-2025-32463 and avoid relying on vulnerable versions.
- Apply security updates promptly and verify the installed package version after patching.
- Restrict local access and monitor unexpected use of sudo's chroot option.
- Review privileged processes for unexpected NSS configuration or shared-library loading.
- Test privilege-escalation techniques only in explicitly authorised environments.

## Evidence and scope

This write-up is based on the three screenshots captured during my exercise. The screenshots document initial enumeration, the contents of the supplied exploit and library source, and successful root verification. The flag has been redacted from the public evidence.
