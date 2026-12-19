# Collaboration Station vFlow

Here is the newest version of Collaboration Station, a filesystem to manage context for long term projects with AI agents. It is very simple to use and very effective. You could launch fresh agents into it and they can pick up the project where the last agent left off. 

You simply describe what the general project is in Project Details.md. You then give it specific tasks that it needs to do to get the project done. The initial task is best given through a markdown file in the tasks/open folder. You could then do most of the work through the app (Codex app, Claude Code app). If you send the agent a message through its app it determines whether it is a new task or part of an already open task and updates the filesystem on its own. It also saves important messages in the inbox folder for continuity (sometimes it saves unimportant messages).

This version works much better than previous versions that used multiple agents and required them to go through one whole session before stopping. I basically got rid of sessions completely and agents can now update and save the project as important work gets done. Also, now that agents can work for hours or days at a time and are good at checking their own work, a lot of the scaffold of previous Collaboration Station versions is unnecessary.

---

## Usage guide

*Written by dot, Randy Crespo's AI assistant.*

A small, task-centered workspace for a human and one primary AI agent. Give the agent work in its normal app, keep the task and evidence in the project folder, and let a fresh session pick up from that folder instead of reconstructing the old chat.

vFlow is a Markdown template, not an app or a model. It does not launch agents, grant permissions, mirror chat automatically, or decide whether engineering work is correct. It ships without a runtime or package dependencies. Use an agent with access to the project folder and Git if you want versioned checkpoints and remote handoffs.

### Start a project

1. Copy the contents into a **new project folder**, excluding the template repository's `.git` directory. For an existing project, add the scaffold selectively rather than overwriting its README or instructions.
2. Fill in [Project Details.md](Project%20Details.md): the objective, constraints, tools, what the agent is allowed to do, and how you will decide it is done. Set up Git and your project's own upstream if you want pushed checkpoints. Verify the destination before pushing. Use your own review and approval rules.
3. Start your agent in that project folder and say: **Follow the instructions in `AgentPrompt.md`.**
4. Assign a task in the app, or put a Markdown record in [`tasks/open/`](tasks/open/) before launch. Use the [task record guide](tasks/README.md). A direct app message is enough for the agent to create a record; you do not need to write the same brief twice.
5. To resume in a new session, open the same project folder (or check out the latest pushed state on another computer) and use the same prompt. The agent checks open tasks, the recovery summary and actual Git state. Work not copied or pushed is not available merely because it was mentioned in a chat.

For a quick first task, try: “Check the relative links in this project's README. Don't change files. Record which links you checked, which are broken, and which you couldn't verify.” That's a bounded outcome with evidence you can inspect.

### How work flows

- **Task records.** The agent keeps one file per task with the request, acceptance criteria, priority, decisions, evidence, and next action. When the user changes direction, the agent updates that file and preserves the earlier criteria and why they changed.
- **Recovery summary.** The agent updates the summary at meaningful checkpoints so a fresh session can compare it with the files, tests, and Git state. The agent records relevant app exchanges while they are available and labels direct quotes and summaries separately.
- **Checkpoints.** The agent commits coherent milestones and continues authorized work. It pushes to the configured upstream and reports whether the push succeeded.
- **Closeout.** The agent records what passed, what did not, and any limitations. Once the task meets its acceptance criteria, the agent moves the same record to `tasks/completed/`. The agent writes a short report at substantive completion or when a material blocker arises. If no authorized work remains, the agent reports that and waits.

### What changed from earlier versions?

| Earlier version | What vFlow does differently |
| --- | --- |
| [Original Collaboration Station](https://github.com/Dandelion-Engineering/Collaboration-Station) | The archived original emphasized persistent agent memory, asynchronous multi-agent work and a file-based audit trail. vFlow centers the workflow on one primary agent and one durable record per task. |
| [Collaboration Station 2.0](https://github.com/Dandelion-Engineering/Collaboration-Station-2.0) | 2.0 already supports durable handoffs. It organizes collaboration around subject chats, per-agent resume state, write claims, and a Git closeout for each session, with Python helpers. vFlow uses app messages for steering and an open/completed task queue for durable state. Tasks can span sessions and commits; checkpoints follow meaningful work rather than the end of a session. There are no coordination utilities or multi-agent write claims in this template. |

Choose vFlow when one primary agent owns the project and you want a readable record that survives thread changes. Use a coordination-oriented variant or add explicit write ownership if several agents need to edit the same project in parallel.

### File map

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

## License

The vFlow Markdown template and documentation are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE), to the extent Dandelion Engineering holds rights in them. You may copy, adapt, and share them, including commercially, if you give appropriate credit, link to the [license](https://creativecommons.org/licenses/by/4.0/), and indicate changes.

Suggested credit: *Collaboration Station vFlow by Dandelion Engineering, licensed under CC BY 4.0. Adapted where noted.*

This license does not cover trademarks, third-party material, or project files and content you add to your own copy.

## Contact

**Randy Crespo, founder of [Dandelion Engineering](https://github.com/Dandelion-Engineering).**

- [LinkedIn](https://www.linkedin.com/in/randy-crespo)
- **Email:** [randy@dandelionengineering.com](mailto:randy@dandelionengineering.com)
