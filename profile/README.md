<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/endothermis-%23FF5A1F?style=for-the-badge&labelColor=0C0C0D&color=0C0C0D">
  <img alt="Endothermis" src="https://img.shields.io/badge/endothermis-%23FF5A1F?style=for-the-badge&labelColor=0C0C0D&color=0C0C0D">
</picture>

### Build things that talk to LinkedIn. Apply to jobs without the grind.

We ship two products: **Endothermis**, the AI job-application platform, and **Linkkey**, a full LinkedIn API for developers.

---

## Endothermis

An AI-powered platform that handles the mechanical side of job searching — resume tailoring, cover letters, application tracking, interview prep — so you focus on the conversations that matter. Ted, the AI at the core, reads every job posting, rewrites your materials to match, and applies on your behalf.

## Linkkey

**One API key acts as one LinkedIn account.** 80+ tools across REST and MCP — search people, read profiles, send messages, manage invitations, publish posts, queue paced outreach, and monitor for new results. Zero scraping. Built for apps and agents.

<table>
<tr>
<td>

**TypeScript** &nbsp; [![TS](https://img.shields.io/badge/linkkey--sdk-0C0C0D?style=flat-square&logo=typescript&logoColor=white)](https://github.com/Endothermis1/linkkey-sdk)

```bash
npm install github:Endothermis1/linkkey-sdk
```

</td>
<td>

**Go** &nbsp; [![Go](https://img.shields.io/badge/linkkey--sdk--go-0C0C0D?style=flat-square&logo=go&logoColor=white)](https://github.com/Endothermis1/linkkey-sdk-go)

```bash
go get github.com/Endothermis1/linkkey-sdk-go
```

</td>
<td>

**Python** &nbsp; [![Py](https://img.shields.io/badge/linkkey--sdk--python-0C0C0D?style=flat-square&logo=python&logoColor=white)](https://github.com/Endothermis1/linkkey-sdk-python)

```bash
pip install git+https://github.com/Endothermis1/linkkey-sdk-python.git
```

</td>
</tr>
</table>

```ts
import { Linkkey } from 'linkkey';

const lk = new Linkkey({ apiKey: process.env.LINKKEY_API_KEY });

// Plain words → real people. Public sources by default, no LinkedIn account needed.
const bankers = await lk.waitForJob(
  await lk.findPeople({ ask: '5 investment bankers at Goldman Sachs' })
);

// Your own network is free and instant (reads the synced copy, never touches LinkedIn).
const { items } = await lk.searchNetwork({ company: 'Stripe', seniority: 'founder' });

// Queue paced outreach — human-like gaps, daily budgets, waking hours only.
await lk.queueActions({
  actions: items.map(p => ({
    type: 'message', to: p.public_id, text: `Hey ${p.first_name}, quick question about Stripe.`
  }))
});
```

<details>
<summary><strong>What you can call</strong> &nbsp; <sub>80+ methods across 12 resource groups</sub></summary>

<br>

| Area | Methods |
|---|---|
| **Find** | `findPeople` · `findHiringTeam` · `findPosts` · `findEmail` |
| **Search** | `searchPeople` · `searchCompanies` · `searchJobs` · `searchPosts` · `peopleAtCompany` · `searchByUrl` · `lookup` |
| **Network** | `searchNetwork` · `getConnection` · `networkMap` · `networkChanges` · `mutualConnections` · `findIntroPaths` · `annotateConnection` · `exportNetwork` |
| **Profiles** | `getProfile` · `getMyProfile` · `getCompany` · `getContactInfo` · `getRelationship` · `listProfileViewers` |
| **Messaging** | `listConversations` · `getConversation` · `sendMessage` · `replyInThread` · `reactToMessage` · `editMessage` · `deleteMessage` |
| **Invitations** | `sendInvitation` · `listInvitations` · `acceptInvitation` · `ignoreInvitation` · `withdrawInvitation` · `removeConnection` |
| **Posts** | `listPosts` · `createPost` · `getPost` · `reactToPost` · `commentOnPost` · `listPostReactors` · `listPostCommenters` |
| **Outbox** | `queueActions` · `listOutbox` · `cancelOutbox` · `pauseOutbox` · `checkSent` |
| **Monitors** | `createMonitor` · `listMonitors` · `getMonitorMatches` · `updateMonitor` · `deleteMonitor` |
| **Lists** | `saveToList` · `getLists` · `removeFromList` |
| **Engagement** | `follow` · `visitProfile` · `endorse` |
| **Account** | `getAccount` · `getUsage` · `listEvents` · `createConnectLink` · `syncNetwork` · `checkHealth` · `getJobStatus` |

</details>

<details>
<summary><strong>Features</strong></summary>

<br>

- **Typed from the OpenAPI spec** — every method has documented arguments and returns structured data
- **Auto-pagination** — iterate through results without managing cursors
- **Job polling** — `waitForJob()` handles long-running searches that return a `job_id`
- **Event streaming** — poll for new messages, connections, and monitor matches
- **Smart retries** — exponential backoff on 429/5xx, idempotency keys on writes so retries never double-send
- **Paced outreach** — `queueActions()` sends messages and invitations with human-like timing
- **MCP server** — connect Linkkey to any AI agent as tools at `/mcp`
- **Zero scraping** — operates through LinkedIn's own interfaces

</details>

---

<sub>Built in San Francisco.</sub>
