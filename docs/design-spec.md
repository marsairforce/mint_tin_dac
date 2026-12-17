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

Firmware starting point: `xmos/sw_usb_audio` reference firmware trimmed
to stereo playback. Note: XMOS XD-SWDAC-316 is a software-DAC example
with no external DAC chip and login-gated design files — useful for
XU316 USB/power support circuitry, but it does not show the AK4493
I2S/I2C hookup.

## Analog power and gain envelope

Decided 2026-12-17: **Recom RD-0515D raw ±15 V, post-regulated to
clean ±12 V** for the discrete stage.

- RD-0515D: 5 V in, ±15 V out, 2 W, ±66 mA/rail, 19.7 × 7.1 × 10.2 mm
  SIP. Unregulated: 150 mVp-p ripple, 20–85 kHz internal frequency,
  ±5% accuracy, up to 10% load regulation — hence post-regulation.
- LT3042 (+12 V) / LT3094 (−12 V) low-noise LDOs (0.8 µVrms,
  ~74–79 dB PSRR at 1 MHz) bury the converter ripple. Reservoir
  capacitance on raw and regulated rails supplies musical peaks.
- Current budget is the constraint, not voltage: ±66 mA/rail total for
  both channels plus bias. Keep discrete-stage bias modest, set the
  output current limit with the rail budget in mind. Plenty for
  300–600 Ω headphones; low-impedance loads at high volume are
  converter-limited, not transistor-limited.
- AK4493 full-scale output is ~2 Vrms differential, so unity gain
  already gives ~125 mW into 32 Ω / ~13 mW into 300 Ω. With ±12 V
  rails a 0 dB / +6 dB gain switch (~2 / ~4 Vrms full-scale) is clean
  headroom for high-impedance cans and quiet recordings.
- DAC/clock rails remain separate low-noise LDOs from USB 5 V.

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
- Analog rails: RD-0515D raw ±15 V post-regulated to ±12 V (see
  "Analog power and gain envelope" above).
- DC-offset protection and mute during enumeration / rate changes.
- 4-layer PCB, solid ground plane, XMOS/clocks at USB end, DAC middle,
  analog amp at headphone end; steel tin as shielding. Measure the actual
  Big Sky tin before PCB outline.

## Open questions for Travis

1. Headphones (answered 2026-12-17): Bose QuietComfort wired, i.e.
   general modern consumer plug-in headphones, nothing with unusual
   impedance. Design centre is therefore low-impedance, high-sensitivity
   loads: low noise floor and good volume-pot behaviour at the bottom
   matter more than raw voltage swing; 0 dB gain is the everyday
   setting, +6 dB is headroom for quieter/harder loads.
2. Volume: analog pot only, digital/HID-reported, or both?
3. Extras: crossfeed, bass boost, line out, gain switch? (Output-only
   scope agreed; extras are proposals, not decisions.)
4. Exact tin dimensions (measure Big Sky tin interior + corner radius).
