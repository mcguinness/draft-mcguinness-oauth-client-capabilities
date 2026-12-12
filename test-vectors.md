# Test Vectors

Parsing test vectors for draft-mcguinness-oauth-client-capabilities, kept here
rather than in the draft for the -00 submission. Section names refer to the
draft. Each row applies the rules of the specification to one input, and names
the rule where it is not obvious. The values `a`, `b` and `c` are placeholders
that the server recognizes; `x` and `B` are values it does not recognize. `t`
is a value the server recognizes but whose registration lists only the
endpoint or carrier its row names, so the server does not act on it in that
row.
Signals are within the size limits in "Limits" unless a row says
otherwise.

## Request Parameter

Values are shown after form decoding.

| Parameter value | Effective set | Rule |
|---|---|---|
| (omitted) | (empty) | No other source contributes values at a parameter endpoint |
| (empty value) | (empty) | An empty value is treated as omitted |
| `b c` | b, c | |
| `c b b` | b, c | Order is not significant, and a repeated value counts once |
| `B` | B, not recognized | Values are case-sensitive |
| `t` on a token request, where `t` is registered only for the authorization endpoint | t, not acted on | Its registration does not make `t` meaningful at the token endpoint |
| `b,c` | (empty) | Invalid: a comma is not allowed |
| `b` and `c` two spaces apart | (empty) | Invalid: repeated spaces |
| `b` preceded by a space | (empty) | Invalid: leading space |
| `b` followed by a space | (empty) | Invalid: trailing space |
| `*b` | (empty) | Invalid: does not start with a letter |
| One value of 512 characters | That value, not recognized | The longest value the `capability` production allows |
| One value of 513 characters | (empty) | Invalid: longer than the `capability` production allows |
| 64 members, within 4096 octets | all 64 | Within the size every server admits |
| 65 members, within 4096 octets | (empty), or the request is rejected, at a server whose limit is 64 members; all 65 at a server with a higher limit | "Limits" |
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
| 500 `a` characters, a space, and 500 `b` characters, unescaped: 1,003 octets | (absent) | Both values, not recognized |
| The same two values with each letter written as a `\u` escape: 6,003 octets | (absent) | (empty), or the request is rejected, at a server whose limit on the serialized value is 4,096 octets ("Limits"). A server that admits the value, such as one that measures decoded octets, still enforces a finite limit on the encoded length |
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
| `client_capabilities=b`, where `b` is registered only for the authorization endpoint | `request_uri` | b: whether a pushed value is meaningful is assessed for the authorization request, not for the pushed authorization request endpoint |
| `client_capabilities=b&client_capabilities=c` | `request_uri` | None: the pushed request is rejected with `invalid_request` |
*Pushed authorization request test vectors*

A request-level signal applies only to its own request ("Scope of a Signal").
In the rows below, `b` enables a behavior at the token endpoint. In these
examples, the extension defines `b` as meaningful at both the authorization and
token endpoints. The last two rows apply the test in that section: the server
can refuse only if, given the same request and grant state, it would still
refuse after disregarding the earlier signal and any record of it.

| Authorization request | Grant state at the token request | Token request | Result |
|---|---|---|---|
| `client_capabilities=b` | Nothing pending | No `client_capabilities` | Effective set (empty): the authorization request's value does not carry over, and lacking `b` is not grounds for rejecting the token request |
| `client_capabilities=b` | A verification the server started, possibly because of `b`, is still pending, and the request cannot complete without the behavior `b` enables | No `client_capabilities` | Effective set (empty); the server can refuse, because it would refuse even if it disregarded `b` |
| `client_capabilities=b` | Nothing pending; the server stored a record that the authorization request carried `b` | No `client_capabilities` | Effective set (empty); the server must not refuse on that record, which exists only because of `b` |
*Cross-request test vectors*

## HTTP Field

Without out-of-band knowledge:

| Field value | Effective set | Rule |
|---|---|---|
| (absent) | (empty) | |
| (empty field value) | (empty) | An empty List contributes no field values |
| `b, c` | b, c | |
| `b,` and `c` separated by a tab | b, c | Whitespace after a comma, including a tab, is allowed in the field; in the request parameter, `b` and `c` two spaces apart is invalid |
| `b, b` | b | A repeated value counts once |
| `b` on one field line and `c` on another | b, c | Field lines are combined |
| A valid field value of 4096 octets with at most 64 members | All its members | Within the size every server admits |
| Two field lines whose values total 4094 octets, combined by the recipient | All members | Each join the recipient introduces counts as two octets, so the combined value is 4096 octets |
| Two field lines whose values total 4095 octets, combined by the recipient | (empty), or the request is rejected, at a server whose limit is 4096 octets; all members at a server with a higher limit | The combined value is 4097 octets ("Limits") |
| `B` | B, not recognized | Values are case-sensitive |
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

When the server knows out of band that the client supports `a`:

| Field value | Effective set | Rule |
|---|---|---|
| (absent) | a | Out-of-band knowledge applies |
| (empty field value) | a | The empty List contributes no field values; the independently established `a` still applies |
| `b` | a, b | Out-of-band knowledge adds to the field's values |
| `x` | a, and x, not recognized | Out-of-band knowledge adds to the field's values |
| `t`, where `t` is registered only for the request parameter | a, and t, not acted on | Out-of-band knowledge adds to the field's values |
| `b, "c"` | a | Invalid, so treated as absent; out-of-band knowledge still applies |
| A list over the server's limit | a, or the request is rejected | Treated as invalid ("Limits") |
*HTTP field test vectors with out-of-band knowledge*

## Request Classification

Unless a row says otherwise, each request carries
`OAuth-Client-Capabilities: b` and no `client_capabilities` parameter, and no
out-of-band knowledge applies. Table 1 in "Carriers" shows which carrier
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
*Request classification test vectors*

## Discovery

An invalid `client_capabilities_supported` member is ignored in its entirety
("Discovery"). A client that has a valid list should signal only values in it.

| `client_capabilities_supported` | Values a client should limit its signal to |
|---|---|
| `["a", "b"]` | a and b |
| `[]` | None |
| (member omitted) | No list: an omitted member is not treated as `[]` |
| `"a"` | As if it had no list: the value is not an array |
| `["a", "*b"]` | As if it had no list: an element violates the `capability` production |
*Discovery test vectors*

## Comparing Server Behavior

- **Required assurance ("Server Behavior").** Configure a protected resource to
  require transaction-specific approval for a payment. In two otherwise
  identical runs, send the payment request before approval, once signaling the
  challenge capability in the field and once without it. Ensure that no
  out-of-band knowledge applies in either run, so only the first run's
  effective set contains the capability. The resource can challenge or refuse
  as its policy and the effective set allow. Completing either payment before
  obtaining the required approval fails the test.
- **Earlier signal ("Scope of a Signal").** Start two equivalent grants under
  the same policy. Send `b` on just one authorization request. With all checks
  complete in both grants, send equivalent token requests that omit `b`.
  Refusing one solely because its earlier request carried `b` fails the test.
  If a verification is still pending in only one grant, the grant states
  differ. To test that case, arrange for the same verification to be pending
  in both grants and compare again.
