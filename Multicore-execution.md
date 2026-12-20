Core 0 alone clears BSS and constructs the page tables. Before enabling the null guard it releases secondary cores via the Raspberry Pi firmware spin table (`0xe0`, `0xe8`, `0xf0`), followed by `DSB` and `SEV`. This requires the Pi 3/4 single-cluster, coherent EL2 spin-table boot environment, not PSCI. Each worker enters EL1 on its own 64 KiB stack, installs vectors and enables translation and caches using the same immutable tables. The linker reserves a 64 KiB guard below each stack, for 384 KiB total address space after BSS, without adding stack bytes to the image.

Workers wait for the boot core's distributor setup before enabling local IRQs. Each checks its live SP, stack translations and guard faults before publishing its bit in `smp::online_mask()`. Core 0 waits up to half a second for `0xf`, then continues with whichever cores are online. A late worker can still join. Core 0 remains the sole owner of the UART and alarm scheduler; worker attempts to schedule alarms return `TimerError::WrongCore`. Reading the architectural counter is supported on every core.

```rust
// One bounded turn per invocation. Returning Some yields behind queued peers.
fn process_chunk(core: usize, remaining: usize) -> Option<usize> {
  process_one_chunk(core, remaining);
  remaining.checked_sub(1)
}

smp::submit(2, process_chunk, 7)?; // eight turns pinned to core 2
```

`submit` accepts a function pointer and a word of state; it returns `InvalidCore`, `Offline` or `Full` instead of silently dropping work. Each worker has a FIFO for 16 jobs including its current turn. Callbacks run with IRQs enabled and without a queue lock. They must return promptly; there is no preemption, migration or work stealing. Use atomics or synchronized storage to publish results. Do not use the boot console from a worker.

Only an idle-to-runnable transition sends a targeted interrupt: local mailbox 0 on Pi 3, GICv2 SGI 1 on Pi 4. A worker masks IRQs across its final queue check and `WFI`; the queue lock is released before sleeping. A pending IPI wakes it even in this window. There is no periodic tick or broadcast on the work path. Shared frame allocation and each queue use separate acquire/release spinlocks. Keep critical sections short and never block while holding one.
