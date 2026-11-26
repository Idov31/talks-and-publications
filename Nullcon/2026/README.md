# Nullcon Berlin 2026

You can view the talk [here](https://www.youtube.com/watch?v=s22wW8I_Jxk).

## Description

Modern Linux systems execute a large amount of privileged code before the kernel ever starts. Firmware, GRUB, compressed kernel code, and early runtime setup all participate in deciding what the operating system will eventually trust, yet security research often treats the final bootloader-to-kernel transition as a simple handoff.

This talk breaks that handoff open. By reverse engineering GRUB on modern Ubuntu systems and following the execution path into the Linux kernel, the talk reconstructs how control is established, transformed, and transferred across the GRUB-to-kernel boundary. The focus is not on “GRUB loads Linux” as a high-level statement, but on the concrete mechanics that make early execution possible: the GRUB runtime environment, module behavior, kernel image loading, vmlinuz decompression, memory layout decisions, and the point where execution context is rebuilt before reaching the kernel entry path.

To prove the model, the research implements a Linux UEFI bootkit inside the reconstructed execution flow. The bootkit is used as a controlled research instrument: it validates where control can be influenced, what constraints exist before and after decompression, and how code execution can survive the transition from GRUB into the kernel. The result is a practical map of an under-documented Linux attack surface, backed by reverse engineering, implementation details, and a live demo.

## What the repository contains

- Presentation.
