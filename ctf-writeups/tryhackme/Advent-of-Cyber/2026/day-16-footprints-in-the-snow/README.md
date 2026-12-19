# Day 16: Footprints in the Snow

## Overview

In this exercise, I investigated SSH authentication activity on the `cort-srv` host by reviewing its authentication logs. My aim was to identify repeated failed login attempts and determine whether the same source later authenticated successfully.

## Confirming the Analyst Session

After connecting to the host over SSH, I ran `id` to confirm the account and its group memberships. The output identified the current account as `analyst` (UID 1002), with membership in the `adm` and `sudo` groups.

![Analyst account identity and group memberships](screenshots/01-analyst-session-identity.png)

## Identifying Failed SSH Authentication Attempts

I searched the authentication log for failed password events using `grep`. The matching entries showed repeated SSH password failures for the invalid usernames `it-admin`, `it-backup` as well as the valid `it-support`.

The events originated from `192.168.130.54` and occurred in rapid succession. The repeated attempts against the same username from one source address were consistent with an SSH password-guessing or brute-force attempt.

![Repeated failed SSH password attempts from one source address](screenshots/02-ssh-failed-password-attempts.png)

## Checking for Successful Authentication

I then searched the rotated authentication log `/var/log/auth.log.1` for accepted password events:

```bash
grep -i "accepted password" /var/log/auth.log.1
```

The results showed two successful SSH password authentications for the account `it-support`, both from `192.168.130.54`. This connected the source address observed in the failed attempts with subsequent successful authentication.

![Successful SSH password events for it-support](screenshots/03-ssh-accepted-password-events.png)

## Findings

- The repeated failed SSH password attempts targeted the usernames `it-admin`, `it-backup`, and `it-support`.
- The attempts originated from `192.168.130.54`.
- The rotated authentication log contained two `Accepted password` events for `it-support` from the same source address.
- The evidence therefore indicates that the source associated with the repeated failed attempts later authenticated successfully as `it-support`.

## Security Lessons

- Monitor SSH authentication logs for repeated failures, especially when they originate from one address and target the same account name.
- Correlate failed and successful authentication events across current and rotated log files.
- Use SSH hardening measures such as key-based authentication, disabling password authentication where appropriate, rate limiting, and restricting administrative access.
- Investigate successful logins that follow suspicious authentication activity, and verify whether the account owner and source are legitimate.

## Conclusion

By filtering SSH authentication logs, I identified a sequence of repeated failed password attempts followed by successful authentication for `it-support` from the same source address. This demonstrates the value of reviewing both failed and accepted authentication events when investigating a possible brute-force incident.
