# Stasheet for Claude

[Stasheet](https://stasheet.com) gives your AI apps typed sheets they can read and write: clients, invoices, projects, habits, reading lists. Tell Claude once, ask ChatGPT later, and undo any change from the Activity tab.

This repo is the official Stasheet plugin for Claude. It connects Claude to Stasheet's server at `https://mcp.stasheet.com/mcp` and adds skills that teach it to use your sheets well:

| Skill | What it does |
|---|---|
| `stasheet` | Read before answering, record with a batch id, propose sheet changes before applying them, undo safely |
| `track-invoices` | Set up clients and invoices and keep them by just talking |
| `weekly-review` | Summarise what changed this week, across every app |

You need a Stasheet account: [start free](https://stasheet.com/start). The first connection opens a Stasheet sign-in page, where you choose which workspace Claude can use.

Find Stasheet in Claude's plugin directory. Other AI apps connect to the same server address.

## Privacy and support

- Privacy policy: https://stasheet.com/privacy/
- Terms: https://stasheet.com/terms/
- Support: hello@stasheet.com

The skills and manifests here are MIT licensed. The Stasheet service itself is not open source.
