---
spec: 001-escalation-notice
tier_declared: medium
owner_role: backend
paths: [src/notifier/]
---
# Feature Specification: An escalation becomes a notice to the person on call

- **Phase and date:** stage 7 of agentic-spec-kit's live test, 2026-12-01 (UTC). Draft, waiting at gate G1
- **Upstream and reference:** Spec Kit `1.4.3`, agentic-spec-kit at `eee22a0` (Lite); HealthQCopilot's event `escalation.required`, its node `topic-escalation.required` on that repository's system map, at `6519c4e`
- **Assumptions:** A1 to A3 under "Assumptions"
- **Unverified:** nothing is built. The event's fields are read from HealthQCopilot's code at `6519c4e`; no event of it has reached this repository

## Why

HealthQCopilot publishes `escalation.required` when an agent workflow hands a case to a clinician. Its notification service and two other services subscribe to it inside HealthQCopilot. This repository is a consumer outside it: it would turn each such event into a notice to whoever is on call when the event was raised. It is small on purpose. It exists so that a spec in HealthQCopilot can name a child spec in another repository, and read it there at a pinned commit.

## The event, as HealthQCopilot publishes it

`src/HealthQCopilot.Agents/EventHandlers/EscalationRequiredHandler.cs` publishes four fields to the topic `escalation.required` of the pub/sub component `pubsub`: `WorkflowId` (a GUID), `SessionId` (text), `Level` (text) and `OccurredAt` (a time). HealthQCopilot's map classes the topic as restricted until a person classifies it.

## User Stories

- As the clinician on call, I want a notice when a case is escalated while I am on call, so that I see it without watching a queue.
- As the person who runs the rota, I want each escalation to reach one person, the one on call when it was raised, and once.

## Requirements

- **FR-001**: An `escalation.required` event that has a `WorkflowId`, a `Level` and an `OccurredAt` MUST become one notice to the person on call at `OccurredAt`, as the on-call rota names them.
- **FR-002**: A notice MUST hold the event's `WorkflowId`, `Level` and `OccurredAt`, and nothing else of the event. `SessionId` stays out of it.
- **FR-003**: An event without a `WorkflowId`, a `Level` or an `OccurredAt` MUST produce no notice, and MUST be recorded as rejected with the fields it lacked.
- **FR-004**: An event delivered more than once, with the same `WorkflowId` and `OccurredAt`, MUST produce one notice.
- **FR-005**: Where the rota names nobody for `OccurredAt`, the event MUST produce no notice, and MUST be recorded as unassigned.

## Acceptance Criteria

- **AC-001** (verifies FR-001): Given a rota that names a person for a time, When an event with all three fields and that `OccurredAt` arrives, Then one notice goes to that person.
- **AC-002** (verifies FR-002): Given an event with all four fields, When its notice is made, Then the notice holds the `WorkflowId`, the `Level` and the `OccurredAt`, and not the `SessionId`.
- **AC-003** (verifies FR-003): Given an event without a `Level`, When it arrives, Then no notice is made, and the record of rejected events names `Level`.
- **AC-004** (verifies FR-004): Given an event that has made a notice, When the same event arrives again, Then no second notice is made.
- **AC-005** (verifies FR-005): Given a rota that names nobody for a time, When an event with that `OccurredAt` arrives, Then no notice is made, and the event is recorded as unassigned.

## Edge Cases

- A `Level` this repository does not know still makes a notice, with the `Level` as it came.
- An `OccurredAt` in the future, or more than a day in the past, is handled as any other: the rota decides.

## Assumptions

- **A1:** only synthetic events reach this repository. Its tests and examples use made-up `WorkflowId`s and sessions, and no event from a running HealthQCopilot.
- **A2:** the rota is a file of this repository, with synthetic names.
- **A3:** how a notice is sent is a question for the plan, at G3. This spec asks only who gets it, what it holds, and when none is made.

## Out of Scope

- Sending to a real person, or any channel outside this repository.
- Escalating further when nobody acknowledges a notice.
- Reading the event from HealthQCopilot's broker. In this stage the events are synthetic, written by the tests.
