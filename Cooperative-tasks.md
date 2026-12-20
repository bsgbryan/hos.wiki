`src/runtime.rs` registers a fixed array of 1–64 tasks on core 0. Each index is a permanent ID in a 64-bit ready bitmap; bit 0 belongs to echo, bit 1 to completions and bit 2 to the UART transmit task. Each callback captures its own state and uses the shared kernel stack. No task heap, thread stack or periodic scheduler tick is required.

Publish the corresponding bit in `READY` to start a task or notify it from an interrupt. Repeated notifications coalesce, so store actual data in a queue. The dispatcher takes one snapshot and runs each selected task once in index order, with IRQs enabled. New notifications and yields go into the next snapshot. Only the empty check and `WFI` need to be atomic with respect to local IRQs.

Return one of the following from each bounded callback:

- `Step::Wait` — stay dormant until another notification.
- `Step::Yield` — run again next round, after other tasks in this round.
- `Step::SleepUntil(at)` — wake at an absolute counter deadline or on an earlier external notification. Starting the next turn drops the previous alarm. An already elapsed deadline schedules the next round without sleeping.

For example, to add another task inside `runtime::run`, register it after echo, completions and I/O:

```rust
let mut remaining = 3;
let mut worker = || {
  remaining -= 1;
  if remaining == 0 { scheduler::Step::Wait } else { scheduler::Step::Yield }
};
let mut scheduler = Scheduler::new(&READY, clock, [
  Task::new(budget, &mut echo),
  Task::new(budget, &mut completions),
  Task::new(budget, &mut io),
  Task::new(budget, &mut worker),
]);
READY.publish(1 << 3);
loop { dispatch(&mut scheduler); }
```

Task budgets are **diagnostic, not preemptive**. `scheduler.tasks[id].stats` records turns, total and maximum elapsed counter ticks (including time interrupted), and turns exceeding the budget. A task that never returns blocks every other foreground task. Use nonblocking I/O and return `SleepUntil` rather than calling `sleep_for` or `Alarm::wait` inside a callback. The shared alarm table holds 16 alarms, not 64. Failure to arm a task returns its ID and timer error to the kernel. I/O reports `TimerUnavailable` for the affected request; other tasks stop the kernel with a diagnostic rather than silently losing the wakeup.
