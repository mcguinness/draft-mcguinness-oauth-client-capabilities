# Proposed adoption by the motivating drafts

Appendix B of [OAuth 2.0 Client Capabilities](draft-mcguinness-oauth-client-capabilities.md)
summarizes the mappings. These separate change proposals include replacement
text, registration requests and transition rules for author review.

- [Deferred Token Response](adoption/deferred-token-response.md) targets
  [DTR -01](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-deferred-token-response-01).
- [Transaction Authorization Challenge](adoption/transaction-authorization-challenge.md)
  targets [TXN-CHALLENGE -01](https://datatracker.ietf.org/doc/html/draft-rosomakho-oauth-txn-challenge-01).

Neither extension depends on the other adopting the common encoding.

## What changes across the two extensions?

| Dimension | Published -01 drafts | With both mappings |
|---|---|---|
| Wire | One dedicated OAuth parameter and one dedicated Boolean HTTP field | One shared parameter and one shared List field. Further capabilities can use them without adding a new carrier. |
| Discovery | DTR Boolean, grant and resource metadata | Retain protocol discovery. Optional lists identify the common encoding separately for each server role. |
| Implementation | Extension-specific list and Boolean parsing | OAuth and HTTP parsers feed the same case-sensitive membership tests. DTR alone tracks the hint. The resource alone evaluates independent support. |
| Security | Extension-specific validation, binding, approval and fallback rules | Keep those checks. Apply CAP-1 through CAP-3 and require an explicit fallback for each new value. |
| Specification | A completion-mode registry, a parameter definition and a field definition | Three short entries in one registry if both migrations finish. Define parsing, malformed input and caching once. |
| Compatibility | Each extension understands its own signal | Dual receivers accept old senders. New senders need the old encoding to obtain the behavior from old receivers. |

For these two drafts alone, the number of carrier names after migration
stays at two. The dedicated names drop from two to zero only after legacy
retirement. During transition there can be four names, two extra optional
metadata members and two sets of parsing rules. The benefit is reuse of the
same carriers and review criteria by additional behaviors. No decrease in
total implementation size is assumed.

## Two extensions sharing a field

Appendix A.2 pairs `txn-challenge` with a hypothetical `step-up` value
for [RFC 9470](https://www.rfc-editor.org/rfc/rfc9470.html#section-4).
The resource parses the field once. A transaction handler can use the
result even if the resource has no step-up handler. Adding that handler
gives the resource another choice only for operations whose policy
permits either path. The [test vectors](test-vectors.md#two-capabilities-in-one-field)
cover both deployments and the effect of a malformed member.

## Deployed example of claims challenge support

[Microsoft's MSAL for Python](https://learn.microsoft.com/en-us/entra/msal/python/advanced/client-capabilities)
lets an application set `CP1` through its `client_capabilities` option.
That option is a library setting, not this draft's request parameter.
Microsoft documents the request as a `claims` parameter asking for the
`xms_cc` claim with the value `cp1`. Microsoft Entra ID can convey that
the client handles claims challenges to an API through the
[optional `xms_cc` access token claim](https://learn.microsoft.com/en-us/entra/identity-platform/claims-challenge).
Entra adds that claim only when the API has requested it as an optional
claim and the client has asked for it.

The timing matters when the same client uses a token in different contexts.
For example, an interactive request might have a way to present a
challenge while a background task using the same token has none. The
token claim stays the same. A request field lets the client signal a
different ability on each request. The proposed mappings define no
translation between `CP1` and a capability value.

## DTR interoperability checks

The proposed mapping expresses both -01 indications. It preserves the
client's choice to opt in and the server's discretion to defer. It cannot
replace a profile's instruction to use a specific completion method.
Complete removal of `completion_mode` also depends on the preceding
endpoint and compatibility issues in the [DTR edits](adoption/deferred-token-response.md#author-review).

For example, an authorization request can carry the following form parameter
directly or in PAR. In a Request Object the member is a JSON string.

~~~ text
client_capabilities=accept-deferred-response
~~~

~~~ json
{"client_capabilities": "accept-deferred-response"}
~~~

The corresponding token request can also indicate interaction support.

~~~ text
client_capabilities=accept-deferred-response+deferred-interactive
~~~

Use the following checks with otherwise valid grants and no other reason
to refuse. **Legacy** means `completion_mode=deferred`. **Common** means
the first value above. **Sync** allows a synchronous grant result or error.

| Preceding hint | Initial token opt-in | -01 server | Dual server |
|---|---|---|---|
| None | None | Sync | Sync |
| None | Legacy | May defer | May defer |
| None | Common | Sync | May defer |
| Legacy | Common | `invalid_request` | `invalid_request` |
| Common | Legacy | May defer | `invalid_request` |
| Common | None | Sync | `invalid_request` |
| Both | Legacy | May defer | `invalid_request` |
| Both | Both | May defer | May defer |

A client needing compatibility can omit the optional hint and use legacy
opt-in with an old server. If both indications are sent, the client must
be prepared for either to take effect. In the absence of an opt-in, the
transaction authorization grant specifically returns `access_denied`
when approval cannot complete synchronously.

## Transaction challenge interoperability checks

Use a resource requiring approval, with no independent evidence of support
except in the last row. Permission to offer a challenge also covers the
binding-key exchange. The transaction still requires authorization.

| Legacy field | Common field | -01 resource | Dual resource |
|---|---|---|---|
| Absent | Absent | Neither response | Neither response |
| `?1` | Absent | May offer | May offer |
| Absent | `txn-challenge` | Neither response | May offer |
| `?0` | `txn-challenge` | Neither response | May offer |
| `?1` | Invalid List | May offer | May offer |
| Absent | Absent, independent support established | May offer | May offer |

Repeat the key-establishment retry without either field or independent
support. A previous indication cannot supply the missing support. Then
repeat with the common field and confirm that a failed transaction or key
binding check still prevents acceptance.
