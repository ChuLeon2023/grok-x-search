# grok-x-search

A skill for searching X (Twitter) from an AI agent, built on the Grok Build CLI's native `x_search` tool.

Most agent frameworks can search the web, Instagram, Facebook and Threads — but not X itself. This skill closes that gap: it drives the standalone Grok Build 1.x CLI in headless mode to run scoped, read-only X searches and returns dated, attributed posts with direct URLs.

Adapted from the open-source skill [kgmkm/muse-grok-x-search](https://github.com/kgmkm/muse-grok-x-search) (MIT), with local verification notes added. Claims below are labeled by source: **verified in our environment** (dated) or **upstream-reported**.

## Why this exists

- **Native X access**: `x_search` reads X directly, including posts that general web search indexes late or never.
- **Read-only by design**: every prompt explicitly forbids posting, replying, liking, reposting and following.
- **Honest emptiness**: prompts require an explicit "not found" instead of invented posts, and results are treated as other people's claims, attributed to their accounts.

## The 1.x pin (important)

Do **not** use Grok Build 2.x ("unified" builds) for X search. The unified builds are a Cursor-platform merger: sign-in goes through cursor.com, and X search fails with "X search is not available for this account" because entitlement is judged on the Cursor side. **Verified in our environment on 2026-12-01** against 2.0.5. The standalone 1.x CLI runs `x_search` on the Grok account's own entitlement. Pin 1.x and do not let an update migrate the install to the unified channel.

## Verification status

Verified in our environment (Grok Build 1.0.97, signed in via grok.com, default model grok-4.7):

- **2026-12-03, test 1** (~23 s): searching a very small account returned nothing — small accounts may not be indexed by `x_search`; for those, read the account directly in a browser.
- **2026-12-03, test 2** (~24 s): a topic search returned 5 representative posts with dates and x.com URLs. Toolchain works end to end.
- **2026-12-05**: the sign-in session had expired; re-authentication via device code is required before further searches. Session expiry is routine maintenance (upstream reports repeated re-authentication in their environment as well).

Upstream-reported (not independently re-verified here): a single search completing in about 26 seconds in the upstream author's 2026-11-01 testing.

## Usage

```bash
export PATH="$HOME/.grok/bin:$PATH"
grok models   # expect: "You are logged in with grok.com"
grok --no-subagents --max-turns 6 --reasoning-effort low -p "<scoped prompt>"
```

See `SKILL.md` for the full operating procedure: sign-in via device code, session-expiry recovery, prompt construction, and cost discipline (searches draw on your Grok subscription pool — keep them scoped and infrequent).

## Field notes

- Detect expiry with `grok models` before every search; recover with the same device-code flow as the first sign-in.
- For single-post reading, a structured API mirror is faster; this skill is for topic-level research: reactions, claims, and discussion around an event or product.

## License

MIT. Adapted from kgmkm/muse-grok-x-search; see `LICENSE` for the upstream copyright notice.
