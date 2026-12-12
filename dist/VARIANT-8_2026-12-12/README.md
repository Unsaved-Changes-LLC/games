# variant-8-cc568d4e

Generated cartridge, certified by the LULZ-SENTRY pipeline and committed by
`investarch/games_publish.py`. No human touched the offsets or the tests.

| field | value |
| --- | --- |
| trend | psychological horror |
| mechanic spec | psychological_horror |
| mechanism | spawn progression + narrowed sweep band |
| sha256 | `cc568d4e51fa79712314b0fe1be748f39d0f88b58c6f2b0fafb12f05f14fbd9c` |
| bytes | 65536 |
| instructions | 974 |
| victory frame | None |
| WORLD_FLAGS at victory | `None` |
| mechanic verdict | None |
| linker | None |
| sentry verdict | None |

## Verification

```bash
sha256sum game.gba   # must equal the sha256 above
```

The cartridge is a 65,536 B ARM7TDMI image. Emulators and flashcart loaders that
skip the BIOS logo check will run it; the 156-byte Nintendo logo region at 0x04
is deliberately left zeroed because it is Nintendo's mark.
