# valley-debt-valley-2d2f1bee

**LOST GBA PROTOTYPE** - a machine-generated
cartridge from the LULZ-GENESIS MemeSynthesizer, certified by the LULZ-SENTRY
pipeline and committed by `investarch/meme_deploy.py`. No human touched the
offsets or the tests.

| field | value |
| --- | --- |
| sincere trope | chosen_one |
| mutation | the reluctant/negotiated one |
| premise | The protagonist is contractually obligated but would rather subcontract the prophecy to a cheaper vendor and keep the margin. |
| market trigger | Chosen One |
| mechanic spec | chosen_one |
| mechanism | mode-0 tile map + OBJ layer + flag-gated entity links |
| sha256 | `2d2f1beeaaa5ce090b99e19f928f96fa5ca7338e4866caf2a787c8208380b633` |
| bytes | 65536 |
| instructions/frame | 638 |
| variant seal | `8f47a74ccd90ea160a9e7ecf4ab968b93507dcda36215d7ba3010422a6f509e4` |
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
