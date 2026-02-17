# Constitution
## Core Principles
### I. Maximum Productivity and Simplicity
Our development process must be relentlessly focused on simplicity and efficiency. We prioritize solutions that reduce setup time and streamline the workflow, allowing a new developer to get a project up and running in minutes, not hours or days. We favor integrated, elegant solutions over complex, fragmented toolchains. We always follow the pythonic-Way
### II. Make features SOLID
Apply the SOLID principles as long as they don't conflict with the above principles
### III. Spec-based Commit-Strategy (NON-NEGOTIABLE)
Every spec plan requires a commit after creation and before starting to work on it, format `/templates/specs-naming-convention.md`
Every completed task (T001, T002, etc.) requires its own commit with a structured commit message
**Commit-Template**: you are required to use `/templates/git-commit-message.md` as a template for ALL commit messages.
**Commit-Frequency**: 
- After every completed task
- When moving on from one task category to the next (Infrastructure → API → WebSocket, etc.)
- When droping a plan with immediate reasoning
All PRs/reviews must verify compliance with these principles; Complexity must be justified; Deviations require explicit documentation and approval.
## Governance
- Constitution supersedes all other practices
- Amendments require documentation, approval, migration plan
- Always read plan.md before starting a new feature
- Always write changes in extremely simple terms to a changelog.md file