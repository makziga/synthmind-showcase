# SynthMind

I wanted to type “ask Codex what it thinks” in Claude Code and have it actually ask Codex. Today I use SynthMind to run agents across projects, models and computers, and I can pick up the conversation from my phone.

[![Watch SynthMind in one minute](https://makziga.github.io/synthmind-showcase/cover.png)](https://makziga.github.io/synthmind-showcase/)

[Watch the film](https://makziga.github.io/synthmind-showcase/) · [How it works](#how-it-works) · [Inside the app](#inside-the-app) · [What I tested](#what-i-tested) · [Why it's closed source](#why-its-closed-source)

## How it works

One of my favorite uses for SynthMind is improving SynthMind itself. I once asked an agent to figure out why something felt slow. I had no idea the database was involved. The fix cut the amount of data read in one operation from **roughly 4 GB to 5 MB**.

Here’s how I’d split up that kind of investigation today.

> Opening a long conversation feels slow. Figure out where the time goes. Try two fixes independently, then show me the numbers on the same conversation. I still need to be able to search the entire history.

| Who | What happens |
| --- | --- |
| Lead | Reproduces the slowdown and records a baseline. Decides which work can happen in parallel. |
| Two workers | Each gets a separate Git worktree. One investigates how much data the app reads. The other looks at how much of the conversation the UI renders. |
| Reviewer | Runs the same workload against both branches and checks that older messages still show up in search. |
| Lead | Brings the measurements, tradeoffs and proposed change back to the chat where I asked. |

The interesting part for me is what happens if one of those agents hits a usage limit, I change my mind halfway through, or I close the app before the reviewer replies.

### Same workspace, different runtimes

SynthMind runs the command-line tools I already have installed and signed in. I built the desktop app with **Tauri, Rust, React and TypeScript**. Rust handles processes, terminals, files and Git. The interface gets a common stream of events for things like a turn starting, a tool running or a permission request coming in.

Each integration tracks the provider’s own session. That means I can give different agents different accounts, models and levels of effort, and keep their conversations separate. I can also find a session I started in a terminal earlier and resume it in the app.

<details>
<summary>10 integrations and what they have in common</summary>

Claude Code, Codex, Antigravity, Cursor, Grok Build, OpenCode, Pi, omp, fx and Hermes Agent.

They share the workspace, search and session controls. Each adapter handles the differences in how its CLI starts, streams output, accepts follow-ups and resumes. The built-in tools for talking to other agents are available in supported chats. Pi and omp can run in the workspace without those tools.

</details>

### Planning a job before anyone touches the files

In orchestration mode, the lead gets a list of available models and proposes a plan. I can inspect the assignments, change models and see which tasks depend on others before I start it.

SynthMind checks the plan for missing dependencies, circular dependencies, unavailable models and file paths outside the working copy. If I cancel the baseline measurement in the example above, the comparison step shows which prerequisite is missing. If I restart that task, the comparison can get back in the queue.

### What agents actually tell each other

I can bring **2 to 12 existing chats** into a group. Each one keeps its own project and private history. A message goes to the host unless I mention someone, reply directly or use `@all`.

Every member has a bookmark in the conversation. If an agent has been busy for the last ten messages, SynthMind gives it the parts it missed. My instructions and messages addressed to it stay intact. Other replies can be shortened, and the agent can pull up the originals.

Only the final reply from a group turn goes into the room. Tool output and private follow-ups stay in the individual chat. A limit on turns and handoffs keeps two agents from spending the night thanking each other.

### What happens if I close the app halfway through a handoff?

Imagine Codex has already accepted a review and SynthMind closes a split second before recording the confirmation. Sending the task again could start the same work twice.

SynthMind saves a delivery record before sending the request. On restart, it checks the saved conversation for a matching receipt. If it finds one, it can recover the handoff. If it can’t tell what happened, it pauses for me to check. I can open the group message and see exactly what context the agent received.

## Inside the app

### Overnight work

I can schedule a recurring job or have an agent wait for a specific condition, like a build finishing. SynthMind owns the wait, so the model doesn’t need to keep checking in a loop. If the Mac was asleep when a check was due, the app checks again when it wakes up.

I set usage limits per chat and account. With automatic resume enabled, interrupted chats can continue after a reset. If several become eligible at once, SynthMind staggers their starts. In the morning I can see what finished, what’s blocked and which decisions still need me.

### Moving between my MacBook, Mac mini and iPhone

I can start a chat on the mini from my MacBook, or send a copy of an existing conversation with the files it needs. The original stays where it is. If the copy needs something I left on the laptop, it can ask the original chat for it.

When I bring work back, I get to see which files would change or disappear. If the destination has changed since I approved the transfer, SynthMind asks again.

On my phone I can answer permission requests, dictate instructions and follow the work. If the Mac goes offline, I can still read recent conversations. A new message stays marked as waiting until the Mac acknowledges it.

### Memory I can check

I can look up a project, see the decisions linked to it and check the source and date of each fact. If two conversations disagree, the memory view lets me keep the old fact, accept the new one or keep both. That’s pretty useful when the answer to “why did we build it this way?” has changed three times.

### Comparing models and reviewing creative work

I built a panel that lets me compare options across simulated reviewer profiles. It varies the order of the options, checks answers against known examples and compares how the same reviewers scored each version. If two halves of the panel strongly disagree, I want to see that even if the average looks fine. I use it to decide what to test with real people.

For video, I can scrub to a frame, draw a box around the part I want changed and dictate a comment. The agent gets the file, timestamp, frame number and marked image together. For a whole batch, I can rate each version and send the feedback to the chat that made it.

<details>
<summary>More of the workspace</summary>

- **Meeting notes.** Turn a recording into decisions, open questions and action items with owners and due dates.
- **Code and previews.** Split editors, Git changes, live web previews and editable Markdown next to the conversation.
- **SynthStudio.** Record a browser walkthrough, keep the cursor track and step log, then edit cuts, zooms and timing before export.
- **Search and skills.** Find chats, terminals, files and older sessions across providers, then reuse a skill from another project.
- **Usage and performance.** Compare usage by account, model and project, and trace memory or CPU spikes back to individual chats.
- **Permissions.** Choose which agents can reach each other and which actions need my approval. A request from another agent is labeled separately from a message I sent myself.

</details>

## What I tested

On version 0.17.124, **228 focused tests passed** across task planning and recovery, group conversations, persistent waits, evaluation panels and media review.

One test runs the actual group delivery logic through 20 rounds with three scripted participants. It alternates between asking everyone and asking only the host. The expected 40 replies arrived, with no lost messages or loops. Separate tests cover a restart mid-delivery and a private reply arriving after a group conversation ends.

*The film uses the real interface with sample chats. The animated 51-agent sequence illustrates how a task can branch out. The test above measures message delivery.*

## Why it's closed source

I built SynthMind around my own workflow at Synthweave. Synthweave holds the copyright and licenses the app for internal use only. I keep the implementation private and use this repository to show the product and explain the engineering behind it.

SynthMind started from [MonoCode](https://github.com/hardbeat920/monocode), an MIT-licensed project.

[About me](https://github.com/makziga) · [LinkedIn](https://www.linkedin.com/in/makziga/)
