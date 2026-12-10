---
title: "AI Agent Isolation: A New Old Problem"
tag: Agent infrastructure
status: published
proposed_by: Samantha Dempsey
proposed_on: 2026-11-13
authors: "Jan Pokorny"
publish_date: 2026-12-09
blurb: "Why each user's agents now share one sandbox, and what that means for security."
schedule_note: "Jenna Winkler, 2026-11-30: scheduled for 2026-12-09."
published_note: "Jenna Winkler, 2026-12-09: published."
draft_note: "2026-11-23: Matous Havlena reports Jan has written a draft; Matous has given feedback. Draft not yet shared in the channel."
related_note: "Overlaps 'Secure AI agents in enterprise' (also Jan Pokorny). Rosso is doing relevant agent-runtime work and could co-write (see 2026-10-16 committee notes)."
---

Agents used to run one agent per sandbox, one pod in Kubernetes. Now each user gets one box with several agents inside that share resources and can run whole software stacks. Why we made the change, why we chose this architecture over Google's open-source approach (performance and scalability), the biggest problems along the way (told through an architectural metaphor, not deep technical detail), and the blast radius if an agent breaks free.
