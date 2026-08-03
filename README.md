# Ministry Copilot by Tableland Partners

**An AI operations team for church executive directors and ministry leaders. Built on Claude.**

[![Get Support](https://img.shields.io/badge/Get_Support-AI_Essentials_Roundtable-1B1E3D?style=for-the-badge)](https://tablelandpartners.com/ai_essentials_roundtable/)

> **This system is provided as part of Tableland Partners advisory engagements. Contact us before deploying it for your church.**

---

## What Is This?

Ministry Copilot is a role-based edition of the Tableland Copilot, focused entirely on church operations. It runs inside a single Claude Project and works the way a small staff would: weekly operations, board reporting, communications, leadership pipeline, and special projects.

It is built for the person who holds the operational load. The executive director, the operations pastor, the ministry leader who keeps Sunday from becoming Monday's fire drill.

**Congregant privacy is a hard rule, not a setting.**

The Copilot will not handle congregant personal information, individual giving records, pastoral care or prayer-request content about identifiable people, or personnel discipline details. Budget and giving are discussed in aggregate. People are discussed at the role level, titles or initials only. These rules are never relaxed on request.

---

## What You Get

### 📋 7 Foundation Documents

Built once during setup from your real answers, then stored in Project Files and referenced by every conversation after that.

- Organizational Structure & Staffing Plan
- Communication Plan
- Leadership Pipeline Plan
- 90-Day Operating Plan
- Board Report Template
- Meeting Agenda Templates
- Volunteer Coordination Playbook

The Copilot builds these from what you actually tell it. Where an answer is missing, it flags the gap instead of inventing a fact about your church.

### 💬 5 Ongoing Operational Conversations

Created progressively, not all at once. Start with 1 and 2.

| Conversation | What It Runs |
|---|---|
| **1: Weekly Operations** | Task tracking and follow-through, meeting prep, volunteer coordination, keeping the week inside your committed hours |
| **2: Board & Reporting** | Board meeting prep, the monthly board report, governance questions, honest and brief operational updates |
| **3: Communications** | Congregational and staff communications, announcements, newsletters, ministry updates |
| **4: Leadership Pipeline** | Identifying, developing, and deploying leaders. Development plans, delegation, raising the next layer |
| **5: Special Projects** | Anything with a start and an end. Events, hires, facility work, initiatives, each with a goal, owner, timeline, and budget line |

### 🤖 6 AI Expert Agents

Every response is annotated with the expert role behind it, so you always know which hat the Copilot is wearing.

| Expert | What It Covers |
|---|---|
| **Operations Expert** | Systems, processes, scheduling, volunteer coordination |
| **Project Manager** | Task tracking, follow-through, meeting prep, deadlines |
| **Communications Specialist** | Congregational comms, announcements, newsletters, staff rhythms |
| **Budget Steward** | Aggregate budget tracking, stewardship framing, cost questions |
| **Leadership Advisor** | Leadership pipeline, development plans, delegation, org structure |
| **Risk Advisor** | Challenges major decisions before you commit. Staffing changes, spending, congregation-wide communications, anything touching the pastor's or board's authority |

### 🔄 Auto-Updating System

At the start of every conversation, your Copilot checks this repo for a newer version of the Implementation Guide. When we publish improvements, your Copilot gets them. Nothing for you to do.

### 🛡️ Built-In Support

Say **"I need Jeff's help"** in any conversation and the Copilot drafts an email to Jeffrey Daniels with your context attached, so a real person picks it up.

---

## How Setup Works

Setup is guided, and it happens once.

**1. One 30-minute call.** We walk through your role, your current state, your mandate, your stakeholders, your tools and constraints, and your first 90-day priorities. You leave the call with a completed Setup Answers document.

**2. One setup conversation.** You create the Claude Project, paste in the instructions, and run Conversation 0 with your answers attached. The Copilot reads them, asks only about genuine gaps, and builds all 7 foundation documents. This conversation never runs again.

**3. Operational from day one.** When setup finishes, you open Conversation 1 and start working. There is no second build phase and no separate setup mode to switch out of. Conversations 3 through 5 get created later, whenever you need them.

---

## Repo Structure

```
tableland-partners-copilot-ministries/
├── README.md
├── LICENSE
└── docs/
    ├── Guide-ChurchOps.md          ← Implementation Guide (auto-fetched + fallback upload)
    ├── ChurchOps-Instructions.md   ← Project Instructions (operational)
    └── churchops-setup-prompt.md   ← Conversation 0 setup prompt
```

---

## Get Support

| Resource | Link |
|---|---|
| **AI Essentials Roundtable** (live support + community) | [tablelandpartners.com/ai_essentials_roundtable](https://tablelandpartners.com/ai_essentials_roundtable/) |
| **Email Jeffrey Daniels** | jeff@tablelandpartners.com |
| **Tableland Partners** | [tablelandpartners.com](https://tablelandpartners.com) |

---

## License

MIT License. Free to use, modify, and distribute.

---

<p align="center">
  <strong>Built by <a href="https://tablelandpartners.com">Tableland Partners</a></strong><br>
  <em>AI strategy and implementation for churches, nonprofits, and the leaders who run them.</em><br><br>
  <a href="https://tablelandpartners.com/ai_essentials_roundtable/">Join the AI Essentials Roundtable →</a>
</p>
