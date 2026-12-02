# Credential kinds — v1

Decided 2026-07-28. Ruled as an INVARIANT, not a feature: Tight Beam
supports BOTH credential kinds — API key and subscription token — for
Claude and Codex, and reports the active kind to the client over the
Clawline protocol.

## Problem

At the time of the ruling, Claude used a subscription setup-token and Codex
used ChatGPT OAuth. Neither path handled API keys (verified 2026-07-28).
Claude and Codex both natively supported API keys, which Tightbeam had not wired.
The operator ruled the gap a deficit.

## Invariants

1. **Both kinds for Claude and Codex, per host.** Each host's auth store holds one
   ACTIVE credential per provider, of either kind. Kind is host-local config —
   satellite A may run claude on an API key while satellite B runs it on a
   subscription token. No global assumption anywhere.
2. **Session status reports the host-local credential kind.**
   `display.credentialKind` is present and is `"apiKey"` or
   `"subscription"` for a readable credential, or `"none"` for a
   resolved owner with no credential on the session's host. An unavailable
   resident harness uses the retained harness and provider to resolve a
   known owner. An unresolved owner yields JSON `null`. A resolved owner
   can report a banked kind while its adapter is dormant. An unreadable
   credential store for a resolved owner retains its existing error.
   `display.provider` remains the recorded session provider, while each
   offered `modelCatalog.models` row carries its own provider.
3. **Every credential-consuming seam dispatches on kind.** Known seams and
   their per-kind shapes (verified where noted):
   - claude env injection: subscription → `CLAUDE_CODE_OAUTH_TOKEN`;
     api key → `ANTHROPIC_API_KEY`.
   - codex auth.json: subscription → `tokens.{...}` (ChatGPT mode);
     api key → the `OPENAI_API_KEY` field (native codex mode, field exists
     today, null under subscription).
   - claude catalog probe: subscription → bearer token (works today, 28
     models observed); api key → `x-api-key` header on the same
     `/v1/models` route.
   - codex catalog probe: subscription → `chatgpt.com/backend-api/codex/models`
     (verified 200); api key → `api.openai.com/v1/models` (API keys carry
     `api.model.read`, the scope the subscription token was refused for —
     verify empirically before relying on it).
   - preflight liveness probes: per-kind endpoints as above.
4. **Onboarding gains a key path.** API-key onboarding is non-interactive:
   the operator supplies the key, the ceremony validates it live (one
   authenticated models call), banks it with metadata recording the kind.
   No browser, no device code, no TUI — which also means none of that
   onboarding machinery is on this path. The interactive subscription
   ceremonies are unchanged.
5. **Kind is recorded in credential metadata** (`credential.json` gains
   `"kind"`), and everything that reads the store dispatches on it rather
   than sniffing file shape. One authority.
6. **Rotation posture differs by kind and the code must know it.** API keys
   are static — no rotation, no refresh, no single-writer constraint.
   Subscription: claude static (year-long setup-token), codex self-rotating
   (in-place, single writer — the shared-runtime constraint). Liveness and
   expiry reporting dispatch on kind.

## Non-goals

- No changing the default or recommending a kind; both are first-class.
- No credential transit between machines, ever, either kind.
- No auto-conversion between kinds.

## Acceptance

1. For each of Claude and Codex, a host with only an API key runs a real turn
   and derives a live catalog. Repeat with only a subscription credential.
2. Mixed fleet: gateway on subscription, satellite on API key (or reverse) —
   catalogs per host reflect each host's own kind; spawns validate correctly
   (per-host-catalogs already keys this).
3. A client reading session status sees the host's current kind for the
   resolved owner. The reported kind changes when the host's credential
   changes kind. For an unavailable resident, a known owner with no
   credential yields `"none"`, a readable banked key yields `"apiKey"`,
   and an unresolved owner yields a present JSON `null`. With a mixed
   provider catalog, the display preserves the session provider and each
   offered model reports its catalog provider.
4. API-key onboarding: non-interactive, validates live before banking,
   failure names the provider/host/kind.
5. Metadata records kind; nothing sniffs file shape to infer it.
