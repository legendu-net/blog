---
title: Develop a GUI Application in Rust
created: '2020-10-03T21:36:53-07:00'
date: '2026-12-04T18:05:00-08:00'
authors:
  - bendu
label: develop-a-gui-application-in-rust
license: CC-BY-4.0
tags:
  - computer science
  - Rust
  - GUI
  - desktop
  - application
  - Tauri
  - Iced
  - Slint
  - egui
  - GPUI
  - Dioxus
  - AI
---

**Things on this page are fragmentary and immature notes/thoughts of the author. Please read with your own judgement!**

## AI Era: Web-Based (Tauri) vs. Native Rust GUIs

AI coding agents have dramatically lowered the "syntax tax" of native Rust GUI frameworks.
If you want to build a desktop app in `Slint`, `Iced`, or `egui`,
you no longer need to spend days memorizing a custom layout DSL or fighting boilerplate just to get a button on screen.

However, the AI era has not made web-based stacks like Tauri obsolete—in fact, it cuts both ways and gives web-based UIs a new edge:

- **Training data gravity:**
  LLMs have seen orders of magnitude more HTML, CSS, Tailwind, React, and SolidJS than fast-moving Rust GUI crates
  (which frequently break APIs across minor versions and involve tricky borrow-checker + UI state interactions).
  An AI agent can routinely one-shot a polished, responsive web layout, whereas native Rust GUI code still sees more API hallucinations.
- **The "missing widget" problem:**
  Even when AI can write any syntax, it cannot conjure up mature, accessible built-in widgets out of thin air.
  As highlighted in [Benchmarking GUI Frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks),
  native Rust toolkits still have notable widget gaps (for instance, `egui` lacked a built-in switch and `Iced` lacked a built-in menu or virtual list in the benchmark suite),
  whereas Tauri can pull from battle-tested web component ecosystems that AI already knows well.
- **Agentic feedback loops:**
  Web UIs offer instant Hot Module Replacement (HMR) and a structured DOM that coding agents can inspect, screenshot, and iterate on in seconds.
  Native Rust GUIs still have slower compile-check-run loops.

At the same time, AI changes the equation for native Rust GUIs when **architecture** matters more than syntax:

- **Lower barrier to native performance:**
  Previously, teams defaulted to Electron or Tauri even for performance-sensitive tools because onboarding developers onto native Rust UI toolkits was too slow.
  With AI handling much of the boilerplate, jumping straight to a native toolkit (`Iced`, `egui`, `Slint`, `Dioxus Native`, or `GPUI`) is far more viable when you want native OS integration, lower overhead, or tighter control over rendering and frame pacing.
- **Hard architectural ceilings matter most:**
  When AI writes most of the UI code, how familiar the syntax looks to humans matters less than the underlying engine's hard ceilings—memory overhead,
  frame pacing under 144 Hz (a 6.9 ms frame budget), and how the framework scales to thousands of live UI elements.

**Takeaway:**
Syntax familiarity matters less to *humans* now, but still matters heavily to *LLMs*.
For standard desktop apps, **Tauri + AI** remains an unbeatable speed-to-market combination;
for dense, latency- or memory-sensitive tools, AI makes going **native Rust** (`Iced`, `egui`, `Slint`, `Dioxus Native`, `GPUI`) much less painful.

## [tauri](#use-tauri-to-build-a-desktop-application)

Please refer to
[tauri](#use-tauri-to-build-a-desktop-application)
for more discussions.

## [dioxus](https://github.com/dioxuslabs/dioxus)

[Dioxus](https://github.com/dioxuslabs/dioxus)
is a portable, performant,
and ergonomic framework for building cross-platform user interfaces in Rust.

## [rinf](https://github.com/cunarist/rinf)

[Rinf](https://github.com/cunarist/rinf)
is a production-ready framework for creating beautiful and performant cross-platform apps
using Flutter and Rust with batteries fully included.

https://github.com/fzyzcjy/flutter_rust_bridge
https://github.com/fzyzcjy/flutter_rust_bridge
High-level memory-safe binding generator for Flutter/Dart \<-> Rust
Want to combine the best between Flutter, a cross-platform hot-reload rapid-development UI toolkit, and Rust, a language empowering everyone to build reliable and efficient software? Here it comes!

## [slint](https://github.com/slint-ui/slint)

[slint](https://github.com/slint-ui/slint)
is a toolkit to efficiently develop fluid graphical user interfaces for any display:
embedded devices and desktop applications.
It supports multiple programming languages, such as Rust, C++ or JavaScript.

## [GPUI](https://www.gpui.rs/)

[GPUI](https://www.gpui.rs/)
is a fast, productive UI framework for Rust from the creators of Zed.

## [iced](https://github.com/hecrj/iced)

A cross-platform GUI library for Rust focused on simplicity and type-safety. Inspired by Elm.

## [egui](https://github.com/emilk/egui)

[egui](https://github.com/emilk/egui)
is a simple, fast, and highly portable immediate-mode GUI library in pure Rust.
Because it is immediate-mode and retains very little state between frames,
it has a low memory footprint and fast page switches/teardowns,
while its per-frame cost scales predictably and linearly with the total number of UI elements
(as shown in [Benchmarking GUI Frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)).
It integrates easily into existing Rust rendering pipelines and game engines,
though complex desktop apps may need extra work for missing built-in widgets or custom layouts.

## [fltk-rs](https://github.com/fltk-rs/fltk-rs)

[fltk-rs](https://github.com/fltk-rs/fltk-rs)
is a rust binding for the FLTK Graphical User Interface library.
The
[fltk-rs](https://github.com/fltk-rs/fltk-rs)
crate is a crossplatform lightweight gui library
which can be statically linked to produce small,
self-contained and fast gui applications.

## [gtk-rs](https://github.com/gtk-rs/gtk-rs)

Works well on Linux but not as well on macOS and Windows.

## [winit](https://crates.io/crates/winit)

[winit](https://crates.io/crates/winit)
is a window creation and management library.
It can create windows and lets you handle events
(for example: the window being resized, a key being pressed, a mouse movement, etc.)
produced by window.

## [druid](https://github.com/linebender/druid)

Druid is an experimental Rust-native UI toolkit.
Its main goal is to offer a polished user experience.
There are many factors to this goal, including performance,
a rich palette of interactions (hence a widget library to support them), and playing well with the native platform.
See the goals section for more details.

## [azul](https://github.com/fschutt/azul)

Azul is a free, functional, reactive GUI framework for Rust and C++,
built using the WebRender rendering engine and a CSS / HTML-like document object model for rapid development of beautiful, native desktop applications

## [orbtk](https://github.com/redox-os/orbtk)

[orbtk](https://github.com/redox-os/orbtk)
is a cross-platform (G)UI toolkit for building scalable user interfaces
with the programming language Rust.
It's based on the Entity Component System Pattern and provides a functional Reactive-like API.

https://crates.io/crates/OrbTk

## [conrod](https://github.com/PistonDevelopers/conrod)

[conrod](https://github.com/PistonDevelopers/conrod)
is an easy-to-use, 2D GUI library written entirely in Rust.

## [imgui-rs](https://github.com/Gekkio/imgui-rs)

[imgui-rs](https://github.com/Gekkio/imgui-rs)
is a Rust bindings for Dear ImGui.

## References

- [Benchmarking GUI Frameworks](https://blog.zortax.de/posts/benchmarking-gui-frameworks)

- [Async GUI in Rust](https://notgull.github.io/async-gui/)

- [50 Shades of Rust - Or emerging Rust GUIs in a WASM world](https://monadical.com/posts/shades-of-rust-gui-library-list.html)

- [Rust: state of GUI, December 2022](https://kas-gui.github.io/blog/state-of-GUI-2022.html)

- [The state of Rust GUI libraries](https://blog.logrocket.com/state-of-rust-gui-libraries/)

- [Advice for the next dozen Rust GUIs](https://raphlinus.github.io/rust/gui/2022/07/15/next-dozen-guis.html)

- [Rust GUI: Introduction, a.k.a. the state of Rust GUI libraries (As of January 2021)](https://dev.to/davidedelpapa/rust-gui-introduction-a-k-a-the-state-of-rust-gui-libraries-as-of-january-2021-40gl)

- [Are We GUI Yet](https://www.areweguiyet.com/)
