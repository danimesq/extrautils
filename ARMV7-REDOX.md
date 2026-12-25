# Redox ARMv7 extrautils porting notes

This document tracks the porting and runtime checks for the additional UNIX
utilities in this repository on Redox ARMv7-A / AArch32, initially targeting
the Cortex-A7 in the Allwinner H3 / Orange Pi One.

## Architecture-sensitive dependency

The current manifest places `raw-cpuid` behind an
`x86` / `x86_64` target-architecture condition. That is appropriate for
x86-specific CPU identification, but commands that report CPU or system
information must not assume CPUID exists on ARM.

## Porting and validation checklist

- Build each binary for the Redox ARMv7 target and identify dependencies or
  source files that assume x86, x86_64, or 64-bit pointers.
- Keep x86-only CPU probing behind architecture-specific configuration and
  provide an ARM-safe or unavailable result where appropriate.
- Verify Redox filesystem, terminal, compression, archive, and process APIs
  used by the utilities.
- Exercise terminal-oriented programs and file utilities in the ARMv7 QEMU
  image, including error paths and larger files.
- Confirm that the package recipe includes only binaries that built and passed
  the target tests.

## Status

**Not yet validated for Redox ARMv7.** The architecture-gated dependency is a
review point, not evidence that the entire project is x86-only.
