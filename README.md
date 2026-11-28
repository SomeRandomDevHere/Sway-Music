> [!IMPORTANT]
> Sway is in the final stages of development.
> The first public release is coming very soon!


# Sway

Sway is a free, self-hosted music streaming app powered by the YouTube Music library, available on Android and Windows.

## Our philosophy

Sway was created for people, not for profit or recognition.
Use it, modify it, redistribute it, make it your own. No credit is required.
The only thing that matters is that people can enjoy music freely.

## Development & transparency

Sway is a human-made application developed with the assistance of Codex.
As the creator, I believe in being transparent about the use of AI rather than hiding it.

## Translations

Sway was originally developed in French. Some translations may contain errors or inconsistencies.

## License

Sway is released under the CC0 1.0 Universal license.
No attribution required. No royalties. Make it yours.

**Music is for everyone. We don't need to pay it!**


## Tested hardware

Sway is designed to be lightweight and run on older, low-end hardware without requiring an expensive dedicated server.
The backend has been successfully tested on the following configuration:

| Component | Specifications |
|---|---|
| CPU | Intel Pentium G3260 @ 3.30 GHz |
| Cores / Threads | 2 cores / 2 threads |
| RAM | 8 GB DDR3 |
| Storage | 500 GB mechanical HDD |
| GPU | NVIDIA GeForce GT 220 |
| Motherboard | Gigabyte H81M-S2H |
| Network | Gigabit Ethernet |
| Operating system | Linux (x86-64) |

This is a tested configuration, not the minimum system requirements. Sway may also run on less powerful hardware.
You don't need a powerful server to enjoy your music.

## Tech Stack

Sway is built using a combination of web and native technologies to provide a cross-platform music streaming experience.

| Language | Usage |
|---|---|
| JavaScript | Application logic, music player, user interface and Windows application via Electron. |
| HTML & CSS | Application structure, visual design, themes and animations. |
| Java | Native Android features, background playback and notifications. |
| Python | FastAPI backend, music search, user accounts, synchronization and exports. |
| TypeScript | Capacitor configuration. |
| PowerShell & Batch | Build automation, updates and deployment scripts. |

### Main frameworks

- **Electron** — Windows desktop application.
- **Capacitor** — Android application and native integration.
- **FastAPI** — Backend and REST API.


**Yes, I know Rust is powerful and increasingly popular. However, I have no plans to rewrite Sway in Rust.**
The backend is already lightweight, and rewriting it in Rust would be unlikely to provide any significant real-world performance improvements, as most of its operations are network and I/O-bound rather than CPU-intensive.
The desktop application is also already highly optimized for an Electron-based application.
As a solo developer, I'd rather spend my time improving features, performance, stability and user experience than rewriting an already functional and optimized application in another language.
**A faster programming language doesn't necessarily mean a faster application.**
