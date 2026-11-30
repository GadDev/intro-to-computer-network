---
layout: "../../../layouts/StudyGuideLayout.astro"
title: "How data reaches the right socket"
description: "Read port numbers in a capture and explain how multiple applications can share one host."
collection: "reading-path"
chapter: 3
nextPath: "tutorials/transport/udp/"
nextLabel: "Next · Follow a UDP datagram"
---

## Zoom in from hosts to programs

IP gets data toward the destination host. A transport protocol such as TCP or UDP lets processes exchange data. On the sending side, **multiplexing** means carrying data from several sockets over the same network stack. At the destination, **demultiplexing** means sorting incoming data to the appropriate socket.

## Trace two clients on one server port

These example addresses are illustrative. Two TCP clients contact the same server at `192.0.2.20:5001`.

| Client address and port | Server address and port |
| ----------------------- | ----------------------- |
| `192.0.2.10:51000`      | `192.0.2.20:5001`       |
| `192.0.2.11:51000`      | `192.0.2.20:5001`       |

The peers can reuse the same source port because they have different IP addresses. A TCP connection is identified by both IP addresses and both port numbers, its **four-tuple**. The service can listen on port 5001 while each established connection has its own connected socket.

With a typical unconnected UDP server socket, an incoming datagram is delivered using its local destination address and port, including a wildcard bind if configured. Datagrams from different senders can reach the same socket. The receiving program can get the sender from `recvfrom()`.

### Predict

A Wireshark display filter says `tcp.port == 5001`. If many clients talk to that server, does the filter isolate one connection?

<details>
<summary>Show the reasoning</summary>
<p>No. It matches all TCP packets where port 5001 is the source or destination port. Select a packet from the conversation you want and use Analyze → Follow → TCP Stream to isolate it.</p>
</details>

**Reading** · Kurose and Ross, 9th ed., §§3.1–3.2 · [Try the filters in the TCP capture](../../../labs/wireshark/#filters-heading).
