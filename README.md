# webrtc-audio-processing-windows-prebuilt

Precompiled Windows binaries (MSVC/x86_64) for the `webrtc-audio-processing-sys` Rust crate. 

If you are trying to add WebRTC Audio Processing (Noise Suppression, AGC, Echo Cancellation) to your Rust or Tauri application on Windows, you have likely run into the absolute nightmare that is compiling this crate from source. It requires Meson, Ninja, LLVM, Clang, and often fails with `appleframeworks` bugs, `cc1plus.exe` path limit errors, and MSVC cross-contamination issues.

This repository provides **100% pre-compiled static `.lib` binaries** and headers for Windows x86_64, built directly via GitHub Actions using MSVC `cl.exe`.

By dropping these into your project, you completely bypass the C++ compilation step. `cargo build` will finish instantly.

## 🚀 How to Use

### 1. Vendor the Binaries
Download or clone this repository, and copy the `vendor` folder directly into your `webrtc-audio-processing-sys` crate root. 
*(If you are using this as a dependency, you should clone `webrtc-audio-processing-sys` locally into your project and point your `Cargo.toml` to it via a `path` dependency, then drop the `vendor` folder into it).*

### 2. Replace `build.rs`
Replace the massive default `build.rs` inside `webrtc-audio-processing-sys` with the provided `build.rs` template in this repository. 

This custom `build.rs` script tells Cargo: *"Skip Meson, skip Ninja, skip compiling. Just link the `vendor/windows/x86_64` folder."*

### 3. Build!
Run `cargo build`. It will instantly link the provided static libraries and finish in seconds.

---
*Maintained by [nikylogic](https://github.com/nikylogic) / [Dexmeet](https://dexmeet.com).*
