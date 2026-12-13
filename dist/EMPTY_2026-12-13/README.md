# empty-empty-void-38960c26

**DEVELOPER CUT** - a machine-generated
cartridge from the LULZ-GENESIS MemeSynthesizer, certified by the LULZ-SENTRY
pipeline and committed by `investarch/meme_deploy.py`. No human touched the
offsets or the tests.

| field | value |
| --- | --- |
| sincere trope | dark_lord_army |
| mutation | onboarding pipeline |
| premise | The legions are new hires in week one. They are not evil, they are unbadged, and they will ask you where the wiki is. |
| market trigger | Dark Lord Army |
| mechanic spec | dark_lord_army |
| mechanism | mode-0 tile map + OBJ layer + flag-gated entity links |
| sha256 | `38960c26f27eedeb23d306ef092aee946f3cd0050e5563d47cc5d906e7c484c6` |
| bytes | 65536 |
| instructions/frame | 638 |
| variant seal | `6ff751bc4612e8afd40ec85efabcb39b1caab88029baf7795fbb7d0510b754f8` |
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
