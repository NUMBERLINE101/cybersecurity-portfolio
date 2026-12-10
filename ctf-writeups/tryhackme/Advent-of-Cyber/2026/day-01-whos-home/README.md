# Advent of Cyber 2026 — Day 1: Who's Home?

## Overview

This write-up documents my investigation of the ElfOS workstation in TryHackMe's Advent of Cyber Day 1 room, **Who's Home?** The environment resembles a Windows desktop and was investigated using its graphical interface.

The objective was to review local accounts, identify privileged users, correlate account-creation and logon events with workplace information, and disable the suspicious account.

## Investigation environment and tools

- **Environment:** ElfOS (Windows-like desktop environment)
- **Interface:** Graphical user interface (GUI)
- **Local account investigation:** Local Users and Groups
- **Event investigation:** Event Viewer, Security log
- **Supporting evidence:** Desktop Mail application and Notice Board

No command-line tools were used during this investigation.

## 1. Local account enumeration

The Local Users and Groups interface showed these accounts:

| Username | Display name | Description / role |
|---|---|---|
| `Administrator` | — | Built-in account for administering the computer |
| `betti_user` | Betti Dangs | — |
| `buzz` | Buzz | — |
| `DisabledGuest` | — | Built-in account for guest access |
| `holly` | Holly | Town Records |
| `McSkidy_Admin` | McSkidy | SOC Lead |
| `svc_backup` | — | Nightly backup service account |
| `vihari` | Vihari | IT Lead |

The account list provided the starting point for checking privileges and correlating activity. An account name or description alone was not treated as proof of legitimacy or maliciousness.

## 2. Privileged group membership

The local **Administrators** group contained:

- `Administrator`
- `betti_user`
- `McSkidy_Admin`
- `vihari`

Membership grants complete and unrestricted access to the computer in this environment. The presence of `betti_user` in this group therefore warranted further investigation.

The other groups visible in Local Users and Groups were:

| Group | Description |
|---|---|
| Administrators | Members have complete and unrestricted access to the computer |
| Backup Operators | Members can bypass file security to back up or restore files |
| Guests | Members have limited access, the same as Users by default |
| Users | Standard local user group |

**Evidence:** `screenshots/administrators-group.png`

## 3. Account creation analysis — Event ID 4720

I reviewed Security log events with ID **4720**, which records that a user account was created.

The account-creation records I identified were:

| New account | Subject account shown in the event |
|---|---|
| `buzz` | `vihari` |
| `betti_user` | `Administrator` |
| `holly` | `vihari` |

This established that the built-in `Administrator` account had been used to create `betti_user`. That was important because the Notice Board explicitly stated that the built-in Administrator account was for emergencies only and should not be used routinely.

The event records identify the account shown as the subject of each creation event. The events alone do not establish whether the account creation was authorised; that required correlation with the other room evidence.

**Evidence:** `screenshots/account-creation-event-4720.png`

## 4. Correlating the Mail application and Notice Board

### Holly's automatic reply

An automatic reply from Holly (`holly@tbfc.example`) to McSkidy (`mcskidy@tbfc.example`), dated 30 November at 14:10, stated that Holly was out of the office until 2 January and had no access to her emails or computer during that period. It directed urgent matters to Town Hall reception after the holidays.

This was consistent with the Notice Board reminder that Holly was away until 2 January.

### Notice Board findings

The relevant announcements stated:

- **New intern:** Buzz was welcomed as a new intern and it was his first week.
- **Backups:** Backups ran every night at 2:00 a.m.; staff were asked not to switch off the workstation.
- **Administrator account:** The built-in Administrator account was for emergencies only and nobody should be using it routinely.
- **Holly's absence:** Holly was away until 2 January.

These details helped distinguish expected activity from activity requiring closer scrutiny. In particular, the nightly backup announcement provided context for the `svc_backup` service account, while the Administrator warning made the use of that built-in account to create `betti_user` significant.

## 5. Successful logon analysis — Event ID 4624

I reviewed Security log events with ID **4624**, which records successful logons.

The investigation window was defined by the room evidence:

- Wareville was emptied at **18:00 on 30 November**.
- McSkidy's own login was at **08:00 on 1 December**.
- Logons between those times were treated as overnight activity for this investigation.

The relevant successful logons I identified within that window were:

| Account | Logon type | Interpretation |
|---|---:|---|
| `vihari` | 10 — Remote | Remote interactive logon |
| `svc_backup` | 5 — Service | Service logon, consistent with the announced nightly backup schedule |
| `betti_user` | 10 — Remote | Remote interactive logon requiring investigation |

The `svc_backup` event was consistent with the Notice Board's nightly backup schedule. The remote logon by `betti_user`, considered alongside its privileged membership and account-creation history, was a significant suspicious indicator.

A remote logon by itself does not prove malicious activity. The conclusion was based on correlating the logon event with the account's privileges, creation history, and the workplace context.

**Evidence:** `screenshots/successful-logons-event-4624.png`

## 6. Investigation conclusion

The account identified as suspicious was **`betti_user`** (display name: Betti Dangs).

The decision was supported by the combined evidence:

1. `betti_user` was a member of the local Administrators group.
2. Its creation event showed the built-in `Administrator` account as the subject.
3. The Notice Board stated that the built-in Administrator account was for emergency use only.
4. `betti_user` successfully logged on remotely during the overnight investigation window.

The evidence was assessed together rather than treating any single event as conclusive on its own.

## 7. Remediation and outcome

Using the graphical Local Users and Groups interface, I disabled `betti_user`. The environment confirmed that the account had been disabled, and the room returned a completion flag.

The screenshot included in this repository has had the challenge flag redacted.

**Evidence:** `screenshots/account-disabled-redacted.png`

## 8. Skills demonstrated

- Enumerating local user accounts
- Reviewing local group membership and privileged access
- Interpreting Windows-style Security events 4720 and 4624
- Correlating technical logs with organisational context
- Establishing an investigation time window
- Identifying suspicious account activity
- Disabling a suspicious local account through a GUI
- Documenting findings and remediation

## 9. Lessons learned

- Privileged group membership should be reviewed and justified.
- Account-creation events are more useful when correlated with organisational context.
- Successful logon events need to be interpreted in light of the account, logon type, timing, and expected activity.
- Service logons may be legitimate when they align with documented scheduled tasks.
- A strong investigation relies on multiple corroborating indicators rather than one event in isolation.
- Disabling a suspicious account is a containment action; further investigation would still be appropriate in a real environment.

## Evidence index

### 1. Administrators Group Membership

![Administrators group membership](screenshots/administrators-group.png)

### 2. Account Creation — Event ID 4720

![Account creation event](screenshots/account-creation-event-4720.png)

### 3. Successful Logons — Event ID 4624

![Successful logons event](screenshots/successful-logons-event-4624.png)

### 4. Account Disabled

![Account disabled confirmation](screenshots/account-disabled-redacted.png)

## Notes

This is a learning-lab investigation based on the evidence available in the room. No real organisation or production system was investigated. The write-up intentionally omits the challenge flag and does not publish credentials.
