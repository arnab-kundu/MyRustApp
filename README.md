# MyRustApp

A minimal Windows desktop UI starter project using Rust and Slint.

## Prerequisites

- Rust toolchain installed with rustup.
- On Windows, install the Visual Studio C++ Build Tools (Desktop development with C++) if your Rust toolchain requires the MSVC linker.
- Optional: Visual Studio Code with rust-analyzer and the Slint extension.

## Run

From this directory:

```powershell
cargo run
```

The first build downloads dependencies, so it needs internet access.

## Build a release executable

```powershell
cargo build --release
```

The executable is created at:

```text
target\release\my-rust-app.exe
```

## Project layout

```text
MyRustApp/
├── Cargo.toml
├── build.rs
├── README.md
├── src/
│   ├── main.rs
│   ├── app.rs
│   ├── models/
│   │   └── user.rs
│   └── services/
│       └── data_service.rs
├── ui/
│   ├── app-window.slint
│   └── components/
│       └── README.md
└── assets/
    └── images/
        └── README.md
```

## Notes

- The starter window contains a heading, counter, Increment button, and Reset button.
- `app.rs`, `models/user.rs`, and `services/data_service.rs` are scaffolding for future application logic; they are not yet wired into `main.rs`.
- The Slint UI is compiled at build time by `build.rs`.
