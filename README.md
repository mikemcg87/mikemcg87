# Michael McGlade

AI product engineer in Belfast. I build software for medical educators and service businesses, and help teams decide where an AI agent can act on their behalf.

At [Causeway](https://michaeljmcglade.com/causeway), I built the connection between an educator’s AI agent and the course editor. An edit needs two permissions. The agent must have write access, and the educator must be allowed to change that course.

## Three places to start

| Project | Engineering decision | See it in the code |
| --- | --- | --- |
| [OSCAR MCP](https://github.com/mikemcg87/oscar-mcp) · Python | Give an assistant read-only access to OSCAR’s local CPAP database. Test the full MCP handshake against synthetic data. | [Database access](https://github.com/mikemcg87/oscar-mcp/blob/main/oscar_mcp/db.py) · [Protocol test](https://github.com/mikemcg87/oscar-mcp/blob/main/tests/test_protocol.py) |
| [LendLoop](https://github.com/mikemcg87/lendloop) · Next.js, TypeScript, Convex | Let neighbours borrow tools. If two people request the same drill, accepting one loan must prevent a second booking. | [Loan tests](https://github.com/mikemcg87/lendloop/blob/main/convex/requests.test.ts) · [Live demo](https://lendloop.michaeljmcglade.com) |
| [Digital Channels AI Care](https://github.com/mikemcg87/digital-channels-ai-care) · TypeScript | Let each brand decide which enquiries need a person. Email and chat share the same routing rules. | [Policy](https://github.com/mikemcg87/digital-channels-ai-care/blob/main/src/core/routing.ts) · [Tests](https://github.com/mikemcg87/digital-channels-ai-care/blob/main/tests/routing.test.ts) |

## Open source

I contributed [three merged changes](https://github.com/sheprd-labs/sheprd/pulls?q=is%3Apr+is%3Amerged+author%3Amikemcg87) to [Sheprd](https://github.com/sheprd-labs/sheprd), a Rust desktop app. I added [project creation and cloning](https://github.com/sheprd-labs/sheprd/pull/415) and [release notes in the update dialog](https://github.com/sheprd-labs/sheprd/pull/421).

The [third change](https://github.com/sheprd-labs/sheprd/pull/832) came from a gap in the second. If you skipped a few versions, you only saw what changed in the latest one. I grouped the missing releases, added six tests and kept the update available even if the release history failed to load.

## How I work with coding agents

I define the behaviour I want, give the agent one change to make and check the result against a case that could break it. For the updater, one such case was a user on a stable release seeing notes for a beta they were never offered.

[My reusable agent skills](https://github.com/mikemcg87/agent-skills) · [Local document retrieval and evaluation](https://github.com/mikemcg87/local-ai-legal-package-assistant) · [Workshops with developers and operations teams](https://michaeljmcglade.com/elvante)
