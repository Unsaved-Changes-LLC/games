# variant-7-cbc99ec8

Generated cartridge, certified by the LULZ-SENTRY pipeline and committed by
`investarch/games_publish.py`. No human touched the offsets or the tests.

| field | value |
| --- | --- |
| trend | psychological horror |
| mechanic spec | psychological_horror |
| mechanism | spawn progression + narrowed sweep band |
| sha256 | `cbc99ec8113730d2de145a4061902b552b139cf34c86e694792d2e21162ee3ec` |
| bytes | 65536 |
| instructions | 1000 |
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
