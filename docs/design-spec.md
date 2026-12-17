# Mint-tin USB headphone DAC — design spec v0

Decided 2026-12-17: **XMOS XU316 + AKM AK4493SEQ + discrete class AB stage.**
ESS ES9038Q2M dropped: not listed at DigiKey Canada; Travis chose not to
source it via Mouser. Parts snapshot: `digikey-research-2026-12-16.md`
(recheck stock/prices before ordering).

## Purpose

Purpose-built USB-C audio **output only** device in a Big Sky Mints tin
(Altoids-sized). Must work with Linux/PipeWire as a bog-standard USB Audio
Class 2 playback device. Not an interface replacement (MOTU M2 covers
serious work); must beat / be less flaky than the UMC22 + Turtles-amp chain
and the old NuSound DAC.

## Architecture

USB-C (data + 5 V power)
→ XMOS XU316-1024-QF60B (UAC2, asynchronous, stereo playback, DFU)
→ I2S + I2C control
→ AKM AK4493SEQ (differential voltage output)
→ discrete differential-to-single-ended + reconstruction filtering
→ volume control (TBD: analog pot / digital / both)
→ stereo discrete power op-amps, bipolar class AB output
→ 3.5 mm headphone jack

Reference starting point: XMOS SWDAC-316 example design (QF60 USB
headphone amplifier, full design files) and sw_usb_audio reference
firmware trimmed to stereo playback.

## Key requirements

- Linux `snd-usb-audio` + PipeWire: standard UAC2 descriptors, no
  proprietary driver, hardware volume/mute declared correctly so PipeWire
  mixer and any physical knob do not fight.
- Both sample-rate families: 22.5792 MHz + 24.576 MHz oscillators
  (NDK NZ2520SDA parts stocked at DigiKey Canada).
- Clean suspend/resume and sample-rate switching: no pops/clicks/thumps,
  device must not vanish.
- DFU firmware update without opening the tin.
- Sensible USB product string (e.g. "Mint Tin DAC").
- Split-rail quiet supply for discrete amp from USB 5 V (TPS65133 /
  LM27762 candidates, both stocked); LT3042/LT3094 low-noise LDOs for
  DAC/clock rails. Rail voltage TBD with headphone load.
- DC-offset protection and mute during enumeration / rate changes.
- 4-layer PCB, solid ground plane, XMOS/clocks at USB end, DAC middle,
  analog amp at headphone end; steel tin as shielding. Measure the actual
  Big Sky tin before PCB outline.

## Open questions for Travis

1. Which headphones will it mostly drive? (impedance + sensitivity set
   gain, rail voltage, output current)
2. Volume: analog pot only, digital/HID-reported, or both?
3. Extras: crossfeed, bass boost, line out, gain switch? (Output-only
   scope agreed; extras are proposals, not decisions.)
4. Exact tin dimensions (measure Big Sky tin interior + corner radius).
