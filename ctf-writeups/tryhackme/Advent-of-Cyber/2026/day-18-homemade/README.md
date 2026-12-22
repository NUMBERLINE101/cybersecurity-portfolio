# Day 18: Homemade — Living Off the Land

## Overview

In this Advent of Cyber challenge, I examined a Windows endpoint activity chain involving a fake verification prompt, PowerShell execution, file creation through a built-in Windows utility, and scheduled-task creation. The investigation focused on how legitimate system tools can be abused to carry out malicious actions while blending into normal Windows activity — a technique commonly called **Living Off the Land (LOTL)**.

## Investigation and observations

### 1. Fake verification prompt

The first screenshot shows a page branded as `wareville-rewards.net` offering access to a Winter Paid Leave claim. Instead of completing a normal browser verification, the page instructs the visitor to open Windows Run, paste a verification code, and press Enter. This is a suspicious instruction because it asks the user to execute clipboard content through the Windows Run dialog.

### 2. PowerShell launched through Run

The next screenshot shows the Run dialog containing a PowerShell command. The visible switches include `-nop`, `-w hidden`, and `-ec`, indicating that PowerShell is launched without loading its profile, with its window hidden, and with an encoded command. I redacted the encoded payload in the public screenshot so the potentially harmful command is not reproduced.

### 3. Sysmon process-creation evidence

In the `task3-logs` saved log, I inspected a Sysmon **Event ID 1 (Process Create)** entry. It records `powershell.exe` running from `C:\Windows\System32\WindowsPowerShell1.0\powershell.exe`. The command-line field includes the hidden-window and encoded-command options seen in the Run dialog. The event list also contains a Sysmon Event ID 3 entry.

### 4. File creation involving certutil.exe

In the `task4-logs` saved log, I inspected a Sysmon **Event ID 11 (FileCreate)** entry. The event identifies `C:\Windows\System32\certutil.exe` as the process image and records the creation of `C:\Windows\stage2.exe`. The event associates the activity with the `WAREVILLE-DSKTP\Administrator` user context.

This establishes that `certutil.exe` was involved in creating the file.

In the `task5-logs` saved log, I inspected another Sysmon **Event ID 1 (Process Create)** entry. Its command line shows `schtasks.exe` being used to create a task named `WindowsUpdateCheck`:

- Schedule: `onlogon`
- Action: run `C:\Windows\stage2.exe`
- Run-as account: `SYSTEM`

This is evidence of a scheduled task configured to launch the staged executable at logon with SYSTEM privileges. The screenshot documents the task-creation command, it does not independently confirm a later successful task execution.

## Key takeaways

- A fake verification page can use ClickFix-style instructions to persuade a user to execute a command manually.
- PowerShell options such as hidden-window execution and encoded commands can make activity less obvious to a user and harder to inspect at a glance.
- Legitimate Windows utilities, including `certutil.exe` and `schtasks.exe`, can be abused as part of an attack chain.
- Sysmon Event ID 1 helps investigators review process creation and command-line arguments.
- Sysmon Event ID 11 records file-creation activity, while Event ID 3 can record network connections, event details should be examined before assigning meaning.
- A scheduled task configured to run an executable at logon can provide persistence. Its creation should be investigated, especially when the task launches an unexpected executable with elevated privileges.

## Evidence

The screenshots below document the observations made during the investigation. The encoded PowerShell payload has been redacted in the public copies.

### Fake verification page

![Fake verification page](screenshots/clickfix-verification-page.jpg)

### PowerShell command entered through Windows Run

![Redacted PowerShell Run command](screenshots/powershell-run-command-redacted.jpg)

### Sysmon Event ID 1 — PowerShell process creation

![Redacted Sysmon PowerShell process event](screenshots/sysmon-powershell-process-create-redacted.jpg)

### Sysmon Event ID 11 — certutil.exe file creation

![Sysmon certutil file creation event](screenshots/sysmon-certutil-file-create.jpg)

### Sysmon Event ID 1 — scheduled-task creation

![Sysmon scheduled task creation event](screenshots/sysmon-scheduled-task-creation.jpg)

## Conclusion

This investigation demonstrated how a social-engineering prompt can lead a user to launch an encoded PowerShell command, followed by activity involving a native Windows utility and a scheduled task. By correlating process-creation and file-creation events in Sysmon, I was able to identify a sequence of suspicious actions and the use of a logon-triggered task to launch `stage2.exe` under the SYSTEM account. The findings reinforce the importance of reviewing command-line arguments, parent/child process relationships, file-creation events, and scheduled-task activity during endpoint investigations.

*Note: This write-up is based on the screenshots captured during my challenge. Where the screenshots do not expose full command details or execution results, I have kept the conclusions limited to the visible evidence.*
