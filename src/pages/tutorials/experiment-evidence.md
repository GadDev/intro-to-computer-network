---
layout: "../../layouts/StudyGuideLayout.astro"
title: "Plan a transfer experiment"
description: "Predict a result, choose what to hold fixed, and decide which evidence would support your explanation."
nextPath: "tutorials/read-transfer-plots/"
nextLabel: "Learn to read the B1–B4 plots"
---

## Start with a prediction

Use a synthetic file for practice. Before running anything, record the file, protocol, topology, buffer sizes, recovery mode, and impairment settings. Circle the single setting you plan to change. Keep the original file and the other settings fixed within that comparison. [PDF p. 5] [PDF p. 6]

| Exercise                  | Predict before you run                                                                                               | Collect to check the prediction                                                                                                                                                                           |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Part A · TCP baseline** | If you increase the send/receive buffer, what might change in timing and what should stay the same in the output?    | Log the configured buffer and transfer time, bytes, throughput, and the saved-file verdict. Keep the file and environment fixed. [PDF p. 2]                                                               |
| **B1 · Chunk size**       | Which small chunks might need more sends per file byte? What else would you check if large datagrams perform poorly? | Vary chunk size. Record throughput, packets sent, and loss. Check the actual path MTU and inspect the trace before attributing a change to fragmentation. [PDF p. 3]                                      |
| **B2 · Pacing**           | With error management off, what might happen to loss and throughput when you pause between sends?                    | Vary only delay and record the receive buffer size. Plot loss against delay and compare throughput. If available, use queue or drop counters to check a queue-overflow explanation. [PDF p. 3] [PDF p. 6] |
| **B3 · Recovery**         | If one ACK is lost, which data does your scheme retry? What changes as the loss setting rises?                       | With recovery on, change the configured loss rate. Report effective throughput and retransmissions. Use logs to distinguish a retry, a duplicate, and a failed transfer. [PDF p. 4]                       |
| **B4 · Reordering**       | If sequence numbers arrive 0, 2, 1, 3, what changes when you append by arrival rather than placing by sequence?      | Compare both reconstructions on the same arrival order where possible. Show the trace, out-of-order count, largest reordering distance, and both hash verdicts. [PDF p. 4] [PDF p. 5]                     |

## Decide what one row means

Write your throughput definition before running. Name the byte count, unit and start/stop events. For example, dividing verified file bytes by the interval from the first data send to receipt of a successful file verdict is one explicitly defined end-to-end measure. Keep the timing boundaries aligned for comparisons or explain what differs. For a failed run, keep the row and its failure verdict. Label any rate computed from partial bytes separately from verified throughput. State how failures are included in your tables and summaries. [PDF p. 2] [PDF p. 5] [PDF p. 6]

Record the run’s config, file size, timing boundaries, byte counts, impairment events, both SHA-256 values if available, and final verdict. Retain failed and incomplete runs. The assignment calls for at least five repetitions per configuration, mean and standard deviation, and error bars. [PDF p. 5] [PDF p. 6]

## Check which observation supports the claim

A packet capture shows traffic at its capture point. If a receiver applies a drop after a packet enters the host, a capture at the network interface can show that packet while the application log records the simulated drop. Compare the capture with the actual arrival and retry evidence. In the 0, 2, 1, 3 practice sequence, the trace proves the order. The two reconstructed file hashes establish whether changing the write order restored the file. [PDF p. 4] [PDF p. 5] [PDF p. 6]

**Check your work.** For one claim, write the changed setting, one control, the measurement you used, and one limit on your conclusion. Then open the plots guide and decide which axis and legend label would expose those choices to a reader.
