# mid-2-4b60fe52

**LOST GBA PROTOTYPE** - a machine-generated
cartridge from the LULZ-GENESIS MemeSynthesizer, certified by the LULZ-SENTRY
pipeline and committed by `investarch/meme_deploy.py`. No human touched the
offsets or the tests.

| field | value |
| --- | --- |
| sincere trope | prophecy |
| mutation | corporate memo |
| premise | The ancient prophecy arrives as a badly formatted internal email with a misaligned table and a reply-all chain nobody can leave. |
| market trigger | Prophecy |
| mechanic spec | prophecy |
| mechanism | mode-0 tile map + OBJ layer + flag-gated entity links |
| sha256 | `4b60fe52196663d588ce646712e80dda7bec3762449b3eec76a4dda8f33312dc` |
| bytes | 65536 |
| instructions/frame | 970 |
| variant seal | `b826ef1112b28f42a94c887ed4aa2e17193d83a63023b2e5a61175e4376c628f` |
| sentry verdict | SHIPPABLE |
| game overs (6 seeds x 800 frames) | 6 |

## What this is

Not a remake and not a reskin. A sincere trope was inverted into an absurd
premise, and that premise was compiled into a real mode-0 ARM7TDMI cartridge:
generated title, generated 16-colour palette, generated dialogue, flag-gated
entity links. The concept passed `concept_mutator.derivation_risk()` before a
single ROM byte was built.

## Easter egg

Dialogue slot 6 holds `RENT FREE IN ROM`. It is decoded back out of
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
