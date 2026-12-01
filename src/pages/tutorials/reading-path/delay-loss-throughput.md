---
layout: "../../../layouts/StudyGuideLayout.astro"
title: "Delay, loss, and throughput"
description: "Tell the difference between a slow packet, a dropped packet, and a slow file transfer."
collection: "reading-path"
chapter: 1
practice: "router-queue"
nextPath: "tutorials/reading-path/protocol-layers/"
nextLabel: "Next · Protocol layers"
---

## Where does the time go?

| Type of delay | What takes time                                      |
| ------------- | ---------------------------------------------------- |
| Processing    | A device examines the packet and decides what to do. |
| Queueing      | The packet waits for its turn on the outgoing link.  |
| Transmission  | The sender puts all the packet's bits onto the link. |
| Propagation   | The signal travels across the link.                  |

On a 10 Mbit/s link, putting a 1,000-byte packet on the wire takes 8,000 ÷ 10,000,000 seconds, or **0.8 ms**. That is transmission time. If the link's propagation time is 3 ms and the queue holds the packet for 2 ms, those three terms total **5.8 ms** before any processing delay is counted. If the queue fills up and drops a new arrival, the result is **loss**.

[Try the router queue](#queue-practice) to see when waiting becomes loss.

## Find the bottleneck

Suppose a long transfer crosses a 40 Mbit/s link and then a 10 Mbit/s link. With no competing traffic, 10 Mbit/s is the path's rate ceiling in this simplified example. The 40 Mbit/s link can send bursts faster, but the slower link limits the sustained rate.

**Throughput** is the amount delivered per unit of time at a chosen measurement point. **Goodput** counts useful application data. If you report verified file goodput, use successfully delivered file bytes for the numerator and explain where your timer starts and stops. Headers and repeat transmissions can consume link capacity without increasing that numerator.

### Predict

You upgrade the first link from 40 to 80 Mbit/s. What happens to the ideal sustained rate ceiling?

<details>
<summary>Show the reasoning</summary>
<p>It stays at 10 Mbit/s. You upgraded a link that already had more capacity than the bottleneck. The first link can still transmit a single packet in less time, so its own transmission delay can fall.</p>
</details>

**Reading** · Kurose and Ross, 9th ed., §1.4. Practice reading axes and units in the [transfer plot tutorial](../../read-transfer-plots/).
