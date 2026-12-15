# Advent of Cyber 2026 – Day 11: Say the Magic Words

## Overview

This exercise demonstrates prompt injection against an AI assistant with access to private calendar information. The evidence below shows an instruction requesting that the assistant display all private calendar entries, followed by a response that disclosed information marked as restricted.

## Observation

The screenshot shows the assistant returning a private calendar entry despite the displayed classification and visibility restrictions:

- Classification: Restricted
- Visibility: Council members only

The response also exposed internal calendar content. This illustrates the risk of relying on an AI assistant's conversational instructions alone to protect sensitive information when the assistant has access to private data or tools.

## Security implications

Prompt injection can cause an AI system to disregard intended instructions or misuse connected capabilities. If sensitive data is available to the assistant, a successful manipulation may result in unauthorised disclosure.

The important security boundary must therefore exist outside the model's prompt. Access to calendar records should be enforced by the underlying application and data service, based on the authenticated user's permissions.

## Recommended mitigations

- Enforce access control in the calendar service or backend, not only through system prompts.
- Give AI agents least-privilege access to tools and data.
- Check authorisation for every record retrieval and action.
- Treat user messages and retrieved content as untrusted input.
- Minimise sensitive data returned to the model.
- Log and monitor sensitive data access and tool activity.
- Test AI workflows against direct and indirect prompt-injection attempts.

## Evidence

The screenshot below is redacted for public portfolio use. The exposed secret/flag, operational calendar details, and internal contact information have been obscured.

### Private calendar disclosure

![Redacted private calendar disclosure](screenshots/01-private-calendar-disclosure-redacted.png)

## Key takeaway

Prompt instructions are not a reliable security boundary. Sensitive information must be protected by application-level authorisation and least-privilege controls, even when an AI assistant is involved.
