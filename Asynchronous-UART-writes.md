After startup, any core can submit a PL011 write. The queue copies 1–64 bytes per request into one of eight static slots, including the active transfer and echo. The caller can immediately reuse its buffer. A single non-transferable transmitter claimed by core 0 services these requests in submission order. Workers publish the I/O ready bit and use the existing boot-core interrupt path, never the device registers.

```rust
use crate::io::{self, Report, Status};

fn finished(report: Report) {
  if report.status != Status::Accepted {
    // Only report.bytes bytes were accepted. Do not replay that prefix.
  }
}

let id = io::write(b"hello\n", None, finished)?;
// If no longer wanted, io::cancel(id) stops the remaining transfer.
```

- `io::write` takes an optional absolute physical-counter deadline, e.g. `Some(time::time_manager().deadline_after(duration)?)`. It returns an opaque ID or `Length`, `Deadline`, `Full` or `IdExhausted`. A rejected request queues no bytes and receives no callback. Yield before retrying a full queue.
- `io::cancel(id)` returns false for an unknown, already stopped or retired request. Cancellation is serialized with FIFO service; it cannot recall bytes that hardware accepted. A slot is reclaimed when the foreground task processes the cancellation. Stopped or expired followers can complete before a stalled head without reordering transmitted data.
- Accepted submissions deliver one `Report` via `Completion::Io` on core 0, with IRQs enabled and no queue lock held. A full completion channel retains one pending result and yields for space. `Accepted` means FIFO acceptance, **not** transmission of the final stop bit. Other outcomes are `Cancelled`, `TimedOut`, and `TimerUnavailable`. The report includes the ID, accepted byte count and elapsed counter ticks through terminal processing, not callback latency.
- The dispatcher checks deadlines before each byte. While waiting for TX it uses at most one shared alarm for the earliest deadline, including queued requests. An earlier wake cancels that alarm. Timeouts are cooperative, not hard real-time guarantees. Undated writes and echo require no alarm.
- `io::stats()` reports submitted and rejected writes, queue depth and peak, accepted bytes, completions, cancellations, timeouts, timer failures, FIFO stalls and total/maximum latency in counter ticks. Compare byte counts over a measured interval for throughput. Synchronous diagnostics are not included.
