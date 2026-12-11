<h1 align="center">DW TONE GENERATOR</h1>

<p align="center">
  <b>A signal generator for CB, 11 meter and bench work.</b><br>
  A clean tone out of the sound card, so you know exactly what went into the radio.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?logo=windows&logoColor=white" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/price-free%20%C2%B7%20donationware-2ea44f" alt="Free and donationware">
  <img src="https://img.shields.io/badge/version-1.0-8a8f98" alt="Version 1.0">
</p>

---

## What it does

Feed a radio, an interface box, a scope or an amplifier, and know what went in.

- **Steady tone**, 100 Hz to 12 kHz, with a level chip for −6 / −4 / −2 / 0 dBFS.
- **Two-tone**, 700 + 1900 Hz at matched amplitude — the standard IM test.
- **Sweep**, 100 Hz to 12 kHz, for mapping a radio's audio passband.
- **AM** at any audio rate, for checking a receiver's detector.
- **Presets**, so the bench settings you use every day are one click away.
- Output goes to the Windows default device, or one you pick in the dropdown.
  No driver, no install needed for the portable copy.

---

## What it looks like

<p align="center">
  <img src="images/board.png" alt="DW Tone Generator" width="100%">
</p>

---

## Before you trust a number

Windows has a volume slider for every output device, and it sits **after** the
app. At 70 percent, "0 dBFS" is not full scale any more — you lose about 3 dB
before the signal reaches the card. Set the slider to 100 percent, and check the
device's Enhancements tab for Loudness Equalization, before you measure anything.

A sound card has no calibrated output: it cannot promise a number of millivolts at
its jack, and no software can make it. What the app guarantees is the tone and the
level relative to full scale. The millivolts are yours to measure.

---

## Download

Go to [Releases](../../releases/latest) and take **`DW_TONE_GENERATOR_Setup_1.0.zip`**.

1. Unzip it.
2. Run the setup inside.
3. Pick your output device, pick the tone, press play.

**A note about the blue box.** Windows may say "Windows protected your PC",
because the setup is not signed with a paid certificate. Click **More info**, then
**Run anyway**.

---

## Free, and donationware

The program is free. No trial, no key, no countdown. If it earns its place on your
bench, you can send a little.

Venmo: [@Davew41](https://account.venmo.com/u/Davew41)

---

## Support

[dwhitepix.com](https://dwhitepix.com)

---

<p align="center">
  <b>BY W3VAD &amp; KC6MFX</b>
</p>
