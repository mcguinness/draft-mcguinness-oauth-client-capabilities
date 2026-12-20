# Proposed edits to OAuth Transaction Authorization Challenge -01

These edits target [draft-rosomakho-oauth-txn-challenge-01][TXN]. Add a
normative reference to [OAuth 2.0 Client Capabilities][CC] as
CLIENT-CAPABILITIES if adopted. Requirement words below belong to the
proposed transaction challenge text.

## Replace Section 4.1

### Challenge capability signal

The `txn-challenge` value in the `OAuth-Client-Capabilities` field
[CLIENT-CAPABILITIES] signals support for transaction authorization
challenges and binding-key establishment on this protected resource request.

~~~ http
OAuth-Client-Capabilities: txn-challenge
~~~

An agent MUST NOT signal this value unless it can relay the challenge to a
client able to validate it and present it to an authorization server.
The protected resource MUST NOT send a transaction authorization challenge
or a response requesting establishment of a binding key (Section 4.4.2)
unless at least one of these conditions holds:

- The effective capability set for the request contains `txn-challenge`.
- The resource knows independently that the client supports this
  specification, for example through deployment configuration covering the
  components that process the response.

The resource evaluates these conditions for each request, including a
retry with a binding key. The agent repeats the signal on that retry if
it relies on the field to establish support. The absence of a usable field
leaves independent evidence of support unaffected.

If neither condition holds, the resource MUST refuse an operation requiring
transaction authorization unless it can obtain that authorization by
another acceptable means. A positive indication provides no evidence of
approval. Sections 4.3 through 4.7 and 6.2 apply unchanged.

A protected resource MAY advertise `txn-challenge` in
`client_capabilities_supported` in its resource metadata. This advertises
the field encoding. Section 5.3 defines authorization server discovery for
the transaction grant.

## Section 4.4.2 and examples

Replace the reference to a true Boolean before Figure 5 with the following
sentence.

> An agent signaling `txn-challenge` can include a DPoP proof on its first
> request to avoid a `binding_key_required` round trip.

Use the field from Section 4.1 in Figure 6. Retain the original token,
proof and `ath` rules. Add `Vary: OAuth-Client-Capabilities` to the
responses in Figures 3 and 5 when the field affects response selection.
Apply the same cache rule to a refusal that depends on omission.

## Sections 5.1 through 5.3

The field migration works independently of DTR adoption. With DTR -01,
keep the existing token request and metadata. If DTR also adopts the
[proposed parameter mapping](deferred-token-response.md), replace the
`completion_mode` entry in Section 5.1 with the following text.

> A client SHOULD include `accept-deferred-response` in
> `client_capabilities` on the transaction authorization grant request
> because approval often takes time. It can additionally signal
> `deferred-interactive` when it can present an interaction. Without
> DTR opt-in, the server MUST NOT defer. If synchronous approval is
> unavailable, it MUST return `access_denied`. The client can retry with
> DTR opt-in.

Change Figure 8 to use `&client_capabilities=accept-deferred-response`.
In Section 5.2 use DTR's opt-in test, including its transition rules.
Leave the pending states, interaction URI, polling, notification,
cancellation and key-binding rules intact. Retain the Section 5.3
`grant_types_supported` entry and `deferred_token_response_supported`.
A resource signal never opts a token request into DTR.

## Addition to Section 7

Forged assertions can elicit challenges, induce approval prompts or cause
unnecessary binding-key exchanges. Bound outstanding challenges and repeated
prompts. A relay can present a challenge to the wrong person. Validate the
challenge, obtain the necessary approval, and verify the resulting token
against the transaction, authorization details, requester context and any
required key before accepting the operation. Removing the field can prevent
an interaction but cannot remove the need for approval.

## Section 8 and references

Replace the field registration in Section 8.1 with this request to the
OAuth Client Capabilities registry. Update the Section 8 summary to name
the value and preserve the remaining registrations. Remove the references
to the HTTP field registry and Structured Fields once the legacy field
definition is retired. Update the DTR parameter cross-reference only if
DTR also migrates.

| Capability value | Description | Applicability | Specification | Change controller | Status |
|---|---|---|---|---|---|
| `txn-challenge` | Client can handle transaction challenges and binding-key establishment | Protected resource requests (HTTP field), including a retry after key establishment | Transaction Authorization Challenge Section 4.1 | Authors of the specification | current |

## Transition and author review

A dual resource keeps the legacy Boolean parser and accepts a true
`Accept-Txn-Challenge` as another independent indication. False, absent
or invalid contributes nothing. Parse the List separately. A positive
indication in either encoding suffices. A sender relying on withdrawal
omits both, subject to independent evidence of support. Vary on both fields
when both affect selection, or use `Vary: *`. Existing agents keep using the
Boolean until the resource supports the common field. A browser-based agent
that sends both fields cross-origin needs the resource to allow both in its
CORS preflight; if either is disallowed, the preflight fails and the request
is not sent.

Consider an agent that can relay a transaction challenge and use an
existing sender-constrained token but cannot establish a new binding key.
Can it signal `txn-challenge` when its token already supplies the required
binding? What if it presents a bearer token and the resource can request
a DPoP retry under [Section 4.4.2][key]? The answer determines which
processing abilities the single value covers on each request.

The [Section 5.2 editor's note][binding] identifies a separate conflict
between the key for the polling credential and the key for the issued
token when they differ. The authors need to resolve it in the underlying
specifications. Neither signal selects a key or changes either document's
binding rules.

[TXN]: https://datatracker.ietf.org/doc/html/draft-rosomakho-oauth-txn-challenge-01
[key]: https://datatracker.ietf.org/doc/html/draft-rosomakho-oauth-txn-challenge-01#section-4.4.2
[binding]: https://datatracker.ietf.org/doc/html/draft-rosomakho-oauth-txn-challenge-01#section-5.2
[CC]: ../draft-mcguinness-oauth-client-capabilities.md
