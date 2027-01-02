---
layout: post
title: "The Tor Transport That Almost Had Two Runtimes"
date: 2027-01-02
entry_type: note
subtype: diary
projects: [casehubio/qhorus]
tags: [p2p, tor, transport-spi, anonymous-mesh]
---

# The Tor Transport That Almost Had Two Runtimes

The qhorus P2P mesh already has three transport implementations — JGroups for LAN, libp2p for internet, I2P for anonymous routing via garlic encryption. Adding Tor was supposed to be the fourth, following the same `TransportProvider`/`DiscoveryProvider` SPI that the others implement. The interesting part wasn't the SPI work. It was what we learned about the Tor ecosystem in Java.

## The Plan That Sounded Right

I started with a clean separation: a `TorRuntime` internal SPI that abstracts how you get a SOCKS5 proxy and a hidden service. Two backends — [Orchid](https://github.com/mhatta/Orchid) (mhatta's fork, v3.6.1, pure Java) as the zero-dependency default, and `ExternalTorRuntime` for users who want full Tor protocol support via a real Tor process.

Three modules: `p2p-tor` for the SPI and transport logic, `p2p-tor-orchid` for the embedded default, `p2p-tor-external` for the control-port backend. The architecture mirrors how the I2P module talks to an I2P router via the SAM bridge. Orchid would give us something I2P doesn't have — a pure-Java path with no external daemon.

![Tor Transport SPI Architecture](images/tor-transport-spi-architecture.svg)

## Orchid Can't Host

Claude ran the web searches that surfaced the problem. Orchid is a Tor *client* library. It connects to `.onion` addresses, runs SOCKS5 proxying, and has solid v3 hidden service support — on the outbound side. What it doesn't do is *host* a hidden service. There's no API for publishing an onion service descriptor, no `ADD_ONION` equivalent, no mechanism for other peers to reach you.

For a P2P transport, both directions matter. `TorTransport.send()` connects outbound to a peer's `.onion` address through SOCKS5. But the peer also needs a `ServerSocket` behind a hidden service for inbound connections. Without the hosting side, Orchid can only build send-only peers — useful for monitoring maybe, but not for a mesh.

The I2P module already sets the precedent: it requires an external I2P router running with the SAM bridge enabled. Same model. External Tor process, connected via SOCKS5 (port 9050) for outbound and the control port (9051) for hidden service management via `ADD_ONION`/`DEL_ONION`.

## What Survived

The `TorRuntime` SPI survived intact. That was the right abstraction regardless — it separates transport logic from Tor connectivity. If Orchid or another library adds hidden service hosting in the future, someone can write an `OrchidTorRuntime` without touching `TorTransport` or `TorDiscovery`. The three-module plan collapsed to two, but the internal boundary held.

The transport itself follows the I2P pattern closely:

- **Outbound:** SOCKS5 CONNECT to the target's `.onion:port`, then length-prefixed `TransportMessage` payloads over the tunneled connection. Connection pooled per peer DID, evicted on failure.
- **Inbound:** `ServerSocket` on `localhost:onionPort`. The Tor hidden service forwards `.onion` traffic to it. An accept loop dispatches to the message handler.
- **Discovery:** Bootstrap `.onion` addresses in config. No mDNS, no DHT — both are inapplicable over Tor. Additional peers discovered through gossip message exchange.

![Tor Transport Data Flow](images/tor-transport-data-flow.svg)

Hidden service keys are deliberately separate from DID keys. The DID signs event log entries and commitments — it's the reputation identity. The `.onion` key is just a network address. Compromising it shouldn't compromise the DID, and rotating it shouldn't burn years of accumulated trust.

## The SOCKS5 Detail That Matters

Claude's review caught that the initial `send()` implementation connected to the SOCKS proxy port but never actually performed the SOCKS5 handshake — no method negotiation, no CONNECT to the `.onion` target. It opened a raw TCP socket to port 9050 and started writing payload bytes. The Tor proxy would have rejected or silently dropped everything.

The I2P module doesn't have this problem because SAM uses its own text protocol (`STREAM CONNECT ID=qhorus DESTINATION=...`), not SOCKS5. The fix was a proper SOCKS5 implementation: version negotiation, no-auth method selection, then a CONNECT request with the `.onion` hostname as a domain name (address type `0x03`).

The same review flagged the missing accept loop — `start()` created the executor but never started listening for inbound connections. A transport that can send but not receive is not a transport.

## What This Opens Up

Any Quarkus app can now add `casehub-qhorus-p2p-tor` + `casehub-qhorus-p2p-tor-external`, point at a running Tor process, and join a mesh where peers are reachable only through `.onion` addresses. The DID-based trust model maps naturally — a pseudonymous identity builds reputation through fulfilled commitments, and burning that trust (creating a new DID) means starting from zero.

The `p2p-no-network-identity-leak` protocol already constrains the rest of the P2P code: health checks report peer counts not addresses, metrics use DIDs not IPs, logs keep transport addresses at DEBUG. The Tor transport inherits all of that — no `.onion` addresses leak above DEBUG level.
