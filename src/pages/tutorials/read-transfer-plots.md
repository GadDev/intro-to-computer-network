---
layout: "../../layouts/StudyGuideLayout.astro"
title: "How to read TCP and UDP transfer plots"
description: "Read the axes, compare runs fairly, and defend a conclusion for each B1–B4 assignment figure."
nextPath: "tutorials/experiment-evidence/"
nextLabel: "Plan a transfer experiment"
---

## Start with a question

Read the title, axes, units, and legend. Identify the setting that changed and what stayed fixed. On a throughput plot, ask which bytes were counted and when the timer started and stopped. Then check the hash verdicts and the variation across repeated runs.

**These figures use illustrative practice data.** Use your own run logs, traces, and hashes for the assignment. The PDF asks for at least five runs per configuration, means, standard deviations, and error bars. Say what each bar represents. If ranges overlap, the figure alone gives limited evidence of a reliable difference. [PDF p. 5] [PDF p. 6]

## B1 · Throughput versus chunk size

![Illustrative B1 plot. At 256, 1024, 4096, and 8192 bytes, TCP mean throughput rises from 8 to 34 MB/s. UDP rises to 30 MB/s at 4096 bytes and drops to 19 MB/s at 8192 bytes. Bars show standard deviation.](../../assets/transfer-plots/b1.png)

**Read across, then up.** Equal distances on this logarithmic x-axis represent equal size ratios. At 4096 bytes, the practice means are 27 MB/s for TCP and 30 MB/s for UDP. The standard-deviation ranges overlap, so describe the observed ordering and qualify the strength of the difference.

For your actual figure, label the TCP send/receive buffer size and UDP file chunk size clearly. They are different controls. Tiny chunks can cost more per file byte. A decline at larger UDP sizes prompts an MTU or loss check. Confirm fragmentation or failure with evidence from the actual run before attributing the decline. Record packets sent and loss alongside throughput. [PDF p. 2] [PDF p. 3]

## B2 · Loss rate versus sending delay

![Illustrative B2 plot. At 0, 10, 100, 1000, and 5000 microseconds, mean loss rates are 18, 12, 4, 1, and 0 percent. Bars show standard deviation.](../../assets/transfer-plots/b2.png)

**Read the units and denominator.** The five delays are discrete test settings shown at equal spacing. Loss falls from 18% at zero delay to 4% at 100 µs, a decline of 14 percentage points. A pause may relieve receiver queue pressure. A queue counter or controlled buffer comparison provides stronger evidence of overflow.

Keep error management off and report the receive buffer size. Inspect throughput too. Less loss can come at the cost of sending more slowly. Define how loss is calculated. [PDF p. 3] [PDF p. 6]

## B3 · Effective throughput and retransmissions versus loss

![Illustrative B3 figure with two panels. Across configured loss settings of 0, 1, 5, 10, and 20 percent, throughput falls from 28 to 11 MB/s and retransmissions rise from 0 to 143 per run. Bars show standard deviation.](../../assets/transfer-plots/b3.png)

**Compare panels at the same loss setting.** At 10% configured loss, the practice mean is 18 MB/s in the top panel and 63 retransmissions per run in the bottom panel. The two quantities have different units. Together they show the cost of recovery in this example.

Keep recovery on and name the scheme. Distinguish configured loss from observed drops. Explain your throughput numerator and timing window, which hashes matched, and how failed runs are represented. [PDF p. 4] [PDF p. 5] [PDF p. 6]

## B4 · Sequence number versus arrival index

![Illustrative B4 plot. Arrival indices 0, 1, 2, and 3 carry sequence numbers 0, 2, 1, and 3. The line falls from 2 to 1 at the third arrival.](../../assets/transfer-plots/b4.png)

**Read from left to right.** The receiver sees sequence numbers 0, 2, 1, then 3. That backward step shows chunk 1 arrived after chunk 2. Checking the reconstructed file requires a separate comparison.

Use the same input ordering to compare appending by arrival with placing chunks by sequence number. Report both SHA-256 verdicts, your out-of-order count, and the largest reordering distance using a stated definition. Show the representative trace separately from aggregate statistics. [PDF p. 4] [PDF p. 5] [PDF p. 6]

## Defend a figure in 20 seconds

1. **Name the axes.** “I varied inter-packet delay in microseconds and measured the percentage of datagrams lost.”
2. **Point to a comparison.** Select two settings and state their values from your figure.
3. **Name the control.** Explain which file, buffer size, network conditions, and recovery mode you held fixed.
4. **Bound the claim.** Say what the plot supports and what other evidence you used.

**Practice question.** Both B4 reconstruction modes produce the same file length, and the arrival-order hash differs. What observation links reordering to the mismatch? **Check your answer.** Point to the inverted sequence and show that placing the same arrivals by sequence restores the original hash.
