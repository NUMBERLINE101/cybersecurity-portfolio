# Day 14: The Pickpocket

## Overview

In this Advent of Cyber task, I investigated a recovered tool that attempted to extract saved browser credentials and access a password-manager vault.

## Investigation

I navigated to the recovered tool directory and reviewed the available files:

```bash
cd ~/recovered-tool
ls
```

The directory contained `peek-passwords.py` and `peek-passwords.sh`. I executed the shell script:

```bash
./peek-passwords.sh
```

The tool reported that it had found four saved browser logins. The associated passwords, including the challenge flag, are deliberately covered in the public evidence screenshot.

![Browser credential extraction output with all password values redacted](screenshots/01-browser-credential-extraction-redacted.png)

I then tested the tool against the password-manager vault:

```bash
./peek-passwords.sh --target vault
```

The output indicated that the vault file was locked and required a master password that was not stored on the machine. The tool reported that nothing was stolen from the vault.

![Password-manager vault access attempt showing the vault remained locked](screenshots/02-password-manager-vault-protection.png)

## Findings

- The recovered script was able to identify four saved browser logins.
- The password-manager vault remained locked during the attempted access.
- The tool could not retrieve vault contents because the required master password was unavailable.

## Security Lessons

- Avoid storing sensitive passwords in browser-managed storage when stronger credential-management controls are available.
- Use unique passwords so a compromise of one service does not expose other accounts.
- Protect password-manager vaults with a strong, unique master password.
- Treat recovered scripts and other untrusted tools as potentially malicious, and inspect them in an isolated environment.

## Conclusion

This exercise demonstrated how information-stealing tools can expose credentials saved in a browser. It also showed the additional protection provided by a locked password-manager vault when its master password is not available.
