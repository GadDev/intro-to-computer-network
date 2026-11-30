---
layout: "../../../layouts/StudyGuideLayout.astro"
title: "From your laptop to a server"
description: "Follow a request across the Internet and see what hosts, links, routers, and protocols each do."
collection: "reading-path"
chapter: 1
nextPath: "tutorials/reading-path/delay-loss-throughput/"
nextLabel: "Next · Delay, loss, and throughput"
---

## Start at the network edge

Imagine asking a campus server for a timetable. Your laptop and the server are **hosts**, devices where applications run. They are at the **network edge**. Your laptop joins an **access network**, such as the Wi-Fi network in your classroom. The server might join a different network through a wired connection. The Internet connects those networks and many others.

A **link** carries data between neighbors over a medium such as radio, copper, or fiber. A **router** forwards a packet toward its destination by choosing an outgoing link. A **protocol** sets the rules that communicating parties follow. For example, a server can only interpret a request if it understands the request's format and what it is supposed to do with it.

## Follow one packet

| Where the packet is       | What happens there                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------ |
| Laptop on Wi-Fi           | The laptop uses the access network to reach its first router.                              |
| First router              | The router examines the destination IP address and selects a next hop.                     |
| Further links and routers | Each router repeats the forwarding decision. Other users' packets share those links.       |
| Server                    | The server's network stack passes the data up to the application that handles the request. |

In **packet switching**, the links are shared and packets are sent as capacity becomes available. A router using **store-and-forward** takes in a packet before sending it on. Several arriving packets can need the same outgoing link, so a packet may wait in a queue.

### Predict

Two laptops send to different servers. Both paths use the same busy outgoing link. Could their packets still delay each other?

<details>
<summary>Show the reasoning</summary>
<p>Yes. The packets compete for the same outgoing link. A packet can wait behind other traffic even when its destination is different.</p>
</details>

**Reading** · Kurose and Ross, 9th ed., §§1.1, 1.2, and 1.3.1.
