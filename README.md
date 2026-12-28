<div align="center">

# crab-core

Shared PSP static recompilation runtime, MIPS-to-C++ translator, analysis tools, and room server for **[Crab Recomps](https://github.com/topics/crab-recomps)**.

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white)
![PSP](https://img.shields.io/badge/platform-PSP-informational)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Crab Recomps](https://img.shields.io/badge/Crab%20Recomps-PSP-e8453c)](https://github.com/topics/crab-recomps)

</div>

---

## Projects using Crab Recomps

- **[Ocean Crab](https://github.com/nikita-crt/OceanCrab)** — *SpongeBob's Truth or Square* (PSP)
- **[Cyborg Kitty](https://github.com/nikita-crt/CyborgKitty)** — *Rengoku II: The Stairway to H.E.A.V.E.N.* (PSP)
- **[Spooky Cerberus](https://github.com/nikita-crt/SpookyCerberus)** — *LEGO Harry Potter: Years 1-4* (PSP)
- **[Gay Unicorn](https://github.com/nikita-crt/GayUnicorn)** — *Peggle* (PSP)

## What lives here

| Directory | Contents |
|---|---|
| `include/psprecomp/` | Public headers: Allegrex context (incl. deterministic VFPU RNG, `vcrs.t`, `vdet.p`), decoder, ELF loader, guest memory, runtime |
| `src/` | Core runtime implementation (`decoder`, `deflate`, `elf32`, `guest_memory`, `nid_registry`, `program_analysis`, `runtime`, `sha256`) |
| `tools/` | `psp_analyze`, `psp_recomp`, `dump_function`, `dump_image`, Ghidra & symbol helpers |
| `configs/` | Shared NID table and function example CSV |
| `server/rooms/` | Cloudflare Worker room-code signaling server for UDP hole punching |
| `tests/` | Unit tests for the decoder, runtime, and code generator |

## Build & test standalone

```bash
cmake -S . -B out/core -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build out/core -j
ctest --test-dir out/core --output-on-failure
```

## License

[MIT](LICENSE)
