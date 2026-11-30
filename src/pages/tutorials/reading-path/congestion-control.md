---
layout: "../../../layouts/StudyGuideLayout.astro"
title: "Why TCP slows down on a busy path"
description: "Follow a queue as it fills and distinguish congestion control, flow control, and UDP pacing."
collection: "reading-path"
chapter: 3
nextPath: "tutorials/reading-path/ipv4-forwarding/"
nextLabel: "Next · Choose the router’s next hop"
---

## Picture a queue with an exit

Imagine two senders each offer 8 Mbit/s to a shared 10 Mbit/s link. The link can transmit only 10 Mbit/s, so the queue grows while that load persists. Packets spend more time waiting. If the buffer fills, a router may drop packets. Retransmissions can take up more of the same limited capacity.

## Follow the classic TCP response

Classic TCP uses a **congestion window** (`cwnd`) to limit bytes in flight based on conditions along the path. During **slow start**, ACKs let the sender build up that window quickly. After a threshold, **congestion avoidance** grows the window more gradually, by roughly one full-sized segment per round trip in the classic model.

Three duplicate ACKs can trigger **fast retransmit**. The sender retransmits the missing segment before the timer expires and continues at a reduced rate during **fast recovery**. A retransmission timeout is a stronger signal in the classic model. It drops the congestion window to one full-sized segment and resumes slow start. Specific algorithms and operating-system settings can change the details.

The receiver advertises a separate **receive window** (`rwnd`) based on how much more data it can accept. That is flow control. If the congestion window is 12,000 bytes and the receive window is 8,000 bytes, the sender uses the smaller limit. With 5,000 bytes already in flight, it can send up to 3,000 more before it needs an ACK or a window update.

## Relate it to UDP pacing

UDP has no built-in congestion-control loop. **Pacing** in a UDP application spreads sends out over time. To reason about a result, compare otherwise equivalent trials. Longer spacing might reduce queue pressure and loss, while too much spacing might lower delivered file bytes per second. Those are hypotheses to check against your logs and plots.

### Predict

The receiving application pauses reading but the network path is idle. The receiver advertises less space. Which mechanism can slow down TCP here?

<details>
<summary>Show the reasoning</summary>
<p>Flow control. The receiver has less space and advertises a smaller receive window. Congestion control responds to conditions along the path.</p>
</details>

**Reading** · Kurose and Ross, 9th ed., §§3.6 and 3.7.1 · [RFC 5681](https://www.rfc-editor.org/rfc/rfc5681.html) · [Interpret a pacing plot](../../read-transfer-plots/).
