Use nightly Rust with `aarch64-unknown-none-softfloat`, `llvm-tools-preview`, and `cargo-binutils` (`rust-objcopy`, `rust-nm`). The automated boot tests also require Python 3, the device tree compiler (`dtc`) for `test_memory`, and a native `qemu-system-aarch64` with the selected `raspi3b` or `raspi4b` machine.

```sh
make test_tools        # Native build commands and serial protocol via pseudo-terminals
make test_unit         # Host Rust tests only
make test_diagnostics  # Cargo BSP selection checks, no QEMU required
make test_entry        # Linked boot layout, instruction budgets and repeated exception recovery
make test_timers       # Separate one-shot timer image (default Pi 3; BSP=rpi4 for Pi 4)
make test_scheduler    # Cooperative tasks, UART and shared timer wakeups
make test_memory       # Synthetic FDT and unsupported-handoff boots
make test_smp          # Concurrent frame ownership, cooperative yields and targeted IPIs
make test_channels     # Frame round trip, completion wakeups and three-producer stress
make test_io           # PL011 interrupts, remote writes, timeouts and backpressure
make test BSP=rpi3     # Host and tool tests, BSP checks and all nine QEMU scenarios
make test BSP=rpi4     # Same checks for the Pi 4
```

`make test_diagnostics` checks that each board compiles on its own and that selecting neither or both produces exactly the expected `build.rs` error, without cascading compiler errors.

`make test_unit` includes simulated interrupt controllers, queue overflow and wraparound, IRQ mask restoration, spurious wakeups and the check-to-sleep race. `make test_boot` uses QEMU's TCG `int,in_asm` trace to check for `WFI` and repeated core 0 IRQ delivery. It verifies isolated bytes, binary bursts larger in total than the queue, and carriage-return conversion. `make test_exceptions` builds a separate image under `target/exception-test/`, checks recovery from the 8 GiB probe, then verifies the fatal 9 GiB abort report. Normal images never skip faulting instructions. Each emulator session has a 10-second timeout.

`make test_timers` builds under `target/timer-test/` without replacing the deployable image. It checks physical compare readback, tied and out-of-order deadlines, cancellation, capacity, and a 150 ms delay with intervening UART and timer IRQs. The test checks elapsed **guest** ticks, the IRQ count and serial echo after disarming. The timing tolerance allows for emulator latency; it is not a hardware latency guarantee.

`make test_scheduler` runs a separate image under `target/scheduler-test/`. Two stateful tasks demonstrate fair yielding, sharing one timer deadline, and reporting a budget overrun. The test requires UART echo while both tasks sleep and after they resume, and checks the IRQ count. The normal image has no demonstration tasks.

`make test_memory` uses a separate image under `target/memory-test/`. A two-byte `no-map` reservation crosses a frame boundary. The test probes both invalid translations, their mapped neighbors and the DTB, writes and reads both ends of an owned frame, checks reuse and exercises pool and arena allocation. A second boot adds an unsupported ATAG after a valid memory record and verifies zero capacity, an unmapped first unused page and continued UART readiness.

`make test_smp` builds under `target/smp-test/`. Three workers simultaneously hold distinct frame leases, reject timer registration, release their frames and resume yielded work. After an idle interval, a relay runs on cores 1, 2 and 3 in order. The test checks exactly two IRQs per worker, one timer and one UART IRQ on core 0, and live serial echo. Normal, timer and scheduler tests reject unexpected worker IRQs. All boot scenarios require the full online mask and verified stack guards.

`make test_channels` builds a separate image under `target/channel-test/`. It fills the completion queue, recovers a rejected frame, moves it to core 1 through SPSC and returns it to core 0 via a completion. The worker writes a pattern before transfer. Core 0 checks the address, data and allocator counts, then verifies 512 ordered results from each worker. The harness withholds UART input until those callbacks finish, checks IRQ counts and verifies echo afterward. Host stress tests also exercise 200,000 SPSC transfers and 40,000 concurrent MPSC sends.

`make test_io` uses a separate image in `target/io-test/`. It injects a full FIFO for alarm exhaustion and a 25 ms deadline using the real scheduler and physical timer. It then uses QEMU's real PL011 model for six 64-byte writes, a worker submission, cancellation, completion-channel saturation and echo recovery. QEMU must deliver exactly 18 TX refills, one deadline, one remote submission and one RX interrupt on core 0. This interrupt budget is for the emulator, not a physical-board throughput guarantee. Host tests cap queue storage at 1.5 KiB on the 64-bit host and check a 16-byte service budget, 10,000 interrupt cycles and 16,000 writes from four concurrent producers.

`Kernel init` measures elapsed architectural counter time from just after vector setup through MMU, driver and boot checks, before diagnostic output. It excludes firmware, assembly startup and serial printing. QEMU timings are not hardware benchmarks. Discovery uses firmware reports, not a physical RAM test or a measurement of worst-case stack usage.

For checks on a Raspberry Pi board, see [Physical UART smoke test (pending)](https://github.com/bsgbryan/hos/wiki/Physical-UART-smoke-test-%28pending%29).
