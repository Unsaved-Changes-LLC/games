# g3-6fec382e

Generated cartridge, certified by the LULZ-SENTRY pipeline and committed by
`investarch/games_publish.py`. No human touched the offsets or the tests.

| field | value |
| --- | --- |
| trend | run-and-gun |
| mechanic spec | high_stakes_speed |
| mechanism | sub-pixel acceleration coefficients + screen-shake interrupt |
| sha256 | `6fec382e6f59c7904d273f623e3b719285bf18f8163dc92cd037cd5baaa8d773` |
| bytes | 65536 |
| instructions | 973 |
| victory frame | None |
| WORLD_FLAGS at victory | `None` |
| mechanic verdict | None |
| linker | None |
| sentry verdict | SHIPPABLE |

## Verification

```bash
sha256sum game.gba   # must equal the sha256 above
```

The cartridge is a 65,536 B ARM7TDMI image. Emulators and flashcart loaders that
skip the BIOS logo check will run it; the 156-byte Nintendo logo region at 0x04
is deliberately left zeroed because it is Nintendo's mark.
