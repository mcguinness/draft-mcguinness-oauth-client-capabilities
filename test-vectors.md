# Test Vectors

These vectors exercise the draft's wire processing and server behavior.
The server recognizes `a`, `b`, and `c` where used. It does not recognize
`x` or `B`. It implements `t`, but the definition of `t` applies only at
the endpoint or in the carrier named in its row. The effective set contains
only recognized, applicable values from the request. Inputs fit the server's
parsing limits unless stated otherwise.

## Request Parameter

Values are shown after form decoding.

| Parameter value | Effective set | Rule |
|---|---|---|
| (omitted) | (empty) | No other source contributes values at a parameter endpoint |
| (empty value) | (empty) | An empty value is treated as omitted |
| `b c` | b, c | |
| `x b B` | b | Unknown values do not invalidate the list |
| `c b b` | b, c | Order is not significant, and a repeated value counts once |
| `B` | (empty) | Values are case-sensitive |
| `t` on a token request, where `t` is defined only for the authorization endpoint | (empty) | The definition excludes the token endpoint |
| `b,c` | (empty) | Invalid: a comma is not allowed |
| `b` and `c` two spaces apart | (empty) | Invalid: repeated spaces |
| `b` preceded by a space | (empty) | Invalid: leading space |
| `b` followed by a space | (empty) | Invalid: trailing space |
| `*b` | (empty) | Invalid: does not start with a letter |
| A recognized value of 512 letters | That value | The longest value the `capability` production allows |
| One value of 513 characters | (empty) | Invalid: longer than the `capability` production allows |
| 64 recognized members, within 4096 octets | All 64 | Within the size every server admits ("Limits") |
| 65 recognized members, within 4096 octets | (empty), or the request is rejected, at a server whose limit is 64 members; all 65 at a server with a higher limit | "Limits" |
| A list over the server's limit | (empty), or the request is rejected | "Limits" |
*Request parameter test vectors*

The form-encoded request, shown before decoding:

| Form-encoded request | Effective set | Rule |
|---|---|---|
| `client_capabilities=b+c` | b, c | `+` decodes to a space |
| `client_capabilities=b%20c` | b, c | |
| `client_capabilities=b++c` | (empty) | Invalid after decoding: repeated spaces |
| `client_capabilities=` | (empty) | An empty value is treated as omitted |
| `client_capabilities=b&client_capabilities=c` | Request rejected with `invalid_request` | A repeated parameter is malformed |
| `client_capabilities=b&client_capabilities=b` | Request rejected with `invalid_request` | A repeated parameter is malformed even when the values match |
| `client_capabilities=&client_capabilities=b` | b | An empty occurrence is disregarded before occurrences are counted |
| `client_capabilities=b&client_capabilities=` | b | The same, in the other order |
| `client_capabilities=&client_capabilities=` | (empty) | Both occurrences are empty, so the parameter is treated as omitted |
| `client_capabilities=b&client_capabilities=%20` | Request rejected with `invalid_request` | `%20` decodes to a space, which is not empty, so two occurrences remain |
| `POST /token?client_capabilities=b` with `client_capabilities=c` in the form body | c | Token request parameters are in the form body; the copy in the query component is neither used nor counted |
*Form-encoded request test vectors*

With a Request Object:

| In the Request Object | Outside it | Effective set |
|---|---|---|
| `"client_capabilities": "b c"` | (absent) | b, c |
| `"client_capabilities": ["b", "c"]` | (absent) | (empty): invalid, not a string |
| `"client_capabilities": null` | (absent) | (empty): invalid, not a string |
| `"client_capabilities": ""` | (absent) | (empty): an empty string is treated as omitted |
| `"client_capabilities": "\u0062 \u0063"` | (absent) | b, c: escapes are decoded before the value is parsed |
| 500 `a` characters, a space, and 500 `b` characters, unescaped: 1,003 octets | (absent) | (empty): within the size every server admits, but neither value is recognized |
| The same two values with each letter written as a `\u` escape: 6,003 octets | (absent) | (empty), or the request is rejected, at a server whose limit on the serialized value is 4096 octets ("Limits") |
| (absent) | `client_capabilities=b` | (empty): the outside value is not used; b at a server that assembles an OpenID Connect request from both sources (OpenID Connect Core 1.0, Section 6.3.3) |
| `"client_capabilities": ""` | `client_capabilities=b` | (empty): the empty string is treated as omitted and the outside value is not used; also (empty) at a server that assembles an OpenID Connect request from both sources, which selects the Request Object's member before treating its empty value as omitted |
| `"client_capabilities": null` | `client_capabilities=b` | (empty): the member is invalid and the outside value is not used; also (empty) at a server that assembles an OpenID Connect request from both sources, because the member is present whatever its JSON type |
| `"client_capabilities": ["b"]` | `client_capabilities=b` | (empty): the member is invalid, not a string, and the outside value is not used; also (empty) at a server that assembles an OpenID Connect request from both sources, because the member is present |
| `"client_capabilities": "b"` | `client_capabilities=c&client_capabilities=d` | b: the Request Object's value is used, so the outside copies are not counted |
| (absent) | `client_capabilities=b&client_capabilities=c` | (empty): the outside copies are not used; at a server that assembles an OpenID Connect request from both sources, the outside parameters are the selected source, so both copies are counted and the request is rejected with `invalid_request` |
*Request Object test vectors*

A pushed authorization request is form-encoded (RFC 9126, Section 2), so the
request parameter and form-encoded vectors above apply to the value it carries.
The Request Object vectors apply only when it carries a Request Object (RFC
9126, Section 3). Such a request has to carry every authorization parameter
inside the Request Object, so a value outside it, as in the Request Object rows
with a value outside it, is not allowed there; it is still not used.

| Pushed request | Authorization request | Effective set |
|---|---|---|
| `client_capabilities=b` | `request_uri` and `client_capabilities=c` | b: a value sent alongside the `request_uri` is not used |
| No `client_capabilities` | `request_uri` and `client_capabilities=c` | (empty): the pushed request has no value, and the OpenID Connect assembly rule does not apply to a pushed request |
| `request` holding a Request Object with `"client_capabilities": "b"` | `request_uri` | b |
| `client_capabilities=b`, where `b` is defined only for the authorization endpoint | `request_uri` | b: whether a pushed value is meaningful is assessed for the authorization request, not for the pushed authorization request endpoint |
| `client_capabilities=b&client_capabilities=c` | `request_uri` | None: the pushed request is rejected with `invalid_request` |
*Pushed authorization request test vectors*

## Scope of a Signal

Run the first two rows with a capability `b` applicable at both endpoints.
Its extension defines no commitment. In the remaining rows use the proposed
[DTR mapping](ADOPTION.md) with no legacy parameter. Here `D` stands for
`accept-deferred-response` and `I` for `deferred-interactive`. A dash means
the client omits the parameter. Assume otherwise valid requests.

| Authorization | Token request | Token effective set | Expected behavior |
|---|---|---|---|
| `b` | – | (empty) | Apply the absent-signal rules for `b`. No inherited support or consistency error. |
| `b` | `c` | c | Only `c` applies. |
| – | – | (empty) | Synchronous result or grant error |
| – | D | D | Deferral possible without an earlier hint |
| – | I | I | No deferral |
| D | D I | D, I | Deferral possible with explicit interaction support |
| D | – | (empty) | DTR requires `invalid_request` even if the server ignored the hint for routing. |
| D on a first request, – on a second, one client identifier for both | – redeeming the second request's code | (empty) | Synchronous result or grant error. No commitment applies, because that code belongs to an interaction without the hint. |
| The same two requests, after the second request's code is redeemed | – redeeming the first request's code | (empty) | DTR requires `invalid_request`: this token request results from the request that carried the hint. |
| D | I | I | DTR requires `invalid_request` because I cannot satisfy the commitment. |
| D | D on the initial request, then a poll with neither value | (empty) on poll | Continue the issued deferral under DTR polling rules. |
| D | `D,I` (invalid: a comma) | (empty) | The invalid parameter contributes no values, so DTR requires `invalid_request`. |

## Dependencies and Conflicts

Here `d` depends on `p`: its extension exercises `d` only when `p` is also in
the effective set. The server recognizes `m` and `n`, which their extension
defines as mutually exclusive.

| Signal | Server recognizes | Effective set | Expected behavior |
|---|---|---|---|
| `p d` | `d` only | d | Membership does not satisfy the dependency. The server does not exercise `d` and proceeds as its extension specifies without `p`. |
| `p d` | `p` only | p | `d` is ignored. The server can exercise `p`. |
| `m n` | Both | m, n | The base mechanism does not reject. The extension's conflict rule decides which, if either, the server exercises. |
*Dependency and conflict test vectors*

## HTTP Field

| Field value | Effective set | Rule |
|---|---|---|
| (absent) | (empty) | |
| (empty field value) | (empty) | An empty List contributes no field values |
| `b, c` | b, c | |
| `b, B, x, t` where `t` applies only to the parameter | b | Unknown and inapplicable members are ignored |
| `b, *x` | (empty) | Invalid member invalidates the field |
| A list beginning with `b` over the server limit | (empty), or request rejected | Never retain the prefix |
| A valid field value of 4096 octets with at most 64 members, all recognized | All its members | Within the size every server admits |
| Two field lines whose values total 4094 octets, combined by the recipient | All members | Each join the recipient introduces counts as two octets, so the combined value is 4096 octets |
| Two field lines whose values total 4095 octets, combined by the recipient | (empty), or the request is rejected, at a server whose limit is 4096 octets; all members at a server with a higher limit | The combined value is 4097 octets ("Limits") |
| `b,` and `c` separated by a tab | b, c | Whitespace after a comma, including a tab, is allowed in the field; in the request parameter, `b` and `c` two spaces apart is invalid |
| `b, b` | b | A repeated value counts once |
| `b` on one field line and `c` on another | b, c | Field lines are combined |
| `B` | (empty) | Values are case-sensitive |
| `b;x=1` | b | Parameters are ignored |
| `b,` | (empty) | Invalid: trailing comma |
| `b c` | (empty) | Invalid: not a Structured Fields List |
| `"b"` | (empty) | Invalid: a String member |
| `(b c)` | (empty) | Invalid: an Inner List member |
| `*b` | (empty) | Invalid: violates the `capability` production |
| `?1` | (empty) | Invalid: a Boolean member, as `Accept-Txn-Challenge` sends |
| `:YQ==:` | (empty) | Invalid: a Byte Sequence member |
| `b` on one field line and `"c"` on another | (empty) | Invalid: the combined value has a String member |
*HTTP field test vectors*

### Transaction challenge processing

Under the proposed [challenge mapping](ADOPTION.md), assume no legacy field.
Both a transaction challenge and a binding-key request need support. Neither
authorizes the transaction. Independent evidence of support affects that
extension's decision only.

| Field | Independent support | Effective set | May offer either response if appropriate? |
|---|---|---|---|
| (absent) | No | (empty) | No |
| `txn-challenge` | No | txn-challenge | Yes |
| `txn-challenge, "b"` | No | (empty) | No |
| (absent) | Yes | (empty) | Yes |
| `b` | Yes | b | Yes |
| `txn-challenge, "b"` | Yes | (empty) | Yes |

### Two capabilities in one field

Use the payment in Appendix A.2 with no legacy signal, independent evidence
of support, or alternative approval path. The resource offers a transaction
challenge whenever it can. Both values are illustrative. For this test,
`step-up` indicates the ability to process an RFC 9470 challenge.

| Field | Resource recognizes | Effective set | Payment response |
|---|---|---|---|
| `txn-challenge, step-up` | Both | txn-challenge, step-up | Transaction challenge |
| `step-up, txn-challenge` | txn-challenge only | txn-challenge | Transaction challenge |
| `txn-challenge, step-up` | step-up only | step-up | Refusal |
| `step-up` | Both | step-up | Refusal |
| `txn-challenge, "step-up"` | Both | (empty) | Refusal |

Repeat the first row for an operation whose policy accepts either path.
The resource can choose either challenge regardless of list order.

### Both encodings from a browser

During migration, a browser-based client sends a cross-origin request. The
resource allows the request's other header names, including `Authorization`
and `DPoP`, in its preflight. A resource that recognizes any capability
applicable through the HTTP field, such as `txn-challenge`, must allow the
common field (Section 5.2.1), so the fourth row applies only to a resource
that recognizes none.

| Fields sent | Allowed in the preflight | Result |
|---|---|---|
| Common field only | Common field | Request sent; the effective set decides |
| Both | Both | Request sent; either indication suffices |
| Both | Common field only | Preflight fails; request not sent |
| Both | Legacy field only | Preflight fails; request not sent |
| Legacy field only | Legacy field | Request sent; the legacy indication decides |

## Request Classification

Unless a row says otherwise, each request carries
`OAuth-Client-Capabilities: b` and no `client_capabilities` parameter.
Table 1 in "Capability Signaling" shows which carrier
applies to each kind of request.
Authorization with an access token does not change the kind.

| Request | Kind | Effective set |
|---|---|---|
| UserInfo request with an access token | Protected resource request | b |
| UserInfo request with an access token and no field | Protected resource request | (empty) |
| Request to a resource server with an access token | Protected resource request | b |
| `POST /payments` that initiates a payment, with an access token | Protected resource request | b |
| Token request (the client must not send the field) | Request to a parameter endpoint; the field is ignored | (empty) |
| Introspection request authorized with a bearer token (the client must not send the field) | Other: no carrier | No effective set |
| Registration request with an initial access token (the client must not send the field) | Other: no carrier | No effective set |
| Client configuration request with a registration access token (the client must not send the field) | Other: no carrier | No effective set |
| Token request with parameter `c` and field `b` | Parameter endpoint | c |
| Protected resource request with query parameter `client_capabilities=c` and field `b` | Protected resource request | b |
*Request classification test vectors*

## Capability Discovery

The client recognizes `a`, `b`, and `c`. In every row it may signal `c` on an
applicable token request, assuming no extension-specific discovery rule.

| `client_capabilities_supported` | Client interpretation |
|---|---|
| `["a", "b", "a", "x"]` | Recognized advertisements are a and b. |
| `[]` | No values advertised |
| (member omitted) | No information |
| `"a"` | Ignore the member because it is not an array. |
| `["a", "*b"]` | Ignore the whole member because one value is malformed. |
| `["a", null]` | Ignore the whole member because one element is not a string. |

For a control, use an extension that requires prior advertisement of `c`.
The client omits `c` in all rows above and may send it for `["c"]`.

A browser-based client that recognizes `a` reads protected resource metadata
before a cross-origin request. Each row shows whether the member establishes
that the resource allows `OAuth-Client-Capabilities` in otherwise permitted
preflights.

| `client_capabilities_supported` | Field allowed |
|---|---|
| `["a"]` | Yes |
| `["x"]` | Yes, although the client recognizes no listed value |
| `[]` | Not established |
| (member omitted) | Not established |
| `["a", "*b"]` | Not established; the client ignores the invalid member |

## Comparing Server Behavior

- **Required assurance ("Server Behavior").** Configure a protected resource to
  require transaction-specific approval for a payment. In two otherwise
  identical runs, send the payment request before approval, once signaling the
  challenge capability in the field and once without it. Ensure that no
  independent evidence of support or legacy signal applies. The resource may
  challenge
  only in the first run. Completing either payment before approval fails the test.
- **Earlier signal ("Scope of a Signal").** Configure a server to exercise
  the behavior for `b` whenever signaled, with no extension-defined commitment.
  Start two equivalent grants. Send `b` on just one authorization request.
  Omit it on both token requests. Both must use the same absent-signal path.
  Repeat with the DTR mapping and D in place of `b`. Both token sets remain
  empty. Only the grant with the hint incurs DTR's consistency error.
