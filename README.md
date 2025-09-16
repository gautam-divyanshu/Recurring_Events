This project was completed as part of Google Summer of Code (GSoC) 2025 under the Palisadoes Foundation, where I worked to enhance Talawa’s event management system. 

### GSOC project reference: [gsoc][1]

[1]: https://summerofcode.withgoogle.com/programs/2025/projects/knuq1bth?utm_source=chatgpt.com

# Description of Contribution:

This repository demonstrates my ability to analyze complex engineering challenges and design scalable solutions in software systems. The project focuses on implementing recurring events for a multi-tenant calendar application (Talawa).

Key aspects of my contribution include:

**Problem Analysis & Critical Reasoning:** Identified core challenges such as data explosion, performance bottlenecks, association complexity, and modification flexibility in recurring event systems.

**System Design & Structured Reasoning:** Proposed a Temporal Sliding Window approach to generate event instances only when needed, ensuring efficiency and scalability.

**Data Modeling & Interpretation:** Designed a Recurrence Rules schema (based on RFC 5545) to support complex repeat patterns like weekly, monthly, and interval-based events.

**Optimized Data Structures:** Implemented an Association Inheritance Model to avoid redundant data by storing defaults once and applying instance-specific overrides only when necessary.

**Scalable Engineering Practices:** Incorporated exception handling, bulk operations, and cron-based background jobs to ensure smooth instance generation and updates.

**Why this sample is relevant:**
This project highlights my ability to break down ambiguous problems, reason about trade-offs, and deliver solutions that are both theoretically sound and practically efficient. It demonstrates not just coding ability, but also critical thinking, structured system design, and data-driven decision-making—skills essential for high-impact software engineering.


# Recurring Events — Related Talawa Issues that I solved

The work is tracked across PalisadoesFoundation repositories (backend: talawa-api and frontend: talawa-admin).


- talawa-api: [Feature Request: Implement Recurring Events in Talawa API](https://github.com/PalisadoesFoundation/talawa-api/issues/3515)
- talawa-admin: [Feature Request: Implement recurring events with monthly paginated query (GSOC)](https://github.com/PalisadoesFoundation/talawa-admin/issues/4025)
- talawa-api: [Feature Request: Delete recurring events (GSOC)](https://github.com/PalisadoesFoundation/talawa-api/issues/3522)
- talawa-api: [Feature Request: Update recurring events (GSOC)](https://github.com/PalisadoesFoundation/talawa-api/issues/3535)
- talawa-admin: [Feature Request: Update recurring event and improve query performance (GSOC)](https://github.com/PalisadoesFoundation/talawa-admin/issues/4061)
- talawa-api: [[GSOC] Associate the action items with recurring events and improve the testing](https://github.com/PalisadoesFoundation/talawa-api/issues/3568)
- talawa-admin: [[GSOC]: Associate action items with recurring series and it's event instances](https://github.com/PalisadoesFoundation/talawa-admin/issues/4182)



