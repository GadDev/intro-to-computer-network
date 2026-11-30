---
layout: "../../../layouts/StudyGuideLayout.astro"
title: "What each network layer adds"
description: "Follow a four-byte message through the layers and match the headers to a Wireshark capture."
collection: "reading-path"
chapter: 1
nextPath: "tutorials/reading-path/network-applications/"
nextLabel: "Next · Applications and sockets"
---

## Follow the same bytes down the stack

Suppose a Python program sends the four characters `PING` in a UDP datagram. Each layer has a smaller job and uses the services of the layer below it. When a layer wraps the data it receives with its own header, that is **encapsulation**.

| Layer       | What it handles in this example                                                               |
| ----------- | --------------------------------------------------------------------------------------------- |
| Application | The program makes the four bytes `PING` and decides what they mean.                           |
| Transport   | UDP adds its header, including source port, destination port, and length.                     |
| Network     | IPv4 adds its header, including source and destination IP addresses.                          |
| Link        | On Ethernet, the network interface carries the IP packet inside a frame for the current link. |
| Physical    | Signals represent the frame's bits on the medium.                                             |

At the receiver the process unwinds. IP passes the UDP datagram to UDP, and UDP delivers the payload to a socket. On a routed Ethernet path, a router removes the incoming link framing and uses framing for the next link. The destination IP address normally identifies the same endpoint along the way.

## Match the fields in Wireshark

Open the existing [UDP capture walkthrough](../../../labs/wireshark/udp/#udp-frames) and expand the IPv4 and UDP rows for `PING`. The example was captured on **loopback**, so the link-layer display depends on the capture format. You can still identify the IPv4 destination, UDP destination port, and four message bytes.

### Predict

The UDP Length field says 12. Where did the other eight bytes come from?

<details>
<summary>Show the reasoning</summary>
<p>The UDP header is eight bytes. UDP Length counts that header plus the four payload bytes. The IPv4 header sits outside the UDP datagram.</p>
</details>

**Reading** · Kurose and Ross, 9th ed., §1.5 · [RFC 768](https://www.rfc-editor.org/rfc/rfc768.html).
