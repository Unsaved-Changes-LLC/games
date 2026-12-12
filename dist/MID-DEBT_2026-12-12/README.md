# mid-debt-3-bb478b4d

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
| sha256 | `bb478b4dbb355519d78d90dba59dd325361c8c031494eeadaa9ccb5040f470ef` |
| bytes | 65536 |
| instructions/frame | 970 |
| variant seal | `7ce9e01f2d337f6ed2b33e3a178513cadd70392cfede7f0c506b2f08fe44f475` |
| sentry verdict | SHIPPABLE |
| game overs (6 seeds x 800 frames) | 6 |

## What this is

Not a remake and not a reskin. A sincere trope was inverted into an absurd
premise, and that premise was compiled into a real mode-0 ARM7TDMI cartridge:
generated title, generated 16-colour palette, generated dialogue, flag-gated
entity links. The concept passed `concept_mutator.derivation_risk()` before a
single ROM byte was built.

## Easter egg

Dialogue slot 6 holds `NO REFUNDS ON AURA`. It is decoded back out of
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
