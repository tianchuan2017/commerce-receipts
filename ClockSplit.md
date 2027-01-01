# ClockSplit · What went missing from the p95?

**DoubleZero Edge | An operator's worked example | Nomad Tech · January 2027**

A support ticket reports a 20× improvement in decode time. A builder sees 98% coverage in both runs. Here is one way to get that result while every frame takes exactly as long as before.

## Replay the incident

Take 100 synthetic frames. On 94 of them, the producer records its receive time 10 μs after the kernel. On six it takes 200 μs. Keep every frame and all the receive times. Remove two kernel stamps, represented by zero, and measure the same-host interval on valid pairs. Use nearest rank throughout.

| Missing fast | Missing slow | Pairs | Observed p95 | Bounds on full p95 |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 100 | 200 μs | 200 μs |
| 2 | 0 | 98 | 200 μs | 200 μs |
| 1 | 1 | 98 | 200 μs | 10–200 μs |
| 0 | 2 | 98 | 10 μs | 10–200 μs |
| 0 | 6 | 94 | 10 μs | ≥10 μs |

With two missing stamps, rank 94 of 98 is the observed p95. It drops to 10 μs if both stamps came from the six slow frames. Exactly **15 of the 4,950** distinct pairs do this. These are counts from an exhaustive construction. Real omissions can cluster.

**Recheck by hand.** The full series needs rank 95. With two unknown intervals, the 95th item falls between observed ranks 93 and 95. With six unknowns, rank 95 has no finite upper bound without an extra assumption. These bounds use the known count of received frames and nonnegative durations. Lost frames outside the sample need separate accounting.

## A support answer that survives the replay

> We measured 10 μs at p95 on 98 of 100 kernel-to-receive pairs. Two kernel stamps were missing. The full-window p95 could still be 200 μs. Keep the timing ticket open and collect a fully stamped window.

## Read the four clocks independently

The [pinned v1 protocol](https://github.com/malbeclabs/doublezero-edge-connect/blob/c5793fc3c0c4e0da085dfe6bc52217b9fbbd28e2/PROTOCOL.md) includes an illustrative quote. Subtract its integer nanosecond stamps in sequence.

| Interval | Example delta | What a support agent can say |
| --- | ---: | --- |
| Source to kernel | −44,005 ns | Check clock alignment before reporting transit time. |
| Kernel to producer receive | 201,220 ns | This interval includes decode and queueing. |
| Producer receive to serialization | 99,210 ns | One shared serialization stamp. Consumer arrival still needs its own observation. |

The protocol example illustrates arithmetic. The synthetic replay above measures no live venue or deployed link. On a missing stamp, keep unrelated pairs. On a reversed interval, show the clock issue and exclude that pair from duration statistics. Always include the valid pair count.

**Parser check.** Set the base to 1,800,000,000,000,000,000 ns. Add −80, 0 and +80 ns in separate test records. All three timestamps round to the same binary64 value. Parse them as exact integers before subtracting, then convert the small difference to display units.

*Public research example for a proposed offline diagnostics demo. No account, endpoint, wallet or market data subscription is needed.*
