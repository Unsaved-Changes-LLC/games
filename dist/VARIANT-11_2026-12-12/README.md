# variant-11-83ce670a

Generated cartridge, certified by the LULZ-SENTRY pipeline and committed by
`investarch/games_publish.py`. No human touched the offsets or the tests.

| field | value |
| --- | --- |
| trend | psychological horror |
| mechanic spec | psychological_horror |
| mechanism | spawn progression + narrowed sweep band |
| sha256 | `83ce670ade4e38b835751520616a86832f208dbba25082777d476baf27768df9` |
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
