<h1 align="center">Goodhertz Tone Control - Tilt EQ and Tone Shaping Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-e11d48?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Goodhertz Tone Control - tilt filter, mid/side balance, output trim, VST3 plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="Goodhertz Tone Control on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Open the Setup Guide</h2>

<p align="center">
  <a href="https://ifeanyinowak.github.io/goodhertz-tone-control/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Goodhertz Tone Control

Goodhertz Tone Control is an EQ and tone shaping plugin by Goodhertz for Windows desktop DAWs. It combines tilt filters, mid/side tone balance, and output trim in a single mixing and mastering tool for shaping overall balance.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU / Network | Any display adapter | Discrete GPU, no network needed |
| Storage | 200 MB free | 500 MB free |
| Plugin format | VST3 host | VST3 host with sidechain support |

## Recipes

### Recipe 1: Tilt the overall balance of a full mix

Rebalance brightness against weight with a single tilt move.

1. Insert Tone Control on the master bus as a VST3 plugin in your DAW.
2. Set the Tilt control to the center detent and play the loudest section.
3. Nudge Tilt toward the bright side until highs open up without harshness.
4. Compensate the level change with the Output Trim knob.

**Gotcha:** Tilt shifts both ends at once, so a small move goes a long way. Start under 1 dB.

### Recipe 2: Balance mids against sides with mid/side tone

Shape the stereo center and edges independently without a separate plugin.

1. Open the Mid/Side section of Tone Control.
2. Lower the Side tone slightly to tighten the stereo image.
3. Raise the Mid tone to bring vocals and kick forward.
4. A/B against bypass using the plugin's compare control.

**Gotcha:** Heavy side reduction can make reverb tails collapse. Check mono compatibility afterward.

### Recipe 3: Trim output level to match bypass

Keep gain-matched comparisons so loudness does not fool your ears.

1. Bypass Tone Control and note the perceived level.
2. Engage the plugin and adjust Output Trim until levels match.
3. Toggle bypass repeatedly on a looped section.
4. Fine-tune Trim in 0.1 dB steps before printing.

**Gotcha:** Tilt and mid/side moves change perceived loudness even at unity gain. Always re-trim after edits.

### Recipe 4: Save a tone shaping preset for a mix bus

Store your go-to master tone curve for reuse across sessions.

1. Dial in your tilt and mid/side settings on the master.
2. Click the preset menu in the plugin header.
3. Choose Save As and name the preset, for example Mixbus Warm.
4. Reload it in a new session from the same preset menu.

**Gotcha:** Presets store Trim as well. Reset Trim to 0 dB before recalling one on a new project.

### Recipe 5: Print a tone-shaped stem through Tone Control

Apply the curve destructively to a rendered stem.

1. Set Tone Control on the stem track with your desired tilt and balance.
2. Bounce or export the stem through the plugin in your DAW.
3. Disable the plugin on the track after the render completes.
4. Import the printed file and compare it to the original.

**Gotcha:** Plugin latency must be compensated by the host. Confirm offline bounce includes delay compensation.

### Recipe 6: Automate tilt across a song section

Ride the tilt control to open up a chorus or close down a verse.

1. Enable automation for the Tilt parameter in your DAW.
2. Write a flat line through the verse.
3. Draw a gentle rise into the chorus over two bars.
4. Smooth the curve to avoid zipper noise on playback.

**Gotcha:** Coarse automation steps on Tilt can click. Use the host's smoothing or thinner curve points.

## FAQ
​
### Does Tone Control run as VST3 on Windows?

Yes. Tone Control installs as a 64-bit VST3 plugin and appears in any VST3-compatible Windows DAW after a plugin rescan.
​
### Can I use Tone Control on individual tracks, not just the master?

Yes. Insert it on any track or bus. It is commonly used on vocals, drum buses, and the master, with Trim to keep levels honest.

### What does the mid/side section actually adjust?

It sets independent tone balance for the mono center (Mid) and the stereo edges (Side), letting you brighten or darken each part separately.

### Does Tone Control add latency?

It reports its latency to the host, which compensates automatically. Offline renders depend on your DAW honoring delay compensation.
​
## Notes

Goodhertz Tone Control is a commercial plugin by Goodhertz. Windows and VST3 are trademarks of their respective owners. Feature sets and system behavior may change between plugin versions, so check the vendor documentation for the release you install.

<!-- m:c097d30a0c -->
