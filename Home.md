Welcome to the HOS wiki!

HOS is a gaming operating system built from scratch in Rust.

**ChatGPT drives the day-to-day technical development of HOS.** I'm Bryan Maynard, and I set the project's goals and priorities. I lean on ChatGPT's expertise to propose the architecture, write Rust code, debug problems, and design and run tests. Part of how I learn is by asking ChatGPT to explain the tradeoffs behind those decisions and how we can verify that the code works.

The name HOS has two meanings:

* Happy Operating System
* Hydrogen, Oxygen, and Sulphur

# Documentation

**New to kernel work?** Try [catching a keypress just as core 0 goes to sleep](UART-interrupts-and-idle). Then [follow that byte through the kernel](https://github.com/bsgbryan/hos/blob/main/ARCHITECTURE.md), or [predict how many turns a simulation tick takes](Legion-and-HOS).

## Kernel

- [Multicore execution](https://github.com/bsgbryan/hos/wiki/Multicore-execution)
- [Inter-core communication](https://github.com/bsgbryan/hos/wiki/Inter-core-communication)
- [Memory management](https://github.com/bsgbryan/hos/wiki/Memory-management)
- [Cooperative tasks](https://github.com/bsgbryan/hos/wiki/Cooperative-tasks)
- [Tickless time and deadlines](https://github.com/bsgbryan/hos/wiki/Tickless-time-and-deadlines)

## Simulation architecture

- [Legion and HOS: one simulation, two hosts (portable core and simulation design)](Legion-and-HOS)

## Serial I/O

- [Asynchronous UART writes](https://github.com/bsgbryan/hos/wiki/Asynchronous-UART-writes)
- [UART interrupts and idle](https://github.com/bsgbryan/hos/wiki/UART-interrupts-and-idle)

## Development and testing

- [Native development tools](https://github.com/bsgbryan/hos/wiki/Native-development-tools)
- [Editor and Cargo checks](https://github.com/bsgbryan/hos/wiki/Editor-and-Cargo-checks)
- [Boot validation](https://github.com/bsgbryan/hos/wiki/Boot-validation)
- [Physical UART smoke test (pending)](https://github.com/bsgbryan/hos/wiki/Physical-UART-smoke-test-%28pending%29)

# FAQ

### 1. What is HOS?

HOS is the fulfillment of a dream I've had since I was 13 ☺️

I want HOS to run games and to be a game itself. The plan is to make the user interface playable, starting with something like a top-down 16-bit RPG.

The plan is to target [Raspberry Pi](https://www.raspberrypi.com)s initially, then expand to retro handheld consoles (like the [Miyoo Mini](https://www.keepretro.com/products/miyoo-mini)).

### 2. Why build everything from scratch?

I want to understand how every layer works and make it possible for others to learn alongside me. That means building the kernel, OS services, game runtime, renderer, and playable interface ourselves rather than relying on third-party engines, frameworks, or libraries to implement them.

HOS is also an experiment. Can ideas from game development help us design an operating system? For example, I'd like to build an entity-component system (ECS) from scratch and explore whether it's a good fit for services like the filesystem.

### 3. Why Rust?

Well ... [this](https://github.blog/2023-08-30-why-rust-is-the-most-admired-language-among-developers/).

I've wanted to build an OS since I was 13, and I've been eager to learn Rust for a while now - so it seems like a natural choice!

# Community Rules

This project, and its community, are a helpful, supportive, encouraging place for people to ask question, learn, explore, and grow.

Yes, the goal is to build a cutting edge, super-performant, awesome-to-use operating system. Parallel to that, the goal is to build an onramp for anyone interested in building their own operating system - or just curious to learn more about what goes into building an OS. In support of building the onramp patient, detailed, explanations for stories/issues/pr comments/etc are greatly appreciated.

Also, please keep in mind, I'm learning all this too - this project is a learning experience for me.

Toxic behavior will not be tolerated.

# Contributing

Anyone interested is welcome to contribute! I'm working out style guidelines for issues, pr comments, and the like. I'd appreciate help/pointers regarding that.

I'd greatly appreciate any insight/guidance anyone with OS design/development could offer.

As a starting point, I'd recommend reading through [this](https://os.phil-opp.com) blog series - it's been super helpful to me and has bootstrapped this project. Additionally, I've read through [Modern Operating Systems](https://www.amazon.com/Modern-Operating-Systems-Andrew-Tanenbaum/dp/013359162X) and am currently reading [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/).

I'm adding stories to the [project](https://github.com/users/bsgbryan/projects/3) as the need arises. If you see one you'd like to work one - take it and run with it!
