# What wakes a sleeping Raspberry Pi?

Imagine you’re reading a book and waiting for a friend. How often do you get up and open the door to check whether they’ve arrived?

If the answer is “never, that’s what knocking is for”, you’ve already got a good intuition for an interrupt. Now let’s try something a little unfair. Your friend knocks **just as you’re deciding there’s nobody at the door**.

Would it help if the door remembered the knock?

## Two ways to spend a quiet afternoon

```mermaid
flowchart TD
  P[Poll the serial port] --> Q{Byte available?}
  Q -->|No| P
  Q -->|Yes| R[Handle the byte]
  R --> P
```

Polling works. That’s precisely why an echo on its own isn’t convincing evidence that the machine was asleep. The default HOS image takes a different route:

```mermaid
flowchart TD
  Check[Mask local IRQs and take ready bits] --> Ready{Work ready?}
  Ready -->|Yes| Run[Restore IRQs and run one round]
  Ready -->|No| Sleep[Wait for interrupt]
  Sleep --> Restore[Restore IRQs and service pending work]
  Restore --> Check
  Run --> Check
```

Here’s where the analogy breaks down. A knock is a sound that fades. A pending interrupt request (IRQ) can wake the Arm processor even while its handler is temporarily masked. The processor checks again after waking because a wakeup alone doesn’t tell us which task is ready.

## Try to tell them apart

With the [native tools](Native-development-tools) and pinned Cargo dependency ready, run `make test_unit` first. Then run `make test_boot BSP=rpi3` from HOS. **Keep a copy of any local `kernel8.img` you need first:** the boot target builds that file. No SD card is required. Repeat separately with `BSP=rpi4`.

[The boot harness](https://github.com/bsgbryan/hos/blob/main/tests/boot.py) checks the echo, looks for the wait instruction (`WFI`) in executed blocks and looks for interrupt delivery. If the echo works but the wait check fails, inspect the ready bits and the trace before changing the serial driver. A task that always yields can keep an otherwise quiet machine busy. Host tests exercise the narrow check-to-wait window; the emulator cannot certify physical board timing.

## What happens after the knock?

Only core 0 services peripheral interrupts. The Pi 3 routes BCM peripheral IRQ 57 through the local GPU interrupt route. The Pi 4 uses GIC-400 SPI 121 (interrupt ID 153). The kernel takes ownership of the controller, routes UART and physical timer interrupts and unmasks only IRQs at EL1. Debug, SError and FIQ stay masked.

PL011 receive and receive-timeout interrupts move up to 32 bytes per handler into a static 256-byte queue. On overflow the oldest queued bytes are retained and new input is discarded. The handler never waits for input or prints. The receive queue converts carriage return to newline on removal. The echo task processes at most 16 characters per turn with a 1 ms budget. If the asynchronous queue is full, echo retains its batch until a slot is released. The TX task attempts at most 16 bytes of one request per turn. On a full FIFO or unfinished batch it enables TX readiness at the half-full threshold and rechecks the flags to avoid losing a drain transition. If space is already available with no pending interrupt it yields. Otherwise the ISR masks and acknowledges TX and wakes the task. RX and TX are serviced from one masked-status snapshot. There is no baud-rate retry timer. Boot and panic diagnostics still use synchronous TX; diagnostic writes bypass the queue and may interleave with asynchronous output.

When no tasks are ready, the foreground masks local IRQs across the bitmap check and `WFI`. An IRQ that arrives during this window stays pending and wakes the CPU. Restoring the IRQ mask lets the handler run before the next check. Local IRQ masking is not a substitute for cross-core mutual exclusion.


[Follow the byte through the code](https://github.com/bsgbryan/hos/blob/main/ARCHITECTURE.md) · [What if the transmitter is full?](Asynchronous-UART-writes) · [Home](Home)
