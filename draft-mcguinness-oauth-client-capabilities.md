---
title: "OAuth 2.0 Client Capabilities"
abbrev: oauth-client-capabilities
docname: draft-mcguinness-oauth-client-capabilities-latest
category: std

ipr: trust200902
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
  RFC9449:
  RFC9700:
  DTR: I-D.ietf-oauth-deferred-token-response
  TXN-CHALLENGE: I-D.rosomakho-oauth-txn-challenge
  CIMD: I-D.ietf-oauth-client-id-metadata-document
  IANA-OAUTH:
    target: https://www.iana.org/assignments/oauth-parameters/
    title: "OAuth Parameters"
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

--- abstract

An OAuth 2.0 client can indicate which optional protocol behaviors it can
process on a particular request. This document defines a registry of capability
values, a request parameter that carries them on authorization and token
requests, an HTTP field that carries them on protected resource requests, and
server metadata for advertising the values a server recognizes. Capability
signals do not authorize access or reduce required security checks. Extensions
define the behavior associated with each capability and the behavior when that
capability is absent.

--- middle

# Introduction {#intro}

An authorization server implementing {{DTR}} can defer a token response that
the client then polls for, and a protected resource implementing
{{TXN-CHALLENGE}} can answer a request, such as one that makes a payment, with
a transaction authorization challenge. Each extension changes what a client
receives in response to an otherwise ordinary OAuth 2.0 {{RFC6749}} request,
and a client that cannot process the new response fails. Each therefore has its
server use the new behavior only on receiving an indication that the client can
process it, and defines its own signal for that ({{existing-drafts}}).

This document defines one vocabulary that such extensions can share, instead of
each defining its own parameter or field, registrations, and metadata. A client
signals capability values, short tokens drawn from a single registry
({{iana-registry}}), in one of two carriers:

- the `client_capabilities` request parameter, on authorization and token
  requests ({{param}}); and
- the `OAuth-Client-Capabilities` HTTP field, on protected resource requests
  ({{field}}).

Because the signal travels on each request, a client can signal capabilities
without prior client registration, and releases that share a client identifier
can signal different capabilities ({{example-deferred-response}}). A server can
advertise the values it recognizes ({{discovery}}) and is never obliged to act
on one. Each value's extension defines the behavior it enables and what a
server does when the value is absent ({{extension-guidance}}). Under the
invariants in {{invariants}}, which every registered value has to meet, a
signal that is absent, removed, added, or untrue leaves the protocol no less
secure.

## Two Request Carriers {#asymmetry}

A user agent, not the client, sends an authorization request: the client
constructs a URI, and the user agent sends the HTTP request with its own
fields, so the client cannot add a field to that request. A protected resource
request is made directly over HTTP, but its query and content belong to the
resource's own application protocol, which a request parameter would have to
share.

At the token endpoint, which the client calls directly, the parameter is still
the carrier: OAuth endpoints are extended through registered request
parameters, as in {{DTR}}. The mappings in {{existing-drafts}} use the
parameter only at the token endpoint. Whether any extension needs it at the
authorization endpoint, to change the authorization response, is an open
question.

## Scope {#scope}

This specification defines carriers and a vocabulary. It defines no capability
values and no client metadata default, changes no existing parameter, and does
not require existing extensions to migrate. The two extensions that motivated it
could adopt it as {{existing-drafts}} proposes.

Two uses are out of scope. Capability values do not carry deployment-local
feature flags or rollout cohort membership: a value names what a client can
process, though a client can use its own cohorts to decide what to send
({{example-deferred-response}}). Nor do capability values signal conformance to
a requirement, since a claim of conformance cannot be verified and can be
omitted by anyone who would violate the requirement.

# Conventions and Definitions {#terms}

{::boilerplate bcp14-tagged}

Capability:
: A named behavior that a client asserts it can process and that a server may
  choose to exercise.

Server:
: The authorization server or protected resource that receives a request.

Signal:
: To convey capability values to a server through one of the carriers defined
  in {{carriers}}; as a noun, the values so conveyed.

Recognize:
: A server recognizes a capability value when it implements the server
  behavior the value names. A client reading a server's list ({{discovery}})
  recognizes a value when it implements the client processing the value names.

Effective capability set:
: The capability set that applies to a request, determined as in {{carriers}}.
  Also called the effective set.

Parameter endpoint:
: An endpoint for whose requests {{carriers}} assigns the `client_capabilities`
  request parameter as the carrier.

Request-level signal:
: The capability values signaled for a particular request through the carrier
  that {{carrier-table}} assigns to it: the request parameter for a request to
  a parameter endpoint, or the HTTP field for a protected resource request. For
  an authorization request represented by a `request_uri` issued by the pushed
  authorization request endpoint, the signal is the parameter value selected at
  push time, if any ({{param-assembly}}).

Out-of-band knowledge:
: A protected resource has out-of-band knowledge when it learns, by a means
  defined by an extension, that a behavior can be processed by the components
  handling the response, individually or together. An extension can specify
  deployment configuration as that means. The resource obtains this knowledge
  independently of the request-level signal. The knowledge need not identify
  the OAuth client.

Terms not otherwise defined are used as in {{RFC6749}} and {{RFC9110}}.

# Capability Values {#values}

A capability value is a bare token. The syntax uses ABNF {{RFC5234}}, including
its `ALPHA`, `DIGIT`, and `SP` core rules:

~~~ abnf
capability        = ALPHA 0*511capability-char
capability-char   = ALPHA / DIGIT / "-" / "_" / "." / ":"
capability-list   = capability *( SP capability )
~~~
{: title="Capability value syntax"}

A value is valid both as a sequence of `NQCHAR` in a form-encoded OAuth
parameter ({{Appendix A of RFC6749}}) and as an `sf-token` in a structured
field, so it has the same unquoted form in both carriers. The 512-character
limit is the Token length that every Structured Fields parser has to support
({{Section 3.3.4 of RFC9651}}).

Capability values are case-sensitive. Four rules apply wherever a capability
value appears, in every carrier in {{carriers}} and in {{discovery}}:

- A value MUST conform to the `capability` production.
- Order is not significant.
- A recipient MUST treat repeated occurrences of a value in a list as one
  occurrence.
- A recipient MUST NOT act on a value it does not recognize, which includes
  rejecting a request because of it.

What a non-conforming value causes differs by carrier, and is stated with each.

Signaling several values asserts that the client can process each behavior as
its own extension defines it, and nothing about how they combine
({{extension-contents}}).

A capability value MUST NOT encode an argument. The registry is a flat
vocabulary. Periods and colons carry no structure, so `timeout:30` is one
opaque value. In the HTTP field, a sender omits Structured Fields parameters
from each member ({{field-sending}}), and a recipient ignores any parameters
on a member ({{field-receiving}}).

# Capability Invariants {#invariants}

A server cannot verify that a client implements what it signals, and a party
other than the client can add, remove, or send a signal
({{unverified-signals}}, {{downgrade}}). The following three constraints keep
that from weakening security. They are normative and apply to every registered
capability value and to every use of the carriers in {{carriers}}. Meeting them
is part of the admission criterion for the registry ({{eligibility}}).

## CAP-1: Security Requirements Are Independent of Capability Signals {#cap-1}

A capability MUST only enable optional server behavior. Removing a capability
value from the effective capability set MUST NOT cause a server to apply weaker
client authentication, weaker sender constraining, weaker user authentication,
or a more permissive policy than it would have applied had the value never been
defined.

Adding a capability value MUST NOT lower the assurance a server requires, or
lead it to accept weaker client authentication, sender constraining, or user
authentication than that assurance demands. Among paths that meet that
assurance, a value can affect which one the server takes ({{server-behavior}}).

A capability MUST NOT enable a security check on behavior that occurs whether
or not the value is present, including stricter validation of the client's own
requests, because removing the value would remove the check. A behavior that a
capability enables can carry checks of its own, such as sender-constraining an
artifact that only that behavior issues. A server MUST apply those checks
whenever it exercises the behavior.

## CAP-2: Capability Signals Do Not Authorize {#cap-2}

A capability MUST NOT establish what a client is permitted to obtain or be
accepted as evidence in an authorization decision. Servers MUST NOT grant
scope, relax consent requirements, or extend token lifetimes on the basis of a
signaled capability.

## CAP-3: Servers Do Not Rely on Capability Signals Being True {#cap-3}

A server MUST NOT rely on a capability signal being truthful. The security
properties of the enabled behavior MUST hold even when the client does not
implement the capability, and when a party other than the client asserts it,
including one that relays the enabled behavior to someone else. A capability
MUST NOT substitute for client authentication, proof of possession, protocol
validation, or other evidence required by the behavior it enables.

# Carriers {#carriers}

The two carriers are the `client_capabilities` request parameter and the
`OAuth-Client-Capabilities` HTTP field. {{carrier-table}} shows which carrier
applies to each request and how the effective capability set is determined.

| Request | Carrier | Effective capability set |
|---|---|---|
| Authorization or token request | Request parameter ({{param}}) | Values of the parameter that {{param-processing}} selects |
| Pushed authorization request | Request parameter | No effective set of its own: the value is validated when pushed and used for the authorization request that the `request_uri` represents ({{param-assembly}}) |
| Request to another endpoint where the server implements an extension that defines the parameter | Request parameter | Values of the parameter that {{param-processing}} selects |
| Protected resource request, including one to UserInfo (Section 5.3 of {{OIDC}}) | HTTP field ({{field}}) | Values of the field, plus any that out-of-band knowledge, where an extension defines it, establishes for the request |
| Other authorization server request | None | No effective set |
{: #carrier-table title="Carrier and effective capability set by kind of request"}

A protected resource request accesses protected data or invokes a protected
operation at a protected resource, including one that an authorization server
hosts, such as UserInfo. A request to an authorization server endpoint at which
a client or another party performs an OAuth operation, such as introspection
{{RFC7662}}, revocation {{RFC7009}}, registration {{RFC7591}}, client
configuration, or device authorization {{RFC8628}}, has no carrier, even
when authorized with an access token, unless that endpoint is a parameter
endpoint. This holds even if the endpoint's specification calls it a protected
resource, as {{Section 2 of RFC7592}} does for client configuration.

## Request Parameter {#param}

`client_capabilities` is an OPTIONAL, space-delimited list of capability values
({{values}}). {{example-deferred-response}} shows a token request carrying the
parameter.

### Sending the Parameter {#param-sending}

A client MAY send `client_capabilities` to the authorization, pushed
authorization request, or token endpoint without first establishing that the
server supports the parameter or recognizes its values. The authorization and
token endpoints ignore unrecognized request parameters (Sections 3.1 and 3.2 of
{{RFC6749}}), and the pushed authorization request endpoint validates a pushed
request as the authorization endpoint would ({{Section 2.1 of RFC9126}}). A
client that has the server's `client_capabilities_supported` list chooses its
values as {{discovery}} describes.

The client sends its values in one occurrence of the parameter. It MUST NOT
send an empty value, either as a form parameter or as a Request Object member.
A client with no capabilities to signal omits the parameter.

An extension MAY define the parameter at another endpoint that accepts OAuth
request parameters. It MUST NOT do so unless the endpoint specification
requires the server to ignore unrecognized request parameters, as
{{Section 3.1 of RFC8628}} does at the device authorization endpoint. The
extension specifies where the parameter appears.

### Processing the Parameter {#param-processing}

An authorization server processes the parameter in three steps:

1. Select the source:

   - For a request using a Request Object or a `request_uri`, apply
     {{param-assembly}}, which takes precedence over the remaining rules. When
     a request uses a Request Object, the authorization server processes
     duplicate claim names as specified in {{Section 4 of RFC7519}} before
     selecting the source. Where {{param-assembly}} uses the outside request
     parameters, the remaining rules locate them.
   - For a GET request to the authorization endpoint, use the query component.
   - For a POST request to the authorization endpoint
     ({{Section 3.1 of RFC6749}} and Section 3.1.2.1 of {{OIDC}}), the pushed
     authorization request endpoint ({{Section 2.1 of RFC9126}}), or the token
     endpoint (for example, {{Section 4.1.3 of RFC6749}}), use the form body.
   - Where an extension defines the parameter at another endpoint, use the
     location the extension specifies.

   A copy anywhere else, such as in the query component of a POST request to
   the token endpoint, is neither used nor counted.

2. Count occurrences. In the selected source, disregard occurrences of
   `client_capabilities` whose value is the empty string. If more than one
   occurrence remains, the authorization server MUST reject the request with
   the `invalid_request` error code (Sections 4.1.2.1 and 5.2 of {{RFC6749}},
   and {{Section 2.3 of RFC9126}} for the pushed authorization request
   endpoint). For example, `client_capabilities=&client_capabilities=b` yields
   `b`, while `client_capabilities=b&client_capabilities=%20` is a repetition,
   because `%20` decodes to a space. This rule prevents servers that take
   different copies from deriving different sets.

3. Interpret the value. Outside a Request Object, apply the `capability-list`
   production ({{values}}) after `application/x-www-form-urlencoded` decoding.
   Inside one, apply it to the decoded JSON string.

   - Empty or absent: an empty string is treated as omitted. An omitted
     parameter contributes no values.
   - Invalid: a non-empty string that fails the grammar is invalid, as is a
     Request Object member of any other JSON type, including `null`. A
     recipient MUST treat an invalid value as contributing no values and
     MUST NOT reject the request solely because the value is invalid, except as
     permitted by {{limits}}. The server can then use the extension's
     absent-signal fallback.
   - Valid: the parameter contributes the values in the list ({{carriers}}).

### Request Objects and Pushed Requests {#param-assembly}

| How the request is processed | Source of `client_capabilities` |
|---|---|
| Request Object under {{Section 6.3 of RFC9101}} | Use only the Request Object. |
| OpenID Connect assembly (Section 6.3.3 of {{OIDC}}) | If the Request Object contains `client_capabilities`, whatever its JSON type, use that member. An empty string contributes no values. Use the outside request parameters only when the member is absent. |
| Pushed request carrying a Request Object ({{Section 3 of RFC9126}}) | At push time, use only the Request Object. |
| Authorization request using a `request_uri` issued by the pushed authorization request endpoint ({{Section 4 of RFC9126}}) | Use only the value selected at push time, if any, including under OpenID Connect assembly. |
{: title="Source used with a Request Object or pushed request"}

The server validates a pushed parameter under {{param-processing}} and
{{limits}} when it receives the push. The pushed request has no effective
capability set of its own. The pushed value is the request-level signal of the
authorization request represented by the resulting `request_uri`, and of
nothing else.

A client that needs its signal protected puts the value inside the Request
Object or pushed request ({{downgrade}}). To protect an empty set, a client
omits the parameter from a pushed authorization request, which works whichever
assembly rule the server applies, provided the server enforces pushed requests
({{downgrade}}). A client that knows the server requires signed Request Objects
for that client and uses only the parameters in the object
({{Section 6.3 of RFC9101}}) can instead omit the parameter from the signed
object.

## HTTP Field {#field}

The `OAuth-Client-Capabilities` field asserts that the sender can process each
signaled behavior, alone or with another component. For example, an agent can
relay a challenge to the component that completes it.

### Sending the Field {#field-sending}

A client MUST NOT send the field on a request it initiates, except on a
protected resource request as {{carriers}} defines it. See {{field-caching}}
for cross-origin browser requests and {{privacy-considerations}} for forwarding
the field across origins.

The field's value is a Structured Fields List ({{Section 3.1 of RFC9651}}).
Each member MUST be an Item, without parameters, whose bare item is a Token
containing a capability value as defined in {{values}}.
{{example-protected-resource}} shows the field on a payment request.

### Receiving the Field {#field-receiving}

A recipient MUST parse the field as a Structured Fields List. It MUST ignore
parameters on a member. The field is invalid if parsing fails, if any member is
not a Token Item, or if any member's Token does not conform to the `capability`
production in {{values}}. A recipient MUST treat an invalid field as absent
({{precedence}}). {{limits}} governs signals that exceed a limit.

An authorization server MUST ignore the field on any request to a parameter
endpoint, where the client uses the request parameter instead ({{param}}).

### Caching and CORS {#field-caching}

A server MUST list `OAuth-Client-Capabilities` in the `Vary` field, or send
`Vary: *` ({{Section 12.5.5 of RFC9110}}), on every response whose status code,
header fields, or content could have differed had the request carried, omitted,
or changed the `OAuth-Client-Capabilities` field. This includes a response to a
request that omits the field.

Varying on `OAuth-Client-Capabilities` alone cannot distinguish requests with
the same field value but different out-of-band knowledge. When such knowledge
affects which response a protected resource selects, the resource accounts for
that knowledge in its caching policy or prevents reuse of the response across
requests for which the knowledge differs.

A protected resource that advertises `client_capabilities_supported`
({{discovery}}) MUST allow the `OAuth-Client-Capabilities` field in any
Cross-Origin Resource Sharing (CORS) preflight that it would allow if the
preflight did not name the field. This never requires it to allow an origin,
method, or other header that it would not otherwise allow.

A browser-based client SHOULD NOT send the field on a cross-origin request
unless it knows that the protected resource allows the field, for example
because the resource advertises `client_capabilities_supported`.

The CORS rules exist because the field is not a CORS-safelisted request header
{{FETCH}}: a browser sends a cross-origin request that carries it only after a
preflight that allows the field, and a `*` in `Access-Control-Allow-Headers`
covers it only when the request's credentials mode is not `include`.

## Values in the Effective Set {#precedence}

A signal that is absent, empty, invalid ({{param-processing}},
{{field-receiving}}), or over a limit ({{limits}}) contributes no values, so
the effective set is then empty apart from any out-of-band values. No other
source contributes values.

A server acts on a value from a carrier only where the specification defining
the value makes it meaningful in that carrier and at that endpoint, as its
registration records ({{iana-registry}}). For an unregistered value, the
agreement under which a deployment's parties recognize it ({{naming}})
identifies the carriers and endpoints in which it is meaningful. Elsewhere, the
server treats the value as one it does not recognize ({{values}}). For a value
pushed for a `request_uri`, the server checks syntax and limits when it
receives the push ({{param-assembly}}) and assesses whether the value is
meaningful for the authorization request that the `request_uri` represents,
not for the pushed authorization request endpoint. Out-of-band knowledge
applies where the extension that defines it states.

## Limits {#limits}

Servers MUST apply finite limits to the encoded length, number of members, and
resources consumed while parsing a signal. Those limits MUST admit any
otherwise-valid signal of at most 4096 octets and at most 64 members, counting
members before duplicates or unrecognized values are removed; a recipient MAY
accept larger signals.

A client SHOULD NOT send a signal that exceeds 4096 octets or contains more
than 64 members, measured as specified in this section.

The octets counted are those of the carrier's value, excluding its name and the
surrounding message:

| Carrier | Octets counted |
|---|---|
| Request parameter | The form-encoded value, before percent-decoding |
| Request parameter in a Request Object | The JSON string as serialized in the decoded JWT Claims Set, including its quotes and escapes |
| HTTP field | The combined field value, including separators and parameters |
{: title="Octets counted toward a limit"}

A recipient that combines separately received field lines counts two octets for
each join it introduces between them ({{Section 5.3 of RFC9110}}). Within a
field line, it counts the octets as received, not those of a reserialized List.

Measuring decoded octets instead preserves the 4096-octet length floor because
decoding does not increase the length. The server still applies a finite limit
to the encoded length.

A server MUST either treat a signal that exceeds a limit as invalid, so it
contributes no values ({{param-processing}}, {{field-receiving}}), or reject
the request that carries the signal, using an error response appropriate to the
endpoint or application protocol. A server that rejects the request can use,
for example, `invalid_request` at an OAuth endpoint or an application-specific
response from a protected resource.

## Scope of a Signal {#signal-scope}

A request-level signal applies only to its own request, not to later requests
in the grant. A server MUST NOT promote the values of a request-level signal to
durable client metadata or to out-of-band knowledge.

A capability governing token endpoint behavior MUST be in the effective set
for the token request that elicits the behavior; the authorization server
MUST NOT infer it from an earlier request in the grant. A request that
continues a behavior an earlier request elicited, such as a poll, does not
elicit the behavior anew.

A server MUST NOT reject a request solely because its effective capability set
lacks a value carried by an earlier request-level signal in the same grant.
Such a request is processed under its own effective set, and the server can
still refuse it when no path that meets the grant's requirements can complete
({{server-behavior}}).

The server can refuse such a request only if, given the same request and grant
state, it would still refuse after disregarding the earlier signal and any
record of it. For this comparison, a verification started because of the
earlier signal remains pending if it is still pending on the current request.
A verification still pending that prevents completing the request without the
behavior can justify refusal; a stored record that the client sent the value
earlier cannot.

The prohibition on rejection does not limit an extension's rule for a
parameter of its own, such as Section 5.2 of {{DTR}}. Nor does the
prohibition apply to a request that continues a behavior an
earlier request elicited, such as a poll of an issued deferral code; that
request follows the rules for the behavior it continues. Each follow-on
request, such as a poll or a retry after a challenge, has its own effective
set, and the extension states whether the follow-on request has to carry that
behavior's value ({{extension-contents}}).

# Server Behavior {#server-behavior}

A server MUST determine the assurance a request requires without reference to
the effective capability set. It MAY use the set to choose among paths that
meet that requirement. If no such path is available, it MUST refuse the
request. For example, a protected resource that needs more assurance for a
request might return a transaction authorization challenge, request step-up
authentication, or refuse; the effective capability set can help it choose a
path the client asserts it can complete. If the set could change the required
assurance, removing a value could steer the server to a weaker path,
reintroducing the downgrade CAP-1 prevents. {{eligibility}} states when such a
choice justifies a capability value.

A server can also decline to exercise a capability that it recognizes,
advertises ({{discovery}}), or receives. Neither signaling a capability nor
advertising it entitles a client to the corresponding behavior. {{precedence}}
says where a value is meaningful, and {{signal-scope}} when a later request in
a grant can be refused.

This specification does not define an error for an absent capability. An
extension MAY define an error for a case in which the server cannot proceed
without a particular client-side behavior. The error reports the extension's
condition; it does not turn the signal into an authorization input.

# Discovery {#discovery}

client_capabilities_supported:
: OPTIONAL. A JSON array of strings containing the capability values that the
  server recognizes and may act upon. Its absence does not indicate that the
  server fails to support this specification.

This metadata member is defined for authorization server metadata {{RFC8414}}
and for protected resource metadata {{RFC9728}}. In authorization server
metadata, the list covers requests to the authorization server's parameter
endpoints. A protected resource that an authorization server hosts, such as
UserInfo, is covered only by protected resource metadata of its own.

A value of this member that is not an array of strings that each conform to
the `capability` production is invalid and MUST be ignored in its entirety.

A client that has a server's `client_capabilities_supported` SHOULD include in
a request-level signal to that server only values that appear in the list. A
client that does not have the list MAY signal values without retrieving it
first, except as {{field-caching}} limits for browser-based clients; a server
that does not recognize a value ignores it.

# Requirements for Extension Specifications {#extension-guidance}

An extension that needs a client to signal a processing capability SHOULD
register a value in the registry established in {{iana-registry}} rather than
define a dedicated request parameter or HTTP field.

## Eligibility {#eligibility}

A value meets the admission criterion for the registry if it satisfies all
three invariants in {{invariants}} and is justified on either of two grounds:

Response compatibility:
: Exercising the behavior can produce a response that a client lacking the
  capability cannot process.

Path selection:
: A server choosing among several paths would otherwise select one the client
  cannot complete ({{server-behavior}}). The signal has to be able to change
  whether the operation completes, not merely make an already-workable path
  more convenient.

An eligible capability can support staged rollout
({{example-deferred-response}}). A need for staged rollout does not by itself
make a behavior eligible.

Some behaviors fit another mechanism better. Three questions identify them:

Does the property need proof?
: A capability is an assertion and cannot prove a property. A property that an
  extension needs to bind to a key or trust in a policy decision is not a
  capability.

Can server discovery establish the requirement?
: If the client-side behavior can be made a requirement conditioned on
  something the server advertises in its own metadata ({{RFC8414}} or
  {{RFC9728}}), specify it that way and register no capability. A new response
  parameter rarely needs one, since Sections 4.1.2 and 5.1 of {{RFC6749}}
  already require clients to ignore unrecognized authorization response
  parameters and token response members.

Is the client selecting a particular option?
: A parameter that names the requested option directly, as a JWS `alg`
  identifier does, fits better; a capability set leaves the choice among
  advertised client behaviors to the server.

An extension MUST NOT assume that a server will exercise a behavior merely
because the client signals the corresponding capability or the server
advertises it ({{server-behavior}}).

## What an Extension Defines {#extension-contents}

An extension specification covers the following:

Requests and carriers:
: The carriers and endpoints at which the value is meaningful, and which
  follow-on requests, such as polls or retries, carry it ({{signal-scope}}).
  If the extension defines out-of-band knowledge, how that knowledge is
  established, since no signal withdraws it.

Other values and existing signals:
: Whether the value takes effect only with another value in the same effective
  set, and what a server does when the set contains values whose behaviors
  combine in one response or exclude each other. If the extension already
  defines its own signal for the behavior, how the two coexist: how a server
  advertises which signal it recognizes, and what a server that recognizes both
  does with a request whose signals disagree. This specification does not
  decide which prevails.

Fallback:
: Because capability signals can be removed by an adversary, an extension MUST
  define a safe absent-signal fallback. The absent-signal fallback has to be at
  least as conservative as what the server would do had the capability value
  never been defined (CAP-1). The registration records the fallback
  ({{iana-registry}}).

  If the enabled behavior is how a server obtains something it requires, the
  fallback is another path that meets the requirement ({{server-behavior}}), or
  refusal when none is available, and never proceeding without it. An extension
  can list refusal as a fallback. If it requires refusal for the current
  request, the server refuses even when another path could meet the
  requirement. Otherwise, the server can take any path that meets the
  requirement.

Cost of false assertions:
: Acting on a falsely asserted capability can consume server, downstream, and
  human resources, such as pending state, approval prompts, and notifications
  to users ({{dos}}). An extension specification MUST analyze this cost and
  define any necessary rate-limiting, state-allocation, or replay protections,
  for example, limits on outstanding state per grant or, where available, per
  sender-constraining key.

Fingerprinting:
: A capability set contributes to fingerprinting ({{privacy-considerations}}).
  Specifications defining capabilities whose availability depends on the
  deployment environment MUST assess whether signaling them creates a useful
  fingerprint and SHOULD choose names that describe behavior without exposing
  implementation details.

## Naming Guidance {#naming}

A capability value names a specific behavior that a client can process and a
server may exercise after receiving the value, not a document:
`accept-deferred-response` is a capability;
`draft-ietf-oauth-deferred-token-response` is not. A specification MAY register
more than one value where a client can usefully implement part of it.

A new revision registers a new value if, under the same signal, a client
implementing either revision could receive a response it cannot process from a
server implementing the other. The old value's change controller can mark it
obsolete ({{iana-registry}}). A server MAY continue to recognize an obsolete
value. A value SHOULD NOT carry a revision number, which is a document
reference that means nothing once the draft is published. Where a revised
behavior cannot be named, a bare sequence suffix, such as `txn-challenge-2`,
indexes variants.

A protocol version is not a capability under any name, such as `oauth-2.1`,
because a version changes how a server processes requests rather than what a
client must process in a response.

An extension SHOULD register a value only once the processing it names is
stable. Because two implementations can give one unregistered value different
meanings ({{unregistered-values}}), unregistered values SHOULD be confined to
deployments whose parties have separately agreed on their meaning, and
registration SHOULD be sought once deployment becomes interoperable.

# Security Considerations {#security-considerations}

The security properties of capability signaling rest on the invariants in
{{invariants}}; for general OAuth security considerations, see
{{Section 10 of RFC6749}} and {{RFC9700}}.

## Unverified Signals {#unverified-signals}

A capability signal asserts, but does not prove, that the client implements the
capability. Transport security, client authentication, or a Request Object
{{RFC9101}} can authenticate the assertion or protect it from modification
without proving it true. TLS protects the field on each TLS connection. A
standard DPoP proof does not cover `OAuth-Client-Capabilities`
({{Section 4.2 of RFC9449}}). Servers MUST NOT treat a capability signal as
evidence of client identity, client software version, or client
trustworthiness.

A signal is not an access control. Any party that can send a request, including
one holding a stolen authorization code, refresh token, or access token, can
assert a value, elicit the enabled behavior, and choose among the paths
{{server-behavior}} permits, including a challenge it could relay to another
user. CAP-3 ({{cap-3}}) requires each such behavior and path to be safe when
the sender holds only the credentials the request carries, and an extension's
security analysis states how. For approval flows, that analysis covers a sender
that relays a challenge or repeatedly triggers approval prompts.

## Downgrade {#downgrade}

On the front channel, the user agent or another intermediary can modify an
unprotected request parameter. Injection can produce a response the client
cannot process, or steer the grant onto a path that a later request cannot
complete; removal can deny optional functionality. An HTTP intermediary that
can modify a protected resource request, such as one that terminates TLS, can
likewise remove or inject the `OAuth-Client-Capabilities` field, with the same
effects on the response. The invariants ({{invariants}}) and each extension's
safe fallback ({{extension-contents}}) keep injection or removal from
weakening security.

A signed Request Object or a pushed authorization request protects a
front-channel signal only where the authorization server enforces its use,
through `require_signed_request_object` ({{Section 10.5 of RFC9101}}) for
Request Objects and `require_pushed_authorization_requests`
({{Section 5 of RFC9126}}) or equivalent policy for pushed requests; otherwise
an attacker can substitute an unprotected request.

A security check that CAP-1 bars a capability from enabling belongs in policy
or an authenticated negotiation mechanism.

## Denial of Service {#dos}

Parsing a capability list, which an attacker controls in size, consumes
resources that {{limits}} bounds. Acting on a falsely asserted capability can
allocate state or prompt a person, a cost each extension analyzes
({{extension-contents}}).

## Unregistered Values {#unregistered-values}

Two implementations can recognize the same unregistered value with different
meanings. Ignoring unrecognized values does not help, because each recognizes
the value, and authenticating the signal does not resolve a disagreement about
its meaning. A server can then exercise a behavior the client cannot process,
or spend resources on a behavior the client will not complete. Provided each
implementation meets CAP-1 through CAP-3 on its own, the result is a failed
exchange or wasted work, not weakened security. {{naming}} says when
an unregistered value can be used and when to register it.

# Privacy Considerations {#privacy-considerations}

A capability set can help distinguish clients and so contributes to
fingerprinting, including of a release or rollout cohort during a staged
rollout ({{example-deferred-response}}), though an authorization server often
learns the software from the `client_id` already. Restricting request-level
signals to the values a server lists ({{discovery}}) limits what a client
discloses.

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

Capability values MUST NOT encode information about an end user or a specific
device. Extensions assess the fingerprinting effect of capabilities whose
availability depends on the deployment environment ({{extension-contents}}).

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
  superseding value exists; an obsolete value remains registered.

Absent-Signal Behavior:
: What the server does when the value is not in the effective set. Recording
  this makes CAP-1 in {{invariants}} checkable at registration time.

Carriers:
: The carriers in which the value is meaningful: either or both of "request
  parameter" and "HTTP field".

Endpoints:
: The endpoints or request types at which the value is meaningful, where
  applicable, including which follow-on requests carry it.

Change Controller:
: For values defined in IETF stream documents, the IETF. Otherwise, the party
  responsible for the registration.

Specification Document(s):
: A reference to the document defining the value.

Designated experts evaluating a registration request should:

- confirm that the value satisfies CAP-1 through CAP-3 in {{invariants}} and is
  justified on one of the grounds in {{eligibility}};
- consider whether one of the three questions in {{eligibility}} shows that
  another mechanism fits the behavior better;
- confirm that the specification defines the optional behavior enabled and
  meets the requirements this document places on extensions, including those
  in {{param}}, {{server-behavior}}, and {{extension-contents}};
- confirm that the registered absent-signal behavior is at least as
  conservative as what the server would apply had the value never been
  defined;
- confirm that the value encodes no information about an end user or a specific
  device ({{privacy-considerations}});
- consider the interoperability and operational effects of false assertions
  and signal removal; and
- reject values that duplicate the semantics of an existing registration, differ
  from one only in letter case, or name a document revision rather than a
  behavior.

The designated experts should presume that a registration is acceptable when
these requirements are met. They may obtain feedback from the OAuth Working
Group or its successor, but working group consensus is not required.

The registry is initially empty.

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

This specification registers no capability values. The
`accept-deferred-response` and `txn-challenge` values below are illustrative,
corresponding to behaviors described in {{existing-drafts}}. Line breaks in
form-encoded request bodies and in field values are for display only.

## Deferred Token Response {#example-deferred-response}

This example adopts the deferred-response behavior as {{existing-drafts}}
proposes and changes only how the client opts in; the deferral, polling, and
behavior when the value is absent are those {{DTR}} defines.

The authorization server advertises the value in its metadata {{RFC8414}}
({{discovery}}):

~~~ json
{
  "issuer": "https://as.example.com",
  "token_endpoint": "https://as.example.com/token",
  "client_capabilities_supported": ["accept-deferred-response"]
}
~~~
{: title="Authorization server metadata excerpt"}

A client release that can process a deferred response signals the value on its
token request. The client is public, so the request also carries a DPoP proof
{{RFC9449}}, which Section 11.1 of {{DTR}} requires on a token request that
yields a deferred response:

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

The authorization server elects to defer and, in place of a token response,
returns the deferred response defined in Section 6.4 of {{DTR}}:

~~~ http-message
HTTP/1.1 400 Bad Request
Content-Type: application/json
Cache-Control: no-store

{
  "error": "authorization_pending",
  "deferral_code": "TfZUlGEqTJeW7oNlcxnXs2kECOk",
  "expires_in": 10800,
  "interval": 60
}
~~~
{: title="Deferred response to a request that signals the capability"}

The client then polls as {{DTR}} describes. The polls continue the deferral
that the original request elicited; a registration of the value states whether
they also carry it ({{signal-scope}}).

A token request whose effective set does not contain the value never elicits a
deferral: the authorization server completes it synchronously, or returns an
error under the grant's rules (Section 5.3 of {{DTR}}). Omitting the value
rules out deferral, not failure.

Because the signal is per request, a client identified by a published metadata
document {{CIMD}} can stage this behavior: an updated release signals the value
to one authorization server and sends others nothing new, older releases that
share the client identifier continue as before, and the updated release can
stop signaling on its next request.

## Challenge at a Protected Resource {#example-protected-resource}

In this example, a payment at the resource requires transaction-specific
approval, whatever the request carries ({{server-behavior}}). The example
adopts the transaction challenge behavior as {{existing-drafts}} proposes and
changes only how the client signals that it can process the challenge; the
challenge, and how the client completes it, are those {{TXN-CHALLENGE}}
defines.

The protected resource advertises the value in its metadata {{RFC9728}}
({{discovery}}):

~~~ json
{
  "resource": "https://api.example.com",
  "authorization_servers": ["https://as.example.com"],
  "client_capabilities_supported": ["txn-challenge"]
}
~~~
{: title="Protected resource metadata excerpt"}

A client that can process the challenge, itself or by relaying it to a
component that completes it ({{field}}), signals the value on its payment
request:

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

The resource elects to return the challenge defined in Section 4.2 of
{{TXN-CHALLENGE}}. The response could have differed without the field, so it
lists the field in `Vary` ({{field-caching}}):

~~~ http-message
HTTP/1.1 401 Unauthorized
Vary: OAuth-Client-Capabilities
WWW-Authenticate: DPoP error="transaction_authorization_required",
  algs="ES256",
  transaction_challenge="eyJhbGciOiJFUzI1NiIsInR5cCI6InR4bi1h..."
~~~
{: title="Challenge in response to a request that signals the capability"}

The resource could return the same challenge to a request without the field
if it knew out of band that the client supports challenges (Section 4.1 of
{{TXN-CHALLENGE}}), since that knowledge also puts the value in the effective
set ({{carriers}}). With neither, it does not return the challenge.

Approval remains required in every case. Without the value, the resource
refuses the request unless another path meets that requirement
({{server-behavior}}); when it challenges, it accepts the payment only with an
access token bound to the challenged transaction (Section 6.2 of
{{TXN-CHALLENGE}}).

## Illustrative Registry Entry {#example-registration}

The following illustrative entry for the deferred-response behavior in
{{existing-drafts}}, filled in as {{iana-registry}} describes, is not a
registration request.

Capability Value:
: `accept-deferred-response`

Description:
: The client can process a deferred token response.

Status:
: current

Absent-Signal Behavior:
: The authorization server does not defer. It responds synchronously only if
  it can complete every check it requires without deferral, and otherwise
  returns an error.

Carriers:
: request parameter

Endpoints:
: token endpoint, on a request that can be deferred but not on polls

Change Controller:
: IETF

Specification Document(s):
: {{DTR}}

# Applying This Specification to Existing Drafts {#existing-drafts}

This appendix is informative. It summarizes how the two extensions that
motivated this work could use the mechanism. The mappings are proposals:
adopting one is for each extension's authors, who also specify how the existing
and new signals coexist ({{extension-contents}}).

| Extension | Existing signal | Proposed value | Carrier |
|---|---|---|---|
| {{DTR}} | `deferred` in `completion_mode` on the token request | `accept-deferred-response` | Request parameter |
| {{DTR}} | `deferred_interactive` in `completion_mode` | A second value, which takes effect only with `accept-deferred-response` | Request parameter |
| {{TXN-CHALLENGE}} | `Accept-Txn-Challenge: ?1` | `txn-challenge` | HTTP field |
{: title="Proposed mappings"}

Two caveats affect the {{DTR}} mapping. The `deferred_token_response_supported`
metadata of {{DTR}} would be subsumed by `client_capabilities_supported`
containing `accept-deferred-response`, although the {{DTR}} metadata alone does
not show that a server recognizes the value ({{discovery}}). And the mapping
assumes a client that opts in at the token endpoint without sending the
pre-token hint of Section 5.2 of {{DTR}}; how an adopting extension handles
clients that send that hint is a separate coexistence decision
({{extension-contents}}).

# Design Rationale {#rationale}

This appendix is informative.

## Survey of Existing Mechanisms {#survey}

OAuth has static client metadata {{RFC7591}}, extensible server metadata
{{RFC8414}} {{RFC9728}}, and per-extension signals; before this specification
it had no generic client capability parameter, field, or registry
{{IANA-OAUTH}}. The registry proposed in {{DTR}} defines values for the
`completion_mode` request parameter and provides no HTTP field for signaling
what a client can process at a protected resource. Client metadata applies to a
registration; instances that share it can still have different capabilities on
a particular request. Server metadata runs only from server to client, and
`scope` concerns authorization, which a capability does not (CAP-2).

## Comparison with HTTP Preferences {#why-not-prefer}

`Prefer` {{RFC7240}} is the closest existing mechanism. A server may ignore a
preference, as it may decline to exercise a capability, and `respond-async`
lets a client indicate "its capability and preference for handling asynchronous
responses" ({{Section 4.1 of RFC7240}}). A registered preference could carry
each behavior in {{existing-drafts}} on direct HTTP requests, such as token
requests and protected resource requests. As an HTTP field, though, `Prefer`
cannot cross the redirect at the authorization endpoint ({{asymmetry}}), and it
has no Request Object or pushed-request form. An extension that needs a
capability signaled on an authorization request can use the request parameter
({{param}}).

For the HTTP carrier alone, a registered preference listing capability values,
such as `Prefer: oauth-client-capabilities="txn-challenge"`, could use the
registry in {{iana-registry}}. A server whose application of a preference
affects caching must, however, list `Prefer` in `Vary` whether or not the
request carried it ({{Section 2 of RFC7240}}), so caches would key on every
preference a client sends rather than only on its capabilities. The list would
also be a quoted string parsed by the `capability-list` rule in {{values}}, not
a Structured Fields List ({{field}}).

## Trade-offs {#tradeoffs}

- Cache variation: a protected resource whose responses vary by capability
  lists the field in `Vary`, keying the cache on the whole list rather than on
  one feature, though protected responses are typically not shared-cacheable.
- Registry coordination: a shared registry requires naming discipline and
  agreement on CAP-1 through CAP-3, which a dedicated parameter does not.
- No preference order: a client signals behaviors it can process, and the
  server chooses among them under current policy. A protocol in which the
  client requests one advertised option also needs to define what happens if
  that option is no longer available.

## Open Issues {#open-issues}
{: removeinrfc="true"}

- Which extension needs the parameter at the authorization endpoint? Without
  one, a later revision may drop it at the authorization and pushed
  authorization request endpoints. See [#37](https://github.com/mcguinness/draft-mcguinness-oauth-client-capabilities/issues/37).
- Should the HTTP carrier be a registered `Prefer` preference
  ({{why-not-prefer}})? See [#35](https://github.com/mcguinness/draft-mcguinness-oauth-client-capabilities/issues/35).
- If it stays a field, should it be named `Accept-OAuth-Capabilities`? See
  [#34](https://github.com/mcguinness/draft-mcguinness-oauth-client-capabilities/issues/34).
- Should a server report which capabilities it acted on, as
  `Preference-Applied` {{RFC7240}} does? See [#33](https://github.com/mcguinness/draft-mcguinness-oauth-client-capabilities/issues/33).
- Should a registered client be able to declare a default capability set in
  its client metadata? See [#36](https://github.com/mcguinness/draft-mcguinness-oauth-client-capabilities/issues/36).

# Acknowledgments
{:numbered="false"}

This work was motivated by {{DTR}} and {{TXN-CHALLENGE}}, which use different
signals to determine whether a client can process a new response.
