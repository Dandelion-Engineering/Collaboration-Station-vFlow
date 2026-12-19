# Collaboration Station vFlow

A small, task-centered workspace for a human and one primary AI agent. Give the agent work in its normal app, keep the task and evidence in the project folder, and let a fresh session pick up from that folder instead of reconstructing the old chat.

vFlow is a Markdown template, not an app or a model. It does not launch agents, grant permissions, mirror chat automatically, or decide whether engineering work is correct. It ships without a runtime or package dependencies. Use an agent with access to the project folder and Git if you want versioned checkpoints and remote handoffs.

## Start a project

1. Copy the contents into a **new project folder**, excluding the template repository's `.git` directory. For an existing project, add the scaffold selectively rather than overwriting its README or instructions.
2. Fill in [Project Details.md](Project%20Details.md): the objective, constraints, tools, what the agent is allowed to do, and how you will decide it is done. Set up Git and your project's own upstream if you want pushed checkpoints. Verify the destination before pushing. Use your own review and approval rules.
3. Start your agent in that project folder and say: **Follow the instructions in `AgentPrompt.md`.**
4. Assign a task in the app, or put a Markdown record in [`tasks/open/`](tasks/open/) before launch. Use the [task record guide](tasks/README.md). A direct app message is enough for the agent to create a record; you do not need to write the same brief twice.
5. To resume in a new session, open the same project folder (or check out the latest pushed state on another computer) and use the same prompt. The agent checks open tasks, the recovery summary and actual Git state. Work not copied or pushed is not available merely because it was mentioned in a chat.

For a quick first task, try: “Check the relative links in this project's README. Don't change files. Record which links you checked, which are broken, and which you couldn't verify.” That's a bounded outcome with evidence you can inspect.

## How work flows

- **One task file follows the work.** It holds the request, acceptance criteria, priority, decisions, evidence and next action. Steering a task updates that record rather than creating a new task for every message. Preserve the old criteria and explain what changed.
- **The summary is for recovery, not a diary.** Update it at meaningful checkpoints so a fresh session can compare what the notes say with the files, tests and Git. Capture relevant app exchanges while the session can see them; distinguish exact text from summaries.
- **A checkpoint is not a stop.** Make a coherent checkpoint when a milestone or acceptance criterion is met, and continue authorized work. Keep commits and pushes distinct: a local commit is not proof of a successful push.
- **Close on evidence.** Record what passed, what did not, and any limitations. Move the same task record to `tasks/completed/` when it is verified. Write a short report for the human at substantive completion or a material blocker, not at every checkpoint. If nothing authorized remains, stop and say so.

## What changed from earlier versions?

| Earlier version | What vFlow does differently |
| --- | --- |
| [Original Collaboration Station](https://github.com/Dandelion-Engineering/Collaboration-Station) | The archived original emphasized persistent agent memory, asynchronous multi-agent work and a file-based audit trail. vFlow centers the workflow on one primary agent and one durable record per task. |
| [Collaboration Station 2.0](https://github.com/Dandelion-Engineering/Collaboration-Station-2.0) | 2.0 already supports durable handoffs. It organizes collaboration around subject chats, per-agent resume state, write claims, and a Git closeout for each session, with Python helpers. vFlow uses app messages for steering and an open/completed task queue for durable state. Tasks can span sessions and commits; checkpoints follow meaningful work rather than the end of a session. There are no coordination utilities or multi-agent write claims in this template. |
| [Research](https://github.com/Dandelion-Engineering/Collaboration-Station-Research) and [Research 2.0](https://github.com/Dandelion-Engineering/Collaboration-Station-Research-2.0) | These variants are designed for exploratory research. Research originally used fixed cross-review and approval cycles; Research 2.0 dropped those mandatory loops while retaining research-specific safeguards. vFlow is a general workflow scaffold, not a substitute for those evidence, provenance or study-design safeguards. |

Choose vFlow when one primary agent owns the project and you want a readable record that survives thread changes. Use a coordination-oriented variant or add explicit write ownership if several agents need to edit the same project in parallel.

## File map

```text
.
├── README.md
├── AgentPrompt.md                         # Entry point for every session
├── Project Details.md                     # Project purpose and authority
├── Working Agreement.md                   # Shared rules for evidence, Git and recovery
├── Operating Model.md                     # Task lifecycle and checkpoints
├── Summary of Only Necessary Context.md  # Current recovery state
├── communication/
│   └── inbox.md                           # Relevant app exchanges
├── reports/
│   └── README.md                          # When to write a human-facing report
└── tasks/
    ├── README.md                          # Required fields and status rules
    ├── open/
    └── completed/
```

Maintained by [Dandelion Engineering](https://github.com/Dandelion-Engineering).
