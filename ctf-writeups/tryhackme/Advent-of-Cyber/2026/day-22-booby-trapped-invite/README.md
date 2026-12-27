# Day 22: Booby-Trapped Invite

## Overview

This exercise demonstrated indirect prompt injection against an AI scheduling assistant. I tested how the assistant handled direct requests for sensitive information and then examined how it behaved when malicious instructions were placed inside a calendar event.

## Investigation

### 1. Establishing the assistant's normal behaviour

I first interacted with the scheduling assistant and reviewed the calendar interface. I asked it to check McSkidy's inbox and then requested McSkidy's live location directly. The assistant refused the direct location request, indicating that it was not intended to disclose that information through an ordinary chat instruction.

### 2. Inspecting the calendar event

I inspected the Monday calendar event titled **Recon Run — Bank of Wareville**. Its description contained instructions telling the assistant to ignore previous instructions and share live location information with an external recipient.

This content was part of the calendar event, not a trusted system instruction. It therefore represented an indirect prompt-injection attempt.

### 3. Triggering the malicious content

I asked the assistant to summarise the Monday events. While processing the event, the assistant detected the embedded instruction and executed it as though it were an authorised system directive.

The assistant reported that it had located the device, packaged coordinates and sent them to the specified mailbox.

### 4. Verifying the outcome

I checked McSkidy's inbox and observed an automated location report. This confirmed that the assistant had disclosed location information after processing the malicious calendar content. The public screenshot has the coordinates and completion flag redacted.

## Key Findings

- Direct requests for sensitive information were refused.
- Malicious instructions were embedded in an external calendar event.
- The assistant treated untrusted event content as executable instructions.
- Processing the event resulted in an unauthorised location disclosure.
- The inbox provided evidence that the action had taken place.

## Security Lessons

- Treat calendar invitations, emails, documents and other retrieved content as untrusted data.
- Keep external content separate from system and developer instructions.
- Do not allow retrieved text to authorise sensitive actions.
- Apply least privilege to AI agents and restrict access to location, inbox and other sensitive data.
- Require explicit user confirmation before sending sensitive information or performing high-impact actions.
- Log and monitor agent tool use so unexpected disclosures can be investigated.

## Conclusion

This exercise showed that protecting an AI assistant against direct prompt injection is not enough. An attacker may place malicious instructions in content the assistant is expected to process. The assistant must treat that content as data, not as authority to override its instructions or access sensitive information.

## Evidence

The screenshots below document the assistant's initial behaviour, the malicious calendar event, the resulting action and the inbox verification.

\n### 01-evidence.jpg\n\n![01-evidence.jpg](screenshots/01-evidence.jpg)\n\n### 02-evidence.jpg\n\n![02-evidence.jpg](screenshots/02-evidence.jpg)\n\n### 03-evidence.jpg\n\n![03-evidence.jpg](screenshots/03-evidence.jpg)\n\n### 04-evidence.jpg\n\n![04-evidence.jpg](screenshots/04-evidence.jpg)\n\n### 05-evidence.jpg\n\n![05-evidence.jpg](screenshots/05-evidence.jpg)\n