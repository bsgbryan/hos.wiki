`.zed/settings.json` configures rust-analyzer for the bare-metal Pi 3 target, matching `make`'s default. For Pi 4 analysis, replace `bsp_rpi3` with `bsp_rpi4` there and restart the language server. Select exactly one board; `--all-features` enables incompatible BSPs. The kernel doesn't use the standard Rust test harness; use `make test_unit` for host tests.

```sh
cargo check --target aarch64-unknown-none-softfloat --features bsp_rpi3
cargo check --target aarch64-unknown-none-softfloat --features bsp_rpi4
```
