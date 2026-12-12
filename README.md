# OAuth 2.0 Client Capabilities

This is the working area for the individual Internet-Draft, "OAuth 2.0 Client Capabilities".

OAuth extensions can require a client to handle a new response or complete
another interaction. This draft proposes a shared vocabulary for signaling
those abilities on each request. It uses the `client_capabilities` parameter
at OAuth endpoints and the `OAuth-Client-Capabilities` HTTP field at protected
resources. A server can choose a compatible path while applying the same
security and authorization requirements. Each extension defines its fallback
and any commitments for later requests. Discovery is advisory by default.

* [Editor's Copy (HTML)](https://mcguinness.github.io/draft-mcguinness-oauth-client-capabilities/draft-mcguinness-oauth-client-capabilities.html)
* [Editor's Copy (TXT)](https://mcguinness.github.io/draft-mcguinness-oauth-client-capabilities/draft-mcguinness-oauth-client-capabilities.txt)
* [Datatracker Page](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-client-capabilities/) (after first submission)

## Companion Analysis

* [Applying the Admission Test to Existing OAuth Behaviors](AUDIT.md): runs the draft's admission criterion over existing specs. Finds that admissibility turns on framing but that framing alone is not enough: a candidate can satisfy CAP-1 and still be barred by CAP-2. DPoP nonce enforcement and token-lifetime concessions fail; offering the nonce challenge, framed as a selection with refusal as the fallback, passes. Also separates gating from selection: a behavior can be safe to issue unconditionally and still warrant a signal, so that a resource server choosing among challenge paths does not pick one the client cannot complete. Most candidates surveyed need no capability at all.

* [Proposed adoption and interoperability checks](ADOPTION.md) compares the
  published -01 drafts with the proposed mappings in Appendix B. The
  [DTR edits](adoption/deferred-token-response.md) and
  [transaction challenge edits](adoption/transaction-authorization-challenge.md)
  include proposed replacement text, transition rules, and questions for
  the extension authors.

* [Test vectors](test-vectors.md) cover request classification, carrier
  parsing, advisory discovery, and server behavior. They distinguish the
  base mechanism from extension-specific commitments.

## Motivating Drafts

Each extension can adopt the common signal independently.

* [Deferred Token Response](https://datatracker.ietf.org/doc/draft-ietf-oauth-deferred-token-response/): `completion_mode=deferred` request parameter
* [Transaction Authorization Challenge](https://datatracker.ietf.org/doc/draft-rosomakho-oauth-txn-challenge/): `Accept-Txn-Challenge: ?1` HTTP field

## Related Drafts

* [OAuth Client ID Metadata Document](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/) (identifying clients without prior registration)
* [OAuth 2.0 Software Statement Issuance](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-software-statement-issuance/) (signed client metadata)
* [OAuth 2.0 Client Instance Assertion](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-client-instance-assertion/) (instance layer; see [#36](https://github.com/mcguinness/draft-mcguinness-oauth-client-capabilities/issues/36) on a client metadata default)

## Contributing

See the [guidelines for contributions](CONTRIBUTING.md).

Contributions can be made by creating pull requests. The GitHub interface supports creating pull requests using the Edit (✏) button.

## Command Line Usage

Formatted text and HTML versions of the draft can be built using `make`.

```sh
$ make
```

Command line usage requires that you have the necessary software installed. See [the instructions](https://github.com/martinthomson/i-d-template/blob/main/doc/SETUP.md).
