<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Hi, I’m Baran Tutal, a software engineer in Istanbul, Türkiye. A retro computer smiles in orange pixels.">
</picture>

I build multi-tenant SaaS products and open-source developer tools. I’ve worked with teams in Türkiye and Europe to connect sales apps to ERP systems and bring on-premises software to the cloud.

I use coding agents every day. I design the architecture, write the acceptance tests, and decide what ships.

[Portfolio](https://www.barantutal.com.tr/) · [LinkedIn](https://www.linkedin.com/in/tutalbaran/) · [Work with me](https://www.barantutal.com.tr/kesif)

## Open source

### <img src="assets/agentvan.svg" width="26" height="26" align="top" alt=""> [AgentVan](https://github.com/barantutal/AgentVan)

**One local dashboard for Claude Code, Codex, Gemini CLI, and Antigravity CLI.**

When I have four agents running, the first thing I want to know is which one needs me. I built AgentVan to manage my own sessions. It brings pending questions and approvals to the top, even when the agents are working in separate Git worktrees.

- Run persistent terminals side by side on macOS or Linux.
- Search across agents, resume a past conversation, and inspect session summaries in a local Git repository.
- Review changes on your desktop or pair your phone to read a diff and answer a request away from your desk.

TypeScript · Node.js · Fastify · React · Electron · SQLite

[Download AgentVan](https://github.com/barantutal/AgentVan/releases/latest) · [Quick start](https://github.com/barantutal/AgentVan#quick-start) · [User guide](https://github.com/barantutal/AgentVan/blob/main/docs/guide.md)

### [FileOps](https://github.com/barantutal/FileOps)

**Transactional file operations for .NET.**

Suppose an upload reaches disk, but the database rejects the new record. FileOps enlists the file operation in the same `TransactionScope` so a rollback also removes the orphaned file.

```csharp
using var scope = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled);

await fileOps.GenerateFileAsync(path, content);
_context.Add(new DbFile { Path = path });
await _context.SaveChangesAsync();

scope.Complete();
```

Install with `dotnet add package FileOps` · [NuGet](https://www.nuget.org/packages/FileOps) · [Usage examples](https://github.com/barantutal/FileOps#usage)

## Selected work

- **Smart Auto Management** · I migrated data from SQL Server to MySQL and built the multi-tenant infrastructure and automated deployment pipeline for a SaaS product in Germany. [Case study in Turkish](https://www.barantutal.com.tr/vakalar/cok-kiracili-saas)
- **GSP-Era** · I helped rebuild an on-premises HR application as a cloud service.
- **S-Leader** · I worked on sales workflows that connect to Logo and Mikro ERP.

## Working together

I help teams test a first product with real users, plan migrations, review code before a handover, and automate repetitive work with AI agents.

[Tell me about your project](https://www.barantutal.com.tr/kesif) or [reach me on LinkedIn](https://www.linkedin.com/in/tutalbaran/).
