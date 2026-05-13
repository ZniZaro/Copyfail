# Copy Fail

A Python 3 implementation of a Linux local privilege escalation technique using the `splice` syscall, with a compatibility layer that supports Python **3.6 through 3.12+**.

---

## Overview

This script leverages the Linux `splice(2)` syscall to perform zero-copy data transfers between file descriptors, exploiting a misconfigured SUID binary. The original implementation relied on `os.splice()`, introduced in Python 3.10. This version replaces that dependency with a `ctypes`-based wrapper around `libc.splice`, extending compatibility to Python 3.6+.

---

## Requirements

- Linux (x86_64)
- Python 3.6 or later
- `libc` available on the target system (standard on all Linux distributions)

---

## Python Compatibility

| Python Version | Supported |
|----------------|-----------|
| 3.6 -> 3.12+   | ✅        |
| < 3.6          | ❌        |

---

## Usage

```bash
python3 exploit.py
```

---

## How It Works

The script:

1. Opens `/usr/bin/su` as a file descriptor.
2. Establishes an `AF_ALG` (Kernel Crypto API) socket using `AEAD` mode.
3. Injects a decompressed payload chunk by chunk via `sendmsg`.
4. Uses `splice` to transfer data between pipe and socket file descriptors — bypassing userspace buffers entirely.
5. Invokes `su` after patching, escalating privileges.

The `ctypes` wrapper mirrors the `splice(2)` signature exactly:

```c
ssize_t splice(int fd_in, loff_t *off_in, int fd_out,
               loff_t *off_out, size_t len, unsigned int flags);
```

---

## Disclaimer

This tool is intended for **authorized security testing and educational purposes only**.  
Do not use it on systems you do not own or have explicit written permission to test.  
Unauthorized use is illegal and unethical.