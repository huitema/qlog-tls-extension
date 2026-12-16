---
title: "QLOG extension for TLS events"
abbrev: "qlog-tls"
category: info

docname: draft-huitema-quic-qlog-tls-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Web and Internet Transport"
workgroup: "QUIC"
keyword:
 - QUIC
 - TLS
 - QLOG
venue:
  group: "QUIC"
  type: "Working Group"
  mail: "quic@ietf.org"
  github: "huitema/qlog-tls-extension"

author:
 -
    fullname: Christian Huitema
    organization: Private Octopus Inc.
    email: huitema@huitema.net
 -
    fullname: Apoorv Kothari
    email: apoorv@toidiu.com

normative:

   RFC9000:
   RFC9001:
   RFC9846:

   I-D.ietf-quic-qlog-main-schema:

informative:

...

--- abstract

When logging QUIC connections using QLOG, we want to capture TLS events
that help understand the behavior of the connection, such as for
example SNI selection or ALPN negotiation. This draft lists the
relevant events and proposes logging extensions.

--- middle

# Introduction {#intro}

This document defines a qlog event schema (Section 8 of
{{I-D.ietf-quic-qlog-main-schema}})
containing concrete events for the TLS events impacting
QUIC connections {{RFC9000}}. QUIC use TLS 1.3 ({{RFC9846}}) as defined in {{RFC9001}}.
In addition to session establishment and key negotiation, QUIC connections
use elements like Service Name Identification (SNI) or Application
Layer Protocol Name (ALPN) that are obtained through the TLS exchange.

The event namespace with identifier tls is defined; see {{event-schema}}.
In this namespace multiple events derive from the qlog abstract Event
class (Section 7 of {{I-D.ietf-quic-qlog-main-schema}}), each extending
the data field and defining their name field values and semantics.
The data types that the events use are defined in {{data-types}}


# Conventions and Definitions

{::boilerplate bcp14-tagged}

# Event Schema Definition {#event-schema}

This document describes how the core TLS protocol and selected extensions can be
expressed in qlog using a newly defined event schema. Per the requirements in
(Section 8 of {{I-D.ietf-quic-qlog-main-schema}}), this document registers the
tls namespace. The event schema URI is `urn:ietf:params:qlog:events:tls`.


## Draft Event Schema Identification

This section is to be removed before publishing as an RFC.

Only implementations of the final, published RFC can use the events
belonging to the event schema with the URI
urn:ietf:params:qlog:events:tls.  Until such an RFC exists,
implementations MUST NOT identify themselves using this URI.

Implementations of draft versions of the event schema MUST append the
string "-" and the corresponding draft number to the URI.  For
example, draft 00 of this document is identified using the URI
urn:ietf:params:qlog:events:tls-00.

# QUIC Event Overview

TODO: fill in the names of other events besides ALPN

{{tls-events}} summarizes the name value of each event type that is defined in
this specification.

| Name value                            | Importance |  Definition |
|:--------------------------------------|:-----------| :------------|
| tls:resumption               | Base       | {{tls-resumption}} |
| tls:alpn_information         | Core       | {{tls-alpninformation}} |
{: #tls-events title="TLS Events"}

QUIC events extend the `$ProtocolEventData` extension point defined in
{{Section 8.2 of I-D.ietf-quic-qlog-main-schema}}. Additionally, they allow for direct extensibility by their use of
per-event extension points via the `$$` CDDL "group socket" syntax, as also
described in {{Section 8.2 of I-D.ietf-quic-qlog-main-schema}}.

~~~ cddl
TLSEventData = TLSALPNInformation / TLSResumption

$ProtocolEventData /= TLSEventData
~~~
{: #quicevent-data-def title="TLSEventData definition and ProtocolEventData
extension"}

The concrete TLS event types are further defined below, their type identifier
is the heading name. The subdivisions in sections on Connectivity, Transport,
Security, and Recovery are purely for readability.

# TLS Events {#tls-ev}

TODO: fill in other events besides ALPN

## resumption {#tls-resumption}

TLS is a collection of 3 sub-protocols: Handshake, Record, and Alert. The goal of the Handshake protocol is to establish encryption keys so that the Record protocol can send and receive encrypted data. Therefore, from the perspective of the Application, the Handshake is pure overhead. TLS 1.2 takes a minimum of 2-RTTs to complete the Handshake, while a TLS 1.3 handshake can complete in 1-RTT.

Session Resumption is a performance optimization which allows secrets and trust established in a previous connection to bootstrap future connections. A Server willing to support Session Resumption, first sends a session-ticket (or session ID for TLS 1.2) to the Client. The Client can then present the session-ticket in a future connection to take advantage of an abbreviated Handshake. The abbreviated Handshake allows peers to save 1-RTT for TLS 1.2 and expensive CPU costs. The `resumption` event has Base importance level and Applications SHOULD emit it.

Session Resumption is an optional TLS feature and Applications SHOULD emit the `resumption_status` field to indicate if a session-ticket was offered by the Client and if resumption was successful. Applications SHOULD emit the `failure_reason` to communicate why a ticket was rejected.

Each session-ticket carries a lifetime for which it is valid. Since expired session-tickets can be a reason for a rejected resumption, the `ticket_ttl` field captures the time left on a session-ticket in seconds. A positive number indicates that the ticket is still valid while a negative number indicates how long ago the ticket expired. Endpoints omit the field when they cannot read the ticket. Applications SHOULD emit the `ticket_ttl` field.

0-RTT is an optimization in TLS 1.3 that allows Clients to request data before completing the Handshake. A Server typically opts-in to 0-RTT support by issuing 0-RTT enabled session-tickets to the Client. A Client can then present the ticket along with an early-data request during its very first payload. A Server can then respond to the early-data request immediately, thus achieving a 0-RTT delay in data transfer. A Server can also change its mind and reject the 0-RTT request. Applications SHOULD emit the `zero_rtt_status` field to indicate the status of 0-RTT.

~~~ cddl
TLSResumption = {
    ?resumption_status: ResumptionStatus

    // The reason for the `rejected` status. Free text covers
    // reasons not listed in ResumptionFailureReason.
    ?failure_reason: ResumptionFailureReason / text

    // Seconds until the ticket expires, as computed by the logging endpoint.
    // A negative number means the ticket expired that many seconds ago.
    ?ticket_ttl: int

    // session-ticket supports 0-rtt/early resumption
    ?zero_rtt_status: ZeroRttStatus

    * $$tls-resumption-extension
}

// not_offered: Client did NOT offer a session-ticket
// resumed: Client offered a session-ticket and session was resumed
// rejected: Client offered a session-ticket and session was NOT resumed
ResumptionStatus = "not_offered" / "resumed" / "rejected"

// expired: the ticket lifetime had elapsed
// unknown_ticket: the server could not decrypt or find the ticket
// cipher_mismatch: the ticket cipher suite was not offered or not acceptable
// alpn_mismatch: the ALPN differs from the original connection
// sni_mismatch: the server name differs from the original connection
// policy: the server declined resumption for a local reason
ResumptionFailureReason = "expired" / "unknown_ticket" / "cipher_mismatch" /
    "alpn_mismatch" / "sni_mismatch" / "policy"

// not_supported: session-ticket does NOT allow early data
// not_offered: session-ticket allows early data but Client sent none
// accepted: Client sent early data and Server accepted it
// rejected: Client sent early data and Server rejected it
ZeroRttStatus = "not_supported" / "not_offered" / "accepted" / "rejected"
~~~
{: #tls-resumption-def title="TLSResumption definition"}

## alpn_information {#tls-alpninformation}

The `alpn_information` event supports Application-Layer Protocol Negotiation
(ALPN) over the QUIC transport; see {{?RFC7301}} and {{Section 8.1 of
RFC9001}}. It has Core importance level.

QUIC endpoints are configured with a list of supported ALPN identifiers. During
the TLS handshake, the client sends its list, and the server chooses one
identifier from both lists and sends it back. If no match is found, the
connection is closed.

ALPN identifiers are byte sequences, which are often valid UTF-8. The
`ALPNIdentifier` type can hold either form: `byte_value` holds the raw bytes,
and `string_value` holds the identifier as text. Implementations SHOULD log at
least one form and MAY log both.

~~~ cddl
TLSALPNInformation = {
    ? server_alpns: [* ALPNIdentifier]
    ? client_alpns: [* ALPNIdentifier]
    ? chosen_alpn: ALPNIdentifier

    * $$tls-alpninformation-extension
}

ALPNIdentifier = {
  ? byte_value: hexstring
  ? string_value: text
}
~~~
{: #tls-alpninformation-def title="TLSALPNInformation definition"}

A client usually logs this event twice: first with `client_alpns` when it
offers its list, then with `chosen_alpn` when it learns the server's choice. It
can instead log a single event with both fields once it learns the choice.

A server logs this event once, after it chooses, with `client_alpns`,
`server_alpns`, and `chosen_alpn`.


# TLS Data Type Definitions {#data-types}

TODO.

# Security Considerations {#security}

TODO Security


# IANA Considerations {#iana}

This document registers a new entry in the "qlog event schema URIs"
registry, which was created in Section 15 of {{I-D.ietf-quic-qlog-main-schema}}):

   Event schema URI:  urn:ietf:params:qlog:events:tls

Event-types: TODO. List the new events that are created here.

Description:  Event definitions related to the use of TLS 1.3 ({{RFC9846}}) as defined in {{RFC9001}}.


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
