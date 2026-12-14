# Advent of Cyber 2026 – Day 9: Next Door Neighbour

## Overview

This challenge investigated insecure direct object references (IDOR) in The Wareville Gazette's subscriber portal. The account page used a `user_id` URL parameter to identify the subscriber record being displayed.

## Investigation and observations

The supplied evidence shows the subscriber portal being viewed with the following URL parameter values:

| Account shown in the original evidence | `user_id` |
|---|---:|
| McSkidy | `54` |
| Wendell Barlowe | `1` |
| Marguerite Holloway | `2` |
| Nell Okonkwo | `10` |
| Marguerite Pettigrew | `3` |

The screenshots show that the portal returned different subscriber records for different `user_id` values. The account pages included subscription information and private account notes. This demonstrates the risk of relying on a client-controlled object identifier without enforcing server-side authorisation for the requested record.

## Security impact

If an authenticated user can change the identifier and retrieve another subscriber's record, the application may disclose information that should be restricted to that subscriber. Depending on the fields exposed, this can create a privacy and confidentiality impact.

## Recommended mitigations

- Enforce server-side object-level authorisation on every account-record request.
- Derive the permitted account from the authenticated session where possible.
- Do not treat an unpredictable or encoded identifier as a substitute for authorisation.
- Return an appropriate denial response when a user requests a record they are not permitted to access.
- Add tests that verify one subscriber cannot retrieve another subscriber's data by changing request parameters.

## Evidence

The screenshots below are redacted for public portfolio use. Account names, email addresses, delivery addresses, and private account notes have been obscured. The URL parameter and subscriber reference remain visible to support the technical explanation.

### 1. McSkidy account
The initially authenticated account.

![McSkidy account – redacted](screenshots/01-mcskidy-account.png)

### 2. Wendell Barlowe account

![Wendell Barlowe account – redacted](screenshots/02-wendell-barlowe-account.png)

### 3. Marguerite Holloway account

![Marguerite Holloway account – redacted](screenshots/03-marguerite-holloway-account.png)

### 4. Nell Okonkwo account

![Nell Okonkwo account – redacted](screenshots/04-nell-okonkwo-account.png)

### 5. Marguerite Pettigrew account

![Marguerite Pettigrew account – redacted](screenshots/05-marguerite-pettigrew-account.png)

## Key takeaway

Authentication confirms who a user is, authorisation determines which records that user is allowed to access. Every request for a subscriber record must be checked against the authenticated user's permissions.
