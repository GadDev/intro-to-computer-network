---
layout: "../../../layouts/StudyGuideLayout.astro"
title: "How two programs find each other"
description: "Use addresses, ports, processes, and sockets to explain who sends what in a client/server exchange."
collection: "reading-path"
chapter: 2
practice: "tcp-port"
nextPath: "tutorials/reading-path/python-sockets/"
nextLabel: "Next · Try Python sockets"
---

## A host can run many programs

A **process** is a running program. A **client** usually starts an exchange. A **server** waits for exchanges at a known address and port. Both programs use **sockets**, operating-system interfaces for sending and receiving data. A socket gives a program a local handle for I/O. A **port** is a number in the transport header that helps the receiving system choose where to deliver the data.

Consider a client connecting to a TCP server at `127.0.0.1:5001`. The IP address `127.0.0.1` is **loopback**, which refers to the computer running the client. Port `5001` tells TCP which service the client wants on that computer. The client normally gets a short-lived local port chosen by the operating system. That port gives the server a destination for its replies.

[Fix a client’s destination port](#port-practice) to see what happens when the host is right and the port is wrong.

| What the application needs                                | What to consider                                                                                                                      |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Ordered delivery of all bytes in a file                   | TCP gives the application an ordered byte stream. The application decides how to mark a file's length and report a verified transfer. |
| Quick updates, where a new sample can replace a stale one | UDP gives the application individual datagrams. The application decides how to handle gaps, timing, and any retries.                  |
| Consistent timing or a guaranteed minimum data rate       | Plan for delays and changing bandwidth. Ordinary Internet TCP or UDP alone cannot promise either guarantee.                           |

### Predict

The server is running on your other laptop. Where does a client running on this laptop go when it connects to `127.0.0.1:5001`?

<details>
<summary>Show the reasoning</summary>
<p>It tries port 5001 on the laptop running the client. To reach the other laptop, use an address of the server reachable over your network.</p>
</details>

**Reading** · Kurose and Ross, 9th ed., §2.1.
