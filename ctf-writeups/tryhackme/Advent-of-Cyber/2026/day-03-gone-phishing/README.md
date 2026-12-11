# Day 3 – Gone Phishing

## Overview

This write-up documents my work in TryHackMe's Advent of Cyber 2026 Day 3 exercise, **Gone Phishing**. The exercise used a simulated mailbox to practise identifying phishing messages and distinguishing them from legitimate organisational email.

The task introduction stated that genuine TBFC email should come from the `wareville.thm` domain and warned that unfamiliar sender or link domains should be treated with suspicion.

## Scope and approach

I reviewed the simulated messages and assessed their sender details, subject lines, message content, urgency, incentives and link destinations. I used the link-hover previews to inspect where selected buttons would lead without opening those destinations.

This was an email-classification and link-inspection exercise. This write-up does **not** claim that I performed raw email-header analysis, downloaded or detonated attachments, or conducted a malware analysis.

## Investigation findings

### 1. Password-expiry notification

The first example claimed that the TBFC network password would expire in three days and encouraged the recipient to update it. Password-expiry notices can be legitimate, but they can also be used to create urgency and persuade users to follow credential-harvesting links. The message needed to be assessed against the sender and destination rather than trusted from its wording alone.

![Password expiry email](screenshots/01-password-expiry-email.jpeg)

### 2. Cloud billing and renewal message

The cloud-billing message claimed unusual activity on the recipient's cloud account and offered an 80% renewal discount. It also warned that access and files could be affected if the recipient did not act. The displayed sender address used `cloud-tbfc-renew.info`, rather than the stated trusted `wareville.thm` domain.

The exercise's feedback explicitly identified the mismatched sender domain, the unusually large discount and the fact that the renewal link did not use `wareville.thm` as reasons the message was phishing.

![Cloud billing email](screenshots/02-cloud-billing-email.jpeg)

![Cloud billing classification feedback](screenshots/03-cloud-billing-classification-feedback.jpeg)

### 3. Free dash-cam giveaway

This message used a free-gift offer and a deadline (“before the offer closes at midnight”) to encourage a quick response. The displayed sender identity referred to TBFC Employee Perks, while the sender address shown was `claims@perks-giveaway-now.thm`.

Hovering over the call-to-action revealed the destination:

`https://perks-giveaway-now.com/claim?ref=99213`

The destination domain did not match the trusted `wareville.thm` domain. The mismatch, giveaway lure and time pressure were indicators that the message should be treated as phishing.

![Dash-cam giveaway email with hovered link destination](screenshots/07-dashcam-giveaway-hovered-link.jpeg)

### 4. Invoice follow-up

The invoice message appeared to come from Priya Nadar and asked the recipient to review an invoice so that a client payment could be released. The sender address used `wareville-finance-team.net`, which resembles an organisational finance domain but is not the stated trusted domain.

The hovered link exposed this destination:

`https://wareville-finance-team.net/invoice?ref=4471`

The use of a lookalike finance-related domain and the business-payment context made this message suspicious. The link preview provided useful evidence without needing to click the link.

![Invoice follow-up email with hovered link destination](screenshots/09-invoice-followup-hovered-link.jpeg)

### 5. Legitimate facilities notification

The facilities message concerned an office-supplies delivery and was shown as coming from `facilities@wareville.thm`. Its sender domain aligned with the trusted domain specified in the exercise.

![Facilities delivery email](screenshots/04-facilities-delivery-email.jpeg)

### 6. Legitimate HR benefits notification

The HR benefits message came from `hr@wareville.thm`. Hovering over its button revealed:

`https://wareville.thm/hr/benefits`

Both the sender and link used the expected domain, providing a useful contrast with the suspicious messages.

![HR benefits email with hovered link destination](screenshots/08-hr-benefits-hovered-link.jpeg)

### 7. Townhall holiday announcement — phishing

This message promised the recipient a fully paid December holiday and an end-of-year gift, then urged them to confirm by clicking a link before a deadline. Although the display name was **Wareville Townhall**, the sender address shown was `townhall@warevile.thm`. The trusted domain given in the exercise was `wareville.thm` (with two consecutive **l** characters), while the sender's `warevile.thm` used only one **l**. This subtle lookalike-domain difference is a strong phishing indicator. The attractive reward and deadline added social-engineering pressure.

![Townhall holiday phishing email](screenshots/05-townhall-holiday-email.jpeg)

## Key phishing indicators observed

- **Domain mismatch and typosquatting:** Sender addresses or link destinations used domains other than the trusted `wareville.thm` domain. The Townhall message used `warevile.thm` (one **l**) instead of `wareville.thm` (two **l** characters).
- **Urgency:** Messages used short deadlines and warnings to pressure the recipient into acting quickly.
- **Unusual incentives:** A large renewal discount or a free dash-cam offer was used to attract attention.
- **Business-context impersonation:** A lookalike finance domain and an invoice request created the appearance of a routine business process.
- **Link deception:** The visible button label did not establish the real destination; hovering exposed the underlying URL for inspection.

## Lessons learned

1. Check the full sender address, not only the display name.
2. Hover over links to inspect their destinations before clicking.
3. Compare sender and destination domains with an independently known trusted domain.
4. Treat urgency, unexpected discounts, prizes and payment requests as reasons to scrutinise a message more carefully.
5. Do not enter credentials or sensitive information through a link in an unexpected email.
6. When uncertain, verify the request through a trusted channel rather than replying to the message or following its link.

## Outcome

I completed the simulated email-classification exercise and practised identifying phishing indicators by reviewing message content, sender addresses and hovered link destinations. The completion screenshot is included with the challenge flag redacted.

![Completion screen with challenge flag redacted](screenshots/06-completion-redacted.jpeg)

## Evidence

All screenshots in this folder were extracted from my submitted exercise document. The completion flag has been redacted before publication. No live malicious links were opened as part of the documented link inspection.

## Disclaimer

This is an educational write-up of a simulated TryHackMe exercise. The domains and messages shown are part of the training environment and should not be treated as live threat intelligence.
