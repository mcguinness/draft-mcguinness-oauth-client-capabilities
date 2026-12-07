# Applying the Admission Test to Existing OAuth Behaviors

Companion analysis to `draft-mcguinness-oauth-client-capabilities`. This is
analysis, not a set of registration requests. The draft registers no capability
values, and nothing here proposes amending another specification. The purpose is
to test whether the admission criterion in the draft actually discriminates, by
running it over behaviors that already exist.

Requirement levels quoted below are from the cited RFC text, verified against
the RFC rather than recalled.

## The result that organizes this

**Admissibility turns on how an extension frames what the capability unlocks,
and framing alone is not enough to save one.**

Two questions have to be asked in order, and the invariants are not redundant:

> 1. When the signal is absent, what does the server do, and is that the
>    conservative direction? (CAP-1)
> 2. Does the framing buy the signal a security-relevant concession, such as
>    scope, relaxed consent, or a longer token lifetime? (CAP-2)

A candidate can pass the first and still fail the second. DPoP nonces are the
worked example. The two framings that gate the nonce fail at different steps,
and a third framing, which selects whether to offer the nonce challenge, passes
both. Admissibility turns on separating enforcement policy, challenge
processing, and token-lifetime concessions.

### Worked example: the DPoP nonce

RFC 9449 Section 8: an authorization server "MAY supply a nonce value," and
responds to a request without one with HTTP 400 and `use_dpop_nonce`, supplying
a `DPoP-Nonce` header. The client's retry after that error carries no keyword:
the client "will typically retry the request with the new nonce value" and "is
expected to retry." Section 8.2 does make one part normative. When a successful
token response carries a `DPoP-Nonce` header, "The client MUST use the new
nonce value supplied for the next token request and for all subsequent token
requests until the authorization server supplies a new nonce." A conforming
client therefore already processes a nonce it receives on success.

Only the error-and-retry path is capability-shaped: a conforming DPoP client may
not implement it, and the authorization server cannot know before it
challenges. There is no signal for it today.

Now the two framings.

**Framing A: gate the challenge.** *"The authorization server MUST NOT send
`use_dpop_nonce` unless the client signaled nonce support."*

Absent the signal, the server accepts nonce-less proofs. RFC 9449 Section 11.2
is explicit about what nonces buy: "By providing new nonce values at times of
its choosing, the server can limit the lifetime of DPoP proofs, preventing
pre-generated DPoP proofs from being used." So removal of the signal weakens
replay protection. **Violates CAP-1.**

**Framing B: gate the reliance.** *"A client signaling nonce support permits
the authorization server to rely on nonces, and therefore to issue longer-lived
DPoP-bound access tokens."*

Absent the signal, the server follows the guidance RFC 9449 Section 11.2
already gives: "Deployments that do not utilize the nonce mechanism SHOULD NOT
issue long-lived DPoP constrained access tokens, preferring instead to use
short-lived access tokens and refresh tokens." The fallback is a more
conservative issuance posture, and it is the fallback the RFC recommends
independently of any capability mechanism. **Satisfies CAP-1, and violates
CAP-2.**

CAP-2 is explicit: "Servers MUST NOT grant scope, relax consent requirements, or
extend token lifetimes on the basis of a signaled capability." Framing B is
precisely an extended token lifetime bought with a signal. A conservative
fallback does not rescue it, because CAP-2 constrains what the signal may
purchase rather than what happens in its absence.

So both gating framings fail, for different reasons: nonce enforcement and
token-lifetime concessions are outside the capability model.

**Framing C: select the challenge.** *"The authorization server requires a
nonce by its own policy, whatever the client signals. The signal decides only
whether the server offers the `use_dpop_nonce` recovery challenge or refuses
the request."*

Absent the signal, the server refuses rather than accepting a nonce-less proof,
so replay protection is unchanged. **Satisfies CAP-1.** The signal buys no
token lifetime. **Satisfies CAP-2.** This is the selection shape of the
transaction challenge: the assurance is fixed first, and the signal chooses a
path the client can complete. It does not follow that a nonce value should be
registered. Section 8.2 already obliges clients to use a nonce delivered on
success, so whether the remaining retry path is worth a signal is a question of
usefulness, not admissibility.

The lesson is not that framing decides the verdict; it is that framing decides
the CAP-1 question and CAP-2 then does independent work. An author who
satisfies only the first has not finished, and an author who rejects every
framing on the strength of two has not looked for the third.

Worth noting that RFC 9449 Section 11.3, "DPoP Nonce Downgrade," already
carries the same instinct at the protocol level: "A server MUST NOT accept any
DPoP proofs without the nonce claim when a DPoP nonce has been provided to the
client." The RFC protects against removal after commitment; CAP-1 generalizes
that to removal before it.

## Tier 1: registry candidates

Capability-shaped, no signal today, and a framing exists that satisfies both
CAP-1 and CAP-2.

| Behavior the server may exercise | Fallback when the signal is absent | Verdict |
|---|---|---|
| Return a deferred response in place of a token or error ([DTR]) | The pre-DTR synchronous response: a token if the grant completes, otherwise an ordinary error | Clean |
| Return a transaction authorization challenge ([TXN-CHALLENGE]) | Deny the operation. | Clean in principle; see below |
| Return `redirect_to_web` at the authorization challenge endpoint ([FIRST-PARTY-APPS]) | Refuse the authorization; see the sweep below | Clean only under the deny framing, which the draft does not state |

Two observations.

DTR is the cleanest case in OAuth. The fallback is not merely conservative, it
is literally the status quo the draft sets out to improve on: a synchronous
token or error response instead of a deferral. Nothing is weakened by removal.

The transaction authorization challenge draft **does not currently state its
fallback.** It says a protected resource "MUST NOT return a transaction
authorization challenge unless" the capability is signaled, but not what the
resource does instead. Denying the operation is the obviously safe reading and
almost certainly the intent, but the draft leaves it unwritten. Under the
draft's Requirements for Extension Specifications, an extension must define a
safe absent-signal fallback, so this is exactly the gap the requirement is
meant to catch.

## Tier 2: needs no gating signal, and why

This tier matters more than tier 1. A registry that admits everything is worth
nothing; the credibility of the mechanism rests on rejecting most candidates.

**Gating and selecting are different questions, and this tier answers only the
first.** Gating asks whether issuing a behavior would break an unprepared client
or weaken a security property. Selection asks, among paths that all clear the
required assurance, which one the client can carry to completion. Everything
below is safe to issue unconditionally, which settles the gating question and
leaves the selection question open. Step-up is where that matters; see
[Selection candidates](#selection-candidates) after this tier.

- **Step-up authentication (RFC 9470).** `insufficient_user_authentication` is
  carried in `WWW-Authenticate` per RFC 6750, so a client that does not recognize
  the error code sees a generic 401. It fails closed, and the resource server can
  challenge unconditionally, so **no signal is needed for gating.** It does not,
  however, degrade gracefully, which an earlier version of this note claimed. RFC
  9470 anticipates the failure itself: its recommended behavior "will help prevent
  clients getting stuck in a loop where the authorization server keeps returning
  tokens that the resource server already identified as not meeting its
  requirements." That mitigation is authorization-server side and engages only
  where the client relayed `acr_values` from the challenge into its authorization
  request, which is exactly what a non-implementing client does not do. So the
  loop is real for precisely the clients that cannot handle the challenge. See
  [Selection candidates](#selection-candidates).
- **Adding a parameter to a response, generally.** RFC 6749 Section 4.1.2
  requires clients to ignore unrecognized authorization response parameters and
  Section 5.1 requires the same for token response members, so delivery is safe
  for any conforming client and needs no gate. This rule disposes of RFC 9207
  and of [RESOURCE-TOKEN-RESP], which returns a `resource` parameter so a client
  can confirm which resource its token is valid for: what it needs is a way for
  clients to learn that a server implements it, which is server metadata rather
  than a client capability. Both were classified as candidates in earlier
  revisions of this note. The recurring error was treating a deployed
  population of strict parsers as evidence that a change is not additive, when
  it is evidence of non-conformance, which the mechanism deliberately does not
  address.
- **Issuer identification (RFC 9207).** Additive on paper: RFC 6749
  Section 4.1.2 requires clients to ignore unrecognized response parameters, and
  RFC 9207 Section 2.4 leans on exactly that. No signal needed, and none is
  possible as written, because support is advertised by a per-issuer metadata
  boolean and clients that read it MUST reject responses lacking `iss`, making
  the feature all-or-nothing per issuer. In deployment it nonetheless breaks
  clients coded to reject unexpected parameters, which is non-conformance the
  mechanism deliberately does not address. An earlier revision of this note argued the counterfactual, that a capability
  could have gated `iss` on a client signal with the signaling client rejecting
  non-delivery. That is withdrawn. It rested on clients that violate RFC 6749
  Section 4.1.2, and on a delivery guarantee the mechanism does not provide,
  since a server retains discretion over whether to exercise optional behavior.
  What survives is a design lesson for extension authors, now in the draft's
  Requirements for Extension Specifications: coupling a client-affecting
  behavior to a per-issuer metadata flag that clients must key on forecloses
  incremental rollout.
- **Endpoint selection is already the signal.** Device authorization
  (RFC 8628), pushed authorization requests (RFC 9126), the authorization
  challenge endpoint, token exchange (RFC 8693). Calling the endpoint is proof
  the client implements the flow. A capability value would be redundant with
  the request itself.
- **Client-initiated features.** `authorization_details` (RFC 9396), resource
  indicators (RFC 8707), `response_mode`, and the OpenID Connect `prompt`,
  `display`, and `ui_locales` parameters. The client asks for the behavior; a
  server that responds within what was requested cannot surprise it. Request
  Object encryption (`request_object_encryption_alg` and `_enc`) belongs here
  too: it describes what the client produces, not a response it must process.
- **Presence is the signal.** The DPoP proof itself (RFC 9449), client
  attestation headers. The artifact's presence proves the capability, which is
  why any DPoP capability would concern the nonce challenge, not DPoP itself.
- **Mandatory-to-implement conformance.** Anything a specification requires
  clients to support is not a capability; signaling it is redundant. RFC 9449
  makes using a nonce delivered on success a MUST (Section 8.2) but leaves the
  error-and-retry path without a keyword, so only that path could need a
  signal.

## Selection candidates {#selection-candidates}

A behavior can be safe to issue unconditionally, and therefore need no gating
signal, while still being one a server should not pick blind. That is the case
your resource server hits when several challenge paths are open to it: all of them
clear the assurance bar, and the question is which one the client can finish.

**Step-up authentication (RFC 9470)** is the first such candidate. Issuing
`insufficient_user_authentication` is always safe. But a client that does not
relay `acr_values` back into an authorization request loops, per RFC 9470's own
warning quoted above, and the specification's mitigation does not reach it. A
resource server deciding between a step-up and a transaction authorization
challenge therefore has a real reason to know, and it is not a convenience: the
difference decides whether the operation completes at all.

It passes the other filters, which is why it is a candidate and not a near miss.
CAP-1 holds, since absence means the server picks another qualifying path or
refuses, and nothing is weakened. CAP-2 buys nothing. And discovery-first cannot
rescue it. A per-request risk decision is not the obstacle: a server could
advertise that it may challenge and require clients to process a challenge when
one arrives, as ABCA does for challenges it supplies in any response (Section 6
of [ABCA]). The obstacle is the installed base. RFC 9470 is deployed and makes
relaying `acr_values` only a SHOULD (Section 4), so a new advertisement would
not tell the resource server which existing clients do it. The retry after a
DPoP `use_dpop_nonce` error is in the same position.

Note the carrier consequence. Client metadata supplies no default at a protected
resource, so selection at a resource server reads the HTTP field and any
out-of-band knowledge an extension defines. A client that wants its paths chosen
well sends the field on resource requests, unless such out-of-band knowledge
already covers it; a metadata default cannot serve this use.

## Tier 3: capability-shaped but already served by static client metadata

For these the question is not shape (they are all genuinely "what I can
process") but whether per-request or per-instance variation matters. Mostly it
does not, and the existing static field is the right answer.

- **Response encryption.** `id_token_encrypted_response_alg` and `_enc`, and
  `userinfo_encrypted_response_alg` and `_enc`; all registered client metadata
  in the IANA OAuth Dynamic Client Registration Metadata registry. Instances of
  one client can differ here: they add support for an algorithm at different
  times, as [OSKAN] shows for signatures, and can hold different decryption
  keys. The registered values are still requirements: [OIDC-REG] Section 2
  defines `id_token_encrypted_response_alg` as the algorithm "REQUIRED for
  encrypting the ID Token issued to this Client", and a `client_capabilities`
  signal does not override it. Static metadata stays correct until an
  extension defines a per-instance encryption selector, which would have to
  define algorithm selection, recipient-key selection, and precedence over
  registration. A client requesting one advertised algorithm suits a
  parameter that names it directly (the draft's Eligibility section).
- **Logout.** `frontchannel_logout_uri`, `backchannel_logout_uri`,
  `frontchannel_logout_session_required`,
  `backchannel_logout_session_required`; also registered client metadata. These
  carry endpoints, so they are inherently per-registration rather than
  per-request.
- **CIBA token delivery mode.** `backchannel_token_delivery_mode` (poll, ping,
  push) is defined in the CIBA specification as client metadata. Note it is
  *not* in the IANA OAuth Dynamic Client Registration Metadata registry; only
  the server-side `backchannel_token_delivery_modes_supported` appears, in
  authorization server metadata. Ping and push require a client notification
  endpoint, so per-registration is correct here too.

**The boundary case.** Variation matters when a single registered client has
heterogeneous instances, which is why a request-level signal overrides the
default in the draft's section on determining the effective capability set.
That replacement applies to capability values, including a default declared in
`client_capabilities` metadata. It does not override other registered
metadata, such as the encryption algorithms above. Moving a tier 3 field to
per-instance selection takes an extension that defines the selector and its
precedence over the registered value, as [OSKAN] does for ID Token signing,
where `id_token_signing_alg`, when the provider honors it, overrides the
registered `id_token_signed_response_alg`. OSKAN's scope excludes encryption.

## CIMD: no capability values, but a carrier that needs care

Taking the direct question first: **CIMD needs no capability value.**

CIMD introduces no new response behavior. The -02 draft does not define new
response fields, error codes, or challenges beyond ordinary OAuth 2.0; the
authorization server fetches metadata from the `client_id` URL and otherwise
runs OAuth unchanged. There is nothing an authorization server might return to
a CIMD-identified client that the client could fail to process, so there is
nothing to gate.

CIMD is also already self-signaling in the tier 2 sense. A `client_id` that is
an `https` URL *is* the declaration that the client speaks CIMD, and the
server-side half is advertised as `client_id_metadata_document_supported` in
authorization server metadata. A capability value would duplicate the
`client_id` itself. CIMD therefore belongs in tier 2.

What is worth attention is CIMD as a *carrier* for other capabilities, where
three of its properties cut against the client metadata field.

- **Public by construction.** The Client Identifier URL "MUST use the `https`
  URL scheme" and any authorization server fetches the document from it.
  Publication is the mechanism, not a deployment choice. The draft's Privacy
  Considerations advise that clients treating their capability set as sensitive
  "SHOULD NOT publish the set in public client metadata"; for a CIMD client that
  advice resolves to "use the request parameter," because the carrier has no
  non-public variant.
- **Uniform across instances by construction.** CIMD does not address
  per-instance variation: each Client Identifier URL is one client identity and
  its metadata applies uniformly to every use of that URL. The draft's Client
  Metadata Declaration section already forbids declaring a capability unless
  every instance covered by the metadata can process the enabled behavior or
  overrides the default, and notes that clients whose instances differ can
  omit the field instead. For CIMD that is not an edge case; it is the default
  for any software deployed more than once, which is the population the
  draft's Clients Without Prior Registration section holds up as its
  motivation. The metadata carrier is thus usually the wrong choice for
  precisely the clients that motivate the mechanism.
- **Stale by construction.** An authorization server "MAY cache the client
  metadata" and "SHOULD respect HTTP cache headers ... but MAY define its own
  upper and/or lower bounds on an acceptable cache lifetime as well." A client
  that edits its document cannot know when the change takes effect and cannot
  bound the delay.

None of this breaks anything, because the request parameter is authoritative for
each request. The conclusion is one of emphasis: **for CIMD-identified clients
the request parameter is the primary carrier, and the metadata field is a narrow
optimization**, appropriate only where a capability is non-sensitive and
genuinely universal across every deployment of the software.

## Client attestation: not a capability, and a counter-example worth copying

Attestation-based client authentication ([ABCA]) is not a capability candidate,
for the ordinary reason: it is a client authentication method. It is negotiated
by `token_endpoint_auth_method` on the client side and discovered through
`token_endpoint_auth_methods_supported` containing `attest_jwt_client_auth` on
the server side. Both directions are already covered by existing mechanisms, and
per-request presence of the `OAuth-Client-Attestation` and
`OAuth-Client-Attestation-PoP` fields is self-signaling. Tier 2.

The interesting part is ABCA's **challenge**, because it is the same mechanism
shape as the DPoP nonce: a server-issued freshness value the client must echo
in a proof. The two inclusion obligations match. ABCA says "If a Challenge is
provided, the Client MUST include it in the proof of possession" (Section 6).
RFC 9449 Section 4.2 says that when a server provides a `DPoP-Nonce` header in
a response, "the DPoP proof MUST also contain" it, and that includes a nonce
delivered with a `use_dpop_nonce` error. Neither obligation says whether the
client retries. What differs is the retry and the server's options: after a
`use_attestation_challenge` error a client "SHOULD retry the request once",
ABCA defines what happens if it does not, and a server can advertise a
challenge endpoint. RFC 9449's retry has no keyword.

| | DPoP nonce (RFC 9449) | ABCA challenge ([ABCA] -12) |
|---|---|---|
| Server advertises that it uses the mechanism | No; the server challenges reactively | Partly. "Support for Challenges is OPTIONAL", and a server that offers a challenge endpoint "MUST signal support for the challenge endpoint" in its metadata (Section 6.3) |
| Client-side requirement | Split. A proof "MUST also contain" a nonce the server supplied, including one delivered with an error (Section 4.2), and after a successful response "The client MUST use the new nonce value supplied for the next token request" (Section 8.2). The retry after a `use_dpop_nonce` error is non-normative: "will typically retry", "is expected to retry" | Normative for a challenge the client holds: "A Client MUST include the most recently received Challenge". A client without one "SHOULD obtain a Challenge from that endpoint", and after a `use_attestation_challenge` error "SHOULD retry the request once" (Section 6; -10 said "MUST retrieve") |
| Can the server know in advance whether the client will cope? | For a nonce the client holds, yes: Sections 4.2 and 8.2 oblige the client to use it. Whether it retries after a `use_dpop_nonce` error, no | For a challenge the client holds, yes: the client must use it. Whether a client fetches one up front or retries after an error, only by the SHOULDs |
| Capability value needed? | Not to gate nonce enforcement (fails CAP-1) or to buy token lifetime (fails CAP-2). Offering the recovery challenge passes as a selection; whether it is worth a value is a separate question, see above | No. A value would be admissible as a selection, as for the DPoP recovery challenge, but would add little; see below |

Version -10 went further. It made retrieval a MUST conditioned on the
advertised endpoint ("the Client MUST retrieve a challenge and MUST use this
challenge"), let resource servers offer the endpoint through protected
resource metadata (RFC 9728 is registered alongside RFC 8414 for
`challenge_endpoint`), and applied the challenge to DPoP proofs. Version -12
keeps the resource-server endpoint but relaxes retrieval to a SHOULD and
confines the challenge to the Client Attestation PoP JWT, using
`use_dpop_nonce` and `DPoP-Nonce` in the DPoP combined mode. Its challenge
endpoint does return a fresh `DPoP-Nonce` when the server uses DPoP nonces,
"both when using the DPoP combined mode ... and when using DPoP independently
of this specification" (Section 6.3), so any DPoP client can obtain a nonce up
front. Nothing obliges a DPoP client to do so, however, so a server still
cannot tell which deployed DPoP clients will.

ABCA also covers the reactive case: a fresh challenge may arrive on any response
in the `OAuth-Client-Attestation-Challenge` field (Section 6.2), and "A Client
MUST include the most recently received Challenge" (Section 6), as RFC 9449
Section 4.2 requires for a supplied nonce. After a `use_attestation_challenge`
error, a client "SHOULD retry the request once" and "MUST NOT retry
indefinitely" (Section 6), where RFC 9449's retry has no keyword.

Whether the challenge would be worth a capability value is a question of
usefulness, separate from the comparison above. A value would be admissible as
a selection, as the DPoP recovery challenge is, but it would add little here: a
conforming client already SHOULD retry once, a client that does not gets the
error ABCA defines, and a server that wants to avoid the round trip can offer
the challenge endpoint. For the DPoP nonce, a retry with no keyword leaves the
server less to rely on, which is why the recovery challenge there remains an
open question of usefulness rather than a settled no.

**The general rule** that ABCA -10 illustrated is more useful than the
capability candidate itself, because it bounds the registry:

> Server-side discovery plus a conditional client requirement is an alternative
> to a capability signal. Where an extension can express the client-side
> behavior as a MUST conditioned on something the server advertises in its own
> metadata, it should do that instead of registering a capability.

Version -12 shows where the rule stops: a specification can decline to make the
behavior mandatory, as ABCA now does for retrieval, and then the server is back
to reacting. A capability is what remains when the client-side behavior cannot
be made mandatory, because it is genuinely optional for the client on grounds
of platform, cost, or deployment shape, and the server therefore cannot
discover conformance. ABCA, still a draft, could write its client obligations
into the specification, and a client that adopts it takes them on. That the
server decides per request was no obstacle: ABCA's challenges also arrive
dynamically, in errors and in other responses (Section 6 of [ABCA]). RFC 9449
cannot now take the same route for the retry after a `use_dpop_nonce` error,
because deployed clients were never required to retry ("will typically
retry"), and a new advertisement would not tell a server which of them do.

What remains of the DPoP nonce splits three ways. Enforcing a nonce stays
outside this mechanism: a removable signal cannot gate it (CAP-1) or buy a
longer token lifetime (CAP-2). Using a nonce delivered in a successful response
needs no signal, because Section 8.2 already requires it. Offering the
`use_dpop_nonce` recovery challenge, where policy already requires a nonce and
refusal is the fallback, is admissible as a selection; whether it is worth a
value is a question of usefulness, not admissibility.

### Attestation as a carrier for capabilities

The Client Attestation JWT permits extension claims ("The JWT MAY contain
other claims. All claims that are not understood by implementations MUST be
ignored"), so nothing stops an implementer from putting a capability set in one.
The draft's admission test already answers this: a value one would want attested
is not a capability. It is worth stating why, because there is a real argument
on the other side.

The argument for it is granularity. An attestation carries `cnf`, the Client
Instance Key, so it is instance-scoped, and instance-level variation is exactly
what the draft's replacement semantics exist to handle. An instance-scoped
signed carrier looks like the right shape.

It is the right granularity and the wrong lifetime, and the signature buys
nothing. An attestation is minted by an issuer at a point in time and reused
across requests for its validity period, so a capability inside it is immutable
for that window, which defeats a per-request override, the very thing
instance-level signaling is for. And CAP-3 forbids a server relying on a
capability signal being truthful, so the signature adds no license to trust it.
The attestation issuer is also poorly placed to vouch for a runtime processing
property of a particular invocation. The request parameter provides the same
granularity, at the right lifetime, at lower cost.

## Sweep of active working group drafts

Every active OAuth working group draft, as listed on the datatracker. The
question asked of each is narrow: does it define behavior an authorization
server or resource server returns *to a client* that a non-implementing client
could fail to process, with a client-side requirement weak enough that the
server cannot assume conformance?

The frame is the OAuth *client* specifically. A draft can define plenty of new
behavior between other parties and still be "no" here: `transaction-tokens`, for
example, concerns a resource server calling a token service, which is real
surface but not client-facing.

The `Basis` column records how far the draft was actually read, because the
verdicts are not all equally well-evidenced.

| Draft | New client-facing server behavior? | Verdict | Basis |
|---|---|---|---|
| `attestation-based-client-auth` | Challenge, with a client MUST to include a challenge it holds (as RFC 9449 has for nonces), a retry SHOULD, and an advertised challenge endpoint | No capability needed; see the attestation section | Targeted read at -10; challenge text rechecked at -12 |
| `client-id-metadata-document` | None; an `https` `client_id` self-signals | No | Targeted read at -02 |
| `first-party-apps` | **`redirect_to_web`**, client fallback non-normative, no AS guidance if the client cannot | **Tier 1 candidate**, conditionally; see below | Targeted read at -04 |
| `refresh-token-expiration` | `refresh_token_timeout`, `authorization_expires_in`; additive, no client MUST to process | No; additive and ignorable | Targeted read at -03 |
| `status-list` | None; token format plus verifier-side status resolution | No | Targeted read at -21 |
| `identity-assertion-authz-grant` | Assertion grant; client-initiated | No | Triage on scope |
| `identity-chaining` | Cross-domain token exchange; client-initiated | No | Triage on scope |
| `rfc7523bis` | JWT client auth and assertion grants; client-initiated | No | Triage on scope |
| `spiffe-client-auth` | Client authentication method | No | Triage on scope |
| `transaction-tokens` | Internal trust-domain exchange; not client-facing | No | Triage on scope |
| `v2-1-15` | Consolidation; removes rather than adds | Not applicable | Triage on scope |
| `security-topics-update` | Best current practice | Not applicable | Triage on scope |
| `browser-based-apps` | Best current practice | Not applicable | Triage on scope |
| `cross-device-security` | Best current practice | Not applicable | Triage on scope |
| `rfc8725bis` | Best current practice | Not applicable | Triage on scope |
| `sd-jwt-vc` | Credential format | Not applicable | Triage on scope |

**One of sixteen** yields a new gating candidate. That ratio is the answer to
"won't you end up registering everything." The mechanism is narrow because the
qualifying conditions are narrow: the behavior has to change what the client
receives, be genuinely optional for the client, and be undiscoverable from server
metadata.

The ratio measures gating only, and so understates the candidate set. Selection
admits values for behaviors that are safe to issue but may not complete, and
step-up is the first of those; see [Selection candidates](#selection-candidates). The sweep was not
re-run against the selection criterion, so that count is not established here.

### The candidate: `redirect_to_web`

At the authorization challenge endpoint an authorization server may return
`error: redirect_to_web`, optionally with a `request_uri` and `expires_in`, when
it needs to interact with the user directly: "based on a risk assessment, the
introduction of a new authentication method not supported in the application, or
to handle an exception flow such as account recovery."

The client-side requirement is non-normative: "If no `request_uri` is returned,
the client is expected to initiate a new OAuth Authorization Code flow with
PKCE." And the capability is genuinely optional in a way the earlier examples
are not: a client with no usable browser (a kiosk, a headless deployment, an
autonomous agent with no interactive surface) cannot perform the fallback at
all, however well written it is.

The two framings behave as before:

- **Gate the error.** "The authorization server MUST NOT return
  `redirect_to_web` unless the client signaled browser-fallback support." Absent
  the signal the server must complete authentication in-app regardless, skipping
  the risk-triggered step-up or the new authentication method it had judged
  necessary. **Weaker user authentication. Violates CAP-1.**
- **Gate the escalation, refuse otherwise.** Absent the signal the server
  returns a terminal error: it cannot perform the interaction it requires, so it
  declines to authorize. **Satisfies CAP-1.**

What makes the omission striking is that the error's own definition nearly
forces the safe answer. `redirect_to_web` means "The request is not able to be
fulfilled with any further direct interaction with the user". The server has
already concluded that in-app interaction is insufficient. If it may not send the
error and cannot finish in-app, refusing is the only CAP-1-safe move left. The
draft never says so. Verified against the -04 text: the only client-side
normative statements near `redirect_to_web` concern PKCE, and nothing addresses a
client that cannot reach a browser.

### The systematic finding

The same omission appears in two forms, and a third draft shows the
alternative:

- `txn-challenge`: an existing signal gate with an unspecified fallback. A
  protected resource "MUST NOT return a transaction authorization challenge
  unless" signaled, with no statement of what it does instead.
- `first-party-apps`: a potential capability whose unavailable behavior needs
  consideration. It defines `redirect_to_web` without conditioning it on any
  client signal, and gives no guidance for a client that cannot fall back to a
  browser.
- `attestation-based-client-auth` at -10 avoided the problem by making
  retrieval of a challenge a MUST conditioned on a metadata advertisement,
  which removed the absent case rather than defining it. Version -12 relaxes
  retrieval to a SHOULD and defines the absent case: an error carrying a fresh
  challenge, a SHOULD to retry once, and a MUST NOT to retry indefinitely.

This is the strongest available argument for the `Absent-Signal Behavior`
registry field. It is not process overhead: it catches an omission that
extension authors make consistently. Authors specify what a signal or behavior
turns *on* and leave what happens when it is *off* implicit, and the implicit
answer is nearly always "proceed without it," which would be the
CAP-1-violating direction in both cases above once a gate exists. Requiring the
fallback at registration time forces the
question while there is still a designated expert reading the answer.

## What this changes in the draft

Three findings, in descending order of consequence.

1. **The fallback framing in Requirements for Extension Specifications is
   load-bearing, not editorial.** Stating the invariant as "the behavior
   enabled MUST NOT be necessary to enforce a security property" would have
   excluded the transaction challenge, which is a sound candidate; stating it
   as "the absent-signal fallback must itself be safe" admits it correctly and
   tells an extension author what to write. CAP-2 then removes what CAP-1 alone
   would let through, as the reliance framing of the DPoP nonce shows.

2. **Registry entries should record the absent-signal fallback, not only the
   enabled behavior.** CAP-1 is unverifiable at registration time without it,
   and a designated expert cannot apply the criterion to a description that
   says only what the capability turns on. Adding this as a registry field
   makes the invariant checkable rather than aspirational.

3. **Unstated fallbacks are systematic, not incidental.** One draft specifies
   a signal gate and omits the absent case, and another defines a behavior that
   would need a capability and leaves the unavailable case open; see the sweep.
   The transaction challenge
   draft's unstated fallback is the first thing the field would have caught, which is a reasonable argument that the
   field belongs in the registry rather than in prose guidance.

Finding 2 is applied to the draft as an `Absent-Signal Behavior` registry
field. Findings 1 and 3 need no change: the former is already the current
wording, and the latter is an observation about another document.

---

[ABCA]: https://datatracker.ietf.org/doc/draft-ietf-oauth-attestation-based-client-auth
[DTR]: https://datatracker.ietf.org/doc/draft-ietf-oauth-deferred-token-response
[TXN-CHALLENGE]: https://datatracker.ietf.org/doc/draft-rosomakho-oauth-txn-challenge
[FIRST-PARTY-APPS]: https://datatracker.ietf.org/doc/draft-ietf-oauth-first-party-apps
[RESOURCE-TOKEN-RESP]: https://datatracker.ietf.org/doc/draft-mcguinness-oauth-resource-token-resp
[OSKAN]: https://dickhardt.github.io/oskan/main.html
[OIDC-REG]: https://openid.net/specs/openid-connect-registration-1_0.html#ClientMetadata
