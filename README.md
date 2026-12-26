<div align="center">

# PRIMEX AI · 1.0

**A unified AI workspace, developed by PRIMEX Dev.**

Chat. Create. Code. Work.

[Launch PRIMEX AI](https://primex-ai.chowdhurysayan2026.workers.dev/) · [Architecture & engineering](ARCHITECTURE.md) · [Source release](PRIMEX-AI-1.0-source.zip)

</div>

## The project

PRIMEX AI began as an experiment in building a personal conversational AI and grew into a multi-workspace web application. Sayan Chowdhury, founder of PRIMEX Dev, directed the design and product decisions. This release combines an original React interface, an edge-hosted TypeScript backend, and a shared inference service.

The objective is a simple experience: create an account, open a chat, choose Low, Medium or High, and send a message. Provider credentials and routing belong to the operator, not ordinary users.

## What's in 1.0

| Surface | Purpose |
| --- | --- |
| Chat | Conversational workspace, drafts, recents, temporary chat, personalization, Markdown and mathematical notation |
| PrimeCode | Code editing, scoped changes, syntax checks, reviewed patches, and exports |
| PrimeWork | Structured work, reviewed artifacts, schedules and document workflows |
| Projects | Organize related conversations and files |
| Settings | Appearance, personalization, opt-in cross-chat memory and data controls |
| Developer Console | Owner-only encrypted connection management, policy and usage |
| Installable web app | Responsive PWA with manifest, icons, standalone display and network-only navigation |

PrimeCode does not currently provide a general-purpose remote shell or fully autonomous background coding runner. PrimeWork supports confirmed scheduled reminders and opt-in browser Web Push alerts from a minute-based Worker trigger. Delivery is best effort and requires device notification permission; it is not a general-purpose background AI execution service. Broad web search, image understanding, PDF export and external model routes depend on the relevant capabilities, permissions and configuration; live end-to-end verification on the shared public route is limited to text chat.

## How the release was built

1. **Product architecture:** separated Chat, PrimeCode and PrimeWork; reduced clutter and made account-owned history, settings and projects explicit.
2. **Frontend:** combined the original app with the Antigravity interface redesign; refined typography, iconography, dark/light/system themes, mobile composition, animations and keyboard behavior.
3. **Backend:** implemented TypeScript request handlers, authenticated session boundaries, D1 persistence, migration-based schemas and structured API contracts.
4. **Model routing:** introduced provider adapters, bounded usage accounting, retryable pre-output fallback and a fixed-cost, shared managed route. External credentials cannot become active without operator policy approval.
5. **Authentication:** added account-specific usernames and passwords, retained legacy access for existing users, and restricted developer controls to the designated owner.
6. **Debugging:** isolated handlers and synthetic model responses; tested database migrations, authorization, quota behavior, interrupted sends and new-chat access; resolved incorrect names, recent-chat mutations, retry and timeout behavior, mobile keyboard focus and installability.
7. **Deployment:** bundled the UI and server into a Cloudflare Worker, preserved persistent D1 records and verified public and protected routes.

## Remember Across Chats

Enable Memory and History Recall in Settings to reuse relevant excerpts from previous user messages (including longer saved messages) from the same project and curated global memories on ordinary sends. Retrieval is account-scoped, bounded and relevance-based, not unlimited context. Temporary chat, attached/special-context messages, other projects’ chats and sensitive identifiers are excluded. Disable recall or memory at any time; existing chats remain until deleted. Same-chat history is independent of optional cross-chat recall: the latest interrupted reply and its preceding request are retained in the model context with an explicit incomplete-answer marker. A Continue action resumes a partial ordinary answer; long exchanges may be shortened to fit the context budget.

## Technical stack

React · TypeScript · Vite · esbuild · Cloudflare Workers · D1/SQLite · Workers AI · Web Crypto · KaTeX · CodeMirror · Vitest · Playwright

## Login and public access

Open the live app, register with a unique username and choose a password of at least 12 characters. Existing users may continue using their original private sign-in key and configure a username/password in Data Controls. Active devices are remembered with a secure 365-day rolling session, renewed automatically on eligible authenticated use after the first week; manual logout, revocation, browser-data clearing or prolonged inactivity can require sign-in. Saved account data is independent of the browser session. Public registration is open, and supported ordinary text chat does not require users to supply an API key. New users see an inline notice and choose Send & agree with their first message; subsequent ordinary sends need no separate Chat Privacy approval while the recipient authorization remains valid. The five-request per-account daily cap was removed in the 1.0 maintenance release. Users now share the available free pool, subject to its request/token budget, short-term rate limits, and actual provider quota. The app identifies daily allowance exhaustion separately from temporary rate limits and expected response-length termination. Individual interrupted Cloudflare streams no longer disable the service for everyone.

## Reproduce locally

Download and extract the source ZIP. Read [AGENTS.md](AGENTS.md) for coding-agent instructions, then the included README and architecture guide; the archive contains the complete source tree and automated tests. Use a current Node runtime, install locked dependencies with `npm ci`, then run the documented checks. Deployment requires your own Cloudflare account, database, model eligibility and secret configuration. Never copy production identifiers or credentials from someone else's environment.

## Release verification

The December 26 continuity maintenance release passed 430 automated HTTP/handler checks (40 password, 60 managed-free and 330 public), 15 focused unit tests, type checking, and a dedicated PWA console regression. The installed-app console now opens in the same window and has loading, retry and expired-session recovery, with owner-only authorization unchanged. Actual Android installation behavior still requires device verification. Low and Medium output caps are now 1,536 and 1,792 tokens, with High at 2,048 on the managed route; very long responses may still need Continue. Live checks confirmed the manifest, icons and service worker return successful public responses while account and owner endpoints reject unauthenticated requests. A separate live disposable-account test reproduced an output-length interruption, verified the preceding request and partial reply were retained, and received the correct fictional project name on the follow-up. Earlier live QA also verified opt-in recall across chats. Automated fixtures are not a guarantee that every optional external provider is available.

## Source, privacy and licensing

This is a public, sanitized source snapshot of PRIMEX AI 1.0, excluding deployment-specific metadata, real secrets, user records, databases, and private development history. The downloadable archive contains source code, schema migrations, tests, example configuration and dependency notices. The original package declares UNLICENSED; public visibility is not an open-source license grant. Third-party notices are included in the source.

**PRIMEX AI is developed by PRIMEX Dev.**

## Scheduled reminders and remembered devices

PrimeWork understands prompts such as “Can you ping on me when the time turns 8:20 pm IST?” if that time is in the future, or “Remind me to revise in 5 minutes”. Confirm the displayed time. To receive a device alert while the app is closed, choose Settings → Data Controls → Reminder notifications → Enable device notifications and grant browser permission. A generic alert keeps reminder text private. A one-minute scheduled Worker, bounded retries and explicit session revocation are included; physical-device receipt requires a live opt-in test. Delivery can be delayed by connectivity, the operating system and free hosting limits. See the included docs/PUSH_NOTIFICATIONS.md. The dedicated push and public-Worker integration fixtures passed.

### Timed personal messages in Chat

The updated normal Chat and PrimeWork Auto recognize local timed self-messages such as “Send me hello today on 8:52 PM as of Indian time” and “Send me hello in 5 minutes”. They open the schedule preview directly without an AI model call. Confirm & save, and enable device notifications on the card when desired. Past times are rejected explicitly; Temporary Chat cannot save reminders. Push is permission-based and best effort, with private reminder text available in-app.
