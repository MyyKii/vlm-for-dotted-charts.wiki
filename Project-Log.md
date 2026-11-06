# Project Log — VLM-Based Visual Pattern Detection in Dotted Charts

**LMU Munich · Winter Semester 2026/27**

The [technical blueprint](blueprint.md) describes the intended research approach and architecture. **This log records what actually happened:** individual contributions, experimental findings, problems, team decisions, and the work agreed for the next meeting. It grows chronologically and serves as the source for university status updates.

## How We Use This Log

**One meeting = one work cycle.** The newest meeting is always at the bottom of the file. Its **last section is the task list for the next meeting**.

| When | Who | What to update |
| --- | --- | --- |
| **During a team meeting** | One note-taker, with team agreement | Add a new dated meeting entry at the bottom. Record decisions, their reasoning, problems requiring team input, and **assigned tasks at the very end**. |
| **Between meetings** | Each team member | Add a dated row under **Individual Work Updates** in the *latest meeting entry*, directly **above** its task list. Record concrete results and evidence; update the status of your assigned task. |
| **At the next meeting** | Everyone | Scroll to the bottom: review the previous meeting's tasks and the individual updates immediately above them. Discuss unresolved issues, then append the next meeting entry with new decisions and tasks. |
| **For university status updates** | Whoever presents | Use recent individual results, meeting decisions, challenges, and the latest task list. No additional status-summary section is required. |

**Keep it lightweight:** One row per meaningful result is enough. Link to commits, PRs, files, or experiment outputs instead of copying technical details. Do not rewrite old decisions; document changes and their reasons in the next meeting entry. Task owners may update **only the status** of previously assigned tasks as work progresses.

**Task status:** `Todo` · `In progress` · `Blocked` · `Done`. **Decision status:** `Decided` · `Open` · `Revisit`. Use stable references such as `T-01` (task) and `D-01` (decision).

## Template — New Meeting Entry

*Copy the following block to the **end of the Meeting History** when a new meeting starts. Keep the task table as the final section. Individual contributors add rows to the update table between meetings.*

```markdown
### YYYY-MM-DD — Meeting Title

**Participants:** …
**Note-taker:** …

#### Decisions and Reasoning

| ID | Topic | Decision / current conclusion | Reasoning / evidence | Status |
| --- | --- | --- | --- | --- |
| D-XX | … | … | … | Decided / Open / Revisit |

#### Problems and Open Questions (if relevant)

| Problem / question | What was tried or discussed | Result / next investigation |
| --- | --- | --- |
| … | … | … |

#### Individual Work Updates — Until the Next Meeting

*Each person adds a dated row here as work is completed. State what was learned or produced, not just what was attempted.*

| Date | Contributor | Task | Result / finding | Evidence | Blocker / next action |
| --- | --- | --- | --- | --- | --- |
| YYYY-MM-DD | … | T-XX | … | Commit / PR / file / experiment | … |

#### Tasks Until the Next Meeting

**Next meeting:** YYYY-MM-DD (or TBD)

| ID | Task / expected result | Owner | Due | Status |
| --- | --- | --- | --- | --- |
| T-XX | … | … | … | Todo |
```
