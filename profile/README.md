<p align="center">
  <a href="https://matari-audio.com"><img src="./matari-header.png" alt="Matari Audio — Native Rust DSP plugins" width="100%"></a>
</p>

<p align="center">
  <strong>Native 64-bit Rust DSP audio plugins for macOS, Windows, and Linux.</strong><br>
  <strong>CLAP · VST3 · AUv2</strong> — offline <code>.dgmlic</code> licensing, zero iLok, no background DRM daemons.
</p>

<p align="center">
  <a href="https://matari-audio.com"><img src="https://img.shields.io/badge/matari--audio.com-Plugins-5681ff?style=flat-square&colorA=1b1b1b" alt="Website"></a>
  <a href="https://discord.gg/7hpCbGasQa"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv10%2Finvites%2F7hpCbGasQa%3Fwith_counts%3Dtrue&query=%24.approximate_presence_count&label=Discord&suffix=%20online&style=flat-square&colorA=1b1b1b&colorB=5681ff&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://www.youtube.com/@MatariAudio"><img src="https://img.shields.io/badge/YouTube-@MatariAudio-252525?style=flat-square&colorA=1b1b1b&logo=youtube&logoColor=white" alt="YouTube"></a>
  <a href="https://x.com/MatariAudio"><img src="https://img.shields.io/badge/X-@MatariAudio-252525?style=flat-square&colorA=1b1b1b&logo=x&logoColor=white" alt="X @MatariAudio"></a>
  <a href="https://www.kvraudio.com/developer/matari-audio"><img src="https://img.shields.io/badge/KVR_Audio-Matari_Audio-252525?style=flat-square&colorA=1b1b1b" alt="KVR Audio Developer"></a>
</p>

> **Holiday gift — [KORRELATE 1.0.1](https://matari-audio.com/korrelate) is FREE through January 9, 2027** (`$39` launch price Jan 10–24 · `$59` regular after). *Spectrally correct your mix.*

### Plugins

<table>
<tr>
<td width="50%" valign="top">
<a href="https://matari-audio.com/buffr"><img src="./assets/buffr.webp" alt="BUFFR retrospective audio and MIDI recorder" width="100%"></a><br>
<strong><a href="https://matari-audio.com/buffr">BUFFR</a></strong> (<code>$69</code> perpetual · 28-day free trial) — Always-on retrospective recorder for DAW audio (16 ch), MIDI/MPE, and System Audio (up to 2 hours rolling history, Spectral Grab, Center Align, Ride). AUv2 · VST3 · CLAP · standalone.
</td>
<td width="50%" valign="top">
<a href="https://matari-audio.com/korrelate"><img src="./assets/korrelate.webp" alt="KORRELATE spectral stereo correlation meter and corrector" width="100%"></a><br>
<strong><a href="https://matari-audio.com/korrelate">KORRELATE</a></strong> (<code>v1.0.1</code> · <strong>FREE through Jan 9, 2027</strong> · <code>$39</code> launch Jan 10–24 · <code>$59</code> regular) — <em>Spectrally correct your mix.</em> <code>+1/0/-1</code> spectral stereo correlation meter &amp; corrector with Channels view, 0 ms Align, and 4 phase modes (Dynamic, Hybrid, Linear, FFT). AUv2 · VST3 · CLAP.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://matari-audio.com/relay"><img src="./assets/relay.webp" alt="RELAY peer-to-peer DAW audio streaming plugin" width="100%"></a><br>
<strong><a href="https://matari-audio.com/relay">RELAY</a></strong> (<code>v0.8.1</code> · Free · <a href="https://github.com/Matari-Audio/relay">MPL-2.0 Open Source</a> · no account) — Direct encrypted peer-to-peer WebRTC DAW streaming (up to 16 peers, no TURN relay by default): lossless PCM on LAN, adaptive Opus up to 510 kbps online, browser listening &amp; talkback, and local OBS loopback. AUv2 · VST3 · CLAP.
</td>
<td width="50%" valign="top">
<a href="https://matari-audio.com/korrekt"><img src="./assets/korrekt.webp" alt="KORREKT spectral phase rotation and multi-track alignment plugin" width="100%"></a><br>
<strong><a href="https://matari-audio.com/korrekt">KORREKT</a></strong> (<code>v0.26.0</code> · Free forever · no account) — Broadband &amp; 16-band ERB spectral phase rotation and <strong>Multi-track Align</strong> (automatic delay, polarity &amp; phase alignment across tracks; 0 ms IIR + linear-phase FIR). AUv2 · VST3 · CLAP.
</td>
</tr>
</table>

### Open Source Stack

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Matari-Audio/MORF"><img src="./assets/morf.webp" alt="MORF GPU UI engine" width="100%"></a><br>
<strong><a href="https://github.com/Matari-Audio/MORF">MORF</a></strong> — Native Vulkan, Metal &amp; Direct3D 11 GPU interface engine and component kits for Rust plugins.
</td>
<td width="50%" valign="top">
<a href="https://github.com/Matari-Audio/moose"><img src="./assets/moose.webp" alt="moose Rust audio plugin framework" width="100%"></a><br>
<strong><a href="https://github.com/Matari-Audio/moose">moose</a></strong> — Rust audio plugin SDK: CLAP, VST3, AU, AAX, and standalone from one codebase.
</td>
</tr>
</table>

Also open source: **[RELAY](https://github.com/Matari-Audio/relay)** (peer-to-peer DAW audio streaming, MPL-2.0) · **[matari-audio-drag-and-drop](https://github.com/Matari-Audio/matari-audio-drag-and-drop)** (cross-platform outbound file drag for Rust plugin editors) · **[PEST](https://github.com/Matari-Audio/PEST)** (plugin end-to-end stress tester for CLAP &amp; VST3).

---

<p align="center">
  <a href="https://matari-audio.com">Website</a> ·
  <a href="https://discord.gg/7hpCbGasQa">Discord</a> ·
  <a href="https://www.youtube.com/@MatariAudio">YouTube</a> ·
  <a href="https://x.com/MatariAudio">X</a> ·
  <a href="https://www.kvraudio.com/developer/matari-audio">KVR Audio</a> ·
  <a href="https://matari-audio.com/support">Support</a> (<code>support@matari-audio.com</code>)
</p>
