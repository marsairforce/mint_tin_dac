# Mint Tin DAC

A USB-C powered, output-only USB audio headphone DAC in a mint tin
(Big Sky Mints / Altoids-sized), designed to work with Linux and PipeWire
as a standard USB Audio Class 2 playback device.

## Architecture

USB-C (data + 5 V power)
→ XMOS XU316 (UAC2, asynchronous, stereo playback, DFU)
→ I2S + I2C
→ AKM AK4493SEQ DAC (differential voltage output)
→ discrete differential-to-single-ended + reconstruction filtering
→ volume control (TBD)
→ stereo discrete power op-amps, bipolar class AB output
→ 3.5 mm headphone jack

Starting points: XMOS SWDAC-316 example design and the `sw_usb_audio`
reference firmware, trimmed to stereo playback.

## Status

Design phase. Decisions so far (2026-12-17):

- Full XMOS route over simpler USB receiver chips.
- XU316 rather than XU208 (current XMOS reference designs).
- AK4493SEQ rather than ESS ES9038Q2M (ESS not listed at DigiKey Canada;
  all parts must be buyable from DigiKey Canada or another reputable
  Canadian distributor).
- Discrete analog stage is the point of the project, not an afterthought.

## Layout of this repo

- `docs/design-spec.md` — requirements, architecture, open questions
- `docs/parts-research-2026-12-16.md` — DigiKey Canada availability snapshot
- `hardware/` — KiCad design (to come)
- `firmware/` — XMOS firmware (to come)

## Licence

TBD.
