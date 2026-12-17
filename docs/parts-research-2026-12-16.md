# Tin USB headphone DAC — DigiKey Canada parts research

Checked 2026-12-16 evening (read-only; no cart/purchase). Prices CAD, MOQ 1 unless noted.
Stock/prices are a snapshot and must be rechecked before ordering.

## Headline

- **ESS ES9038Q2M / ES9039Q2M / ES9028Q2M: not listed as ICs on DigiKey Canada.**
  Per Travis's sourcing rule, the ESS design cannot be built as chosen. Pivot needed.
- **XMOS is fine:** XUF208, XU208 and XU316 all stocked. XUF316 not listed.
- **Best fallback DAC:** AKM AK4493SEQ, well stocked.
- THAT340 not listed. TPS7A47/TPS7A33 listed but 0 stock (expected early 2027).

## XMOS

| Part | DigiKey PN | Stock | CAD @1 | CAD @10 | Package |
|---|---|---:|---:|---:|---|
| XUF208-128-TQ64-C10A | 880-XUF208-128-TQ64-C10A-ND | 19 | 30.39 | 25.234 | 64-TQFP-EP 10x10 |
| XU208-128-TQ64-C10 (no flash) | 880-1103-ND | 238 | 28.98 | 24.055 | 64-TQFP |
| XU208-128-QF48-C10 | 880-1124-ND | 18 | 23.62 | 19.578 | 48-UQFN |
| XU316-1024-QF60B-C24 | 880-XU316-1024-QF60B-C24-ND | 948 | 20.94 | 17.349 | 60-QFN 7x7 |

Links:
- https://www.digikey.ca/en/products/detail/xmos/XUF208-128-TQ64-C10A/13534909
- https://www.digikey.ca/en/products/detail/xmos/XU208-128-TQ64-C10/5148718
- https://www.digikey.ca/en/products/detail/xmos/XU208-128-QF48-C10/6206218
- https://www.digikey.ca/en/products/detail/xmos/XU316-1024-QF60B-C24/16839845

Note: XUF = internal flash; XU = needs external QSPI flash. XU316 is newer, cheaper,
better stocked than XU208, but firmware/reference-design maturity for stereo UAC2
playback needs checking before choosing it over XU208.

## DACs

| Part | DigiKey PN | Stock | CAD @1 | CAD @10 | Package |
|---|---|---:|---:|---:|---|
| AKM AK4493SEQ | 974-AK4493SEQCT-ND | 3,960 | 15.63 | 12.177 | 48-LQFP 7x7 |
| TI PCM5102APW | 296-41603-5-ND | 1,223 | 11.83 | 9.108 | 20-TSSOP |

- AK4493EQ (non-S) is obsolete; AK4493SEQ is the current part.
- https://www.digikey.ca/en/products/detail/asahi-kasei-microdevices-akm/AK4493SEQ/16341796
- https://www.digikey.ca/en/products/detail/texas-instruments/PCM5102APW/3902495

## Audio oscillators

| Part | DigiKey PN | Stock | CAD @1 | Notes |
|---|---|---:|---:|---|
| NDK NSC5083D-22.5792M | 644-NSC5083D-22.5792MCT-ND | 2,146 | 3.69 | NZ2520SDA, 2.5x2.0mm, 3.3V |
| NDK NSC5083D-24.576M | 644-NSC5083D-24.576MCT-ND | 2,839 | 4.72 | NZ2520SDA, 2.5x2.0mm, 3.3V |
| Crystek CCHD-957-25-22.5792 | 744-1456-ND | 63 | 52.86 | low phase noise, 14.2x9.14mm module |
| Crystek CCHD-957-25-24.576 | 744-1457-ND | 51 | 49.87 | low phase noise, 14.2x9.14mm module |

NDK pair is the sensible default; Crystek pair costs ~$103 CAD and eats tin space.

## Low-noise LDOs

| Part | DigiKey PN | Stock | CAD @1 |
|---|---|---:|---:|
| LT3042EMSE#PBF | 505-LT3042EMSE#PBF-ND | 3,745 | 13.24 |
| LT3094EMSE#PBF | 505-LT3094EMSE#PBF-ND | 2,315 | 16.05 |
| TPS7A4700RGWR | 296-39503-1-ND | 0 (exp. 2027-02-08) | 10.83 |
| TPS7A3301RGWR | 296-39502-1-ND | 0 (exp. 2027-01-04) | 12.93 |

## Split-rail / inverting power

| Part | DigiKey PN | Stock | CAD @1 |
|---|---|---:|---:|
| TPS65133DPDR | 296-40874-1-ND | 6,959 | 4.57 |
| LM27762DSSR | 296-47331-1-ND | 24,577 | 3.93 |
| TPS60403DBVR | 296-27005-1-ND | 11,639 | 2.20 |

## Transistors

| Part | DigiKey PN | Stock | CAD @1 |
|---|---|---:|---:|
| BC847BLT1G | BC847BLT1GOSCT-ND | 731,433 | 0.21 |
| BC857BLT1G | BC857BLT1GOSCT-ND | 69,203 | 0.19 |
| MMBT3904LT1G | MMBT3904LT1GOSCT-ND | 1,925,533 | 0.22 |
| MMBT3906LT1G | MMBT3906LT1GOSCT-ND | 1,482,120 | 0.24 |
| BD13916STU (BD139-16) | BD13916STU-ND | 2,132 | 1.81 |
| BD140G | BD140GOS-ND | 3,535 | 2.66 |
| SSM2212RZ matched pair | 505-SSM2212RZ-ND | 2,664 | 19.69 |

THAT340: not listed.

## Mechanical

| Part | DigiKey PN | Stock | CAD @1 |
|---|---|---:|---:|
| GCT USB4105-GF-A USB-C receptacle | 2073-USB4105-GF-ACT-ND | 289,669 | 1.20 |
| Alps RK09712200HA dual 10k log pot | 4809-RK09712200HA-ND | 144 | 7.13 |
| Same Sky SJ-3523-SMT-TR 3.5mm jack | CP-3523SJCT-ND | 72,445 | 1.51 |

## Implications / suggestion for Travis

1. ESS is out under the DigiKey-only rule. **AK4493SEQ is the natural pivot:**
   still a serious DAC (123 dB DR class), voltage output (friendlier than ESS
   current output; discrete stage becomes filter/buffer/power amp rather than I/V),
   well stocked, CAD 15.63.
2. XMOS choice: XUF208 (internal flash, proven UAC2 reference designs, 19 in stock)
   vs XU316 (cheaper, 948 in stock, newer toolchain). Stock depth favours XU316;
   firmware maturity favours XU208. Needs a decision.
3. Rough core-parts cost (XUF208 + AK4493SEQ + NDK clocks + LT3042/LT3094 +
   TPS65133 + pot/jack/USB-C): about CAD 105 before passives, transistors,
   PCB, and shipping. DigiKey Canada: $15 CAD flat shipping, free over $100 CAD
   (as shown on site 2026-12-16).
4. Linux/PipeWire requirement: standard UAC2 descriptors, both clock families,
   hardware volume/mute declared correctly, clean suspend/resume and rate switching.
