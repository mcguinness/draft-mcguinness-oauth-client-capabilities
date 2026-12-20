---
title: "OAuth 2.0 Client Capabilities"
abbrev: oauth-client-capabilities
docname: draft-mcguinness-oauth-client-capabilities-latest
category: std

ipr: trust200902
submissiontype: IETF
area: "Security"
workgroup: "Web Authorization Protocol"

keyword:
 - OAuth
 - Client Capabilities
 - Capability Signaling

stand_alone: yes
pi: [toc, sortrefs, symrefs]

author:
 -
    ins: K. McGuinness
    name: Karl McGuinness
    org: Independent
    email: public@karlmcguinness.com

normative:
  RFC5234:
  RFC6749:
  RFC7519:
  RFC8126:
  RFC8414:
  RFC9101:
  RFC9110:
  RFC9126:
  RFC9651:
  RFC9728:
  OIDC:
    target: https://openid.net/specs/openid-connect-core-1_0-errata2.html
    title: "OpenID Connect Core 1.0 incorporating errata set 2"
    author:
      - ins: N. Sakimura
      - ins: J. Bradley
      - ins: M. Jones
      - ins: B. de Medeiros
      - ins: C. Mortimore
    date: 2023-12-15
  FETCH:
    target: https://fetch.spec.whatwg.org/
    title: "Fetch Living Standard"
    author:
      org: WHATWG
    date: false

informative:
  RFC7240:
  RFC7120:
  RFC7009:
  RFC7591:
  RFC7592:
  RFC7662:
  RFC8628:
  RFC9111:
  RFC9449:
  RFC9470:
  RFC9700:
  FIPA: I-D.ietf-oauth-first-party-apps
  DTR: I-D.ietf-oauth-deferred-token-response
  TXN-CHALLENGE: I-D.rosomakho-oauth-txn-challenge

--- abstract

An OAuth 2.0 client can indicate which optional protocol behaviors it can
process on a particular request. This document defines a shared vocabulary,
a request parameter for authorization and token requests, an HTTP field for
protected resource requests, and optional server metadata. Extensions define
the behavior associated with each capability and what happens in its absence.
A capability can influence how a server meets a security requirement without
changing that requirement or authorizing access.

--- middle

# Introduction {#intro}

OAuth 2.0 {{RFC6749}} extensions increasingly introduce optional behaviors
that require additional client processing. An authorization server implementing
{{DTR}} can defer a token response that the client then polls for. A protected
resource implementing {{TXN-CHALLENGE}} can answer a payment request with a
transaction authorization challenge. Before taking either path, the server
needs to know whether the client can handle the response. Each extension
defines its own way for the client to say so.

This specification defines a common signal that extensions can reuse.
A client lists the behaviors it can process on a request, using short values
drawn from one registry ({{iana-registry}}). The signal helps a server avoid
returning a response the client cannot process or selecting an interaction
the client cannot complete, while applying the same authorization and
security requirements. For example, a client sending a payment request to a
protected resource could signal that it can process a challenge with the
following HTTP field, using an illustrative value ({{txn-mapping}}):

~~~
OAuth-Client-Capabilities: txn-challenge
~~~

Whether or not the client can process a challenge, a payment that requires
approval still requires approval.

The signal belongs to the request, not to the client registration or the
access token. A client might use the same access token for an interactive
operation and a background task. It can present a challenge to the user
during the interactive operation but cannot do so during the background
task. A capability associated with the registration or the token would be
the same in both cases.

The mechanism uses two carriers ({{carriers}}).

- The `client_capabilities` request parameter fits the OAuth parameters a
  client sends to the token endpoint or includes in an authorization URI.
  The user agent that follows that URI controls the HTTP fields.
- The `OAuth-Client-Capabilities` HTTP field leaves the query and content of
  a protected resource request to the resource's application protocol.

An extension can therefore define a capability without specifying another
list syntax, duplicate handling, or metadata format. The extension still
defines when the behavior is useful and what a server does when support
is unknown. A new value in a list does not prevent an older implementation
from acting on the values it recognizes, provided the list stays within the
limits in {{limits}}.

When several extensions share a carrier, a server parses one list and can
advertise the values it recognizes in one metadata member ({{discovery}}).
A browser-facing protected resource can allow one field name in CORS
preflights and use that same name in `Vary` on responses that depend on the
field ({{field-caching}}). Fields that an extension uses for other purposes
keep their own CORS and caching treatment, and because `Vary` covers the
whole field, values that do not affect a response can still reduce cache
reuse. {{example-protected-resource}} shows a client signaling in one field
that it can handle either a transaction authorization challenge or a
step-up challenge.

Moving the two motivating extensions to the common signal would simplify
little on the wire by itself, and clients could send both encodings during
migration ({{existing-drafts}}). The benefit grows as other extensions reuse
the registry, syntax, and eligibility criteria. {{eligibility}} gives an
example involving step-up authentication {{RFC9470}}.

Instances or releases sharing a client identifier can signal different
capabilities without changing their registration. Servers can advertise
support ({{discovery}}). Neither client registration nor discovery is a
prerequisite of the common mechanism.

This specification defines no capability values. It does not negotiate
protocol versions, select client preferences, or establish client trust.
Existing extensions can keep their signals. {{existing-drafts}} illustrates
how they could adopt the mechanism. {{rationale}} identifies design choices
for working group discussion, including the carriers and discovery.

# Conventions and Terminology {#terms}

{::boilerplate bcp14-tagged}

Terms are used as in {{RFC6749}} and {{RFC9110}}.

Capability:
: A client ability to process a particular optional protocol behavior.

Signal:
: The capability values a client conveys for a request.

Carrier:
: The request parameter ({{param}}) or the HTTP field ({{field}}) that
  conveys a signal. {{carrier-table}} assigns at most one carrier to each
  request.

Server:
: The authorization server or protected resource receiving the request.

Recognize:
: A server recognizes a value if it implements the corresponding server
  behavior. A client recognizes an advertised value if it implements the
  corresponding client processing.

Parameter endpoint:
: An endpoint where {{carrier-table}} assigns the request parameter as
  the carrier.

Interaction:
: In {{signal-scope}} and {{extension-contents}}, when a signal creates
  protocol state or a commitment: the request that carried the signal and
  the related requests and responses that continue it. The extension
  defining the state or commitment specifies how a later request is bound
  to the interaction and when the interaction ends.

# Capability Values {#values}

A capability value is a bare token. The syntax uses ABNF {{RFC5234}}, including
its `ALPHA`, `DIGIT`, and `SP` core rules:

~~~ abnf
capability        = ALPHA 0*511capability-char
capability-char   = ALPHA / DIGIT / "-" / "_" / "." / ":"
capability-list   = capability *( SP capability )
~~~
{: title="Capability value syntax"}

Both carriers use the same case-sensitive tokens. The 512-character limit
matches the Token length every Structured Fields parser supports
({{Section 3.3.4 of RFC9651}}). A value MUST match `capability` and MUST NOT
encode arguments. Periods and colons have no special meaning. For example,
`timeout:30` would be one opaque token. It cannot supply a duration to a
capability named `timeout`.

Each value is valid both as a sequence of `NQCHAR` in an OAuth parameter
({{Appendix A of RFC6749}}) and as an `sf-token` ({{RFC9651}}).
The list delimiters differ.
For example, the form-encoded parameter `client_capabilities=a+b` and
the HTTP field `OAuth-Client-Capabilities: a, b` convey the same two
values if both apply. A comma is invalid in the decoded parameter.

In both carriers and in discovery metadata, order has no significance.
A recipient MUST count repeated values only once and MUST ignore individual
values it does not recognize. An unknown but syntactically valid value does
not invalidate the list. {{carriers}} and {{discovery}} define how to handle
malformed lists.

# Capability Semantics {#invariants}

A client MUST NOT signal a capability unless it can perform the processing
defined for that capability in the context of the request, either directly or
through another component. For example, an agent can relay a challenge to a
client that completes it. Servers still do not rely on a signal being true
({{cap-3}}). A list implies no preference or ability to combine behaviors
beyond what their specifications define ({{extension-contents}}).

A client can implement a behavior without signaling it on every request.
For example, a client that supports deferred responses but cannot wait
for a deferred result in a particular operation omits both the advance
hint and the token request opt-in described in {{dtr-mapping}}.

{{precedence}}, {{server-behavior}}, and {{signal-scope}} define the
effective capability set, how a server uses it, and the scope of a signal.
Three invariants then apply to every capability ({{eligibility}}) and to
every extension that uses these signals ({{signal-scope}}): CAP-1
({{cap-1}}), CAP-2 ({{cap-2}}), and CAP-3 ({{cap-3}}).

## Effective Capability Set {#precedence}

A server MUST determine the effective capability set for a request by parsing
the applicable carrier ({{carriers}}) and keeping the distinct values whose
behaviors it implements and whose definitions apply to that request and
carrier. A server MUST ignore other values without rejecting the request on
their account. An absent, empty, or invalid signal contributes no values.
The effective set describes only what the request conveys. Membership does
not establish that a value's dependencies are met ({{extension-contents}}).
A request for which no carrier is defined has no effective set.

For example, suppose `a` is defined only for the authorization endpoint and
`b` only for the token endpoint, and a server implements both. On a token
request carrying
`client_capabilities=a+b+x`, where `x` is unknown, the effective set
contains only `b`. Sharing an implementation across endpoints does not
change which values apply.

An extension MAY define independent evidence of support: a means other than
the signal, such as a deployment agreement, of establishing that a client
supports a capability. The extension defines when that evidence applies and
how it affects processing. It does not change the effective set.
An extension MUST NOT treat a signal from an earlier request, or a record of
one, as independent evidence of support.

## Server Behavior {#server-behavior}

Capabilities can influence how security requirements are satisfied, but
never which requirements apply. A server MAY use the effective set to select
among paths that meet those requirements. It MAY decline to exercise a
behavior even when the client signals it and the server advertises it. If no
available path meets the requirements, the server MUST refuse the request.

For each capability the server recognizes that applies to the request and
is absent from the effective set, the server MUST apply the extension's
absent-signal rules: its processing for a request whose effective set
lacks the value ({{extension-contents}}). These can provide another path,
allow independent evidence of support, or require refusal. This
specification defines no error for an absent capability.

## Scope of a Signal {#signal-scope}

A signal applies to the request that carries it. A server MUST NOT infer
that a later request signals a capability because an earlier one did.
A pushed authorization request is not an earlier request in this sense:
it carries the signal of the authorization request it represents
({{param-assembly}}).

An extension MAY define protocol state or commitments resulting from a
signal and MAY require a subsequent request to signal particular values
to continue the interaction; such a requirement is a commitment. The base
mechanism imposes no consistency check across requests. An extension MUST
bind each commitment to the interaction in which the signal was sent, for
example through the authorization code or an equivalent artifact that the
server issues in that interaction. A commitment applies only within that
interaction, which ends as its extension specifies ({{extension-contents}}).
An extension MUST NOT apply a commitment to a request solely because that
request shares a client identifier with the one that carried the signal.

For example, signaling a value on an authorization request can commit the
client to repeat it on the token request that redeems the resulting
authorization code. If the
value is missing from that request's effective set, the extension can
require an error. After a successful opt-in, a poll can continue the
interaction using a handle issued by the server without repeating the signal.
That handle is protocol state, not independent evidence of support for a new
request ({{precedence}}).

All extensions using these signals MUST conform to CAP-1 through CAP-3,
including when they define consequences for subsequent requests or
independent evidence of support.

## CAP-1: Security Requirements Are Independent of Capability Information {#cap-1}

A server MUST determine the required assurance independently of the effective
set and of any independent evidence of support ({{precedence}}). A capability
MUST only enable optional server behavior. Removing a capability
value from the effective capability set MUST NOT cause a server to apply weaker
client authentication, weaker sender constraining, weaker user authentication,
or a more permissive policy than it would have applied had the value never been
defined.

Adding a capability value MUST NOT lower the assurance a server requires, or
lead it to accept weaker client authentication, sender constraining, or user
authentication than that assurance demands.

A capability MUST NOT enable a security check on behavior that occurs whether
or not the value is present, including stricter validation of the client's own
requests, because removing the value would remove the check. A check that a
later request's effective set contains a capability value that an earlier
signal committed the client to repeat ({{signal-scope}}) is a consistency
check, not a security check, provided that without the earlier value the later
request is handled under its own effective set and the absent-signal rules.
A behavior that a capability enables can carry checks of its own, such as
sender-constraining an artifact that only that behavior issues. A server MUST
apply those checks whenever it exercises the behavior.

## CAP-2: Capability Information Does Not Confer Authorization {#cap-2}

A capability, whether signaled or established by independent evidence of
support ({{precedence}}), MUST NOT establish what a client is permitted to
obtain or be accepted as evidence in an authorization decision. Servers
MUST NOT grant scope, relax consent requirements, or extend token lifetimes
on the basis of a signaled capability or of independent evidence of support.
Refusing a request because no available path meets requirements determined
independently of both ({{server-behavior}}) does not use either as evidence
in an authorization decision.

## CAP-3: Security Does Not Depend on Accurate Capability Information {#cap-3}

A server MUST NOT rely on a capability signal being truthful, or on
independent evidence of support being accurate for the client instance making
the request. The security properties of the enabled behavior MUST hold even
when the client does not implement the capability, when a party other than
the client asserts it, including one that relays the enabled behavior to
someone else, and when independent evidence of support is stale, incorrect,
or associated with another client instance. A capability MUST NOT substitute
for client authentication, proof of possession, protocol validation, or other
evidence required by the behavior it enables. A server MUST NOT treat a
signal as evidence of client identity, software version, or trustworthiness.

# Capability Signaling {#carriers}

The request's purpose determines its carrier, even when the request uses
an access token. A client MUST use only the assigned carrier to signal
capabilities. A server MUST ignore a signal in any other carrier.

| Request | Carrier |
|---|---|
| Authorization or token request | Request parameter ({{param}}) |
| Pushed authorization request (PAR) | Request parameter for the represented authorization request ({{param-assembly}}) |
| Other OAuth request for which an extension defines the parameter | Request parameter in the location the extension specifies |
| Protected resource request, including UserInfo (Section 5.3 of {{OIDC}}) | HTTP field ({{field}}) |
| Other authorization server request | None |
{: #carrier-table title="Carrier by request type"}

A protected resource request accesses protected data or invokes a protected
operation. An authorization server can host such a resource. Introspection
{{RFC7662}}, revocation {{RFC7009}}, registration {{RFC7591}}, client
configuration {{RFC7592}}, and device authorization {{RFC8628}} are OAuth
operations, even when an endpoint is itself protected. They have no carrier
unless an extension defines the parameter there.

When several components contribute values to one request, the client can
collect and validate the values before serializing the list once. This
avoids repeated parameters ({{param-processing}}) and malformed members
that would invalidate the whole HTTP field ({{field}}).

## Request Parameter {#param}

The OPTIONAL `client_capabilities` parameter contains a `capability-list`
({{values}}). A client MUST send at most one occurrence and MUST NOT
send an empty value. With no values to signal, it omits the parameter.
The same rule applies inside a Request Object.

The authorization and token endpoints ignore unknown request parameters
(Sections 3.1 and 3.2 of {{RFC6749}}). An extension MAY define this parameter
at another OAuth endpoint only if the endpoint specification requires
ignoring unrecognized request parameters, as {{Section 3.1 of RFC8628}} does.

### Processing the Parameter {#param-processing}

An authorization server processes the parameter as follows:

1. Select the source. Use the query component for an authorization GET and
   the form body for an authorization POST, PAR, or token request. For other
   endpoints use the extension's specified location. {{param-assembly}}
   takes precedence when a Request Object or `request_uri` is used. Ignore
   copies outside the selected source, including for counting occurrences.
2. Decode form parameters as `application/x-www-form-urlencoded` or use the
   decoded JSON member in a Request Object. Disregard empty strings. If more
   than one occurrence remains, the server MUST reject the request with
   `invalid_request` (Sections 4.1.2.1 and 5.2 of {{RFC6749}} and
   {{Section 2.3 of RFC9126}}). Choosing among copies could give different
   components different sets.
3. Parse the remaining string as a `capability-list`. A single space
   separates values. A syntax error or a JSON type other than string,
   including `null`, invalidates the entire parameter. The server MUST
   treat it as absent and MUST NOT reject the request solely for that
   invalidity; {{limits}} governs a signal that also exceeds a limit.

For example, `client_capabilities=&client_capabilities=b` supplies `b`.
In `client_capabilities=a&client_capabilities=b`, two occurrences remain,
so the server rejects the request with `invalid_request`. The same applies
to `client_capabilities=b&client_capabilities=%20`: the space is nonempty,
so the server rejects the repeated parameter before checking list syntax.
A single `client_capabilities=b++c` contains two consecutive spaces after
decoding. It contributes no capabilities, and the server continues under
the absent-signal rules ({{server-behavior}}).

### Request Objects and Pushed Requests {#param-assembly}

After processing duplicate JWT claim names under {{Section 4 of RFC7519}}, an
authorization server MUST select the parameter source as follows:

| How the request is processed | Parameter source |
|---|---|
| Request Object under {{Section 6.3 of RFC9101}} | Use only the Request Object. |
| OpenID Connect assembly (Section 6.3.3 of {{OIDC}}) | If the Request Object contains `client_capabilities`, whatever its JSON type, use that member. An empty string contributes no values. Use the outside request parameters only when the member is absent. |
| Pushed request carrying a Request Object ({{Section 3 of RFC9126}}) | At push time, use only the Request Object, including under OpenID Connect assembly. |
| Authorization request using a `request_uri` issued by the pushed authorization request endpoint ({{Section 4 of RFC9126}}) | Use only the value selected at push time, if any, including under OpenID Connect assembly. |
{: title="Source used with a Request Object or pushed request"}

When it receives a pushed authorization request, the authorization server
MUST process the parameter as {{param-processing}} specifies. A push has no
effective set of its own.
Determine applicability for the authorization request it represents.
A value alongside the resulting `request_uri` cannot add to or replace
the pushed values, even when the push contained no signal. These rules
select the parameter without relaxing the validation requirements of
{{RFC9101}} or {{RFC9126}}. {{example-sources}} illustrates them.

## HTTP Field {#field}

A client MAY send `OAuth-Client-Capabilities` on a protected resource request.
The field is a Structured Fields List {{RFC9651}}. A sender MUST use Token
Items matching `capability`, without parameters, for every member.
Parameters are reserved for future specifications.

A recipient MUST parse the field as a List under {{RFC9651}}, combining
field lines per {{Section 5.3 of RFC9110}}. It MUST ignore member parameters.
If parsing fails or any member is not a Token Item matching `capability`,
the recipient MUST treat the entire field as absent.

For example, `a, b;v=1` conveys `a` and `b`. In `a, "b"`, the second
member is a String, so even `a` is lost. The same result follows if
those members arrive on separate field lines.

### Caching and CORS {#field-caching}

A server MUST list `OAuth-Client-Capabilities` in the `Vary` field, or send
`Vary: *` ({{Section 12.5.5 of RFC9110}}), on every response whose status code,
header fields, or content could have differed had the request carried, omitted,
or changed the `OAuth-Client-Capabilities` field. This includes a response to a
request that omits the field.

If independent evidence of support affects the response, the resource also
needs to prevent reuse across requests for which that evidence differs, for
example by sending `Cache-Control: no-store` ({{Section 5.2.2.5 of RFC9111}}).

A protected resource that recognizes at least one capability applicable
through the HTTP field MUST allow the `OAuth-Client-Capabilities` field in any
Cross-Origin Resource Sharing (CORS) preflight that it would allow if the
preflight did not name the field. This never requires it to allow an origin,
method, or other header that it would not otherwise allow.

A browser-based client SHOULD NOT send the field on a cross-origin request
unless it knows that the protected resource allows the field. A valid,
nonempty `client_capabilities_supported` array in protected resource metadata
({{discovery}}) shows that the resource recognizes a capability and so allows
the field in otherwise permitted preflights, even if the client recognizes
none of the listed values. An empty array, an omitted member, or a member the
client ignores as invalid does not.

The field is not CORS-safelisted {{FETCH}}. A wildcard in
`Access-Control-Allow-Headers` does not cover it for a request with
credentials mode `include`, and never covers `Authorization`, which these
requests usually carry, so a resource lists the header names it allows.

Extensions intended for browser-based clients also need to consider CORS
access to response fields that the enabled behavior requires. For example, a
client processing a challenge in `WWW-Authenticate` needs the resource to
expose that field, for example by listing it in
`Access-Control-Expose-Headers`, as {{Section 7.1 of RFC9449}} notes for
DPoP.

## Limits {#limits}

Servers MUST bound the input size and resources consumed parsing a signal.
Those limits MUST admit any otherwise-valid signal of at most 4096 octets and
at most 64 members, counting members before duplicates or unrecognized values
are removed; a recipient MAY accept larger signals. The floor ensures that a
list of ordinary size is not lost to a recipient's capability-processing
limit.

A client SHOULD NOT send a signal that exceeds 4096 octets or contains more
than 64 members, measured as specified in this section.

The octets counted are those of the carrier's value, excluding its name and
the surrounding message:

| Carrier | Octets counted |
|---|---|
| Request parameter | The form-encoded value, before percent-decoding |
| Request parameter in a Request Object | The JSON string as serialized in the decoded JWT Claims Set, including its quotes and escapes |
| HTTP field | The combined field value, including separators and parameters |
{: title="Octets counted toward a limit"}

A recipient that combines separately received field lines counts two octets
for each join it introduces between them ({{Section 5.3 of RFC9110}}). Within
a field line, it counts the octets as received, not those of a reserialized
List.

On exceeding a limit, a server MUST treat the entire signal as absent or
reject the request using an error appropriate to the endpoint. It MUST NOT
process a partial list.

These limits apply to capability processing of a request that the underlying
protocol has received within its own limits. They do not override field size
limits, including the 4xx response that {{Section 5.4 of RFC9110}} requires
for a field larger than a server wishes to process, or limits on a URI,
Request Object, or message as a whole.

# Capability Discovery {#discovery}

The OPTIONAL `client_capabilities_supported` member of authorization server
metadata {{RFC8414}} and protected resource metadata {{RFC9728}} is a JSON
array of strings. Each string names a capability the server recognizes and
may act upon where its definition applies. A client MUST ignore the whole member
if it is not an array or any element fails the string type or `capability`
syntax check.

Authorization server metadata covers that server's parameter endpoints.
A hosted protected resource such as UserInfo uses its own protected resource
metadata. Advertising a value promises no particular response. A server
with no values to advertise omits the member, as {{Section 3.2 of RFC8414}}
and {{Section 3.2 of RFC9728}} require for a member with zero elements. A
client that receives an empty list treats it as advertising no values. An
omitted member supplies no information about support.

Unless an extension specifies otherwise, a client MAY signal an applicable
capability without retrieving metadata and even if a published list omits
the value, subject to {{field-caching}}. Extensions MAY impose stronger
discovery requirements. Discovery of a capability and discovery of the
underlying extension are separate unless the extension explicitly equates
them.

# Defining Capabilities {#extension-guidance}

## Eligibility {#eligibility}

A capability MUST satisfy CAP-1 through CAP-3 ({{invariants}}) and serve
at least one of these purposes:

Response compatibility:
: A server could otherwise return a response the client cannot process.

Protocol path selection:
: A server choosing among paths could otherwise initiate an interaction
  the client cannot complete. The choice qualifies only if it affects the
  ability to complete the operation, not merely convenience or preference.

For example, an unrecognized error can cause an older client to abandon a
request instead of polling. In a different case a client understands a
challenge but cannot present it to the user in its current environment.
A server with several acceptable paths can use that distinction to choose
one the client can complete. Similarly, a protected resource that could meet
its requirements with either a step-up challenge {{RFC9470}} or a transaction
authorization challenge needs to know which one the client can complete.
{{Section 4 of RFC9470}} only recommends that a client use the requested
authentication context, so a client that ignores it can obtain another token
that fails the same check. A resource can offer multiple challenges in one
response ({{Section 11.6.1 of RFC9110}}), but each challenge remains subject
to its own conditions for issuance.

A common signal is useful when multiple extensions need such distinctions.
An extra response member that clients already ignore rarely qualifies
(Sections 4.1.2 and 5.1 of {{RFC6749}}). If all clients can follow a rule
conditioned on server metadata, that rule may suffice. A client choosing a
specific option can name it directly in an extension parameter.

Application features, rollout cohorts, protocol versions, authorization
attributes, and claims of security conformance are outside this registry.

## What an Extension Defines {#extension-contents}

A specification defining a capability MUST describe:

1. The processing ability the client asserts.
2. The requests, endpoints, and carriers where the value applies.
3. The behaviors the server can select and any discovery requirements.
4. Safe processing in the absence of the value, including the use of any
   independent evidence of support.
5. Dependencies, combinations, and conflicts with other capabilities. When
   replacing an existing signal, specify how peers discover and process each
   signal, including conflicting indications.
6. Any state or commitment a signal creates, the interaction it governs,
   how a later request is bound to that interaction and when the
   interaction ends, which values later requests must carry, and the
   outcome when they are omitted.
7. The risks of the signal and the protections the extension requires:
   the effects of incorrect, injected, or removed assertions, including
   resource costs, and, for a signal that depends on the deployment
   environment, the fingerprinting risk ({{privacy-considerations}}).

A server that recognizes only some of the signaled values ignores the rest
({{values}}). Suppose a client signals `x` together with a value `y` that
modifies how `x` is exercised. A server that recognizes `x` but not `y`
exercises `x`, if it does, as the definition of `x` describes. Because the
client signals `x` only if it can process that behavior ({{invariants}}),
it cannot rely on `y` to narrow the behavior. An extension defining such a
combination can describe the outcome at a server that recognizes only some
of the values (item 5).

## Naming {#naming}

Name a specific behavior, such as the ability to process a deferred response.
An extension can define several values when clients can implement behaviors
separately. An incompatible change that could cause a client to receive a
response it cannot process needs a new value. Avoid document revision
numbers.

Extensions SHOULD register stable values ({{iana-registry}}). Use of
unregistered values SHOULD be confined to parties that agree on their
meaning and applicability. A collision, in which parties implement
different definitions under one name, can cause a failed exchange.

# Security Considerations {#security-considerations}

See {{Section 10 of RFC6749}} and {{RFC9700}} for general OAuth security
considerations. {{invariants}} governs both the enabled behavior and the
absent-signal rules.

## False Assertions and Authorization {#unverified-signals}

Client authentication or a signed Request Object can establish who made an
assertion without proving it true. CAP-3 therefore forbids treating a signal
as evidence of client identity, software version, or trustworthiness. Using
a signal to grant more access or to lower required assurance would let a
sender choose its own privileges or bypass a check (CAP-2 and CAP-1).

A client identifier is not a secret and cannot alone authenticate a client
({{Section 2.2 of RFC6749}}). If a server associates independent evidence of
support with a public client identifier alone, any party presenting that
identifier can cause the server to select the associated behavior. Under
CAP-3, the security properties of that behavior must hold in this case.

A party holding a stolen credential can assert support, obtain a challenge,
and relay it to another user. Under CAP-3 the extension's validation must
remain effective against that party. For a transaction, approval for one
operation cannot suffice for another.

A requester can influence which protocol path a server selects. An attacker
can exploit this influence to induce an interaction it can relay to a victim
or move to another device. Each offered path needs to meet the applicable
security requirements even when a malicious requester induces its selection.

## Stripping and Injection {#downgrade}

A user agent can alter an unprotected authorization URI, and a third party
can send a victim's user agent to an authorization URI it crafted. An
intermediary terminating TLS can change the HTTP field or the body of a
token or pushed authorization request. Client authentication alone does not
guarantee the integrity of the request body. A standard DPoP proof covers
neither the field nor the body ({{Section 11.7 of RFC9449}}). Removal can
deny functionality.
Injection can elicit an incompatible response or create a commitment whose
later violation causes an error. CAP-1 and the absent-signal rules
({{extension-contents}}) keep either case from lowering the required
assurance.

A client can place the signal inside a signed Request Object or a pushed
request. Where an attacker can substitute a plain request, protection depends
on the server enforcing the chosen mechanism ({{Section 10.5 of RFC9101}}
and {{Section 5 of RFC9126}}). OpenID Connect assembly can still draw an
omitted member from outside a signed object ({{param-assembly}}). An
enforced push can protect omission as well as presence.

## Request and Carrier Confusion {#confusion}

Reusing a cached capability list across requests can send a response to
an instance that cannot process it. Combining a field with a parameter can
let an intermediary override a protected source. Apply {{carrier-table}} and
{{param-assembly}} before interpreting any extension-defined commitments
({{signal-scope}}).

## Resource Exhaustion {#dos}

Parsing limits ({{limits}}) do not bound the cost of acting on even one
value. A false assertion can allocate pending state or repeatedly trigger
approval prompts. Extension authors need to consider limits on outstanding
state, rate controls, and replay protections ({{extension-contents}}).

# Privacy Considerations {#privacy-considerations}

A set of capabilities can identify a release, deployment environment, or
rollout cohort. A client SHOULD NOT signal a value whose definition does not
apply to the request ({{extension-contents}}). The defining extension
determines applicability; advertisement does not change it. Capability values
MUST NOT encode information about
a user or specific device. An extension whose signals depend on the
deployment environment describes their fingerprinting risk
({{extension-contents}}) and SHOULD avoid disclosing implementation details in
capability names.

An authorization request that carries the capability set on the front channel,
other than in an encrypted Request Object, exposes it to the user agent. If the
set appears in the request URL, browser history and access logs can record it.
When signaling a capability set in an authorization request, a client that
considers the set sensitive SHOULD use a pushed authorization request
{{RFC9126}} or an encrypted Request Object {{RFC9101}}. A signed but
unencrypted Request Object provides integrity, not confidentiality.

A client that follows a redirect can forward `OAuth-Client-Capabilities` to
another origin. On a cross-origin redirect, Fetch removes `Authorization` but
leaves a field such as this one in place ({{FETCH}}), so a destination that
allows the field in its preflight receives the list the client chose for the
original resource. A client that considers its list sensitive, or chooses it
per resource, SHOULD NOT let such a redirect carry the field without
re-evaluating it for the destination. With Fetch's "manual" redirect mode, a
browser-based client cannot inspect the redirect target. It can use "error"
mode to fail the request on any redirect ({{FETCH}}).

# IANA Considerations {#iana}

## OAuth Client Capabilities Registry {#iana-registry}

This specification requests that IANA establish an "OAuth Client Capabilities"
registry in the "OAuth Parameters" registry group. Values are registered on a
Specification Required basis as defined in {{Section 4.6 of RFC8126}}, which
allows registration once a stable specification documents the value. An
IETF-stream specification that will be published as an RFC can also use early
allocation {{RFC7120}}.

The registry contains the following fields:

Capability Value:
: The token, conforming to the `capability` production in {{values}}.

Description:
: A brief description of the client behavior signaled by the value.

Status:
: Either `current` or `obsolete`. A value is registered as `current`. Its
  change controller can later ask IANA to set it to `obsolete` to record that a
  superseding value exists. An obsolete value remains registered.

Applicability:
: A summary of the requests, endpoints, or carriers where the value applies,
  including any later request that must carry it.

Change Controller:
: For values defined in IETF stream documents, the IETF. Otherwise, the party
  responsible for the registration.

Specification Document(s):
: A reference to the document defining the value.

The registry is initially empty. The referenced specification is the
authority for carrier and endpoint applicability, dependencies, and
absent-signal rules.

Designated experts should verify eligibility
({{eligibility}}), conformance to CAP-1 through CAP-3, and unambiguous
processing in the referenced specification ({{extension-contents}}),
particularly applicability and safe behavior when the value is absent.
They should check that the Applicability entry agrees with that
specification.
They should reject redundant definitions and names differing from an existing
value only in case. They may consult the OAuth working group or its successor.
Working group consensus is not required.

## OAuth Parameters Registry {#iana-params}

This specification requests registration of the following value in the IANA
"OAuth Parameters" registry established by {{RFC6749}}:

Parameter Name:
: `client_capabilities`

Parameter Usage Location:
: authorization request, token request

Change Controller:
: IETF

Specification Document(s):
: This specification, {{param}}

## OAuth Authorization Server Metadata Registry {#iana-as-metadata}

This specification requests registration of the following value in the IANA
"OAuth Authorization Server Metadata" registry established by {{RFC8414}}:

Metadata Name:
: `client_capabilities_supported`

Metadata Description:
: JSON array of capability values the authorization server recognizes and may
  act upon

Change Controller:
: IESG

Specification Document(s):
: This specification, {{discovery}}

## OAuth Protected Resource Metadata Registry {#iana-pr-metadata}

This specification requests registration of the following value in the IANA
"OAuth Protected Resource Metadata" registry established by {{RFC9728}}:

Metadata Name:
: `client_capabilities_supported`

Metadata Description:
: JSON array of capability values the protected resource recognizes and may act
  upon

Change Controller:
: IETF

Specification Document(s):
: This specification, {{discovery}}

## HTTP Field Name Registry {#iana-field}

This specification requests registration of the following value in the
"Hypertext Transfer Protocol (HTTP) Field Name" registry:

Field Name:
: `OAuth-Client-Capabilities`

Status:
: permanent

Structured Type:
: List

Reference:
: This specification, {{field}}

--- back

# Examples {#examples}

The following examples use illustrative values and assume servers that
implement the mappings in {{existing-drafts}}.
Credentials and proofs are abbreviated. Line breaks within form bodies
and field values are for display only.

## Token Request {#example-deferred-response}

A public client willing to accept a deferred response includes a DPoP proof
as required by Section 11.1 of {{DTR}}.

~~~ http-message
POST /token HTTP/1.1
Host: as.example.com
Content-Type: application/x-www-form-urlencoded
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7...
Content-Length: 205

grant_type=authorization_code&code=SplxlOB...
&client_id=https%3A%2F%2Fapp.example%2Fclient
&redirect_uri=https%3A%2F%2Fapp.example%2Fcb
&code_verifier=dBjftJeZ...
&client_capabilities=accept-deferred-response
~~~
{: title="Signaling at the endpoint where the behavior occurs"}

The server can still respond synchronously. If it defers, the client uses
the returned `deferral_code` to poll. For example, the initial response
could contain the following JSON body under Section 6.4 of {{DTR}}.

~~~ json
{
  "error": "authorization_pending",
  "deferral_code": "TfZUlGEqTJeW7oNlcxnXs2kECOk",
  "expires_in": 10800,
  "interval": 60
}
~~~
{: title="Body of a deferred response"}

## Protected Resource Request {#example-protected-resource}

A client signals that it can handle a transaction authorization challenge.

~~~ http-message
POST /payments HTTP/1.1
Host: api.example.com
Authorization: DPoP Kz~8mXK1EalYznwH-LC-1fBAo.4Ljp~zsPE_NeO.gxU
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7...
OAuth-Client-Capabilities: txn-challenge
Content-Type: application/json
Content-Length: 61

{"amount": "250.00", "currency": "EUR", "payee": "acct-4471"}
~~~
{: title="Signaling on a protected resource request"}

The resource requires transaction-specific approval. In this example it
has no independent evidence of support. It challenges when the effective
set contains `txn-challenge` and otherwise refuses the request. Both
responses vary on the field.

~~~ http-message
HTTP/1.1 401 Unauthorized
Vary: OAuth-Client-Capabilities
WWW-Authenticate: DPoP error="transaction_authorization_required",
  algs="ES256",
  transaction_challenge="eyJhbGciOiJFUzI1NiIsInR5cCI6InR4bi1h..."
~~~
{: title="Challenge response with an abbreviated challenge"}

Suppose an extension defines `step-up` to indicate that a client can
handle the challenge in {{RFC9470}}. A client that can handle either
challenge could send both values in one field.

~~~
OAuth-Client-Capabilities: txn-challenge, step-up
~~~

If the resource recognizes only `txn-challenge`, it ignores `step-up`
and offers the same challenge. If it recognizes both, it still offers the
transaction challenge, because the payment requires transaction-specific
approval.

Now suppose an operation, such as adding a payee, whose requirements
either a transaction approval or step-up authentication meets
({{eligibility}}). The resource recognizes both values, and its policy
prefers step-up authentication when the client can handle either
challenge. It responds as follows:

- `txn-challenge`: a transaction challenge.
- `step-up`: a step-up challenge.
- Both, in either order: a step-up challenge, as its policy prefers.
- Neither: the absent-signal rules apply, and the resource refuses the
  request if no path meets its requirements ({{server-behavior}}).

## Selecting the Parameter Source {#example-sources}

The following cases apply {{param-processing}} and {{param-assembly}} to
the illustrative advance hint in {{dtr-mapping}}. The authorization server
recognizes `accept-deferred-response` at the authorization endpoint, each
request to that endpoint uses GET, and each request is otherwise valid. A
Request Object that carries the value includes this member:

~~~ json
{
  "client_capabilities": "accept-deferred-response"
}
~~~
{: title="Request Object member with an illustrative value"}

- An authorization request without a Request Object carries
  `client_capabilities=accept-deferred-response` in its query component.
  The request conveys the hint.
- An authorization request carries a Request Object that omits the member,
  and its query component carries the parameter. A server that processes
  the Request Object under {{Section 6.3 of RFC9101}} uses only the Request
  Object, so the request conveys no hint. Under OpenID Connect assembly,
  the query component supplies the value, so the request conveys the hint.
- A pushed authorization request carries a Request Object that includes
  the member. The authorization request that uses the issued `request_uri`
  conveys the hint.
- A pushed authorization request carries no value. A copy of the parameter
  alongside the issued `request_uri` cannot add one, so the authorization
  request conveys no hint.

## Protected Resource Metadata {#example-metadata}

The protected resource in {{example-protected-resource}} could publish the
following metadata ({{RFC9728}}):

~~~ json
{
  "resource": "https://api.example.com",
  "authorization_servers": ["https://as.example.com"],
  "client_capabilities_supported": ["txn-challenge"]
}
~~~
{: title="Protected resource metadata with an illustrative value"}

The member shows that the resource recognizes `txn-challenge`
({{discovery}}). Advertising the value does not guarantee that the
resource will issue a challenge on any particular request. The member also
says nothing about deferral at the token endpoint.

# Integration with Existing Extensions {#existing-drafts}

These informative mappings use the -01 versions of {{DTR}} and
{{TXN-CHALLENGE}}. They illustrate changes each extension could specify.
Neither draft currently defines these values.

## Deferred Token Response {#dtr-mapping}

Section 5 of {{DTR}} lets the client accept deferral while the server
chooses whether to defer. Two values in `client_capabilities` could express
the two current indications in `completion_mode`:

| Existing value | Proposed value | Meaning |
|---|---|---|
| `deferred` | `accept-deferred-response` | The client accepts and can process a deferred response. |
| `deferred_interactive` | `deferred-interactive` | The client can also present an interaction to a user or other actor. |
{: title="DTR indications on an originating token request"}

Under Section 5.3 of {{DTR}}, only the first value permits deferral.
Although Sections 5.1 and 13.2 of {{DTR}} also describe `deferred_interactive`
as indicating willingness to defer, that value alone cannot satisfy
Section 5.3 of {{DTR}}.
With both, the server can choose a path involving client assistance. Section 6.6
of {{DTR}} requires an `interaction_uri` with `interaction_required`.
The client can present the URI to the other actor and continue polling.
Appendix A.6 of {{DTR}} illustrates interaction after signaling only
`deferred`. The mapping preserves that possibility, so a client that can
poll but cannot present an interaction, such as a background service, has
no value that rules one out. What the second value
makes available beyond the first is therefore unsettled. It becomes a
registration candidate only once DTR specifies how it affects path
selection and what a server does without it.

The first value can also carry the optional advance hint of Section 5.2
of {{DTR}} on an authorization request, including via PAR or a Request
Object. DTR could also specify it in the form body of a device
authorization request ({{Section 3.1 of RFC8628}}). For the authorization
challenge endpoint, Section 5.1 of {{FIPA}} allows extension parameters,
and Section 4.1 of {{FIPA}} leaves the handling of a parameter without
meaning in that use case out of scope. Neither requires ignoring
unrecognized parameters. Until a specification of that endpoint does,
{{param}} of this specification does not let DTR define the common
parameter for it, so a hint at that endpoint keeps the native encoding.
A hint can route a grant to review without changing the preceding response
or lowering assurance.

A hint commits the client to include the first value on the resulting
token request. Omission then causes `invalid_request`, even if the server
did not act on the hint. Without a hint the client can still opt in at
the token endpoint. With no hint and no token opt-in, the server responds
synchronously or returns an error under the originating grant. Requests
using the DTR polling grant carry neither DTR value. The deferral code
identifies the continuing interaction. DTR retains its sender constraints,
timers, errors, callbacks, and cancellation rules.

A supporting server publishing metadata still sets
`deferred_token_response_supported` to true as Section 5.1 of {{DTR}}
requires. That Boolean alone says nothing about the new encoding. A server
accepting the mapping could list the new values in
`client_capabilities_supported`. Clients can still opt in optimistically.
A client using a legacy hint repeats the legacy opt-in at the token endpoint.

For example, a server supporting both encodings could accept opt-in through
either parameter on the token request, while requiring each preceding hint
to be repeated in its own encoding. A client that sent both hints would
then repeat both. An older server ignores the common parameter, so a
common-only token opt-in cannot elicit deferral from that server.

The first indication can move for peers adopting this mapping, and the
second once DTR settles its meaning.
Selection of a particular completion method by the client, if introduced,
would remain a DTR option. Existing peers and profiles using other modes
would still need their original encoding.

## Transaction Authorization Challenge {#txn-mapping}

The field with the illustrative value `txn-challenge`, as in
{{example-protected-resource}}, could replace the `Accept-Txn-Challenge: ?1`
field of Section 4.1 of {{TXN-CHALLENGE}}.
An agent signals only when it has a path to a client that can validate the
challenge and present it to an authorization server. The value also permits
a response requesting establishment of a binding key (Section 4.1 of
{{TXN-CHALLENGE}}), so its definition would need to specify when the sender
of the request must be able to establish one, including when the request
already supplies a binding key. An agent relying on the field
signals again on a retry that seeks a challenge after key establishment.

Without the value, the resource can still use the out-of-band knowledge of
client support that Section 4.1 of {{TXN-CHALLENGE}} allows, as independent
evidence of support ({{precedence}} of this document). Without either basis
it sends neither a transaction challenge nor a request to establish a binding
key (Section 4.1 of {{TXN-CHALLENGE}}). Under {{server-behavior}} of this
document, it obtains the
required authorization another way or refuses. A challenge still requires
validation of the resulting token against the transaction and any required
key binding (Section 6.2 of {{TXN-CHALLENGE}}).

During migration a resource could recognize either an affirmative legacy
field or the new value. Under Section 4.1 of {{TXN-CHALLENGE}}, a false
legacy field has the same effect as omission. It cannot cancel the new
value. A response that depends on both fields varies on both. A
browser-based client that sends both fields on a cross-origin request
needs the resource to allow both in its CORS preflight. If the resource
allows only one, the preflight fails and the browser does not send the
request ({{field-caching}}).

The field says nothing about deferral at the token endpoint. That request
uses DTR's own opt-in rules. Grant discovery and the DTR metadata required
by Section 5.3 of {{TXN-CHALLENGE}} remain separate from resource metadata.
If the client has not opted in to deferral and approval cannot complete
synchronously, the token endpoint returns `access_denied` under Section 5.1
of {{TXN-CHALLENGE}}. The client can retry with the DTR opt-in.

# Design Alternatives and Open Issues {#rationale}
{: removeinrfc="true"}

These are proposed starting points for working group discussion.

- **Eligibility and vocabulary.** Do both response compatibility and protocol
  path selection justify a common signal ({{eligibility}})? Should authorization
  servers and protected resources share one registry, with applicability
  defined by each extension?
- **Adoption.** Would Deferred Token Response {{DTR}} and Transaction
  Authorization Challenge {{TXN-CHALLENGE}} adopt the mappings in
  {{existing-drafts}}? Which other OAuth extensions would benefit from the
  common mechanism, and what dedicated signaling would it replace?
- **HTTP carrier.** Should a registered `Prefer` preference {{RFC7240}}
  carry the values instead? A client can be prepared to process a
  transaction authorization challenge while preferring immediate completion.
  A capability signal communicates processing ability without expressing a
  preference for the associated behavior. A dedicated Structured Field
  permits standard List parsing and limits `Vary` to capabilities. Varying
  on `Prefer` includes unrelated preferences in the cache key. Neither
  `Prefer` nor any other HTTP field can replace the parameter on a
  browser-mediated authorization request. See
  [#35](https://github.com/mcguinness/draft-mcguinness-oauth-client-capabilities/issues/35).
- **Authorization and PAR.** The pre-token hint of Section 5.2 of {{DTR}}
  lets a server select a path for the grant early, without changing the
  authorization response, and commits the client to repeat the value at
  the token endpoint. Does that benefit justify source selection for
  Request Objects and pushed requests ({{param-assembly}}), front-channel
  exposure ({{privacy-considerations}}), and commitments ({{signal-scope}})?
  See
  [#37](https://github.com/mcguinness/draft-mcguinness-oauth-client-capabilities/issues/37).
- **Multistep interactions.** Is request-local signaling with
  extension-defined commitments sufficient ({{signal-scope}})?
- **Discovery.** Do optional advisory lists provide enough information
  for deployment ({{discovery}})?

Other open questions are tracked in the
[issue tracker](https://github.com/mcguinness/draft-mcguinness-oauth-client-capabilities/issues).

# Acknowledgments
{:numbered="false"}

This work was motivated by {{DTR}} and {{TXN-CHALLENGE}}, which use different
signals to determine whether a client can process a new response.
