# g4-3acb81ce

Generated cartridge, certified by the LULZ-SENTRY pipeline and committed by
`investarch/games_publish.py`. No human touched the offsets or the tests.

| field | value |
| --- | --- |
| trend | quirky RPG |
| mechanic spec | collection_obsession |
| mechanism | bitfield flag tables + entity data-link arrays |
| sha256 | `3acb81ceb7f2bed91e6d20f7b05a32b3ceedae4305cc8504239a0e24eb63ea5f` |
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
