# Endothermis

Endothermis is an AI-powered job application platform that automates resume tailoring, cover letters, and application tracking — so you spend time on interviews, not paperwork.

---

### Linkkey

**One API key = one LinkedIn account.** A REST and MCP API with 80+ tools for search, messaging, invitations, posts, and the full network graph. Zero scraping.

| SDK | Install |
|---|---|
| [TypeScript](https://github.com/Endothermis1/linkkey-sdk) | `npm install github:Endothermis1/linkkey-sdk` |
| [Go](https://github.com/Endothermis1/linkkey-sdk-go) | `go get github.com/Endothermis1/linkkey-sdk-go` |
| [Python](https://github.com/Endothermis1/linkkey-sdk-python) | `pip install git+https://github.com/Endothermis1/linkkey-sdk-python.git` |

```ts
import { Linkkey } from 'linkkey';
const lk = new Linkkey({ apiKey: process.env.LINKKEY_API_KEY });

const result = await lk.waitForJob(
  await lk.findPeople({ ask: '3 engineering managers at Stripe' })
);
```

Find people, read profiles, send messages, search posts, queue outreach, and monitor for new results — from your app or your agent.
