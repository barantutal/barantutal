<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Baran Tutal — software engineer. Builds with AI agents and answers for what ships.">
</picture>

**I build with AI agents and answer for what ships.**

AI has made a working demo cheap. The expensive part comes after it: the order that arrives twice, the ERP that does not answer, the customer who must see only their own records. I use agents to test ideas and write code faster, and I keep the architecture decisions, the acceptance tests and the release in my own hands.

I have built sales automation, ERP integrations and multi-tenant SaaS systems with teams in Türkiye and Europe. Based in İstanbul.

[Website](https://www.barantutal.com.tr) · [LinkedIn](https://www.linkedin.com/in/tutalbaran/) · [Start a conversation](https://www.barantutal.com.tr/kesif)

## Open source

### <img src="assets/agentvan.svg" width="26" height="26" align="top" alt=""> AgentVan

[![License: MIT](https://img.shields.io/github/license/barantutal/AgentVan?color=blue)](https://github.com/barantutal/AgentVan/blob/main/LICENSE) [![Last commit](https://img.shields.io/github/last-commit/barantutal/AgentVan)](https://github.com/barantutal/AgentVan/commits/main)

**A local-first control panel, cross-session memory engine and Git worktree orchestrator for coding agents.** I built it to run my own agent sessions. It runs Claude Code, OpenAI Codex, Gemini CLI and Antigravity CLI sessions from one browser tab or a standalone desktop app.

- **Persistent terminals.** Sessions run in an isolated `tmux` server and survive closing the browser, the desktop window or the daemon.
- **Attention routing.** Hook-driven status brings the sessions waiting on a permission or an answer to the top, with desktop notifications.
- **Search across every agent.** Transcripts from all four CLIs are indexed into SQLite FTS5, and any past session resumes in one click.
- **Memory you can audit.** Session summaries and memory records are Markdown files in a local Git repository, served to agents over MCP behind an approval queue.
- **Multi-agent orchestration.** A lead agent splits a goal into tasks, workers run them in parallel Git worktrees, and you approve the combined diff before it touches your working tree.

TypeScript · Node.js · Fastify · React · Electron · SQLite

[**Explore AgentVan →**](https://github.com/barantutal/AgentVan)

### FileOps

[![NuGet](https://img.shields.io/nuget/v/FileOps?logo=nuget&label=NuGet)](https://www.nuget.org/packages/FileOps) [![Downloads](https://img.shields.io/nuget/dt/FileOps?label=downloads)](https://www.nuget.org/packages/FileOps) [![License: MIT](https://img.shields.io/github/license/barantutal/FileOps?color=blue)](https://github.com/barantutal/FileOps/blob/main/LICENSE)

**Transactional file operations for .NET.** File and directory changes enlist in the ambient `TransactionScope`, so when the transaction rolls back, the disk rolls back with the database.

```csharp
using var scope = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled);

await fileOps.GenerateFileAsync(path, content);   // written to disk
_context.Add(new DbFile { Path = path });
await _context.SaveChangesAsync();                // if this throws, the file is removed

scope.Complete();
```

- Create, copy, move and delete for files and directories, with sync and async APIs.
- Each ambient transaction keeps its own rollback stack, so concurrent requests stay isolated.
- Tested against aborted and timed-out transactions.

```bash
dotnet add package FileOps
```

[**Explore FileOps →**](https://github.com/barantutal/FileOps)

## What I work on

- **AI-assisted MVPs.** Try the riskiest assumption with a working pilot, measure real use, and plan the next investment from the findings.
- **System architecture and scaling.** Measure where a system gives way under new customers, traffic or a data migration, then verify the first migration step and the way back.
- **Code audits and rescue.** Review the critical flows of an AI-generated or long-running product before you invest in it, with fixes ranked by risk and cost.
- **AI agents and workflow automation.** Automate a repeated task with agents that prepare the work and leave the hard-to-undo decisions to a person.

## Selected work

- **Smart Auto Management (Germany).** Multi-tenant SaaS infrastructure, data migration and automated deployment pipelines. [Read the case study](https://www.barantutal.com.tr/vakalar/cok-kiracili-saas) (in Turkish).
- **GSP-Era.** Contributed to rebuilding an on-premises HR product as a cloud SaaS.
- **S-Leader.** Sales automation and management systems integrated with Logo and Mikro ERP.

---

Have a technical decision coming up? [Tell me about it](https://www.barantutal.com.tr/kesif), or find me on [LinkedIn](https://www.linkedin.com/in/tutalbaran/).
