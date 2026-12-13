# grind-candlelit-grind-ed5f594e

**LOST GBA PROTOTYPE** - a machine-generated
cartridge from the LULZ-GENESIS MemeSynthesizer, certified by the LULZ-SENTRY
pipeline and committed by `investarch/meme_deploy.py`. No human touched the
offsets or the tests.

| field | value |
| --- | --- |
| sincere trope | magic_sword |
| mutation | beta-tested prototype |
| premise | The legendary weapon is an unreleased build. It lags, duplicates damage on a desync and occasionally shows a server error mid-swing. |
| market trigger | Magic Sword |
| mechanic spec | magic_sword |
| mechanism | mode-0 tile map + OBJ layer + flag-gated entity links |
| sha256 | `ed5f594ecfc70b0d3be61d1e18049365e46cad426c2eb683be922eb138e26d9e` |
| bytes | 65536 |
| instructions/frame | 638 |
| variant seal | `135607bb7a5c6c4e50d944358d8155128a8213912e46fdece3991e6268f1a964` |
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
