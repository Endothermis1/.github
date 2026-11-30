# Endothermis

We build tools that give software direct access to LinkedIn — search, messaging, invitations, posts, and the full network graph — through a single API key.

### Linkkey

**One API key = one LinkedIn account.** REST and MCP, 80+ tools, zero scraping.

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

Find people, read profiles, send messages, search posts, queue outreach, monitor for new results — from your app or your agent.
