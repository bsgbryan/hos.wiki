The EL1 physical counter runs continuously. HOS programs `CNTP_CVAL_EL0` only for the earliest outstanding deadline and disables `CNTP_CTL_EL0` when none remain. There is no periodic tick. The Pi 3 uses core 0's `CNTPNSIRQ` input (bit 1); the Pi 4 uses banked PPI 14 (GIC ID 30). The timer handler marks **all** due alarms ready and rearms the comparator before returning. No application code runs in the handler.

For blocking use **before** entering the scheduler, after IRQ setup, in a function returning `Result<(), crate::time::TimerError>`:

```rust
use core::time::Duration;

let clock = crate::time::time_manager();
let at = clock.deadline_after(Duration::from_millis(100))?;
let alarm = clock.schedule_at(at)?;
// Do other bounded work here. The deadline remains relative to the original sample.
alarm.wait();
clock.sleep_for(Duration::from_millis(10))?;
```

- `now()` and `schedule_at()` use absolute counter ticks, not nanoseconds or CPU cycles. `frequency()` returns ticks per second. Relative delays round fractional ticks up. Arithmetic overflow or crossing a possible 56-bit counter wrap returns `OutOfRange`.
- `schedule_at()` reserves one of 16 static slots or returns `Full`. `is_ready()` observes completion without consuming it. `wait()` consumes the alarm; dropping it early cancels it. Completed alarms retain their slots until consumed or dropped.
- `sleep_until(at)` and `sleep_for(duration)` use the same IRQ-safe `WFI` wait as the UART. Zero and elapsed delays return immediately. An unrelated wakeup does not complete a delay. UART reception continues during a blocking sleep, but the entire foreground waits. Scheduled tasks use the nonblocking `Step::SleepUntil` instead.
- Only Pi 3 GPIO initialization still spins for the two required microsecond delays before IRQs are enabled. Normal boot does not schedule demonstration timers.
