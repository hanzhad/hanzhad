### Hi, I'm Dmytro

I am a Senior Software Engineer and Team Lead with 7+ years of experience, specializing in bridging the gap between engineering and business. Over the years, I've built scalable platforms for enterprise logistics, delivery, loyalty, booking, medical, and taxi systems.

While I love tackling complex technical challenges using Node.js, NestJS, and React, my true drive lies in fixing broken processes and leading teams. I am the "firefighter" who steps into chaotic environments, unblocks paralyzed projects, and aligns cross-functional teams (Engineering, Sales, Clients) to deliver predictable business results.

- **Leadership & Management:** Team building (up to 10 engineers), establishing CI/CD and delivery workflows, mentoring (launched a full engineering internship program), crisis management, and C-level strategic consulting.
- **Technical Core:** JavaScript, TypeScript, Node.js, NestJS, React, Next.js, PostgreSQL, MongoDB, AWS.

I am driven by transforming vague business needs into clear engineering roadmaps and ensuring smooth, predictable delivery from the ground up.

### Featured: Local Agentic Engineering Stack

A zero-trust, self-hosted engineering platform for running parallel coding agents safely on a single workstation:

```mermaid
flowchart LR
  Slots["agent-dev-slots"] --> Vault["pin-vault"]
  Vault --> CI["docker-ci-gate"]
  Vault --> Review["pr-auto-review"]
  CI --> Gate["pr-gate"]
  Review --> Gate
  Slots -.-> Ops["ops-console"]
  CI -.-> Ops
  Review -.-> Ops
```

| Repository | Role |
| --- | --- |
| [`agent-dev-slots`](https://github.com/hanzhad/agent-dev-slots) | Isolated, leased dev containers for parallel coding agents |
| [`pin-vault`](https://github.com/hanzhad/pin-vault) | PIN-protected, machine-bound credential vault with `stdin` daemon unlock |
| [`docker-ci-gate`](https://github.com/hanzhad/docker-ci-gate) | Single-use Docker GitHub Actions runners behind a `tmpfs` credential gate |
| [`pr-auto-review`](https://github.com/hanzhad/pr-auto-review) | Sandboxed continuous PR auto-reviewer across repositories (`uid 10001 -> 10002`) |
| [`pr-gate`](https://github.com/hanzhad/pr-gate) | Deterministic zero-dependency PR merge gate and NDJSON watcher |
| [`ops-console`](https://github.com/hanzhad/ops-console) | Zero-dependency HTTP/SSE operations console for slots, CI queue, and API quota |

📍 Warsaw &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/hanzhad)
