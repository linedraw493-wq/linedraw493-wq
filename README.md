# Daniil Suslyakov

**AI Automation Engineer · agentic systems & business workflow automation**
Karaganda, Kazakhstan (UTC+5) · open to remote

AI Automation Engineer building agentic systems and business workflow automation. I design agent architectures, integrate LLMs with APIs, databases and business tools, and take solutions from process analysis through testing, deployment and ongoing operation. My background in systems administration and networking helps me build AI solutions that fit real production environments.

Telegram [@NaniTaki](https://t.me/NaniTaki) · linedraw493@gmail.com · [netiq.kz](https://netiq.kz)

---

## Kot — a personal head agent

A long-running assistant built on Claude Code that manages my projects, knowledge and routine.

**What it does**
- keeps one map of all projects, decisions and tasks, and routes every new piece of information to its place;
- gives a status picture and a daily plan on request;
- works with real systems: databases, e-mail, browser, Bitrix24;
- runs scheduled jobs: lead research, outreach, daily summaries;
- produces media: scripts, video editing, subtitles, covers.

**Architecture**

```
            owner (one chat)
                  |
            Kot - head agent
                  |
  +---------------+----------------+------------------+
  | Entry files   | Knowledge vault| Skills (29)      |
  | rules at every| markdown:      | repeatable       |
  | folder level  | maps, decisions| commands         |
  |               | operations,    |                  |
  |               | journal        |                  |
  +---------------+----------------+------------------+
                  |
  MCP connectors / REST API / scheduled tasks
                  |
  databases · mail · browser · CRM · files
```

**Design principles**
- **The data outlives the tool.** Knowledge is plain markdown; the model and the client app are replaceable (it runs in Claude Code and Codex).
- **Work from procedures, not from memory.** Recurring tasks have written operations.
- **Decisions are recorded** with their reason, so a new session does not argue them again.
- **Secrets stay outside version control;** irreversible actions need a human.

## AI deployments for companies: 5 implementations

| Task | What the agent does |
|---|---|
| First-line communication | receives incoming inquiries, answers and passes them on to staff |
| CRM management | creates and updates records, keeps the pipeline in order |
| File work | finds, processes and organises company documents |
| Mail server | handles incoming mail and prepares replies |
| Network shares | works with files in shared folders on the company server |

Where needed, I installed local AI models and assembled the servers for them.

## Other agents and products

| Project | What it does |
|---|---|
| AI clinic receptionist (own product) | WhatsApp + Claude API: answers patients, collects requests, books visits, sends reminders |
| Dental CRM (demo) | schedule, patient records, roles, cash desk, payroll, Grafana reports |
| Content / SMM agent | video, subtitles, covers and post texts |
| Sales agent | sales support for a company team |
| Finance and decision agent | personal money, business and decision support |
| Work orchestrator | task planning and reporting for a system administrator |
| Bloggers registry | React + FastAPI + PostgreSQL, Telegram bot, phone verification |
| Billing desktop app | documents from templates, Excel export, single-file Windows build |

## Stack

**AI:** Claude Code · Claude API · multi-agent workflows · MCP · local LLMs
**Backend and delivery:** FastAPI · PostgreSQL / Supabase · REST API · webhooks · Docker · Git
**Additional profile, networks:** Windows Server · Linux · MikroTik · Cisco · VLAN · VPN · Zabbix

Source code of client and company work is private. I can show how it works on a call.
