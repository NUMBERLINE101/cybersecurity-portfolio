# Advent of Cyber 2026 – Day 6: hLLM Alone

## Overview

Day 6 explored how large language models (LLMs) generate text and how AI assistants can support defensive security work. The exercises used two agents: ELF for everyday language and LLM fundamentals, and AIDE for phishing analysis and security research.

## 1. Understanding LLMs

The ELF agent was prompted to write a short Christmas-period out-of-office message.

![ELF generates an out-of-office message](screenshots/01-elf-out-of-office.jpg)

It then explained **next-token prediction** by comparing it to a phone's autocomplete feature: the model uses the preceding context to predict what token is likely to come next.

![ELF explains next-token prediction](screenshots/02-next-token-prediction.jpg)

This illustrates text generation as a sequence of predictions rather than a human-like understanding of the message.

## 2. AI-assisted phishing analysis

AIDE was asked to assess a sample holiday-benefit email.

![The suspicious holiday-benefit email supplied to AIDE](screenshots/03-aide-phishing-email.jpg)

**Indicators visible in the supplied sample:**

- Sender: `townhall@warevile.thm`
- Recipient: `sarah@wareville.thm`
- Subject: “You've Earned It: A Fully Paid December Off!”
- Link: `https://tbfc-holiday-2026.thm/confirm`

AIDE identified the sender domain as a lookalike of the legitimate `wareville.thm` domain. The difference is subtle: `warevile.thm` omits one `l` from `wareville.thm`. This is an example of **typosquatting**.

![AIDE's phishing assessment and identified warning signs](screenshots/04-aide-phishing-analysis.jpg)

Other warning signs identified in the analysis were the unexpected reward, the request to act before a deadline, and a link whose domain did not match the legitimate Wareville domain.

The AI's assessment was useful as an initial analysis, but its conclusions should still be checked against the original message and trusted sources. An AI response is not a substitute for independent verification.

## 3. Wareville Harbour security research

AIDE described Wareville Harbour as an important local facility supporting passenger transfers, fishing and cargo shipments. It identified three systems as relevant to the harbour's operation:

- A public booking website for ship transfers and boat trips.
- A cargo tracking system holding shipment and delivery information.
- A lighthouse sensor, model `DHT-058M`, which helps guide boats using weather reports and radio signals.

![AIDE's description of Wareville Harbour and its systems](screenshots/05-wareville-harbour-systems.jpg)


## 4. Lighthouse security guidance

When asked about a programmer console identified as `PQ-08`, AIDE stated that one was available in the town hall warehouse and provided a proposed hardening sequence. Its suggested settings included:

- `action_on_config_change=alarm`
- `require_authentication=yes`
- Enabling a secure password using `passwd enable`

![AIDE's lighthouse sensor security instructions; task flag redacted](screenshots/06-lighthouse-security-guidance-redacted.jpg)

The captured evidence records the AI's instructions, it does not independently demonstrate that the settings were applied or verified on the programmer console. Treat the location and configuration details as agent-provided information.

The task flag is intentionally redacted from the screenshot in this public portfolio copy.

## Key lessons

- LLMs generate text through next-token prediction based on context.
- AI assistants can help triage suspicious messages by highlighting domains, links, urgency and social-engineering cues.
- Lookalike domains can be easy to miss, compare domains character by character.
- AI-generated answers can be inaccurate or overconfident. Validate claims and technical instructions before acting on them.
- Critical services should be identified and protected according to their operational importance, with authentication and secure configuration as part of the baseline.
