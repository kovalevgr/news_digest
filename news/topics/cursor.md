---
company: Cursor
aliases:
  - Anysphere
sources:
  - https://cursor.com/changelog/rss.xml
updated: 2026-12-07
---

MOC page for **Cursor** — AI-news items collected daily by the news routine (see [[workflow]]); newest week on top, one line per item.

## 2026-W50

- **2026-12-07** — [Multiplayer Agents Everywhere you Work](https://cursor.com/changelog/multiplayer-slack) — Cursor makes Cloud Agents multiplayer by default across Slack, Microsoft Teams, Linear, GitHub, and Jira; agents run as team-owned service accounts with per-user auth, attribution, and billing so any teammate can steer a running agent.

## 2026-W45

- **2026-11-06** — [Voice Chat with Agents](https://cursor.com/changelog/voice-chat) — Cursor adds realtime voice calls with coding agents (describe changes aloud, hear progress updates), running on Grok Voice. Backfilled: missed by prior gap-scrapes, confirmed today via primary source.
- **2026-11-05** — [Build Live Apps in Cursor](https://cursor.com/changelog/build-live-apps) — Cursor lets users build and publish web apps directly in the editor; a cloud agent scaffolds the app, provisions Postgres/hosting, and sets up auth behind Cursor SSO. Backfilled: missed by prior gap-scrapes, confirmed today via primary source.

## 2026-W43

- **2026-10-20** — [Agent SDK](https://cursor.com/changelog/agent-sdk) — Cursor ships the Agent SDK GA: define an agent as a code project (instructions.md + tools/skills/MCP/channels folders), test with evals, deploy to Cursor's infra or your own; triggers via GitHub/GitLab/Bitbucket/Slack/webhooks/cron. Found via gap-scrape (WebFetch of cursor.com/changelog — missed by TIER-1 RSS and prior runs' gap-scrapes).

## 2026-W42

- **2026-10-16** — [Cloud Agent Canvases and Environment Improvements](https://cursor.com/changelog/cloud-agent-canvases-and-environments) — Cursor lets cloud agents build interactive canvases shareable via link, and launches a beta Environments API; environments now support up to 300 repositories and load 5x faster.
- **2026-10-13** — [Origin App Marketplace](https://cursor.com/changelog/origin-app-marketplace) — Cursor opens the Origin App Marketplace with 20+ integrations (Cloudflare, Linear, Sentry, Socket Security among them) and opens public submissions to any dev-tools team building against the Origin API.

## 2026-W41

- **2026-10-06** — [Remote control for local agents](https://cursor.com/changelog/remote-control-local-agents) — Cursor launches Remote Control, letting users view and reply to agents running on their desktop from the Cursor iOS app, after pairing the app with the desktop; agents keep running on the paired machine. Found via gap-scrape (WebFetch of cursor.com/changelog — TIER-1 RSS showed zero fresh).

## 2026-W38

- **2026-09-23** — [Rollouts and Security Review](https://cursor.com/changelog/rollouts-and-security-reviewer) — Cursor launches two bots for Teams/Enterprise plans: Rollouts monitors deployment health per environment, and Security Review identifies exploitable vulnerabilities on pull requests.

## 2026-W37

- **2026-09-10** — [Cursor Projects](https://cursor.com/changelog/projects) — Cursor launches Projects, a coordinator-agent system managing large-scale work (features, migrations, full apps), maintaining context over months and delegating to thousands of parallel subagents on cloud infra, with recurring-task support via Slack/PR integrations.

## 2026-W36

- **2026-09-02** — [Self-hosted machines](https://cursor.com/changelog/self-hosted-machines) — Cursor adds self-hosted machines for Cloud Agents, keeping codebases/secrets in a team's own infrastructure (My Machines for individuals, Team Pools with dynamic scaling/hibernation), with AWS Lambda/Coder/Cloudflare/Vercel/E2B integrations and Linux/Mac computer-use support.

## 2026-W35

- **2026-08-27** — [Start from scratch, without a repo](https://cursor.com/changelog/start-from-scratch) — Cursor Cloud Agents can now start new projects without a connected GitHub repo, beginning work immediately in a live browser preview with an Origin repo created automatically to save later.

## 2026-W34

- **2026-08-19** — [Cloud Agents and Cursor Harness Improvements](https://cursor.com/changelog/08-19-26) — Cursor ships event-driven subscriptions (PRs, Slack threads, scheduled tasks), pinned custom modes, subagents on isolated cloud VMs, a `/goal` command for long-lived objectives, and non-interrupting steering.

- **2026-08-17** — [Origin Code Hosting](https://cursor.com/changelog/origin-code-hosting) — Cursor launches Origin, an early-beta code-hosting platform for all paid plans with in-app repos, pull-request management, bidirectional GitHub sync, and agent integration.

## 2026-W33

- **2026-08-13** — [Cloud Agents Start 3x Faster with Builds](https://cursor.com/changelog/08-13-26) — Cursor introduces "builds", pre-configured environments cloud agents boot into, cutting agent startup time 3x with automatic fallback to the last successful build.

## 2026-W31
