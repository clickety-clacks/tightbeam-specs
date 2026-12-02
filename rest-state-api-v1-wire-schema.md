# REST state API v1 — normative wire schema

Status: CANONICAL r4, 2026-08-25. This file is the normative wire companion to
`rest-state-api-v1.md` canonical r4. r4 adds the landed ExecutionMap composed
response, closed error envelope, and dependency-entry schema. The durable
Toplines schema below is unchanged. The coupled REST, firehose, and wire bytes
landed at `0139d9a71180a7175965473fade9b183d2b57601`.

## Spec homing

The canonical wire spec lives only in the `tightbeam-specs` repository as
`rest-state-api-v1-wire-schema.md` canonical r4. Its coupled custody set is
this file, `rest-state-api-v1.md`, and `event-firehose-v1.md`. A projection,
envelope, dependency-entry, or shared serializer change lands each affected
file in one reviewed revision. A worktree, report, transcript, or artifact row
is evidence, not canonical custody.

G4 error-contract successor, 2026-08-26: PROPOSED. Promote the existing
ExecutionMap error variants into one canonical REST error type while
preserving every encoded ExecutionMap error byte.

G1 current-main composition successor, 2026-08-27: PROPOSED. Add the optional,
open `messageType` discriminator to the canonical transcript-message item on
base `277bb5031a06270aabbc57e3c222cbd2ec89bc73`. REST, CLI wrappers, and
`message.created` use this same item shape. This composition preserves the G4
error and G8 authority-label contracts.

G2 session-freshness amendment candidate, 2026-08-27: session item keys and
types remain unchanged. The complete item, including materialized
`mechanicalStatus`, is the versioned value shared by REST and the registered
`session.*` firehose classes.

Operator-ruling-provenance candidate, 2026-08-31: add the closed public
provenance item shared by its REST detail route and
`operator_ruling.provenance_recorded` firehose payload. This adds no field to
the existing decision-request item.

Work-item priority/shared-seam candidate, 2026-09-01: add required integer
`priority` in the R7 position immediately before `rowVersion`. Its value is in
the inclusive range 0 through 8. This adds no other field or wire change.

G9 setHarness capability successor, 2026-08-28: PROPOSED. Add the required
current-producer session `capabilities` object and its closed `setHarness`
union. The five-file candidate set is this file, `rest-state-api-v1.md`,
`event-firehose-v1.md`, `cli-surface-v1.md`, and
`session-status-set-harness-capability-v1.md`.

Reset-safe history amendment, 2026-10-25: PROPOSED. Defined by
`chat-reset-safe-history-v1.md`. Add the optional transcript-message `marker`
key, its closed `TransitionMarker` shape and closed kind domain, and the
nonempty `sender` rule for human rows. This adds no other field or wire
change.

Selected-session history snapshot amendment, 2026-10-25: PROPOSED. Defined
by `selected-session-history-snapshot-v1.md`. Add the closed
transcript-messages collection envelope with the non-nullable `session` key.
Session item keys and types are unchanged.

Tool-call and session-transition successor, 2026-10-25: PROPOSED. Add the
`tool calls` item, the closed `ToolCallTruncation` shape, and their enum
domains, and open the `TransitionMarker.kind` reader domain. The `marker` key
and `TransitionMarker` shape are the reset-safe history amendment's, made once
(its §8a C2 and C3). The
exact set is this file, `rest-state-api-v1.md`, `event-firehose-v1.md`, and
the behavior contract `tool-call-and-session-transition-records-v1.md`; all four
land in one reviewed revision, and `cli-surface-v1.md` is unchanged. Its TR
labels are cited here as defined there.

## Encoding rules

JSON is UTF-8. Integers are signed JSON integers and never floating-point
encodings. Timestamps are Unix epoch milliseconds. Fields typed `S` below and
all digests are strings. ExecutionMap's non-resource dependency-vector primary
keys use the exact types defined under “Canonical array and map order.”
`rowVersion` is a positive integer. `dependencyVersion` is a lowercase
64-character SHA-256 hex string.

The work-item `priority` key is required in its R7 position immediately before
`rowVersion`. Its value is an integer from 0 through 8, inclusive. An absent,
null, string, non-integer JSON number, negative integer, or integer greater
than 8 is invalid and produces `500 projection_invalid` with no partial item.
The serializer does not omit, default, derive, clamp, or mutate this field.

For a sessions item, `rowVersion` changes if and only if at least one other
serialized R7 field changes. The transaction stores the greater version with
the changed item before its post-commit session notice becomes eligible for
publication. `mechanicalStatus` is exactly `idle` when the committed count of
this session's turns with `status` equal to `queued` or `running` is zero, and
exactly `running` when that count is positive. No other value or mutable input
is valid. A turn transaction that crosses the zero/positive boundary stores
the new `mechanicalStatus` and session `rowVersion` atomically. The serializer
reads that stored value; it does not count turns or compute the field from
another mutable input.

A build-owned harness-catalog change follows G9 SH10 in
`session-status-set-harness-capability-v1.md`: it requires a gateway release
and a fresh authorized REST rebuild, whose capability value is authoritative
even when the session `rowVersion` did not change. A running producer does not
hot-reload that catalog, so it is not a mutable input within that build.

The condition-fact projection `id`, firehose notice `refs.factId`, and natural
version are positive JSON integers with the same numeric value.
`facts.rowVersion` equals `facts.id`. A decimal string is invalid for any of
these three fields. `facts.id` is the sole numeric public field named `id` in
v1.

Every item contains exactly the keys listed by R7/R7a, in that listed order.
Nested objects contain exactly the keys listed here, in their listed order,
except that decision options preserve additional stored fields as defined by
`DecisionOption` below.
The encoder emits no insignificant whitespace. It escapes JSON strings by the
same library path for REST, CLI, and firehose.

For transcript messages, “exactly” applies after the conditional
`messageType` and `marker` rules below. They are the only transcript-message
keys that the encoder may omit conditionally. Decision requests apply the
agent-only return-field condition below.

A current-producer session encoder always emits `capabilities`. A compatibility
reader accepts a pre-G9 session item that omits that key; this reader rule does
not permit a current producer to omit it.

Maps whose keys are product data encode keys in ascending Unicode code-point
order. Set-like arrays sort by the tuple named below. Sequence arrays preserve
the named semantic order. Null is allowed only where this file names it.

The transcript-message `messageType` key is present in the R7 position only
when the stored discriminator is non-null. Its value is then a string. A null
stored discriminator omits the key; an encoder never emits `messageType:null`.
Current writers emit exactly `assistant`, `substrate`, `marker`, or `agent`;
human-authored and historical unclassified rows omit the key. The string
domain is open for additive compatibility: a reader accepts an unrecognized
string. A missing or unrecognized value means `assistant` for message-type
presentation and does not change the item's `role`. An encoder does not derive
this field from `content`, `sender`, or another public field.

The transcript-message `marker` key is present immediately after
`messageType` exactly when the row has a stored marker, which the stored row
ties to `messageType:"marker"`. Its value is then `O<TransitionMarker>`. Other
items omit the key; an encoder never emits `marker:null`.

On a human row (main R7s), `sender` is a nonempty string. The nullable
`sender` rule below applies to every other transcript-message row.

Notation: `S` string, `I` integer, `B` boolean, `N` JSON number, `O<T>` closed
object shape T, `M<T>` string-keyed map of T, and `A<T>` array of T.
`J` is an opaque user-content JSON value. J objects recursively sort keys;
J arrays preserve author order. J is permitted only for the fields explicitly
typed J below and still passes SR2/SR6 secret exclusion.

## Shared closed shapes

- `Actor`: `{kind:S, ref:S}`; kind is `user|session`.
- `Attachment`: `{assetId:S, mimeType:S, filename:S, size:I}`.
- `TransitionMarker`: `{kind:S, from:S, to:S}`.
- `CommitRef`: `{repo:S, commit:S}`.
- `Document`: `{path:S, content:S, sha256:S}`.
- `McpServer`: `{name:S, envNames:A<S>}`.
- `Reference`: `{name:S, location:S, access:S|null}`.
- `ModelPreference`: `{model:S, effort:S, context:S|null}`.
- `ReasoningLevel`: `{effort:S, description:S}`.
- `ModelCapabilities`:
  `{supportedReasoningLevels:A<O<ReasoningLevel>>}`.
- `HarnessModel`: `{provider:S, model:S, displayName:S, efforts:A<S>,
  capabilities:O<ModelCapabilities>}`.
- `HarnessCapability`: `{name:S, supported:B}`.
- `ToolCallTruncation`: `{field:S, originalBytes:I}`.
- `ArchetypeDefaults`:
  `{harness:S|null, model:O<ModelPreference>|null}`.
- `Containment`: `{fs:S, network:S}`.
- `SessionOverrides`: `{skillsAdd:A<S>, guidanceExtra:S|null}`.
- `HarnessOption`: `{title:S,value:S,enabled:B}`. `title` equals `value`.
- `SetHarnessUnsupported`: `{supported:false,reason:S}`; `reason` is exactly
  `session is not active`, `resident harness is not enabled`, or
  `no alternate harness is registered`.
- `SetHarnessSupported`:
  `{supported:true,options:A<O<HarnessOption>>}`.
- `SessionCapabilities`:
  `{setHarness:O<SetHarnessUnsupported>|O<SetHarnessSupported>}`. The
  unsupported form has no `options`; the supported form has no `reason`.
- `DecisionOption`: an open object containing `label:S` and zero or more
  additional string-keyed `J` fields. Additional fields, including `effect`,
  retain their stored values and are not rejected for being unrecognized.
- `ToplineMembership`: `{id:S, toplineId:S, workItemId:S,
  ownerUserId:S, linkReason:S, linkedActor:O<Actor>, linkedAt:I,
  unlinkReason:S|null, unlinkedActor:O<Actor>|null, unlinkedAt:I|null,
  workItemTitle:S, workItemState:S}`.
- `Concern`: `{id:S, kind:S, note:S, createdAt:I}`.
- `Attribution`: `{provenanceStatus:S, reasonKind:S|null,
  primaryWorkKind:S|null, primaryWorkId:S|null}`.
- `ExecutionMapOrigin`: `{principal:S, createdBy:S}`.
- `ExecutionMapCreationContext`: `{recorded:B, turnSeq:I|null}`.
- `ExecutionMapParent`: `{status:S, item:S|null}`.
- `ExecutionMapOutcomes`: `{completed:I, surrendered:I, revoked:I}`.
- `ExecutionMapAssignmentCounts`:
  `{open:I, closed:I, byOutcome:O<ExecutionMapOutcomes>}`.
- `ExecutionMapAttestCounts`:
  `{total:I, byKind:M<I>, byVerdictKind:M<I>}`.
- `ExecutionMapClosingAttest`:
  `{assignmentId:S, attestId:S, commitRefs:A<O<CommitRef>>|null}`.
- `ExecutionMapTurns`: `{total:I|null, lastEndedAt:I|null}`.
- `ExecutionMapMind`:
  `{model:S|null, context:S|null, effort:S|null, harness:S|null}`; an object
  with both `model` and `harness` null is absent from the array.
- `ExecutionMapActive`:
  `{runningTurn:B, pendingSessionWake:B, pendingWakeClasses:M<I>}`.
- `ExecutionMapCoverage`:
  `{attributionCutoff:I, basis:S}`; basis is `conservative_shared`.
- `Page`:
  `{oldestCursor:S|null, newestCursor:S|null, hasMoreBefore:B,
  hasMoreAfter:B}`.

Canonical REST error responses are closed top-level objects in this key order:
`{schemaVersion:I, resource:S, error:O<RestError>}`. `schemaVersion` is exactly
`1`. `resource` is the exact literal in R4c's canonical route-to-resource
table for that route. The same literal appears in the route's success
envelope; no other route or error-only resource literal is permitted.
`RestError` is one of these closed variants:

- `{code:S}`, where `code` is exactly one of `auth_failed`,
  `invalid_as_user`, `invalid_message`, `not_found`, `invalid_filter`,
  `malformed_query`, `invalid_cursor`, or `projection_invalid`;
- `{code:S, message:S}`, where `code` is exactly `identity_not_yours` and
  `message` is exactly `this session belongs to <session.owner_user_id>`, with
  `<session.owner_user_id>` replaced by the target session row's exact stored
  non-null owner user id;
- `{code:S, candidateIds:A<S>}`, where `code` is exactly `ambiguous_id` and
  `candidateIds` contains the visible full typed ids in ascending order.

`identity_not_yours` is the sole message-bearing variant. `ambiguous_id` is
the sole `candidateIds`-bearing variant. The simple variant contains only
`code`; no variant contains another key. The encoder emits no insignificant
whitespace. R4c owns the status mapping, allowed route conditions, exact
application headers, and evaluation precedence.

Transcript-messages collection success responses are closed top-level
objects in this key order: `{schemaVersion:I, resource:S,
session:O<sessions item>, items:A<O<transcript message>>, page:O<Page>}`.
`resource` is exactly `transcript messages`. `session` is not nullable.

ExecutionMap responses are closed top-level objects in this key order:

- flat: `{schemaVersion:I, resource:S, edgeBasis:S,
  coverage:O<ExecutionMapCoverage>, dependencyVersion:S,
  items:A<O<execution map node>>, page:O<Page>}`;
- tree and subtree: `{schemaVersion:I, resource:S, edgeBasis:S,
  coverage:O<ExecutionMapCoverage>, dependencyVersion:S,
  roots:A<O<ExecutionMapTreeNode>>}`;
- assignments: `{schemaVersion:I, resource:S, edgeBasis:S,
  coverage:O<ExecutionMapCoverage>, dependencyVersion:S,
  items:A<O<execution map node>>, noItem:A<S>}`.

`resource` is exactly `execution map`; `edgeBasis` is exactly
`concurrent_turn`. `ExecutionMapTreeNode` contains the execution-map-node keys
in the R7 order followed by `children:A<O<ExecutionMapTreeNode>>`. No unpaged
response contains `page`, and no flat or assignment-selected node contains
`children`.

ExecutionMap error responses use `RestError`, set `resource` to exactly
`execution map`, and retain R4b's route-specific variant restrictions. Each
ExecutionMap success and error response sets exactly the application headers
`Content-Type: application/json; charset=utf-8` and
`Cache-Control: no-store`.

## Resource field types and nullability

Fields not listed under “nullable” are required and non-null. Enum fields use
the domains in the next section.

The transcript-message `messageType` and `marker` keys are optional and
non-null when present.
The decision-request return triplet is present only for `kind:"agent"`, as
defined by the decision-request table note below. These are the only
conditional-presence exceptions.

The decision-request `deadlineAt` key is present in its R7 position.
Its value is null exactly when `kind` is `agent`. Its value is a positive
integer exactly when `kind` is `statute` or `effort`. An agent row with a
non-null value, or a statute or effort row with a null, non-integer, or
non-positive value, is invalid and produces `500 projection_invalid` with no
partial item. The serializer does not omit, default, derive, backfill, or
mutate this field.

### Catalog and identity

| Resource | Strings | Integers | Booleans | Arrays / objects | Nullable |
|---|---|---|---|---|---|
| org | id, dependencyVersion | — | — | archetypes `A<S>`, hosts `A<S>`, modelCatalog `A<O<HarnessModel>>` | none |
| harness catalog | harness, provider, dependencyVersion | — | — | models `A<O<HarnessModel>>`, capabilities `A<O<HarnessCapability>>` | none |
| hosts | host | rowVersion | — | — | none |
| identity | name, liveRevision, state | rowVersion | — | sessionRevisions `M<S>`, staleness `A<S>`, conflicts `A<S>` | none |
| archetypes | name, compiledGuidance, sourceSha256, dependencyVersion | — | — | skills `A<S>`, where `A<S>`, defaults `O<ArchetypeDefaults>`, references `A<O<Reference>>`, modelPreferences `A<O<ModelPreference>>`, containment `O<Containment>`, mcpServers `A<O<McpServer>>` | none |
| kungfu | name, purpose, rootArchetype, installedRevision, status | rowVersion | — | phrases `A<S>`, documents `A<O<Document>>` | installedRevision |
| guidance | name, content, sha256, dependencyVersion | — | — | — | none |
| rails | name, on, mode, tool, pattern, text, dependencyVersion | — | — | — | none |
| config | key, value | updatedAt, rowVersion | — | — | value |
| host environment | host, harness, name, value | updatedAt, rowVersion | valuePresent | — | value |
| harness processes | id, host, harness, state | pid, createdAt, resolvedAt | — | — | pid, resolvedAt |

### Core stored resources

| Resource | Strings | Integers | Booleans | Arrays / objects | Nullable |
|---|---|---|---|---|---|
| sessions | sessionKey, displayName, kind, ownerUserId, origin, spawnedBy, handle, archetype, identityName, identityRevision, harness, provider, model, thinkingLevel, modelContext, host, state, mechanicalStatus | orderIndex, clearedThroughSeq, createdAt, updatedAt, rowVersion | isBuiltIn, adopted | overrides `O<SessionOverrides>`, capabilities `O<SessionCapabilities>` | ownerUserId, spawnedBy, handle, identityName, identityRevision, provider, model, thinkingLevel, modelContext, host, clearedThroughSeq, overrides |
| transcript messages | id, sessionKey, role, messageType, content, sender, deviceId, clientMessageId, replyToMessageId, replyToClientMessageId, llmVisibleMessageId, assignmentId, jobRef, harness, provider, model, effort | seq, at, attentionTier, turnSeq, rowVersion | — | attachments `A<O<Attachment>>`, marker `O<TransitionMarker>`, context `J` | sender (except on a human row), deviceId, clientMessageId, replyToMessageId, replyToClientMessageId, assignmentId, jobRef, harness, provider, model, effort, turnSeq, context |
| tool calls | id, sessionKey, harnessToolCallId, title, kind, toolName, status | seq, turnSeq, afterMessageSeq, startedAt, endedAt, rowVersion | — | truncated `A<O<ToolCallTruncation>>`, rawInput `J`, rawOutput `J`, content `J` | toolName, rawInput, rawOutput, content, endedAt |
| work items | id, title, specRefName, specRefSha256, ownerUserId, state, failReason, routingWakeId, slateWakeId, createdByUser, createdBySession | createdInTurnSeq, createdAt, priority, rowVersion | isBug, createdContextKnown | — | specRefName, specRefSha256, ownerUserId, failReason, routingWakeId, slateWakeId, createdByUser, createdBySession, createdInTurnSeq |
| assignments | id, subject, holderKey, holderRole, openedByUser, openedBySession, state, outcome, closedByUser, closedBySession, closingAttestId, revocationReason, workItemId, reviewsAssignmentId, holderHarness, holderProvider, effectKind, derivedStatus | openedAt, closedAt, rowVersion | holderFallback | files `A<S>` | holderRole, openedByUser, openedBySession, outcome, closedAt, closedByUser, closedBySession, closingAttestId, revocationReason, workItemId, reviewsAssignmentId, holderHarness, holderProvider |
| attests | id, assignmentId, kind, verdictKind, note, bySession, byUser, producer, producerCommand, byHarness, byProvider | ts, rowVersion | — | commitRefs `A<O<CommitRef>>` | verdictKind, note, bySession, byUser, producer, producerCommand, byHarness, byProvider, commitRefs |
| wakes | wakeId, sessionKey, targetRole, origin, prompt, consumer, state, reresolve, reresolveSeed, conditionKind, conditionScope, firedBy, creatorSessionKey, workItemId, assignmentId, class, classElection, deliveryRule | dueAt, createdAt, firedAt, reresolveRung, conditionAfterId, canceledAt, targetGate, rowVersion | rumination, digest, summon | — | targetRole, prompt, firedAt, reresolve, reresolveSeed, reresolveRung, conditionKind, conditionScope, conditionAfterId, firedBy, creatorSessionKey, workItemId, assignmentId, canceledAt, class, classElection, deliveryRule |
| turns | sessionKey, messageId, wakeId, origin, prompt, roleRef, roleFallback, assignmentId, jobRef, model, thinkingLevel, modelContext, harness, owner, requestRef, error, status | seq, replyAttention, adapterGen, createdAt, startedAt, endedAt, publishedAt, rowVersion | — | — | messageId, wakeId, roleRef, roleFallback, assignmentId, jobRef, model, thinkingLevel, modelContext, harness, owner, adapterGen, requestRef, error, startedAt, endedAt, publishedAt |
| artifacts | artifactId, kind, title, description, createdBySession, workItemId, parentSession, originPath, contentSha256, recordedMessageId, recordedTurnEvidence, state, home | createdAt, updatedAt, rowVersion | — | — | description, parentSession, contentSha256, recordedMessageId, home |
| assets | assetId, ownerUserId, mimeType, filename | size, createdAt, rowVersion | — | — | none |
| read markers | userId, scopeKey, marker | updatedAt, rowVersion | — | — | none |
| roles | name, boundSessionKey, ownerUserId | createdAt, updatedAt, rowVersion | — | — | boundSessionKey, ownerUserId |
| users | userId | createdAt, rowVersion | isAdmin | — | none |
| devices | deviceId, userId, claimedName, status, platform, model | createdAt, rowVersion | — | — | claimedName, platform, model |
| facts | kind, scope, origin | id, ts, rowVersion | — | — | scope |
| critical state | sessionKey, reason | startedAt, expiresAt, hardDeadline, updatedAt, rowVersion | — | — | none |

Assignment `revocationReason` follows
[`assignment-revocation-reason-v1.md`](assignment-revocation-reason-v1.md):
the field is a JSON string for a revoked assignment and JSON null for an open,
completed, or surrendered assignment. A revoked assignment exposes the stored
reason for its current close generation; historical migrated revocations retain
the explicit `legacy_unknown` sentinel. The R7 key order places the field after
`closingAttestId`.

### Decisions and composed resources

| Resource | Strings | Integers / numbers | Booleans | Arrays / objects | Nullable |
|---|---|---|---|---|---|
| decision requests | id, kind, raiserId, raiserSessionKey, ownerUserId, assignmentId, expecterSessionKey, expecterUserId, deadlineWakeId, statuteName, question, status, decision, rationale, ruledBy, withdrawnBy, withdrawnReason, askedOfRole, answer, answeredBy, returnedBy, returnReason | lineageRung, effortGeneration, raisedAt, deadlineAt, ruledAt, consumedAt, withdrawnAt, answeredAt, returnedAt, rowVersion | — | options `A<O<DecisionOption>>`, context `J` | raiserId, raiserSessionKey, ownerUserId, assignmentId, expecterSessionKey, expecterUserId, deadlineWakeId, deadlineAt (only when kind is agent), statuteName, decision, rationale, ruledBy, ruledAt, consumedAt, withdrawnBy, withdrawnReason, withdrawnAt, askedOfRole, answer, answeredBy, answeredAt, context, returnedBy/returnReason/returnedAt (agent only, before return) |
| operator ruling provenance | requestId, authorityPrincipal, state, submittingSessionKey | ruledAt, rowVersion | — | — | submittingSessionKey |
| toplines | id, ownerUserId, title, state, dependencyVersion | createdAt, updatedAt, closedAt, activeWorkCount, openConcernCount | — | createdActor `O<Actor>`, workMemberships `A<O<ToplineMembership>>`, concerns `A<O<Concern>>` | closedAt |
| execution map node | id, title, specRefName, specRefSha256, state, failReason | finishedAt, jobs, startedAt, openDecisionRequests, fanOut, sinceProgressMs | bracket1Armed | origin `O<ExecutionMapOrigin>`, creationContext `O<ExecutionMapCreationContext>`, parent `O<ExecutionMapParent>`, assignments `O<ExecutionMapAssignmentCounts>`, attests `O<ExecutionMapAttestCounts>`, closingAttests `A<O<ExecutionMapClosingAttest>>`, turns `O<ExecutionMapTurns>`, minds `A<O<ExecutionMapMind>>`, active `O<ExecutionMapActive>` | specRefName, specRefSha256, failReason, finishedAt, startedAt, fanOut, minds |
| coordination share | sessionKey, dependencyVersion | from, to, turns, wakeTurns, classedTurns, coordinationTurns, summons, algedonic, share `N` | — | byClass `M<I>` | share |
| digest members | wakeId, prompt, class, classElection, dependencyVersion | createdAt | — | — | class, classElection |
| work-item trace | dependencyVersion | — | — | workItem `O<work items>`, assignments `A<O<assignments>>`, causalChildren `A<S>`, attribution `O<Attribution>` | none |


Decision-request table note — agent return. The R7 key order places
`returnedBy`, `returnReason`, and `returnedAt` immediately after `answeredAt`
and before `rowVersion`. An agent item before return includes the null triplet.
An agent item after return has `status:"returned"`, stored string `returnedBy`,
stored string `returnReason`, and stored positive integer `returnedAt`.
Non-agent items omit all three keys. A missing agent key, a non-null pre-return
value, a null or wrongly typed post-return value, or a non-positive returned
timestamp is invalid and produces `500 projection_invalid` with no partial
item. A non-agent item containing any return key or `status:"returned"` is
invalid. The existing shared query/serializer/ordered encoder and version
source rules in the REST decision-request table note apply identically to
canonical REST and notices; legacy response shapes remain unchanged.

## Harness and provider identifiers

Harness and provider IDs are opaque strings wherever they appear on the wire,
including in historical records, catalog entries, and capability option values.
Clients SHALL accept any ID satisfying the field's declared string type and
SHALL NOT validate it against a closed list or assume a fixed set of IDs.
Clients SHALL preserve the exact value in the decoded record and display an
unrecognized ID as received. Clients SHALL use the applicable descriptor,
registry, or explicit capability fields to determine available actions and
SHALL NOT infer capability from an ID. Existing type and nullability rules
still apply. The server validates new selections using its enabled registry
and the applicable route and catalog rules.

## Enum domains

- session kind: `main|dm|custom`; session state: `active|retired`.
- message role: `user|assistant`; attentionTier: `-1|0|1`.
- messageType current producer values: `assistant|substrate|marker|agent`.
  This discriminator is one of the two open reader discriminators;
  missing and unrecognized values use the `assistant` fallback defined above.
- `TransitionMarker.kind` current producer values:
  `harness-switch|model-retune|session-restart|context-compacted`. This is the
  second open reader discriminator (TR5): a reader accepts an unrecognized kind
  string and shows the message `content`.
- tool-call status: `pending|in_progress|completed|failed`;
  `ToolCallTruncation.field`: `rawInput|rawOutput|content`. Tool-call `kind`
  is an open string, not an enum.
- work-item state: `open|iceboxed|closed|failed`.
- assignment state: `open|closed`; outcome:
  `completed|surrendered|revoked|null`.
- attest kind: `progress|completion|surrender|verdict`. `verdictKind` is the
  registered review-verdict string and is null for non-verdict attests.
- wake state: `pending|fired|canceled`; reresolve: `lineage|null`; firedBy:
  `condition|fallback|null`; classElection: `sender|classifier|batcher|null`.
- turn status: `queued|running|delivered|canceled|failed|failed_unknown`.
- artifact kind: `spec|report|doc|data|other`; artifact state:
  `in-workspace|archived|released`; recordedTurnEvidence:
  `tool-call-observed|session-concurrent|none`.
- device status: `allowlisted|pending|denied`.
- decision kind: `statute|effort|agent`; decision status:
  `open|ruled|consumed|withdrawn|superseded|answered|returned`.
  `returned` is valid only for `kind:"agent"`; statute and effort retain their
  existing status domain. This adds no transition or change to accepted retry
  behavior.
- operator-ruling-provenance state: `recorded|unknown`.
  `submittingSessionKey` is a non-null string exactly when state is `recorded`
  and is null exactly when state is `unknown`.
- topline state: `open|closed`; actor kind: `user|session`.
- execution-map origin principal: `user|session`; parent status:
  `linked|from_turn|no_turn_observed|unrecorded`. `parent.item` is non-null only
  for `linked`. An execution-map node's `state` uses the work-item state enum.
- harness-process state: `launching|running|park_requested|closed_gracefully|
  killed|kill_failed|exited`.
- identity state: `ready|relearn_conflicted`; kungfu status:
  `available|installed`.
- rail on: `tool-call`; rail mode: `gate`.
- A harness-process item carries the exact stored launch-ledger `harness`
  string and serializes it independently of the live harness catalog.
- Outside the harness-process exception and the five record families below,
  the existing catalog-membership rule for harness, provider, model, effort,
  and context is unchanged.

### Recorded selections

A recorded selection is the metadata held by a record in these fields:

| Record family | Recorded selection fields |
|---|---|
| sessions | `harness`, `provider`, `model`, `thinkingLevel`, `modelContext` |
| turns | `harness`, `model`, `thinkingLevel`, `modelContext` |
| transcript messages | `harness`, `provider`, `model`, `effort` |
| assignments | `holderHarness`, `holderProvider` |
| attests | `byHarness`, `byProvider` |

The shared serializer SHALL report these selections without checking
membership in the live harness or model catalog. A recorded ID remains
readable when the current catalog excludes it or the resident harness is
disabled. For example, a session with recorded model `retired-sonnet` and
effort `xhigh` retains both values when the live model catalog is empty.

Preserve field names, order, types, nullability, and explicitly recorded
provider values. An assignment's null `holderProvider` stays null;
a turn has no provider field. Transcript `context` remains opaque nullable
`J`. For a transcript message with no explicit provider, legacy inference
uses only retained harness and model evidence. A known single-owner adapter
may identify its provider from the retained harness. Pi requires a reserved
provider namespace in the retained model. An unknown harness or ambiguous
model retains a null provider. This inference uses neither the current
resident harness nor the live model catalog.

Declared wire shape and closed lifecycle enum checks still apply. For example,
a numeric session `model` or an unknown session `state` is malformed. REST
returns `500 projection_invalid` for a malformed projection and Firehose
emits no malformed item. Existing authorization and visibility apply, and
canonical REST and the corresponding Firehose payload use identical item
bytes. Spawn, tune, and set_harness still validate new choices at selection
time, including choices whose historical values remain readable.

## Canonical array and map order

- `org.archetypes`, `org.hosts`, skills, where, envNames, phrases,
  capabilities, efforts, conflicts, staleness, causalChildren, and all other
  set-like string arrays sort ascending by string.
- harness models and modelCatalog sort by `(provider, model)`.
- references sort by `(name, location, access-or-empty)`; modelPreferences by
  `(model, effort, context-or-empty)`; MCP servers by name; documents by path.
- transcript attachments preserve stored attachment ordinal. Assignment files,
  decision options, and opaque J arrays preserve author order.
- In the supported form, `SessionCapabilities.setHarness.options` preserves
  enabled registry order. It contains each enabled registry entry exactly
  once, with the resident harness's option disabled and every other option
  enabled.
- tool-call `truncated` sorts by `field` in the order `rawInput`,
  `rawOutput`, `content`.
- topline memberships sort by `(linkedAt, id)`; concerns by `(createdAt, id)`.
- ExecutionMap flat items, assignment-selected items, forest roots, siblings,
  and children sort by source `(createdAt,id)`. `closingAttests` sorts by
  `assignmentId`. `minds` sorts by `(model-or-empty,context-or-empty,
  effort-or-empty,harness-or-empty)`. `noItem` sorts ascending by assignment id.
- digest members sort by `(createdAt, wakeId)`. Trace assignments use the
  assignments collection order. Work trace causal children sort by id.
- `byClass`, `sessionRevisions`, and every M or J object sort keys ascending.
- The dependency vector sorts by `(resource, canonical primary-key bytes)`.
  Its digest input is canonical JSON of `[resource, primaryKey, rowVersion]`
  entries with no whitespace. ExecutionMap's non-resource entries have these
  exact types and values: `["causal events",I,I]` with both integers equal to
  one positive `causal_events.seq`; `["subagent markers",I,I]` with both
  integers equal to one positive `subagent_markers.id`; and
  `["causal events epoch","causal_events_epoch",I]` with the final integer
  equal to the stored positive epoch-millisecond value.

Any field without a declared type, nullable rule, enum value, nested key, or
order is a schema failure. A reviewed projection-field amendment must change
this file and the main R7/R7a row together. An envelope or dependency-entry
amendment must change this file and the corresponding main R4 or R9 clause
together.

A present `messageType` that is not a string is a schema failure. An
unrecognized `messageType` string or `TransitionMarker.kind` string is one of
the two enum exceptions and remains valid.
