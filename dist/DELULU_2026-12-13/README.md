# delulu-clocked-out-f1edd2bc

**LANDFILL RECOVERY** - a machine-generated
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
| sha256 | `f1edd2bc172734470cd3846231888f53c7e3f3e0db607b5631606356f3881d10` |
| bytes | 65536 |
| instructions/frame | 638 |
| variant seal | `af4ed713d3b2db71c16e64c35a1b14e4d8cd146dd9c8113934f88e83c747c5a5` |
| sentry verdict | SHIPPABLE |
| game overs (6 seeds x 800 frames) | 6 |

## What this is

Not a remake and not a reskin. A sincere trope was inverted into an absurd
premise, and that premise was compiled into a real mode-0 ARM7TDMI cartridge:
generated title, generated 16-colour palette, generated dialogue, flag-gated
entity links. The concept passed `concept_mutator.derivation_risk()` before a
single ROM byte was built.

## Easter egg

Dialogue slot 6 holds `IT WAS ALL A DREAM`. It is decoded back out of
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
