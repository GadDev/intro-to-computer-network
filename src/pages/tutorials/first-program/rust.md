---
layout: "../../../layouts/StudyGuideLayout.astro"
title: "Your first Rust program"
description: "Install Rust, build with Cargo, and add a crate."
collection: "first-program"
nextPath: "labs/tcp-file-transfer/"
nextLabel: "Explore the Python TCP lab"
---

## Install Rust and run a program

Install Rust using **rustup** from the official guide. It manages the Rust toolchain, including the `rustc` compiler and `cargo`. Follow the installer’s platform guidance for a linker and system tools, especially the Windows MSVC prerequisites. Open a fresh terminal and run `rustc --version` and `cargo --version`.

Run the following from the folder where you keep projects.

```sh
cargo new hello-rust
cd hello-rust
cargo run
```

Cargo has created `Cargo.toml` and `src/main.rs`. You should see its default greeting. Now run `cargo add humantime` and replace `src/main.rs`.

```rust
use std::time::Duration;

fn main() {
    let timeout = Duration::from_secs(2);
    println!("Hello, networks! Example timeout: {}", humantime::format_duration(timeout));
}
```

Run `cargo run`. Expect `Hello, networks! Example timeout: 2s`. Cargo downloads dependencies, calls the compiler, and launches the executable. `cargo build` keeps the executable under `target/debug/`. `Cargo.toml` declares the crates and `Cargo.lock` records the exact resolved versions. Rust projects use Cargo manifests and toolchains to manage these choices. If Cargo cannot find `Cargo.toml`, go back into the project folder. If the compiler reports a missing linker, follow the official setup guide for your platform.

[Install Rust](https://www.rust-lang.org/tools/install) · [Cargo getting started](https://doc.rust-lang.org/cargo/getting-started/first-steps.html) · [cargo add](https://doc.rust-lang.org/cargo/commands/cargo-add.html)

**Check your work.** Open a new terminal, return to the project folder, and run it again. Find the executable and explain the difference between Cargo.toml and Cargo.lock.
