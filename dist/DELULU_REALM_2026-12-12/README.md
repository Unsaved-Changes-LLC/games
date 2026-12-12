# delulu-realm-64a1de63

**LOST GBA PROTOTYPE** - a machine-generated
cartridge from the LULZ-GENESIS MemeSynthesizer, certified by the LULZ-SENTRY
pipeline and committed by `investarch/meme_deploy.py`. No human touched the
offsets or the tests.

| field | value |
| --- | --- |
| sincere trope | None |
| mutation | None |
| premise | None |
| market trigger | None |
| mechanic spec | psychological_horror |
| mechanism | palette-cycling flicker + randomised OBJ positions |
| sha256 | `64a1de6312cd8aa59d46f2faaf52f7bd6f874d4deea9b49f3b9cb09a943dc8cb` |
| bytes | 65536 |
| instructions/frame | 970 |
| variant seal | `None` |
| sentry verdict | REJECTED |
| game overs (6 seeds x 800 frames) | None |

## What this is

Not a remake and not a reskin. A sincere trope was inverted into an absurd
premise, and that premise was compiled into a real mode-0 ARM7TDMI cartridge:
generated title, generated 16-colour palette, generated dialogue, flag-gated
entity links. The concept passed `concept_mutator.derivation_risk()` before a
single ROM byte was built.

## Easter egg

Dialogue slot 6 holds `None`. It is decoded back out of
the ROM bytes by `meme_deploy.decode_dialogue()` during certification, so it
cannot be claimed without actually being in the cartridge.

## Verification

```bash
sha256sum game.gba   # must equal the sha256 above
```

The cartridge is a 65,536 B ARM7TDMI image. The 156-byte Nintendo logo at 0x04
is stamped from a dump-verified source, because the GBA BIOS compares that region
byte for byte and locks the CPU if it differs. `0xB2` is 0x96 and `0xBD` is the
complement check over 0xA0..0xBC. `gba_header.gate()` verifies all of it.
