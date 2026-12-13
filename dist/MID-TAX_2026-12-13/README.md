# mid-tax-candlelit-grind-c72a76b2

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
| sha256 | `c72a76b2927ddb1f882fdb174f4f1dbafcb23594c6da5a1cc0249a26b91752dc` |
| bytes | 65536 |
| instructions/frame | 638 |
| variant seal | `2db5ae7c6d23cd7214e2aff26b7dbcf200b4ac4bc51d176b01ffd9859f633047` |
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
