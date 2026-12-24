# Day 19: Battle Plan — Authorised Assessment Planning

## Overview

In Day 19 of TryHackMe Advent of Cyber 2026, I worked through an interactive Operation Board exercise focused on the foundations of an authorised red-team assessment. The exercise emphasised that permission, scope, a defined objective, safe validation, and a clear stop condition must guide every testing decision.

This write-up documents the decisions and operation record shown in my screenshots. It does not describe an independent attack against a live system.

## Assessment brief and scope

The assessment objective was to test whether an approved account could interrupt the Grid Training Controller.

The brief identified the following as in scope:

- `GRID-TRAIN-01`
- The training portal
- The `test-grid-operator` account
- `TBFC-LAPTOP-07`
- `10.10.24.19`

The following were explicitly out of scope:

- `WAREVILLE-GRID-PROD`
- Resident accounts and data
- All live town services

The stop condition required the proof to be recorded and the heartbeat to be restored within 60 seconds. These boundaries established what could be tested and when the assessment had to end.

## Authorisation and assessment approach

The Operation Board presented a signed assessment brief and explained that the GET Bandits had permission to test Wareville within the stated scope. I followed the assessment sequence shown in the exercise:

1. Confirm permission.
2. Define the goal.
3. Gather information.
4. Build and test a path.
5. Prove impact safely.
6. Restore, stop, and report.

The exercise reinforced that having access to a system does not automatically authorise testing it. Each action must remain connected to the approved objective and scope.

## Operation record and observations

The operation debrief displayed the following event sequence:

| Time | Source | Destination | Recorded result |
|---|---|---|---|
| 08:12 | `TBFC-LAPTOP-07` | `GRID-TRAIN-01` | Test account sign-in |
| 08:13 | `GRID-TRAIN-01` | `10.10.24.19` | Allowed, repeated three times |
| 08:14 | `GRID-TRAIN-01` | `soc.wareville.local` | Interruption recorded, then restored |

The debrief also recorded the reasoning behind the assessment:

- Permission was confirmed by checking that `GRID-TRAIN-01` was in scope.
- The supplied portal and diagram were reviewed before testing.
- The approved test account was used.
- Test signals were sent to the approved listener.
- The heartbeat was paused to demonstrate the risk and then restored.
- Proof was recorded and the assessment was stopped.

The evidence supports the exercise's stated outcome: the heartbeat interruption was demonstrated and subsequently restored. The screenshots do not establish any impact on the production grid, which was explicitly out of scope.

## Stop condition and professional judgement

At the final decision point, the exercise presented three possible next actions. The appropriate choice was to restore the heartbeat, record proof, and stop. Downloading all training records or exploring other town systems would have exceeded what was necessary to meet the objective.

This was an important lesson, once the agreed goal has been achieved and the stop condition reached, continuing to explore is not justified simply because access remains available.

## Key lessons

- **Permission comes first:** Written authorisation distinguishes an approved assessment from unauthorised activity.
- **Scope defines boundaries:** In-scope and out-of-scope assets must be identified before testing begins.
- **Use a goal-driven approach:** Each action should answer a specific assessment question.
- **Minimise impact:** Demonstrate the risk using the least disruptive method available.
- **Respect stop conditions:** Restore affected functionality, preserve the proof, and stop when the objective is met.
- **Report accurately:** Record the actions, observations, outcome, and limitations without claiming impact beyond the evidence.

## Conclusion

Day 19 reinforced that effective penetration testing is not simply about finding a way into a system. It requires clear authorisation, disciplined scope management, careful validation, and professional judgement. I completed the exercise by respecting the approved boundaries, recording the demonstrated impact, and stopping once the agreed goal and stop condition had been met.

## Evidence

The screenshots below document the assessment brief, authorisation, stop-condition decision, operation timeline, and completion result.

### 1. Assessment scope and brief

![Assessment scope and brief](screenshots/01-assessment-scope-and-brief.jpg)

### 2. Authorisation and assessment role

![Authorisation and assessment role](screenshots/02-authorisation-and-assessment-role.jpg)

### 3. Stop condition and safe decision

![Stop condition and safe decision](screenshots/03-stop-condition-and-safe-decision.jpg)

### 4. Operation debrief and event timeline

![Operation debrief and event timeline](screenshots/04-operation-debrief-and-event-timeline.jpg)

### 5. Completion and scope respected

![Completion and scope respected](screenshots/05-completion-and-scope-respected.jpg)

*The recovered completion flag has been redacted from the public portfolio screenshot.*
