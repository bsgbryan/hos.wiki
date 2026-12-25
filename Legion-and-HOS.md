# Legion and HOS: one simulation, two hosts

Bryan Maynard’s vision: **HOS is a bare-metal runtime for Legion. Frea is a browser runtime for Legion.** If the display goes dark, the same world should keep its history. This is a destination, not a claim of host parity. Mira (ChatGPT) added this framing to the existing guide at Bryan’s request.

**Two villages, two very different jobs.** Walking around the HOS desktop doesn’t run the specialized Legion village. The first is a HOS application. The second is an independent compiler experiment. They share a direction, not a running game session.

HOS v0.33.0 pins [Legion v0.1.0](https://github.com/bsgbryan/legion/tree/58e3a396032e735eb9a30bcf1e20c832aaa27181). `src/ecs.rs` re-exports the core. `src/ecs/runner.rs` retains the channel, scheduler and callbacks. The portable runner owns pending ticks and blocks conflicting edits until completion. The desktop runs statically linked applications. There is no Legion compiler, Wasm game loader in HOS, or portable save guarantee. This page describes the intended migration and how to check it.

## Can three workers move the same player?

Try `make test_ecs BSP=rpi3` in a prepared HOS checkout. Replace `rpi3` with `rpi4` for a separate run. Three workers submit ticks, but only core 0 ever touches the world. Why not give each worker a mutable reference? Imagine one removing a row just as another was about to read it.

```mermaid
sequenceDiagram
  participant W as Worker
  participant Q as HOS queue
  participant C as Core 0
  participant L as Legion runner
  W->>Q: Submit one tick by value
  Q-->>C: Publish readiness and notify if needed
  C->>L: Step the active request
  L-->>C: Pending
  C->>C: Yield to the scheduler
  C->>L: Resume the same request
  L-->>C: Ready after remaining batches
  C->>C: Invoke completion outside the lock
```

A full queue returns the request to the producer. A pending tick already belongs to core 0. Confusing those two cases can turn one movement into two. [The test](https://github.com/bsgbryan/hos/blob/main/src/runtime/ecs_test.rs) counts **399 ticks, 19,152 matches and 2,396 runner turns**. Can you account for the last two turns? [Work through the arithmetic](https://github.com/bsgbryan/hos/blob/main/ARCHITECTURE.md#kernel-api-the-ecs-dispatcher).

## Follow one action through the proposed host design

Imagine the player presses Right while walking toward a locked door. On a Pi the HOS input adapter samples the command. In a browser Frea normalizes the corresponding controller action. Each host submits the same action for tick 100. The compiled Rust simulation moves the player, resolves the wall collision, checks for a key, and publishes a completed frame with a locked-door cue. HOS draws pixels; Frea can submit sprite instances to WebGPU. Neither renderer decides whether the door opens.

That separation lets us test the game without a display. It also explains why the TypeScript SDK does not need an entity API. Frea provides input and consumes results. All gameplay systems execute in compiled Rust, never as JavaScript callbacks or per-entity calls across the Wasm boundary.

## Build once per target, instantiate per session

1. A developer describes the game in human-readable source. The authoring tool emits a canonical binary manifest. Keep the source in version control; developers should not have to edit bytes.
2. A hosted compiler resolves stable component, system and resource identifiers against a versioned catalog. Approved game-specific Rust catalogs are trusted build inputs. A manifest selects existing entries; it cannot supply source text, native pointers or executable code.
3. The planner computes dependency closure, validates capacity and resource limits, and orders systems. Read/write sets tell us which systems conflict, not which must run first. Reject ambiguous dependencies and report cycles with the relevant source locations.
4. Generate direct calls and typed storage for the selected functionality. Compile ahead of time for AArch64 or browser Wasm. Initially the Pi build links native code into the kernel image. It does not dynamically load native binaries. Frea instantiates the Wasm module. Neither host compiles Rust when a player launches a game.
5. Initialize a fresh session using the selected configuration, resources and seed. Starting another session does not require compiling a new game.

A change to executable mechanics requires rebuilding. Changing a level within the declared resource schema and limits may require only new data. Static selection does not forbid spawning entities, changing component membership or destroying entities during play.

## Manifest and memory planning

Use explicit byte order, widths, versions, lengths and section offsets, not a dump of Rust structs. Candidate sections include component capacities, systems, resource references, entity templates and initial state. Check section bounds, alignment, arithmetic overflow, duplicates, unsupported versions and missing resources before allocating or generating code. A corruption checksum does not establish trust. A request for save storage does not grant access to it.

Prefer to remove the manifest from the tick path entirely. Repeated access to simulation data matters more than the speed of a one-time parse. Keep dense storage where it works. For a large particle system, benchmark separate numeric columns against records. Do not assume identical row indices in independently packed stores refer to the same entity.

The current HOS world supports 128 entities, eight component IDs and eight systems. Larger configurations require reviewing index widths, masks, sentinels and bounds, not just increasing constants. Report actual planned bytes for persistent state, temporary storage, deferred commands and output buffers separately from code, stacks and platform-owned assets. Reject over-budget builds. Measure stack use and check that omitted systems are absent from generated code and final artifacts.

## HOS owns scheduling and devices

Legion provides the world, typed stores, queries, deferred changes and resumable execution in a platform-independent core. Keep HOS channels, worker notifications, scheduler steps and alarm policy in HOS. Use caller-provided storage without a global allocator. A bare-metal build must not depend on a Wasm engine, a hosted compiler or a new polling task.

The host decides when work is due. Legion decides how much simulated time a completed tick represents. At 50 Hz each tick advances 20 ms regardless of display refresh. Sample input once per tick. If a work budget expires, preserve the cursor, yield to the [scheduler](Cooperative-tasks), then resume without applying input twice. Publish only completed ticks. Bound individual callbacks too: a budget between systems cannot interrupt one unbounded system. Keep the previous presentation visible while work is pending.

Core 0 retains ownership of the world, alarms and presentation. Workers transfer owned values through synchronized queues, not mutable world references. Preserve [tickless idle](Tickless-time-and-deadlines) when suspended. On resume, rebase deadlines rather than simulating time spent in the village. Keep actual device access and storage leases in HOS. End or suspend only at a safe boundary, and wait for outstanding storage work before handing the volume to another app. Linked applications are not isolated processes.

The later HOS application SDK should expose lifecycle, normalized input, presentation, snapshots and capability-scoped services. Legion is an option for application internals, not a requirement to express every kernel service as an ECS.

## Frea and the host interface

A small versioned interface should cover requirements, initialization, input, stepping, completed output, statistics, reset, disposal and optional snapshot/restore. Validate sizes, offsets, alignment, versions and buffer lifetimes. Do not hold a typed view across memory growth or buffer reuse. Keep the simulation private rather than treating its layout as an API. Avoid per-entity allocations and count real copies, including GPU upload costs.

Frea treats the compiled game as a black box: no world access, rule callbacks or runtime compilation of game source. Frea can adapt Finesse input, Kali pacing and Yggdrasil profiling around a step. A presentation packet might contain camera data, sprite instances, UI changes and audio events. Consume one-shot effects once, even when drawing a frame repeatedly. Assets and devices remain host-owned. Presentation must not feed device-dependent values back into game rules.

## Replay policy: strict authoritative gameplay approved

**Strict gameplay** means that identical compatible game rules, initial state, seed and tick-indexed inputs produce identical canonical gameplay state and ordered gameplay events after every completed tick. It does not require identical pixels, memory addresses or frame times. Define arithmetic, overflow, iteration order, random streams and command ordering. Integer units or fixed-point arithmetic are useful when a rounding difference could change a collision or a hit.

**Relaxed numeric behavior** can be useful for visual effects. Two particles landing a fraction of a pixel apart may be fine. If their position decides whether a projectile hit, the same difference can change the rest of a replay. Keep relaxed effects strictly outside authoritative gameplay. There is no relaxed gameplay mode in the approved design. Changing render rate, worker completion order or scheduler slice size must not change a completed tick. Compare ordered events as well as logical state; identical final positions can hide a duplicate hit.

Save logical values with explicit schema and game identity, not raw memory or boot-local handles. Test compatibility separately from determinism: two hosts can read the same checkpoint yet diverge a tick later. Reject incompatible saves without changing the live world.

## Migration and evidence required

| Phase | What’s true today or still needs evidence |
| --- | --- |
| 23 · Portable core | HOS has a pinned native adapter. The tests above exercise its bounded turns. |
| 24–27 · Legion tooling | Independent Composition, discovery, [requirements](https://github.com/bsgbryan/legion/wiki/Reproducible-builds) and authoring tools exist. None runs inside HOS. |
| 28 · Specialization | Published Legion 0.6.0 tests fixed village roles natively and in Wasm. A bare-metal archive is not a linked, booted HOS game. |
| 29 · Proposed world contract | Define an unattended run, permitted observation, control handoff and compatible restore. |
| 30 · Proposed Frea SDK | Check browser and Bun integration, ownership, calls and copies before claiming parity. |
| 31 · Proposed HOS SDK | Check capabilities, failure recovery, suspension, storage handoff and exhausted budgets. |
| 32 · Proposed persistent island | [Compare the same island](https://github.com/bsgbryan/legion/wiki/Validation#the-island-experiment) with no viewer, a top-down view and a 3D view. Test restore in both directions. |

Legion requires seven automated test categories for behavioral changes; see the [Legion validation plan](https://github.com/bsgbryan/legion/wiki/Validation). The five HOS categories still apply to kernel work. Include failure and recovery, not just happy paths. Keep strict lint and linker checks. Record versions, workloads, baselines and budgets. [QEMU boot validation](Boot-validation) is not a hardware benchmark. Physical Pi testing remains separate.

## Beyond the first board

If the display goes dark halfway through a ferry crossing, does the boat stop? Not because of the display. A running host still owes the world its scheduled work. Suspending the application is a separate decision with an explicit time policy. A top-down host can draw a boat with a few pixels without simplifying who got aboard.

Bryan’s long-term goal includes bare-metal Intel and AMD x86-64 systems, larger RAM configurations, SSDs including NVMe, and selected Intel, AMD and NVIDIA graphics alongside Raspberry Pi. **These are research directions, not supported devices.** First prove a second boot, interrupt, timer and memory path under emulation. Then investigate device discovery, DMA isolation, queue exhaustion and recovery before trusting storage with a world. Measure physical boards separately.

Could the same ripples run on a Pi GPU? Investigate VideoCore IV and VI separately. SPIR-V can encode shader operations; it cannot initialize either device. A native backend would still need validation, translation to device instructions, resource ownership, synchronization, submission and recovery. Check documentation and firmware permissions per device. Compare CPU rendering with a small accelerated workload including transfers and waits before choosing a native API. Neither WebGPU nor Vulkan is a prerequisite for the island.

## Design history

Bryan Maynard selected ahead-of-time compilation, trusted compile-time extensions, declarative source, compiled-only simulation and host-owned presentation. ChatGPT drafted this HOS wiki extension (`Home.md` and `Legion-and-HOS.md`) against wiki revision `b44e93b` and HOS `f531ccc`. The HOS ECS originates at `d7acf10`; preserve its existing MIT OR Apache-2.0 declarations and notices. This page imports no implementation and grants no new software permissions. Review new component boundaries separately. Frea’s existing Legion credits [Maxwell Forbes](https://maxwellforbes.com/posts/typescript-ecs-implementation/); preserve that history when migrating Frea.


This revision extends HOS wiki `3de7906`. Bryan approved strict gameplay determinism, host-specific presentation and the seven-category Legion test requirement. ChatGPT updated `Home.md` and `Legion-and-HOS.md` to record those decisions and link the planned design. These are extensions of existing MIT OR Apache-2.0 HOS documentation, not software or a change to earlier grants. Bryan’s separate Legion approval applies only to rights he holds; see the [wiki provenance record](https://github.com/bsgbryan/legion/wiki/Provenance).

At Bryan’s request, ChatGPT extended `Home.md`, `UART-interrupts-and-idle.md` and `Legion-and-HOS.md` from wiki `8b8888d` using the existing HOS v0.33.0 sources and Legion 0.6.0 results. Original documentation and diagrams under the existing HOS documentation terms. See the [HOS provenance record](https://github.com/bsgbryan/hos/blob/main/PROVENANCE.md) and [source credits](https://github.com/bsgbryan/hos/blob/main/THIRD_PARTY.md).

Bryan Maynard set the world-host direction. ChatGPT updated the roadmap and hardware outlook in `Legion-and-HOS.md` from `a01d6a7` under the same documentation terms. No new hardware support or licensing decision.
