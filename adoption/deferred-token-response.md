# Proposed edits to Deferred Token Response -01

These edits target [draft-ietf-oauth-deferred-token-response-01][DTR].
They describe the common encoding for new peers. The [transition rules](#transition)
also support -01 peers. Add a normative reference to
[OAuth 2.0 Client Capabilities][CC] as CLIENT-CAPABILITIES if adopted.
Requirement words below belong to the proposed DTR text.

In these edits, a poll means a request using the DTR polling grant and
a deferral code. A request carrying a device code still belongs to the
originating device grant.

## Replace Section 5.1 and the introduction to Section 5

### Client opt-in

DTR uses the `client_capabilities` request parameter of [CLIENT-CAPABILITIES].
An authorization server MUST accept that parameter on originating token
requests for all grants in scope. The following values apply at the token
endpoint on the originating grant's initial request.

- `accept-deferred-response` indicates that the client is willing and able
  to handle a deferred response in place of an immediate token or error.
- `deferred-interactive` indicates that the client can also present an
  external interaction to a user or other actor. A client signaling this
  ability includes both values. The second value alone MUST NOT be treated
  as opt-in to deferral.

A server can use the second indication to select a path requiring client
assistance. Section 6.6 continues to govern processing of
`interaction_required`, including presentation of `interaction_uri` and
continued polling. Neither value requests a specific delivery channel.

An authorization server that implements DTR and publishes metadata MUST set
`deferred_token_response_supported` to true. False or omission from published
metadata indicates no DTR support. A server implementing this encoding and
publishing metadata SHOULD list each capability value it implements in
`client_capabilities_supported`. A client MAY opt in without seeing an
advertisement. A server without support MUST NOT reject an otherwise valid
request merely because it carries an unfamiliar indication.

## Replace Sections 5.2 and 5.3

### Pre-token hint

A client MAY signal `accept-deferred-response` on the preceding request
of an originating grant. Use the authorization request parameter, including
in a Request Object or pushed request, or the form body at the device
authorization endpoint. For an authorization challenge request, the
parameter goes in the initial form body only where the endpoint's
specification or applicable profile requires ignoring unknown request
parameters. A future preceding endpoint needs to specify the location
and meet the same compatibility condition.

The server MAY use the hint to choose a review queue, verification path,
or consent presentation consistent with the originating grant's assurance
and consent requirements. The endpoint returns its ordinary response. If
the server does not use the hint for routing, it processes the request as
usual and still enforces the commitment below.

A client sending the hint MUST repeat `accept-deferred-response` on the
resulting initial token request. The server MUST return `invalid_request`
if that request omits the value. An effective set containing only
`deferred-interactive` does not meet this requirement. The server MUST NOT
reject a token opt-in solely because the client sent no hint.

### Server discretion

After checking the commitment, the authorization server MAY defer only if
the initial token request signals `accept-deferred-response`. Otherwise it
MUST complete synchronously or return an error under the originating grant.
Opt-in permits a synchronous result as well. A client MUST NOT include
either DTR value on a poll. Polling continues the original deferral under
Section 6.5. Other capabilities on that request follow their own definitions.

## Transition

Insert the following subsection for implementations supporting both encodings.
Keep the -01 syntax and validation for the legacy parameter during transition.

> A server supporting both encodings evaluates each separately. A valid
> `completion_mode` containing `deferred` or an effective set containing
> `accept-deferred-response` opts in. Count an indication of interactive
> support only in an encoding that also opts in. Omission in one encoding
> does not cancel the other.
>
> For each hint received, the server MUST require the corresponding opt-in
> in the same encoding on the resulting token request. Failure of either
> check results in `invalid_request` before the server considers deferral.
> Clients that send both hints repeat both opt-ins. Polls MUST omit
> `completion_mode` and both DTR capability values.

A client can omit the hint and choose the encoding at the token endpoint.
Using the legacy parameter remains interoperable with an -01 server.
A common-only client can lose deferral at such a server. The Boolean
advertises DTR and cannot establish support for the new encoding.

## Consequential edits

| Location in [DTR] | Edit |
|---|---|
| Sections 3, 5.4, 6.1, 6.3, Appendix A | Replace `completion_mode=deferred` in examples and figures with `client_capabilities=accept-deferred-response`. Add `+deferred-interactive` when explicitly signaling client assistance. Retain one example of interaction after the first value alone. |
| Section 4.2(C) | Allow profiles to register additional processing capabilities under [CLIENT-CAPABILITIES]. Retain DTR-specific options and all profile guarantees. |
| Sections 6.1.1 and 6.2 | Parse the preceding request per [CLIENT-CAPABILITIES]. Associate a hint with the originating grant. Keep normal validation, error, and response rules. |
| Sections 6.3.1, 6.4 and 6.6 | Apply Section 5's opt-in and commitment tests before choosing a response. Keep the `invalid_request` case, deferred response fields and all pending and terminal outcomes. |
| Sections 6.5 and 9.3 | Poll by deferral code. To request an independent synchronous result, omit both DTR indications on the separate grant without suppressing unrelated capabilities. |
| Sections 7, 8, 11.1 and 13.5 | Retain callback registration, cancellation, sender constraints and the DTR Boolean registration. |
| Section 11 | Add the security paragraph below. |
| Sections 13.1 and 13.2 | In a full migration remove only the `completion_mode` parameter registration and its dedicated registry. Request the entries below. Retain the old registrations while supporting legacy modes. |

### Addition to Section 11

An injected hint can make an otherwise valid token request fail the
commitment check. Removal can prevent deferral. A false opt-in can consume
pending state and trigger prompts. Bound outstanding deferrals per client or
grant and limit repeated interaction attempts. Neither signal authenticates
the requester or satisfies consent. Apply Section 11.1 whenever deferring
and recheck consent at resolution as specified in Section 11.7.

### Proposed OAuth Client Capabilities registrations

| Capability value | Description | Applicability | Specification | Change controller | Status |
|---|---|---|---|---|---|
| `accept-deferred-response` | Client accepts deferred token responses | Initial token request of an originating grant. Also a hint on the preceding authorization request, including in a Request Object or pushed request, or on the device authorization request; the token request must then repeat it. Not on polls. | DTR Section 5 | IETF | current |
| `deferred-interactive` | Client can present an external interaction during deferral | Initial token request of an originating grant, together with `accept-deferred-response`. Not on polls. | DTR Section 5 | IETF | current |

The `deferred-interactive` row is conditional. It becomes a registration
candidate only once DTR specifies how the value affects path selection and
what a server does without it (see the author review below).

## Author review

- A device client can receive `authorization_pending` and repeat its
  [device grant request](https://www.rfc-editor.org/rfc/rfc8628.html#section-3.4)
  before any deferral code exists. If it sent an advance hint, does it
  repeat the opt-in on every request carrying the device code or only
  the first? Once the server issues a deferral code, requests using
  the DTR polling grant omit both DTR values.
- [Section 5.1][modes] associates willingness with both legacy values.
  [Section 5.3][choice] expressly requires `deferred`. The edits preserve
  that condition. [Section 6.6][errors] and [Appendix A][examples] do not
  establish the second indication as a prerequisite for returning
  `interaction_required`. Should it become one? That would change the
  existing examples and needs a DTR decision. The answer matters most to
  a client that can poll but cannot present an `interaction_uri`, such as
  a background service. Today it cannot opt in to deferral without risking
  `interaction_required`, after which it can only cancel or keep polling
  until the request resolves or the deferral expires. If the second
  indication were a prerequisite, that client could signal
  `accept-deferred-response` alone and rely on the server not to return
  `interaction_required`.
- [First-Party Applications -04 Section 5.1][FIPA] permits extensions but
  gives no general unknown-parameter guarantee like
  [RFC 8628 Section 3.1][device]. Keep the native hint there pending an
  applicable profile or endpoint clarification. Token-only opt-in remains
  possible. A complete retirement of the native encoding depends on this
  and on migration of profiles that use additional completion modes.

[DTR]: https://datatracker.ietf.org/doc/html/draft-ietf-oauth-deferred-token-response-01
[modes]: https://datatracker.ietf.org/doc/html/draft-ietf-oauth-deferred-token-response-01#section-5.1
[choice]: https://datatracker.ietf.org/doc/html/draft-ietf-oauth-deferred-token-response-01#section-5.3
[errors]: https://datatracker.ietf.org/doc/html/draft-ietf-oauth-deferred-token-response-01#section-6.6
[examples]: https://datatracker.ietf.org/doc/html/draft-ietf-oauth-deferred-token-response-01#appendix-A
[FIPA]: https://datatracker.ietf.org/doc/html/draft-ietf-oauth-first-party-apps-04#section-5.1
[device]: https://www.rfc-editor.org/rfc/rfc8628#section-3.1
[CC]: ../draft-mcguinness-oauth-client-capabilities.md
