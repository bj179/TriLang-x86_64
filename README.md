# TriLang x86_64

Low-level trilingual compiler and bare-metal OS builder written in pure C99 for **Intel/AMD x86_64**, with built-in local AI integration (`llama.cpp`). It translates human-readable instructions directly into native machine code (`0` and `1`) with zero external dependencies.

## Key Features
* **Direct Hardware Control:** Generates native Linux `ELF64` executables and `Bare-Metal` raw binaries (`--raw`) for OS kernel development.
* **Trilingual Syntax:** Every instruction works seamlessly in **English**, **Arabic**, and **Romanized Arabic (Arabizi)**.
* **Offline Local AI Agent (`--ai`):** Integrates with `llama.cpp` to generate, analyze, and debug system scripts and OS kernels from natural English descriptions without internet access.

## Quick Start (Linux / Debian)

### 1. Compile the Compiler
```bash
gcc -O2 -Wall -Wextra -std=c99 -o trilang_cc trilang_cc.c
```

### 2. Compile & Run an Executable (`ELF64`)
```bash
./trilang_cc app.tri -o app && ./app
```

### 3. Build a Bare-Metal OS Kernel Binary (`0` & `1`)
```bash
./trilang_cc kernel.tri --raw --org 0x100000 -o kernel.bin --bits kernel.bits
```

### 4. Use Offline AI Mode
```bash
./trilang_cc --ai --model model.gguf --prompt "Create a lightweight system monitor"
```

## Contributing & Feature Requests
Developers are welcome to contribute!
* **Feature Requests / Bug Reports:** Open an **Issue** to suggest new hardware instructions or improvements.
* **Code Contributions:** Fork this repository, make your improvements, and submit a **Pull Request** for review.

