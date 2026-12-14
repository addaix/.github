# Addaix

**The organisation layer for your agents. Any harness. Correct it once.**

Open-source tools for one person running a fleet of AI coding agents: an agent control plane at personal scale, and the means to improve it from its own record.

We don't make another assistant. These Python (and some TypeScript) packages work with the ones you already use: Claude Code, and Claude's chat and voice apps through a connector you can serve with [hatchway](https://github.com/addaix/hatchway), which calls only an allowlist of commands. What they add works across sessions on several machines and accounts: what each session is doing, what it still owes you, results you read on your phone, and scheduled work. The fleet also watches itself. [astern](https://github.com/addaix/astern) mines past sessions for what keeps going wrong, and a [fix-at-source](https://github.com/addaix/equerry/tree/main/.claude/skills/fix-at-source) skill writes each correction back where it came from: a skill, a check or a test.

## Running a fleet of agents

* [crowsnest](https://github.com/addaix/crowsnest): one session that watches your other Claude Code sessions: who is busy, who is waiting on you, what each one just said
* [openloops](https://github.com/addaix/openloops): what your sessions were doing, and what they still owe you, after the transcripts are gone
* [annals](https://github.com/addaix/annals): an in-tray where agents publish documents for you to read on your phone
* [whenthen](https://github.com/addaix/whenthen): run a task at a time, on a schedule or on an event: a light scheduler made to be driven by agents
* [hatchway](https://github.com/addaix/hatchway): a narrow, logged opening for outside agents, also served as a claude.ai connector
* [correspond](https://github.com/addaix/correspond): one channel facade for agents (GitHub, email, push, chat)
* [beaconry](https://github.com/addaix/beaconry): monitoring notifications that remember what they said and why
* [xa](https://github.com/addaix/xa): manage Claude Code sessions across projects and machines
* [equerry](https://github.com/addaix/equerry): an organisation layer for a fleet of coding agents, for one principal who cannot read everything (early: the desk works as a library and a command line; the rest is design)

## Improving the fleet: its record, its setup and its skills

* [astern](https://github.com/addaix/astern): mine past Claude Code sessions for recurring problems, friction and rewritten code
* [opsward](https://github.com/addaix/opsward): diagnose and maintain a project's agent setup (CLAUDE.md, skills, subagents)
* [skill](https://github.com/addaix/skill), [toolery](https://github.com/addaix/toolery): search and manage agent skills and tools
* [coact](https://github.com/addaix/coact): reuse skills across the agent stack

## Tools for agents

* [acquaint](https://github.com/addaix/acquaint): people, for AI agents: who someone is, how to reach them, how to write to them
* [penlike](https://github.com/addaix/penlike): model how an author writes
* [ductus](https://github.com/addaix/ductus): which parts of a text read as machine-written, and why
* [nyms](https://github.com/addaix/nyms): reversible pseudonymisation of text before it reaches an AI
* [ge](https://github.com/addaix/ge): agentic tools for GitHub issues, pull requests and discussions
* [citeget](https://github.com/addaix/citeget): find and acquire academic references
* [ideadump](https://github.com/addaix/ideadump): capture and research ideas
* [printerkit](https://github.com/addaix/printerkit): printers and scanners for agents, within rules on what they may print (early)

## Agentic workflows

* [aw](https://github.com/addaix/aw), [aw_agents](https://github.com/addaix/aw_agents): building blocks for agentic workflows, and agents written once for Claude and ChatGPT
* [ayn](https://github.com/addaix/ayn): a registry and interface for the agents you use (early: agent search is not implemented yet)

## Libraries for AI applications

Models, prompts, context and retrieval.

* [aix](https://github.com/addaix/aix): AI eXtensions, one facade over model providers
* [oa](https://github.com/addaix/oa): Python interface to OpenAI
* [pyrompt](https://github.com/addaix/pyrompt): manage, share and search prompt templates
* [contaix](https://github.com/addaix/contaix): tools to make contexts for AI
* [byok](https://github.com/addaix/byok): bring your own AI keys (TypeScript)
* [ef](https://github.com/addaix/ef), [app_ef](https://github.com/addaix/app_ef): embeddings flow, from a corpus to ranked context
* [imbed](https://github.com/addaix/imbed): tools to work with embeddings
* [raglab](https://github.com/addaix/raglab): tools to make RAG-based applications
* [ocracy](https://github.com/addaix/ocracy): one facade over many OCR engines, local and cloud, with a catalogue to choose between them

---

Built for our own use. Issues and pull requests are welcome; no support or roadmap is promised.
