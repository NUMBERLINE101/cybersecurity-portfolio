# Advent of Cyber 2026 – Day 13: Neighbourhood Watch

## Overview

In this exercise, I worked through Wareville Watch, a Security Operations Centre (SOC) simulation. I explored how a SIEM collects events, reviewed a normal network event, and investigated an alert involving a grid controller that stopped sending its heartbeat during a blackout.

## My investigation

### 1. I explored the Wareville Watch SIEM overview

I started by reviewing the dashboard and its SIEM overview. The diagram showed how records from different devices and sources are collected centrally, analysed, and used to raise alerts for the SOC analyst.

![Wareville Watch SIEM overview](screenshots/01-wareville-watch-siem-overview.png)

### 2. I reviewed a normal network event

I examined a normal connection event:

- Time: 08:02
- Source: `SCHOOL-LAPTOP-03`
- Destination: `school.wareville.local`
- Action: `Allowed`

This provided a baseline for understanding the source, destination, and action fields in an event.

![Normal network event](screenshots/02-normal-network-event.png)

### 3. I investigated the grid controller alert

I investigated the alert stating that the grid controller heartbeat had been lost. The affected asset was `GRID-TRAIN-01`, and the alert was raised at 08:15.

I reviewed the event timeline in chronological order:

- **08:11:** `GRID-TRAIN-01` made an allowed connection to `updates.wareville.local`.
- **08:12:** `TBFC-LAPTOP-07` made a test-account sign-in to `GRID-TRAIN-01`.
- **08:13:** `GRID-TRAIN-01` connected to `10.10.24.19`; the activity was allowed and repeated three times.
- **08:14:** `GRID-TRAIN-01` stopped sending its heartbeat.

The sequence highlighted activity requiring further investigation, particularly the test-account sign-in and repeated connection to an unapproved destination.

![Grid controller blackout alert and event timeline](screenshots/03-grid-controller-blackout-alert.png)

### 4. I pinned evidence and escalated the alert

I pinned the relevant events in the timeline. The simulation identified the concern as an unapproved destination followed by the controller stopping its reporting.

I chose to **escalate for investigation** rather than close the alert as expected activity or declare a confirmed attack. The simulation confirmed that the activity needed more investigation, but its cause was not confirmed.

![Pinned evidence and escalation decision](screenshots/04-pinned-evidence-and-escalation.png)

### 5. I reviewed the investigation outcome

The completion screen summarised the exercise:

- 2,481 SIEM records collected.
- 4 events on the controller timeline.
- 2 pieces of evidence pinned.
- 1 alert escalated.

The completion flag has been obscured in this public portfolio copy.

![Investigation completion summary with flag redacted](screenshots/05-investigation-complete-redacted.png)

## Key concepts and lessons

- **SIEM:** A platform that centralises records from different sources so analysts can search, correlate, and investigate activity.
- **Event:** A recorded activity, such as a connection or sign-in.
- **Alert:** A notification that activity may require attention.
- **Evidence pinning:** Preserving relevant events that support an investigation.
- **Triage and escalation:** Assessing an alert using available evidence and escalating when the cause or impact is not yet established.

## Key takeaway

I learned that effective alert triage is about following the evidence rather than jumping to conclusions. Although the timeline contained suspicious activity and the controller stopped reporting, the available evidence did not establish the cause. Escalating the alert preserved the need for further investigation without claiming that an attack had been confirmed.
