---
layout: "../../../layouts/StudyGuideLayout.astro"
title: "When a UDP datagram is too big"
description: "Calculate the payload that fits a path and explain why losing one IP fragment can lose the whole UDP datagram."
collection: "reading-path"
chapter: 4
nextPath: "tutorials/transport/reassembly/"
nextLabel: "Apply it · Reassemble and verify a file"
---

## Do the byte budget

The **maximum transmission unit**, or MTU, gives the largest IP packet one link can carry without fragmentation. The **path MTU** is the smallest MTU along the route. Suppose the path MTU is 1,500 bytes and the IPv4 header has no options.

| Part of the IP packet                        | Byte budget |
| -------------------------------------------- | ----------: |
| IPv4 header                                  |          20 |
| UDP header                                   |           8 |
| Maximum UDP payload without IP fragmentation |       1,472 |

The UDP payload contains everything your program passes to the socket. If your application adds the assignment's 11-byte DATA header, the file chunk itself can use at most **1,461 bytes** under those assumptions. Other paths and header sizes can change that number. [PDF p. 3]

## Follow a datagram that exceeds the budget

When a packet is too large for the outgoing MTU, IPv4 can split it into fragments if fragmentation is permitted. The receiving IP layer reassembles the fragments before passing the datagram to UDP. If one fragment is missing, the receiver cannot deliver the complete UDP datagram to the waiting application. When fragmentation is forbidden, an oversized packet can be dropped instead.

IP fragment reassembly reconstructs **one IP packet**. File reassembly in your lab uses application sequence numbers to place **many chunks** in a file. A sequence number in your application header and the IPv4 fragment offset describe two different positions.

### Predict

Your file chunk is 1,470 bytes. You add the 11-byte application header. Will it fit the 1,500-byte IPv4 budget?

<details>
<summary>Show the reasoning</summary>
<p>No. The UDP payload would be 1,481 bytes. With eight bytes for UDP and twenty bytes for IPv4, the IP packet would be 1,509 bytes, nine bytes above the assumed MTU.</p>
</details>

**Reading** · Kurose and Ross, 9th ed., §4.3, especially §4.3.1 · [RFC 791](https://www.rfc-editor.org/rfc/rfc791.html) · [Read a B1 chunk-size plot](../../read-transfer-plots/).
