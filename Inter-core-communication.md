Use `channel::Spsc<T, N>` for one producer and one consumer, or `channel::Mpsc<T, N>` when several cores send to one consumer. Both are inline FIFOs with `N` usable slots (`N > 0`), suitable for `static` storage. Messages move by value. For a large buffer, send its `memory::Frame` lease rather than copying its contents. The sender must stop using the frame address once ownership transfers.

| Channel | Send | Receive | Synchronization |
| --- | --- | --- | --- |
| `Spsc` | `queue.producer()` leases one sender | `queue.receiver()` leases one receiver | Lock-free slot transfers, acquire/release atomics |
| `Mpsc` | Share `&queue` among producers | `queue.receiver()` leases one receiver | Per-queue spinlock with local IRQs masked; no waiting for free space |

`producer()` and `receiver()` return `None` when that endpoint is already leased. Dropping a lease permits reacquisition without flushing messages. Forgetting it permanently reserves the endpoint. `try_send(value)` returns `Err(value)` unchanged on overflow; `try_recv()` returns `None` on empty. There is no disconnection signal. Only `Send` payloads may cross cores. The generic channels carry data, not wakeups: schedule the consumer separately or use a completion for automatic delivery to core 0.

```rust
use crate::{channel::Spsc, memory::Frame};

static FRAMES: Spsc<Frame, 4> = Spsc::new();

fn hand_off(frame: Frame) -> Result<(), Frame> {
  let Some(mut tx) = FRAMES.producer() else { return Err(frame) };
  tx.try_send(frame)
}

fn take_frame() -> Option<Frame> {
  FRAMES.receiver()?.try_recv()
}
```

**Worker completions.** `channel::post` queues `Completion::Value(fn(usize), usize)` or `Completion::Frame(fn(Frame), Frame)` for the boot-core scheduler. On failure it returns the complete message. For example, a worker can retry a result on its next cooperative turn rather than busy-waiting:

```rust
use crate::channel::{Completion, post};

fn report_on_boot(value: usize) {
  crate::info!("Worker result: {}", value);
}

fn return_result(_core: usize, value: usize) -> Option<usize> {
  post(Completion::Value(report_on_boot, value)).err().map(|_| value)
}
```

The 16-slot completion queue publishes the ready bit on an empty-to-nonempty transition. A remote producer sends a core-0 mailbox interrupt (Pi 3) or SGI (Pi 4) only when the bit was not already pending. Local posts need no interrupt. The IRQ acknowledges the doorbell; it never invokes a user callback. Core 0 runs up to eight callbacks per turn with IRQs enabled and no queue lock held, then yields if more remain. Keep callbacks bounded. A delayed notification may cause an empty turn, not duplicate delivery.

`queue.stats()` and `channel::completion_stats()` expose capacity, current and peak occupancy, successful sends and receives, full-queue rejections and contended send attempts. Counts saturate; measure throughput by comparing snapshots over a counter interval. SPSC fields are sampled independently during traffic and contention is always zero. MPSC snapshots are consistent under the lock. Ordering across different producers follows successful enqueue order, not submission time.
