# lag-tax-1-55e27286

**DEVELOPER CUT** - a machine-generated
cartridge from the LULZ-GENESIS MemeSynthesizer, certified by the LULZ-SENTRY
pipeline and committed by `investarch/meme_deploy.py`. No human touched the
offsets or the tests.

| field | value |
| --- | --- |
| sincere trope | save_the_world |
| mutation | stakeholder alignment |
| premise | The world ends unless four departments agree on a definition of 'world' by end of quarter. |
| market trigger | Save The World |
| mechanic spec | save_the_world |
| mechanism | mode-0 tile map + OBJ layer + flag-gated entity links |
| sha256 | `55e2728693749596ae74e38de8d2a74653feaa73890ff39cd21f4abe28210d2f` |
| bytes | 65536 |
| instructions/frame | 970 |
| variant seal | `47b691c650bb30e6da7b02df2aecb53b175bd112005873e344ec6306f745db51` |
| sentry verdict | SHIPPABLE |
| game overs (6 seeds x 800 frames) | 6 |

## What this is

Not a remake and not a reskin. A sincere trope was inverted into an absurd
premise, and that premise was compiled into a real mode-0 ARM7TDMI cartridge:
generated title, generated 16-colour palette, generated dialogue, flag-gated
entity links. The concept passed `concept_mutator.derivation_risk()` before a
single ROM byte was built.

## Easter egg

Dialogue slot 6 holds `TOUCH GRASS TO SAVE`. It is decoded back out of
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
