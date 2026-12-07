# Proposed Adoption by the Motivating Drafts

Companion to `draft-mcguinness-oauth-client-capabilities`. It proposes how the
two extensions that motivated the draft could use its mechanism; adopting a
mapping is for each extension's authors. The draft keeps a summary table in
"Applying This Specification to Existing Drafts". Section names refer to the
draft unless a section of another document is named.

## Deferred Token Response

References are to [DTR] -01.

### Token request signal

`completion_mode=deferred` would become `client_capabilities` containing
`accept-deferred-response`, and `deferred_interactive` would become a second
value that takes effect only together with it. The second value signals that
the client can also surface an interaction, and alone it enables nothing,
since the authorization server still defers only when
`accept-deferred-response` is in the token request's effective set ("Scope of
a Signal"). The adoption would state that dependency ("What an Extension
Defines"). A server that keeps `completion_mode` alongside the value is shown
under [Coexistence with the existing signal](#coexistence-with-the-existing-signal).

### Pre-token hint

The pre-token hint of DTR would map to an advance declaration: the value in
the preceding request's effective set when that set comes from its
`client_capabilities` parameter ("Determining the Effective Capability
Set"). A metadata default is not an advance declaration: the client did not
send it, and
counting it could put the grant on a deferral-aware path that a less-capable
instance redeeming the code cannot complete. Where that request goes to an
endpoint other than the authorization or pushed authorization request
endpoint, such as the device authorization endpoint, DTR would define the
request parameter there ("Request Parameter"). The authorization server can
act on a declaration for the originating grant as Section 5.2 of DTR
describes for a hint, provided the assurance the grant requires is decided
without it ("Selecting Among Alternatives") and no consent requirement is
relaxed (CAP-2).

The rule in Section 5.2 of DTR that a token request omitting `deferred` after
a hint is rejected with `invalid_request` would not carry over to the
declaration. Omitting a value declared earlier is not, by itself, grounds
for rejecting the token request ("Scope of a Signal"): a token request whose
effective set lacks the value, including one that sends `none`, is handled under
that set and the absent-signal behavior, whether or not the server acted on
the declaration. The server can still return an error when no path can
complete, such as while a verification it started is still pending; a stored
record that the client sent the declaration is not such a reason.
Leaving the value out of the token request's effective capability set rules
out deferral but does not guarantee success.

### Clients that send DTR's own hint

The native hint and the proposed declaration have different outcomes:

- A client that sends DTR's native hint, `completion_mode=deferred` on the
  preceding request, has to send `completion_mode=deferred` on the token
  request as well. Under Section 5.2 of DTR, a token request that omits it
  after the hint is rejected with `invalid_request`. Sending only
  `client_capabilities=accept-deferred-response` does not satisfy that rule
  at a server built to DTR -01.
- The hint is optional. A client that sends no hint can opt in at the token
  endpoint alone, choosing the signal by what the server advertises, as the
  coexistence table below shows.
- A client that sends only the advance declaration,
  `client_capabilities=accept-deferred-response` without
  `completion_mode=deferred`, on the preceding request is not bound by the
  rule in Section 5.2 of DTR: its token request is handled under its own
  effective set, as the previous section describes. A client that sends both
  is bound by it.

The difference also matters on the front channel. A party that injects
`completion_mode=deferred` into an authorization request can make the token
request of a client that never sent the hint fail with `invalid_request`. An
injected declaration cannot cause that error, though it can steer the grant
onto a path that a token request without the value cannot complete.

### Discovery and registry

The proposed single-purpose registry is subsumed by the draft's "OAuth Client
Capabilities Registry", and the `deferred_token_response_supported`
authorization server metadata Boolean would be subsumed by
`client_capabilities_supported` containing the value. The two do not show the
same thing. Section 5.1 of DTR requires a server that publishes metadata to
advertise the Boolean, so a server built to DTR advertises it while ignoring
`client_capabilities`. Only `client_capabilities_supported` containing the
value shows that a server recognizes the capability value ("Discovery"). How
the two signals coexist is for DTR to specify ("What an Extension Defines");
the next section shows one choice.

### Coexistence with the existing signal

An extension that adopts a capability value in place of its own signal meets
servers and clients built to its earlier form. This example uses the
deferred-response mapping above, with one precedence choice that DTR would
have to make for itself ("What an Extension Defines").

A legacy-only server implements DTR as published. It advertises
`deferred_token_response_supported`, may defer when `completion_mode` includes
`deferred`, and ignores `client_capabilities` as an unrecognized parameter. A
dual-support server also lists `accept-deferred-response` in
`client_capabilities_supported`. Under the illustrative precedence rule, it may
defer when the token request's effective set contains the value, or when the
request carries no request-level signal ("Determining the Effective Capability
Set") and its `completion_mode` includes `deferred`. In the second case the
deferral comes from the extension's own parameter, not from an effective set.
That is why this server, unlike the one in the draft's "Worked Adoption" and
"Illustrative Registry Entry", can defer a request whose effective set lacks
the value: there `completion_mode` is retired.

The client instructions and the table below assume that the preceding request
carried no hint in either form: neither `completion_mode=deferred` nor
`accept-deferred-response` in `client_capabilities`. After the native hint,
the client repeats `completion_mode=deferred` on the token request whatever the
server advertises, because Section 5.2 of DTR rejects a token request that
omits it ([Clients that send DTR's own hint](#clients-that-send-dtrs-own-hint)).
After the mapped hint, the token request's effective set has to contain the
value ([Pre-token hint](#pre-token-hint)).

An old client sends `completion_mode=deferred`. A new client sends
`client_capabilities=accept-deferred-response` to a server that lists the
value, `completion_mode=deferred` to a server that advertises only the
Boolean, and both to a server whose metadata it does not have. Each request in
the following table comes from a client that can process a deferred response,
except the last:

| Token request carries | Legacy-only server | Dual-support server |
|---|---|---|
| `completion_mode=deferred` | May defer | May defer |
| `client_capabilities=accept-deferred-response` | Does not defer | May defer |
| Both of the above | May defer | May defer |
| `completion_mode=deferred` and `client_capabilities=none` | May defer | Does not defer |

The last request is the conflict: a client sends `none` to withdraw the
capability, while a library it uses still adds `completion_mode=deferred`. The
dual-support server does not defer it. The request carries a request-level
signal, so `completion_mode` is not consulted, and the effective set is empty;
the server completes the request synchronously or returns an error under the
grant's rules. The legacy-only server ignores `none` and may defer anyway,
which this client cannot process. A client therefore withdraws the capability
from a legacy-only server by omitting `completion_mode` as well.

## Transaction Authorization Challenge

References are to [TXN-CHALLENGE] -01.

`Accept-Txn-Challenge: ?1` would become
`OAuth-Client-Capabilities: txn-challenge`, and the Boolean would become
membership of `txn-challenge` in the request's effective set ("Determining the
Effective Capability Set"). Out-of-band knowledge of support applies only when
the request carries no valid field with at least one member.

---

[DTR]: https://datatracker.ietf.org/doc/draft-ietf-oauth-deferred-token-response
[TXN-CHALLENGE]: https://datatracker.ietf.org/doc/draft-rosomakho-oauth-txn-challenge
