# moebiusv

[Security](#security) | [pdp64](#pdp64) | [Compilers](#compilers) | [Computer History](#computer-history) | [Filesystems](#filesystems) | [AI](#ai) | [Business and Productivity](#business-and-productivity) | [Windows](#windows) | [Home Automation, Robotics, and Device Control](#home-automation-robotics-and-device-control) | [Networking](#networking) | [Writings](#writings)

Hiring? There is a plain-language version of this page at [/hr](hr/). Code: [GitHub](https://github.com/moebiusV).

I work in open source on Linux and BSD. Over the years I've contributed to Debian, the Linux kernel, the FreeBSD kernel, OpenBSD, and the newLisp programming language. Lately Alpine Linux and the Ada language have my attention.

## Security

**Military grade for the modern age.**

The Ada language was designed for the US Department of Defense and became MIL-STD-1815 in 1980. These projects make Ada, and other secure programming technologies, usable for everyday programming and study on modern open source operating systems: Linux, BSD, macOS, and Windows.

- [imp72](https://moebiusv.github.io/imp72/): Edgar "Ned" Irons's extensible systems language, developed at the NSA and used for their Folklore time-sharing system. Walter Bilofsky's 1973 PDP-10 implementation, ported to LLVM for Linux, BSD, and macOS, and it makes programs for Windows too (mingw-w64, tested under Wine). Cross compiling is one command, for Linux (glibc and musl), the BSDs, macOS, and Windows: `imp --target=aarch64-linux-gnu prog.imp` fetches the target's C library and headers from [cruntime](https://moebiusv.github.io/crunt/) and links.
- [ada-on-alpine](https://moebiusv.github.io/ada-on-alpine/): a complete Ada development toolchain packaged for Alpine Linux.
- [imsg-ada](https://moebiusv.github.io/imsg-ada/): Ada implementation of the OpenBSD imsg wire protocol and API for inter-process communication.
- [soja](https://moebiusv.github.io/soja/): a drop-in replacement for the soju IRC bouncer, written in Ada 2022: same configuration, database and BouncerServ commands, with OAuth 2, PAM, Web Push and SASL EXTERNAL certificates. *We are all sojas now.*
- [libsodium-ada](https://moebiusv.github.io/libsodium-ada/): Ada wrapper for the libsodium cryptography library.
- [mustache-ada](https://moebiusv.github.io/mustache-ada/): Ada implementation of the Mustache template language and API.
- [rushlight](https://moebiusv.github.io/rushlight/): a lightweight encrypted tunnel, good enough for simple jobs that need some security, on old machines that cannot build a modern TLS stack. X25519 key exchange and ChaCha20-Poly1305, in C.

## pdp64

**Bringing the good bits of 16-bit and 8-bit computing into the modern age. Practical nostalgia.**

What started as a light refresh of the PDP-11 for modern times turned into a speedrun through computer history. We added the good bits from the Commodore 64, Blit, VT100, and KiTTY terminals. We made virtio devices the default. We bumped it up to 64-bit registers and addresses. SMP support. A vector unit for graphics and AI, and hypervisor support for cloud usage. seL4 support. We reviewed 50 years of Unix kernel bugs and security issues, and tweaked the architecture to mitigate or eliminate every one. Our guiding principle was easy to use and understand at an assembly language level, and simplicity of security.

- [pdp64](https://moebiusv.github.io/pdp64/): the PDP-11 architecture expanded to 64 bits and SMP. Along the way, the design incorporated the lessons of other CPU architectures since the PDP-11 was released in 1970, to make operating systems and software faster, safer, more secure, and more reliable. The manual, the grammars everything else is generated from, the assembler, linker, and simulator.
- [llvm-pdp64](https://moebiusv.github.io/llvm-pdp64/): the LLVM back end for the pdp64, including its use of the vector unit.
- [qemu-pdp64](https://moebiusv.github.io/qemu-pdp64/): the pdp64 machine for QEMU, with a PCI Express bus, an IOMMU, and hypervisor mode.
- [pcc-pdp64](https://github.com/moebiusV/pcc/tree/pdp64): the Portable C Compiler with the pdp64 back end, built on [pcc-dmr](https://github.com/moebiusV/pcc/tree/dmr), our fork with the optimizations from the original PDP-11 and VAX compilers.
- [openbsd-pdp64](https://moebiusv.github.io/openbsd-pdp64/): the OpenBSD port: the plan, the assembly to translate, what the compiler must provide, and what each of OpenBSD's mitigations costs on this machine.
- [debian-pdp64](https://github.com/moebiusV/debian-pdp64): the Debian port: the smallest bootable Debian 13 you can ssh into, and the plan for it. It follows the OpenBSD port.

## Compilers

- [C4](https://moebiusv.github.io/c4/): *Explosively powerful. A portable assembler for the space age.* A systems language evolved from C that splits physical representation (width, byte order, overflow, layout, storage) from logical constraints (refinement types, layout-explicit `tunion` overlays, linear views), repairs C's operator precedence ladder, replaces the textual preprocessor with guaranteed dead-code elimination and structural compile-time forms, and eliminates undefined behavior. Includes two books: the 96-page [*The C4 Programming Language*](https://moebiusv.github.io/c4/book/web/) ([PDF](https://moebiusv.github.io/c4/book/the-c4-programming-language.pdf), [PDF with covers](https://moebiusv.github.io/c4/book/the-c4-programming-language-full.pdf)) (with a back-of-book C-to-C4 quick reference card), the 108-page [*Using C4 on a POSIX System*](https://moebiusv.github.io/c4/book/web/system/) ([PDF](https://moebiusv.github.io/c4/book/using-c4-on-a-posix-system.pdf), [PDF with covers](https://moebiusv.github.io/c4/book/using-c4-on-a-posix-system-full.pdf)), the specification, and an executable HyperBNF grammar generating C, Rust, Zig, and Ada parsers.
- [pcc-dmr](https://github.com/moebiusV/pcc/tree/dmr) (fork): the Portable C Compiler. Includes the optimizations from Dennis Ritchie's (dmr) original PDP-11 compiler and Steve Johnson's (sj) VAX compiler, and now produces code even better than the originals. Until the fixes are merged, upstream produces code 60% larger than the original compilers did. The dmr and sj optimizations benefit all architectures, and the back ends below are built on this branch.
- [pcc-aarch64](https://github.com/moebiusV/pcc/tree/aarch64): pcc with an AArch64 (the 64-bit ARM architecture, in Apple Silicon Macs, most phones and the Raspberry Pi) back end, for testing porting and cross compiling, built on pcc-dmr.
- [v7unix-toolchain](https://moebiusv.github.io/v7unix-toolchain/): the Research Unix V7 cross-compiler (cc, as, ld, lex, yacc, make). Runs natively on modern platforms and makes V7 Unix binaries for the PDP-11, byte identical to what the original tools produce on a real PDP-11.
- [imp72](https://moebiusv.github.io/imp72/): Edgar "Ned" Irons's extensible systems language, developed at the NSA and used for their Folklore time-sharing system. Walter Bilofsky's 1973 PDP-10 implementation, ported to LLVM for Linux, BSD, and macOS, and it makes programs for Windows too (mingw-w64, tested under Wine). Cross compiling is one command, for Linux (glibc and musl), the BSDs, macOS, and Windows: `imp --target=aarch64-linux-gnu prog.imp` fetches the target's C library and headers from [cruntime](https://moebiusv.github.io/crunt/) and links.
- [crunt](https://moebiusv.github.io/crunt/): C runtime files for cross compiling: the headers, start files, C library and libm of Linux (glibc and musl), Windows (mingw-w64) and the BSDs, one directory per OS, version and architecture, laid out as a `--sysroot`: everything LLVM needs to cross compile for them. Begun for imp72, not specific to it. Any cross compiler can use it.
- [pcc-pdp64](https://github.com/moebiusV/pcc/tree/pdp64): the Portable C Compiler with the pdp64 back end, built on [pcc-dmr](https://github.com/moebiusV/pcc/tree/dmr).

## Computer History

- [pcc](https://moebiusv.github.io/pcc/) (fork): the Portable C Compiler. Includes the optimizations from Dennis Ritchie's (dmr) original PDP-11 compiler and Steve Johnson's (sj) VAX compiler, and now produces code even better than the originals. Until the fixes are merged, upstream produces code 60% larger than the original compilers did. Also adds AArch64 (the 64-bit ARM architecture, in Apple Silicon Macs, most phones and the Raspberry Pi) and pdp64 CPU backends for testing porting and cross compiling. The dmr and sj optimizations benefit all architectures.
- [v7unix-toolchain](https://moebiusv.github.io/v7unix-toolchain/): the Research Unix V7 cross-compiler (cc, as, ld, lex, yacc, make). Runs natively on modern platforms and makes V7 Unix binaries for the PDP-11, byte identical to what the original tools produce on a real PDP-11.
- [prebsd](https://moebiusv.github.io/prebsd/): fetch and run Research Unix V4, V5, V6, V7, and 32V on the SIMH emulator (PDP-11/70, VAX-11/780).  Plus a few more ancient 1970s operating systems like TOPS-10 on the PDP-10.  Handles all the configuration and setup for you.
- [filsys](https://moebiusv.github.io/filsys/): the Unix filesystem, from the very first version on the PDP-7 to the last release, Version 10, and on to the BSDs and NeXT. Keeping the promise the Linux kernel made in the beginning: it supports existing filesystems.
  - **18 filesystem editions**: pdp7, v1/v2/v3, v4/v5/v6/usgpg3, v7/sysvr1,
    vax32, coherent, xenix, bsd41, bsd29, bsd211, sysiii, sysvr2/sysvr3, sysvr4,
    v8, v9, v10, ufs1, ufs2; each with mount, fsck, mkfs, findfs and extract;
    16-, 18-, 32- and 64-bit; little-, big- and middle-endian.
  - **13 disk label formats** read and written: unixpc, 3b2, smi, bsd211, next,
    vtoc, solaris, freebsd, dragonfly, openbsd, netbsd, bsd, mbr; with boot
    blocks and bad-block remapping.
  - **11 systems tested through FUSE**: Linux, Windows (WinFsp), macOS, FreeBSD,
    NetBSD, OpenBSD, illumos, HardenedBSD, MidnightBSD, GhostBSD, DragonFly
    (read-only before 6.6); plus 4 host word-size and byte-order targets in CI (amd64,
    s390x, m68k, armhf).
  - **2 native kernel drivers** in the tree, `src/linux/` and `src/openbsd/`:
    read, write, remount and exec; both compile the same 29-file libc-free
    engine listed in `MANIFEST.kernel`, no stack frame over 512 bytes.

## Filesystems

- [filsys](https://moebiusv.github.io/filsys/): the Unix filesystem, from the very first version on the PDP-7 to the last release, Version 10, and on to the BSDs and NeXT. Keeping the promise the Linux kernel made in the beginning: it supports existing filesystems.
  - **18 filesystem editions**: pdp7, v1/v2/v3, v4/v5/v6/usgpg3, v7/sysvr1,
    vax32, coherent, xenix, bsd41, bsd29, bsd211, sysiii, sysvr2/sysvr3, sysvr4,
    v8, v9, v10, ufs1, ufs2; each with mount, fsck, mkfs, findfs and extract;
    16-, 18-, 32- and 64-bit; little-, big- and middle-endian.
  - **13 disk label formats** read and written: unixpc, 3b2, smi, bsd211, next,
    vtoc, solaris, freebsd, dragonfly, openbsd, netbsd, bsd, mbr; with boot
    blocks and bad-block remapping.
  - **11 systems tested through FUSE**: Linux, Windows (WinFsp), macOS, FreeBSD,
    NetBSD, OpenBSD, illumos, HardenedBSD, MidnightBSD, GhostBSD, DragonFly
    (read-only before 6.6); plus 4 host word-size and byte-order targets in CI (amd64,
    s390x, m68k, armhf).
  - **2 native kernel drivers** in the tree, `src/linux/` and `src/openbsd/`:
    read, write, remount and exec; both compile the same 29-file libc-free
    engine listed in `MANIFEST.kernel`, no stack frame over 512 bytes.
- [9Frank](https://moebiusv.github.io/9Frank/): a network filesystem protocol that is a superset of all 9P2000 dialects, combining their good features.
- [9share](https://moebiusv.github.io/9share/): share a directory with another machine over 9P, through ssh. One command on each side; the machine with the files dials out, so the other needs no open port and no server to configure. A connection that drops is picked up again where it stopped, and a file read in order is read ahead the way scp does it. Includes daud, our fork of the diod 9P server.

## AI

- [hbnf](https://moebiusv.github.io/hbnf/): HyperBNF is a parser generator and compiler-compiler that solves some of the major pain points of parsing.  Emits parsing code in the major languages (C, Rust, Zig, and Ada) to be included directly in your program. From small configuration files, to binary wire protocols, to complex languages like COBOL and C++, it does it all in a form that is compact, readable, and very efficient. No LR conflicts ever!  The compact, clear grammars allow human and AI alike to implement compilers and other things much faster and more efficiently. See [How HyperBNF came to be](https://moebiusv.github.io/hbnf/HYPERHISTORY.html), [Metahistory (1943–2014)](https://moebiusv.github.io/hbnf/METAHISTORY.html), and the [USENIX systems paper (v2)](https://moebiusv.github.io/hbnf/USENIXSUBMISSION-v2.html) ([v1 snapshot](https://moebiusv.github.io/hbnf/USENIXSUBMISSION.html)).
- [cngpt](https://moebiusv.github.io/cngpt/): nanoGPT translated to C, with full speed optimizations.  OpenBLAS matmul, full backprop, and a compiler benchmark harness. Up to 1.6 times faster than the original PyTorch nanoGPT on the same CPU.
- [cugpt](https://moebiusv.github.io/cugpt/): microgpt translated to C, with full speed optimizations.  One with tape autograd and one with BLAS manual backprop. Up to 2500 times faster than the original Python code.

## Business and Productivity

CSV is the universal business interchange format. The csv tool lets you use it securely, safely, and easily from the Unix command line and in scripts.

- [winmore](https://moebiusv.github.io/winmore/): a vi-like text editor for Windows. It can run remotely over ssh, and makes it very easy to annotate, edit, and correct documents directly or with the help of an AI.
- [wincan](https://moebiusv.github.io/wincan/): *for the men who stare at <s>goats</s> candles.* A Windows GUI and a Linux server to view your stock and crypto charts in real time, and see your win/loss as it happens. The chart is a small window that stays on top of your desktop, or full screen; it is keyboard driven, fast and responsive, with mouse input adding tasteful enhancements and never getting in the way. The two talk over TLS: the server answers only the clients whose key you have authorized, the way an IRC bouncer handles certfp.
- [snip](https://moebiusv.github.io/snip/): the PrtSc key takes a screenshot straight into cropping, and Enter saves it. No window to click through: the screen freezes with a crop box already around it; drag a corner, or steer it with the keys, which accelerate like a car and glide to a stop at the edges. Shift+PrtSc takes a whole window, even the parts off the screen. One small program, installed without administrator rights, and its uninstall gives PrtSc back exactly as it was.
- [bepsi](https://moebiusv.github.io/bepsi/) *(wip)*: code for the famous DCTRL (Decentral, Decontrol) refurbished Pepsi machine. Pay bitcoin, get a beverage. Whatever beverage we stocked the machine with. Sometimes things get wild. Solenoids and a Raspberry Pi make this project work.
- [buildabook](https://moebiusv.github.io/buildabook/): builds a finished book, cover included, ready to send straight to the printer. Makes sure the page numbers, footnotes, table of contents and everything else are correct. Keywords: Markdown, Typst, PDF.
- [ytran](https://moebiusv.github.io/ytran/): fetch YouTube transcripts, clean them up with Claude, write an executive summary, and store them in a local database.
- [bs3](https://moebiusv.github.io/bs3/): an interactive terminal browser for SQLite databases, with vi-style navigation.  Makes it easy to explore and edit your databases with a few keystrokes.
- [csv](https://moebiusv.github.io/csv/): work with your CSV business data files from the Unix command line. Includes head, tail, cut, grep, sort, and more. It handles CSV headers and comments, and works in Unix pipelines.
- [wsl-dns-forward](https://moebiusv.github.io/wsl-dns-forward/): makes .local printer and computer names resolve inside WSL2 on Windows 10, so ssh, ping, and CUPS find them. It is for Windows 10; it is compatible with Windows 11, although not needed there.

## Windows

Windows software for the Windows desktop and for WSL2.

- [snip](https://moebiusv.github.io/snip/): the PrtSc key takes a screenshot straight into cropping, and Enter saves it. No window to click through: the screen freezes with a crop box already around it; drag a corner, or steer it with the keys, which accelerate like a car and glide to a stop at the edges. Shift+PrtSc takes a whole window, even the parts off the screen. One small program, installed without administrator rights, and its uninstall gives PrtSc back exactly as it was.
- [winmore](https://moebiusv.github.io/winmore/): a vi-like text editor for Windows. It can run remotely over ssh, and makes it very easy to annotate, edit, and correct documents directly or with the help of an AI.
- [wincan](https://moebiusv.github.io/wincan/): *for the men who stare at <s>goats</s> candles.* A Windows GUI and a Linux server to view your stock and crypto charts in real time, and see your win/loss as it happens. The chart is a small window that stays on top of your desktop, or full screen; it is keyboard driven, fast and responsive, with mouse input adding tasteful enhancements and never getting in the way. The two talk over TLS: the server answers only the clients whose key you have authorized, the way an IRC bouncer handles certfp.
- [wsl-dns-forward](https://moebiusv.github.io/wsl-dns-forward/): makes .local printer and computer names resolve inside WSL2 on Windows 10, so ssh, ping, and CUPS find them. It is for Windows 10; it is compatible with Windows 11, although not needed there.

## Home Automation, Robotics, and Device Control

- [bepsi](https://moebiusv.github.io/bepsi/) *(wip)*: code for the famous DCTRL (Decentral, Decontrol) refurbished Pepsi machine. Pay bitcoin, get a beverage. Whatever beverage we stocked the machine with. Sometimes things get wild. Solenoids and a Raspberry Pi make this project work.
- [seatuya](https://moebiusv.github.io/seatuya/): a C library with a stable ABI for local Tuya smart-device control. Makes it easy to connect to and control Tuya devices over Wi-Fi from any programming language. I use it for temperature control when making cheese.
- [sousctl](https://moebiusv.github.io/sousctl/): controls sous vide cooker controllers from the command line, locally, with no cloud. Developed to control industrial cheese making in home kitchens: ramps, holds and pauses chained together, and the cooker powered off when the chain ends. It accounts for the PID integral windup flaw of cheap controllers, by never letting the target run ahead of the water and by switching the heater off when a hold overshoots. Built on seatuya.

## Networking

- [9Frank](https://moebiusv.github.io/9Frank/): a network filesystem protocol that is a superset of all 9P2000 dialects, combining their good features.
- [9share](https://moebiusv.github.io/9share/): share a directory with another machine over 9P, through ssh. One command on each side; the machine with the files dials out, so the other needs no open port and no server to configure. A connection that drops is picked up again where it stopped, and a file read in order is read ahead the way scp does it. Includes daud, our fork of the diod 9P server.
- [rushlight](https://moebiusv.github.io/rushlight/): a lightweight encrypted tunnel, good enough for simple jobs that need some security, on old machines that cannot build a modern TLS stack. A C99 compiler, make and sh, and no library; a key for each client.
- [wsl-dns-forward](https://moebiusv.github.io/wsl-dns-forward/): makes .local printer and computer names resolve inside WSL2 on Windows 10, so ssh, ping, and CUPS find them. It is for Windows 10; it is compatible with Windows 11, although not needed there.
- [winmore](https://moebiusv.github.io/winmore/): a vi-like text editor for Windows. It can run remotely over ssh, and makes it very easy to annotate, edit, and correct documents directly or with the help of an AI.


## Writings

- [Ada functional style guidelines](ada-style-guidelines.html): a style guide for writing Ada code in a functional style. Ada is famously verbose; this shows how to make it smaller and clearer, closer to modern programming languages.
- [What the Viking Poets Knew](https://moebiusv.github.io/papers/papers/viking-poets/) ([PDF with covers](https://moebiusv.github.io/papers/papers/viking-poets/viking-poets-full.pdf)): a book arguing that traditions which have survived for millennia have lessons for AI researchers, some of which have already been rediscovered since the book was released.
- [12 Hz Power for Energy Security](https://moebiusv.github.io/papers/papers/12hz-power-grid/) ([PDF with covers](https://moebiusv.github.io/papers/papers/12hz-power-grid/12hz-power-grid-full.pdf)): *When the supply chains fail, our power won't.* A six-part volume on keeping the lights on and the water running by breaking the 2.5–4 year GOES transformer chokehold: running transmission backbones at 12 Hz (60 Hz regions) or 12.5 Hz (50 Hz regions) with aging-immune automotive sheet steel, fire-resistant canola/rapeseed ester dielectric, vacuum switchgear, and passive 12-pulse 380 V DC building buses. Includes the engineering white paper, ballistic-resilient large transformer spec, Canadian defence-first transition plan, electrician's field guide, and all-DC comparison.
- [The C4 Programming Language](https://moebiusv.github.io/c4/book/web/) ([PDF](https://moebiusv.github.io/c4/book/the-c4-programming-language.pdf), [PDF with covers](https://moebiusv.github.io/c4/book/the-c4-programming-language-full.pdf)): *Explosively powerful. A portable assembler for the space age.* Volume 1 of two: a 96-page systems-language architecture book starting from the twelve footguns of C and walking chapter by chapter through the five representation axes, the fifteen-tier operator precedence ladder (built on high-school BEDMAS), disciplined early-C `tunion` overlays, the static number stack (Scheme tower, COBOL `PIC`, F# erased units, algebras), zero-hidden-allocation functional combinators, guaranteed dead-code elimination and hybrid fexprs, binary-section ABI linkage segueing directly into cooperative inline assembly, C-like modules, concurrency, whole-program debuggability, and a back-of-book C-to-C4 quick reference card.
- [Using C4 on a POSIX System](https://moebiusv.github.io/c4/book/web/system/) ([PDF](https://moebiusv.github.io/c4/book/using-c4-on-a-posix-system.pdf), [PDF with covers](https://moebiusv.github.io/c4/book/using-c4-on-a-posix-system-full.pdf)): *Where C gets in your way, C4 makes a way.* Volume 2 of two, 108 pages: the system library and runtime, the binary interface, startup code and the build and debugging tools.
- [How HyperBNF came to be](https://moebiusv.github.io/hbnf/HYPERHISTORY.html): the evolution of HyperBNF from an OpenBSD config parser into a self-rewriting metacompiler — its naming arc, speed and `gzip -9` conceptual-compression wins, forensic audits, and recent milestones.
- [HyperBNF: Return of the Metacompiler](https://moebiusv.github.io/hbnf/METAHISTORY.html): a short history of parser generators and metacompilers from 1943 to 2014, including Backus's 1974 critique of PL/I and what HyperBNF takes from it.
- [HyperBNF: Fast, Conforming Systems Parsers from Conceptually Compressed Grammars](https://moebiusv.github.io/hbnf/USENIXSUBMISSION-v2.html) ([v1 snapshot](https://moebiusv.github.io/hbnf/USENIXSUBMISSION.html)): 12-page USENIX systems paper covering OpenBSD `pfctl`/`ntpd`, JSON/TOML/YAML/XML conformance, C11, COBOL, `lispfmt`, binary wire rules, and conceptual compression.
