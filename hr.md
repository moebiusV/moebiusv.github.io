---
title: David Walther
permalink: /hr/
---

# David Walther

**Systems programmer | Compilers and language tooling | High-reliability infrastructure**

Vancouver, BC, Canada. Canadian citizen. Open to office, remote or contract work.
[moebius@a-lang.org](mailto:moebius@a-lang.org) | [GitHub](https://github.com/moebiusV) | [Engineer's view of this site](../)

I design and ship systems software that has to run across operating systems, processor
architectures and decades of existing code. The work is compilers, parsers, filesystems,
packaging and security-minded low-level infrastructure, and everything below is open source,
so each claim can be checked against the code.

Background: a video driver for the Linux kernel (shipped in 2.6.17), FreeBSD kernel drivers,
packages for Debian, Ubuntu and OpenBSD, the newLISP language runtime, and currently the Ada
toolchain for Alpine Linux.

I am most effective in technically strong environments where long-term systems problems are
visible and solvable, with other experienced systems, compiler, language or infrastructure
people around.

## Start here

Five projects that show the range. Each says what it is, how it is tested, and why it matters.

### HyperBNF (hbnf): a parser generator

You write one readable grammar; `hbnf` produces a parser and a typed syntax tree in C, Rust,
Zig or Ada. It reads configuration formats (JSON, TOML, YAML) and programming languages (six
dialects of C, and fixed-format COBOL).

**How it is tested:** the JSON, TOML and YAML parsers are checked against the formats' own test
suites in all four languages. The C parsers are checked against `gcc` and run over the SQLite
source code.

**Why it matters:** parser and compiler work is a rare skill, and this is a tool other people
can use and test. It applies to language tooling, protocol work, static analysis, and any code
base that has outgrown hand-written parsers.

[Project page](https://moebiusv.github.io/hbnf/)

### pdp64: a 64-bit processor design with its software toolchain

A design for a 64-bit, multiprocessor successor to the PDP-11 processor, in which security and
safety rank first among the design principles. It comes with a manual, an assembler, a linker,
an emulator, a C compiler back end and a QEMU machine that boots a kernel image, with the tools
built from one set of grammars so they cannot drift apart. An LLVM back end is under way. This
is a specification and software; no hardware has been built.

**Why it matters:** long-horizon architecture work carried through to documentation and working
tools, with the reasons for each decision written down so that others can audit them.

[Project page](https://moebiusv.github.io/pdp64/)

### filsys: mount, repair, and boot 57 years of Unix filesystems

One C17 library, six tools, and two native kernel drivers covering Unix disk images from the
1969 PDP-7 through Research Unix V1–V10, System III/V (including the AT&T 3B2 and UNIX PC),
Coherent, early Xenix, 2.9/2.11/3/4.1/4.2/4.4BSD, FreeBSD, OpenBSD, NetBSD, DragonFly,
Solaris, and NeXTSTEP. Current release: 4.5.0.

- **18 filesystem editions**: pdp7, v1/v2/v3, v4/v5/v6/usgpg3, v7/sysvr1,
  vax32, coherent, xenix, bsd41, bsd29, bsd211, sysiii, sysvr2/sysvr3, sysvr4,
  v8, v9, v10, ufs1, ufs2; 16-, 18-, 32-, and 64-bit; little-, big-, and
  middle-endian; each with `mount`, `findfs`, `fsck`, `mkfs`, and zero-mount/zero-root `extract`.
- **Zero-flag forensic autodetection**: one shared engine identifies the disk label, edition,
  byte order, alignment, block size, free-space format, and exact BSD/Solaris/NeXT kernel that
  last wrote a UFS volume — and refuses unsafe writes when incompatible formats genuinely tie.
- **13 disk label formats** read and written: unixpc, 3b2, smi, bsd211, next,
  vtoc, solaris, freebsd, dragonfly, openbsd, netbsd, bsd, mbr; with boot
  blocks and bad-block remapping.
- **11 systems tested through FUSE**: Linux, Windows (WinFsp), macOS (macFUSE), FreeBSD,
  NetBSD, OpenBSD, illumos, HardenedBSD, MidnightBSD, GhostBSD, DragonFly
  (read-only before 6.6); plus 4 host word-size and byte-order targets in CI (`amd64`,
  `s390x`, `m68k`, `armhf`).
- **2 native kernel drivers** in the tree (`src/linux/` and `src/openbsd/`):
  read, write, remount, and `exec`; both compile the same 29-file libc-free
  engine listed in `MANIFEST.kernel`, no stack frame over 512 bytes.

**How it is tested:** on every change across six Linux distributions (Alpine, Debian, Ubuntu,
Fedora, openSUSE, Arch), seven BSD systems, illumos, Windows, and macOS, plus emulated
big-endian and 32-bit hosts (`s390x`, `m68k`, `armhf`). Write ordering follows soft-updates
rules, verified with exhaustive crash-prefix recovery, I/O fault injection, property-based
model checking, libFuzzer + ASan/UBSan, and real kernels from Research Unix V4–V9 to
FreeBSD 15, OpenBSD 8, NetBSD 11, DragonFly 6.4, and NeXTSTEP 3.3.

**Why it matters:** one clean, auditable, libc-free engine spans 16- to 64-bit storage formats,
cross-platform userspace FUSE, standalone recovery/extraction tools, and two kernel VFS
implementations — fixing 18 documented bugs of the original Unix and BSD kernels along the way.

[Project page](https://moebiusv.github.io/filsys/)

### 9share: share a directory between machines over ssh

One command on the machine that has the files shares a directory with another machine. The
machine with the files dials out, so the other side needs no open port. A dropped connection
is picked up where it stopped. The mount is `nosuid,nodev` and limited to the one account
named for it. Includes `daud`, a fork of the diod 9P server.

**How it is packaged:** man pages, Debian packaging, and start-up integration for systemd,
sysvinit, OpenRC and WSL2. This is an early release (0.1.0).

**Why it matters:** a finished, packaged utility that combines protocol work, a resumable
transport, a security model and release engineering.

[Project page](https://moebiusv.github.io/9share/)

### Ada systems work: a safe language made practical on a minimal system

A complete Ada development toolchain packaged for Alpine Linux (library builder, test
framework, web server, language server and their libraries), plus Ada libraries: the OpenBSD
`imsg` inter-process protocol (byte-for-byte compatible with the C original), a binding to the
libsodium cryptography library, and a Mustache template engine that passes the official
136-test suite. An IRC bouncer in Ada 2022, `soja`, is a drop-in replacement for soju.

**How it is tested:** continuous integration builds and tests the Alpine packages on x86_64,
x86, aarch64, armv7, armhf, ppc64le and loongarch64; s390x and riscv64 are being brought up.
A move to newer compiler and library versions is in progress.

**Why it matters:** Ada is the language written for the US Department of Defense for software
that must not fail. Making it usable on a modern distribution is packaging, cross-architecture
and maintenance work, which is where high-reliability projects usually stall.

[ada-on-alpine](https://moebiusv.github.io/ada-on-alpine/) |
[imsg-ada](https://moebiusv.github.io/imsg-ada/) |
[libsodium-ada](https://moebiusv.github.io/libsodium-ada/) |
[mustache-ada](https://moebiusv.github.io/mustache-ada/) |
[soja](https://moebiusv.github.io/soja/)

## Shipping evidence

What the repositories show, project by project:

- **filsys:** continuous integration on six Linux distributions, seven BSD systems, illumos, Windows and macOS; two native kernel drivers (`src/linux/`, `src/openbsd/`) sharing one libc-free engine (`<=512B` frames); tagged releases; 32- and 64-bit, little- and big-endian checks.
- **imp72** (a 1973 compiler revived on LLVM): continuous integration on Linux (amd64 and
  arm64), FreeBSD, NetBSD, OpenBSD and macOS, and on Alpine across eight architectures
  including big-endian s390x; a Debian package that is built, installed and run in the test;
  one-command cross-compiling to Linux, the BSDs, macOS and Windows.
- **ada-on-alpine:** every package built and tested per architecture in continuous
  integration, 32-bit and 64-bit, natively or under emulation.
- **rushlight:** continuous integration on Linux (glibc and musl) and OpenBSD, memory and
  undefined-behaviour checkers, and fuzz testing.
- **9share:** packaged for the main init systems, with man pages and a configuration that
  starts with nothing shared.
- **hbnf and pdp64:** verified against external test suites, real source trees and benchmark
  corpora, and documented with manuals.

That is the difference between "I wrote some code" and "other people can build, install and
run this."

## Technical strengths

- Systems programming in Ada and C
- Compiler and parser construction
- Filesystems and storage formats
- Unix, Linux and BSD internals and history
- Packaging, release engineering and cross-platform portability
- Security-minded design: least privilege, closed-by-default configuration, cryptography bindings
- Long projects that reach a usable state

## All projects

**Compilers and language tools**

- [hbnf](https://moebiusv.github.io/hbnf/): the parser generator above.
- [C4](https://moebiusv.github.io/c4/): a research project into safer, more effective programming languages: a systems language evolved from C, with a specification, a grammar and two books.
- [imp72](https://moebiusv.github.io/imp72/): a 1973 systems-language compiler (developed at the NSA), revived to produce native code through LLVM for Linux, the BSDs, macOS and Windows.
- [crunt](https://moebiusv.github.io/crunt/): the system files a compiler needs to build programs for Linux, the BSDs and Windows from another machine.
- [pcc](https://moebiusv.github.io/pcc/): a fork of the Portable C Compiler that **beats the original Unix compilers**: on Seventh Edition Unix's own libraries and commands it produces smaller programs than Dennis Ritchie's PDP-11 compiler (3% to 4% smaller), and on the VAX smaller than Steve Johnson's (5% to 8% smaller). Against the unmodified compiler, its output is 17% to 22% smaller on today's PC processors.
- [v7unix-toolchain](https://moebiusv.github.io/v7unix-toolchain/) and [prebsd](https://moebiusv.github.io/prebsd/): the Seventh Edition Unix C toolchain ported to modern machines, and a tool that fetches and boots Research Unix V4 to V7 and 32V in an emulator for testing it.

**Operating systems, filesystems and networking**

- [filsys](https://moebiusv.github.io/filsys/) and [pdp64](https://moebiusv.github.io/pdp64/): above.
- [9share](https://moebiusv.github.io/9share/) and [9Frank](https://moebiusv.github.io/9Frank/): file sharing over ssh, and the design of a network file protocol that is a superset of the 9P2000 dialects.
- [rushlight](https://moebiusv.github.io/rushlight/): a lightweight encrypted tunnel in portable C, good enough for simple jobs that need some security, on old machines; also usable as a single header file inside another program.
- [wsl-dns-forward](https://moebiusv.github.io/wsl-dns-forward/): makes `.local` printer and computer names resolve inside WSL2 on Windows.

**Secure, high-reliability code (Ada)**

- [ada-on-alpine](https://moebiusv.github.io/ada-on-alpine/), [imsg-ada](https://moebiusv.github.io/imsg-ada/), [libsodium-ada](https://moebiusv.github.io/libsodium-ada/), [mustache-ada](https://moebiusv.github.io/mustache-ada/), [soja](https://moebiusv.github.io/soja/): above.

**Machine-learning performance**

- [cngpt](https://moebiusv.github.io/cngpt/) and [cugpt](https://moebiusv.github.io/cugpt/): language-model training implemented in C, with a compiler benchmark harness.

**Everyday tools**

- [winmore](https://moebiusv.github.io/winmore/) (a window for reading, marking up and reviewing text, over ssh too), [snip](https://moebiusv.github.io/snip/) (a Windows screenshot tool: the PrtSc key goes straight to cropping), [csv](https://moebiusv.github.io/csv/) (CSV-aware head, tail, cut, grep and sort for shell pipelines), [bs3](https://moebiusv.github.io/bs3/) (a terminal browser for SQLite), [buildabook](https://moebiusv.github.io/buildabook/) (typeset books from Markdown), [seatuya](https://moebiusv.github.io/seatuya/) (a C library for local smart-device control), [sousctl](https://moebiusv.github.io/sousctl/) (controls sous vide cookers locally, built on seatuya), [wincan](https://moebiusv.github.io/wincan/) (live stock and crypto charts on Windows), [ytran](https://moebiusv.github.io/ytran/) (YouTube transcripts into a searchable database).

## Fit

Strongest alignment:

- Compiler, language and developer-tooling roles
- Systems software: filesystems, networking utilities, operating-system tooling, storage, virtualization
- Infrastructure and release engineering that still involves real systems work
- Security-oriented and high-reliability engineering, including defence, aerospace and industrial groups
- Technically strong teams that value completed, maintainable, multi-platform delivery
- Web and application development, permanent or contract, including e-commerce with payment-processor integration
- Management, planning, architecture and coordination roles: specifying, directing and reviewing the work of other developers through to release

---

[Full project index, for engineers](../) | [GitHub](https://github.com/moebiusV) | [moebius@a-lang.org](mailto:moebius@a-lang.org)
