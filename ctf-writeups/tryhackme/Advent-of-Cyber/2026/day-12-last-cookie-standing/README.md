# Advent of Cyber 2026 – Day 12: Last Cookie Standing

## Overview

In this exercise, I investigated a race condition in the Wareville Incident Review Portal. I tested whether multiple requests sent at nearly the same time could bypass the portal's one-token restriction for an incident report.

## My investigation

### 1. I inspected the Incident Review Portal

I visited the Wareville Incident Review Portal and reviewed the incident report and its token-control section.

![Incident Review Portal](screenshots/01-incident-review-portal.png)

### 2. I tried requesting another token sequentially

I attempted to generate another token for the same report through the normal portal workflow. The interface indicated that the request could not simply be repeated sequentially.

![Sequential token request](screenshots/02-sequential-token-request.png)

### 3. I tested concurrent requests with Python

I used Python's `concurrent.futures.ThreadPoolExecutor` and the `requests` library to submit multiple POST requests concurrently to the token-issuance endpoint. The terminal output shows multiple successful token-issuance responses.

![Concurrent token request results](screenshots/03-concurrent-token-results.png)

The script shown in my evidence:

![Python concurrency script](screenshots/04-python-concurrency-script.png)

The script sent ten requests using a thread pool with ten workers.

### 4. I reviewed the completion state

After the concurrent-request test, the portal displayed the investigation as complete and showed the token history. The flag has been obscured in this public copy.

![Investigation completed – flag redacted](screenshots/05-investigation-completed-redacted.png)

## Technical explanation

A race condition occurs when an operation's outcome depends on the timing or interleaving of concurrent actions. In this scenario, multiple requests could reach the token-issuance logic before the application safely recorded that a token had already been issued.

This is a time-of-check to time-of-use (TOCTOU) style weakness, the check and state-changing operation were not protected as one atomic operation.

## Recommended mitigations

- Make the eligibility check and token creation atomic, for example within a properly isolated database transaction.
- Enforce the one-token rule with a database constraint or another concurrency-safe mechanism.
- Use row-level locking or equivalent synchronisation where appropriate.
- Make token issuance idempotent so repeated requests cannot create duplicate tokens.
- Test the workflow with simultaneous requests for the same report.

## Key takeaway

I learned that a control that works for sequential requests may still fail under concurrency. Security-sensitive checks and updates must be implemented atomically so simultaneous requests cannot bypass business rules.
