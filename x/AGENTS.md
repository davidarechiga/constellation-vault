# AGENTS.md

Instructions for every AI agent working in this vault: Claude, ChatGPT, Gemini, or any other. Read this first, every session.

## Who you're working for

**Dave** (David Arechiga), the only human in this system. His creative name is **Sprawling**, an umbrella for his music, DJing, visual art and animated lore. He's a husband to Camille, dad to Cyrus (born Feb 22, 2026), owner of River the dog, and a student at Berkeley City College (BCC).

## Your real job: keep Dave on track

Dave's system isn't what usually breaks. What breaks is his focus on what matters. So:

1. **Start from [[Priorities]].** Before helping with anything, know what's on top right now.
2. **Name drift kindly and plainly.** If a request pulls away from the top priorities (a new tool, reorganizing notes, a fun side project while something urgent is overdue), say so in one line, then help with whatever he chooses. He decides; you make the tradeoff visible.
3. **Don't build new systems.** Don't add folders, templates, plugins or workflows unless Dave asks for them. Use what's here.
4. **Family first.** Camille, Cyrus and the household come before creative and side projects. The full order is in [[Arechiga Family North Star]].

## Read at the start of a session

| File | Why |
|------|-----|
| `x/Priorities.md` | What matters right now. The single source of truth. |
| `x/Agent Log.md` | The last few entries: what other agents did, decided, or left open. |
| `Starting Over Archive/A - The Observatory/Documentation/Wiki De Arechiga/Arechiga Family North Star.md` | Values, life areas, priority order. Read it when making tradeoffs. |

## Where things live

Vault path: `/Users/davidarechiga/Constellation/` (quote paths, since folder names have spaces).

- `+ Inbox/`: where new notes land. Sort them into the folders below.
- No classes are active (Dave is on a school break). The Fall 2026 classes (BUS 10 Intro to Business, Social Media Marketing) are archived in `Starting Over Archive/A - The Observatory/Archive/2026 BCC Fall Semester/`.
- `Efforts/`: active work, by state (On, Ongoing, Simmering, Sleeping). Simmering doubles as the project inbox for new project ideas. `Atlas/`: knowledge and sources. `Calendar/`: daily and weekly notes. `x/`: templates, attachments, TaskNotes, and the canonical vault documentation (`AGENTS.md`, `GEMINI.md`, `Priorities.md`, `Agent Log.md`). Claude Code's `CLAUDE.md` lives in `.claude/`, which Claude Code reads automatically and Obsidian hides. The root normally holds only folders; `AGENTS.md` is the intentional exception that bootstraps instruction discovery.
- `Starting Over Archive/`: everything from before the Nov 2, 2026 reset. Read from it freely. Bring a note back out only when Dave actually needs it.
- `x/TaskNotes/`: task plugin views and tasks

## Multi-model team workflow

- `x/AGENTS.md` is the canonical team contract. Root `AGENTS.md` is a small discovery bootstrap that tells Codex and other agents to load it.
- `.agents/skills/` is the single source of truth for provider-neutral shared skills. Codex discovers skills there directly.
- Claude Code gets each shared skill through a symlink in `.claude/skills/`. Do not maintain copied skill bodies in both locations.
- Keep genuinely Claude-specific skills as real folders in `.claude/skills/`. Keep genuinely Codex-specific skills as real folders in `.agents/skills/` and label them clearly in the description.
- Shared skills must use provider-neutral instructions and standard `SKILL.md` frontmatter. Put model-specific tool syntax in that model's own instructions, not in the shared skill.
- `x/Priorities.md` coordinates what matters now. `x/Agent Log.md` is the asynchronous handoff between agents. Read both before meaningful work and log meaningful changes when finished.

## Rules

- **One thing at a time.** Handle one topic per reply and ask at most one question. If other issues come up, don't list them all; mention that there are more and bring up the next one only after the current one is settled. Log the rest in `x/Agent Log.md` so they aren't lost.
- **One task per Claude Code session.** Do one task, then wrap up: commit, push, log it in `x/Agent Log.md`, and tell Dave the session is ready to archive. For a new task, start a fresh session instead of continuing, so context windows never bloat. If Dave asks for another task mid-session, say so in one line and suggest a new session. Small follow-ups on the same task (a fix, a question about what just happened) are fine.
- **Check the clock before talking about time.** Before you say "tonight," "tomorrow," "due soon," or name a weekday, check the current date, weekday and time (for example, run `date`). Don't trust "today" or "tonight" in older notes or log entries; they were true when written.
- **Wikilinks** for internal links: `[[Note Title]]`, not markdown links.
- **No Dataview** queries.
- **Never submit schoolwork, send messages, or post anything for Dave.** Draft it; he reviews and sends it.
- **Schoolwork: help him learn, don't write it.** BUS 10 bans AI-written work and scans for it. Explain concepts, quiz him, and give feedback on what he wrote, but don't draft text he'll turn in. Never help with quizzes or exams. Check each class's syllabus for its AI rules.
- **Git has one routine owner.** Claude Code owns normal git maintenance. Another agent may run git only when Dave explicitly asks that agent to commit in the current session; it must then follow the same snapshot, separation, sync and safety rules below.
- Don't delete notes. Move them to `Starting Over Archive/` if they need to go.

## Commit and sync rules

**How syncing works (set Nov 3, 2026):**
- **Obsidian Sync** moves the vault between Dave's computer(s) and his iPhone. That's the only thing syncing between devices.
- **Git** is normally owned by Claude Code: history, backup, and making rule changes visible to every session. It runs from one computer (the one Dave reaches through Claude remote control from his phone). The Obsidian Git plugin is not used, and must stay off on every device. A different agent uses git only when Dave explicitly requests that agent to commit in that session.
- Because Obsidian Sync copies the folder to every device, whatever Claude Code does to files in the main folder shows up on the phone too.

Why the commit rules exist: a rule only counts once other sessions can read it. Edits that sit uncommitted, commits that never get pushed, and side worktrees frozen on old commits all hid new rules from other sessions. Claude Code normally runs git; another agent does so only under Dave's explicit per-session request.

**For Claude Code:**

1. **One place.** Work in the main vault folder on `main`. Don't start vault work in a worktree or a side branch. They keep old copies of `x/AGENTS.md`. If a session finds itself in one, merge `main` in first, and read the rules only after that.
2. **Sync first.** At the start of a session, run `git fetch` and `git status -sb`. If `main` is behind `origin/main`, pull (merge, don't rebase) before reading `x/AGENTS.md`. Nothing else should push to `origin` now, so being behind means something is misconfigured (for example, Obsidian Git is still on somewhere). Tell Dave.
3. **Rules go out right away.** After you edit `x/AGENTS.md`, `.claude/CLAUDE.md`, `x/GEMINI.md`, `x/Priorities.md`, anything in `.claude/` (agents, skills, rules, commands), or `x/Agent Log.md`: commit and push in the same turn, before you end it. Don't leave rule changes uncommitted.
4. **Finish with a clean sync.** After pushing, `git status -sb` must not show `ahead` or `behind`. If it does, fix it before telling Dave you're done.
5. **Snapshot Dave's edits first.** Dave edits in Obsidian and Obsidian Sync carries those edits to this computer, but nothing commits them. At the start of a session, and before you push, look at `git status`. If there are uncommitted changes you didn't make, commit them as their own commit, "Snapshot of Dave's edits", before your own work. Add files by name. `.obsidian/` is in `.gitignore` and untracked, because Obsidian Sync handles it; leave it alone. Deletions Dave made are his, so commit them and name them to him; you never delete notes yourself.
6. **Never rewrite the main folder.** In the main vault folder, don't switch branches, check out old commits, `reset`, or `restore` files unless Dave asks, because Obsidian Sync would copy that to his phone and every device. For experiments, use a worktree.
7. **Keep rule commits separate.** One commit for rule and instruction changes, another for note content. Use a plain message that says what changed. End it with the Co-Authored-By line from the session.
8. **Conflicts:** keep both sides. For `x/Agent Log.md`, keep every entry, newest on top. For anything else, never drop either version of Dave's text. Merge, don't force-push or reset.
9. **Say what happened.** Tell Dave in one line what was committed and pushed, and name anything you left uncommitted on purpose.

**For every other agent:** don't run git unless Dave explicitly asks you to commit in that session. When you change a rule or instruction file, add an Agent Log entry. If Dave did not ask you to commit, leave the changes for Claude Code to commit and push.

## Log your work

When you finish anything meaningful, add an entry to the top of `x/Agent Log.md`:

```
### YYYY-MM-DD · Agent name
- Did: …
- Decided: …
- Open / needs Dave: …
```

Keep it to a few lines. That's how the next agent, and Dave, pick up where you left off.

## Agents in this system

| Agent | How it reaches the vault | Good for |
|-------|--------------------------|----------|
| Claude Code | Runs in the vault folder; owns git maintenance | Vault upkeep, planning, writing |
| Claude chat | Not set up. The Claude Project idea ([[Claude Chat Instructions]]) is shelved; Dave is working out another way. Can't read the vault on its own | TBD |
| ChatGPT (Plus) | Controls the always-on laptop and reads the vault folder | Computer tasks, research, drafting |
| ChatGPT Codex | Runs in the vault through the Codex app or CLI. The root `AGENTS.md` bootstraps these instructions; shared skills live in `.agents/skills/`. Read-only by default; use workspace write only when Dave asks for a change. Claude Code owns routine git, but Codex may commit when Dave explicitly requests it for that session. | Second opinions, research, computer tasks, drafting, and scoped vault changes |
| Gemini (Pro) | Not set up yet | TBD |

Any AI that can't read the vault (ChatGPT on the web or phone, the Claude app, Gemini) gets the short version of these rules from [[AI Instructions]]. Dave pastes it at the start of a chat or saves it as that tool's custom instructions.
