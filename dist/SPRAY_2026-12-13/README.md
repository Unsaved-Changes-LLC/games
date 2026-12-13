# spray-spray-and-pray-4871ad74

**DEVELOPER CUT** - a machine-generated
cartridge from the LULZ-GENESIS MemeSynthesizer, certified by the LULZ-SENTRY
pipeline and committed by `investarch/meme_deploy.py`. No human touched the
offsets or the tests.

| field | value |
| --- | --- |
| sincere trope | evil_emperor |
| mutation | the micromanager |
| premise | The antagonist does not conquer. They audit. They win by requesting documentation of your inventory and disputing your workflow. |
| market trigger | Evil Emperor |
| mechanic spec | evil_emperor |
| mechanism | mode-0 tile map + OBJ layer + flag-gated entity links |
| sha256 | `4871ad74aec462fa4543cb3686d51da2ae9f107de064813c1ebca31a567c77cb` |
| bytes | 65536 |
| instructions/frame | 638 |
| variant seal | `d4556207312640439cffa5b802c47d43e060a49bd010021cfc56a6ebd636fa7a` |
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
