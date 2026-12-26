<div align="center">

<img src="./assets/hero-banner.svg" alt="GraphicEQ Editor animated banner" width="100%" />

<br />

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Web_Audio_API-3B82F6?style=for-the-badge&logo=soundcharts&logoColor=white" alt="Web Audio API" />
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Chart.js" />
  <img src="https://img.shields.io/badge/Zero_Build-10B981?style=for-the-badge&logo=lightning&logoColor=white" alt="Zero Build" />
</p>

<p>
  <strong>A fast, browser-based 127-band equalizer editor for crafting custom Wavelet <code>GraphicEQ</code> profiles.</strong><br />
  No install, no backend, no tracking — open it in your browser, hear your tweaks live, and export.
</p>

<p>
  <a href="#-live-curve-preview">Preview</a> •
  <a href="#-features">Features</a> •
  <a href="#-how-it-works">Workflow</a> •
  <a href="#-how-to-use">How to Use</a> •
  <a href="#-project-structure">Structure</a> •
  <a href="#-author">Author</a>
</p>

</div>

<img src="./assets/divider.svg" alt="" width="100%" />

## 🎛 Live Curve Preview

<div align="center">
  <img src="./assets/eq-visualizer.svg" alt="Animated logarithmic frequency response curve cycling through EQ profiles" width="100%" />
  <sub><em>Shape Bass, Low Mids, Mids, High Mids, and Treble across 127 bands (20 Hz – 19,871 Hz) with instant visual feedback.</em></sub>
</div>

<img src="./assets/divider.svg" alt="" width="100%" />

## ✨ Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎚 Precision 127-Band Control</h3>
      Fine-tune every frequency from <strong>20 Hz to 19,871 Hz</strong> across a <strong>−20.0 dB to +20.0 dB</strong> range in <strong>0.1 dB</strong> increments using sliders, <code>−</code>/<code>+</code> buttons, or direct numeric input.
    </td>
    <td width="50%" valign="top">
      <h3>📈 Real-Time Logarithmic Graph</h3>
      Powered by <strong>Chart.js</strong>, the response curve updates instantaneously as you adjust any slider, giving you a clear logarithmic view of your sound signature.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎵 Built-In Audio Player</h3>
      Load local <code>.mp3</code>, <code>.wav</code>, or <code>.m4a</code> tracks and audition your EQ changes live with play/pause, stop, and interactive seek controls.
    </td>
    <td width="50%" valign="top">
      <h3>🔊 Sine Frequency Generator</h3>
      Sweep a pure sine tone from <strong>10 Hz to 20,000 Hz</strong> directly through the active EQ chain to pinpoint resonances, sibilance, or bass dips.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🌊 One-Click Smoothing &amp; Resets</h3>
      Iron out jagged transitions with the <strong>Smooth</strong> button (3-band moving average), or quickly reset individual bands, sections, or the entire curve.
    </td>
    <td width="50%" valign="top">
      <h3>📤 Wavelet Import &amp; Export</h3>
      Import existing <code>GraphicEQ: ...</code> <code>.txt</code> presets, copy the live output string in one click, or download it with a custom filename ready for Wavelet.
    </td>
  </tr>
</table>

> [!NOTE]
> Everything runs **100% locally in your browser** via the Web Audio API and `FileReader`. Your audio files and presets are never uploaded anywhere.

<img src="./assets/divider.svg" alt="" width="100%" />

## 🔄 How It Works

<div align="center">
  <img src="./assets/signal-flow.svg" alt="Signal flow diagram from audio input through 127-band EQ, live graph, text export, to Wavelet" width="100%" />
</div>

<img src="./assets/divider.svg" alt="" width="100%" />

## 🚀 How to Use

### 1. Launch the Editor
Clone the repo and open `index.html` in any modern browser — no build step required:

```bash
git clone https://github.com/dev-arun7/eq.git
cd eq
```

You can double-click `index.html`, or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

### 2. Audition Your Audio *(optional)*
- **Track Preview:** Click **Load MP3**, pick an `.mp3`, `.wav`, or `.m4a` file, and hit **Play** (▶).
- **Tone Sweep:** Use the **Frequency Generator** slider and hit **Play** (▶) to listen to a sine wave routed through your EQ.

### 3. Sculpt Your EQ Curve
- Drag any of the **127 frequency sliders** (or use `−` / numeric input / `+` for exact `0.1 dB` edits).
- Watch the **logarithmic graph** update in real time as you tune.
- Hit **Smooth** to blend sharp peaks and dips into a natural curve.
- Use the per-band reset button (`↻`), per-section **Reset**, or **Full Reset** to start over.
- Already have a preset? Click **Load File** and select any `.txt` file containing a `GraphicEQ:` line (sample presets are included in `EQs/`).

### 4. Export & Use in Wavelet
1. Enter a preset name in the header input (defaults to `Wavelet custom eq`).
2. Click **Download** to save `<name>.txt`, or click **Copy** on the **GraphicEQ Output** panel.
3. Open **Wavelet** on Android → enable **AutoEq** → import the saved `.txt` file.

<details>
<summary><strong>📄 Output Format Example (click to expand)</strong></summary>

```text
GraphicEQ: 20 9.5; 21 7.7; 22 6.6; 23 5.4; 24 5.4; 26 4.5; 27 3.4; 29 1.5; 30 0; ... ; 19871 0
```

Each entry is a `<frequency_Hz> <gain_dB>` pair separated by `; `, compatible directly with Wavelet's AutoEq importer. Ready-to-inspect examples live in [`EQs/`](./EQs).

</details>

> [!TIP]
> For smooth listening tests, make small `±1–3 dB` adjustments and click **Smooth** periodically to avoid harsh narrow spikes.

<img src="./assets/divider.svg" alt="" width="100%" />

## 📁 Project Structure

<details>
<summary><strong>View repository layout</strong></summary>

```text
eq/
├── index.html          # Main UI layout & script entry point
├── css/
│   └── styles.css      # Dark theme & responsive styling
├── js/
│   ├── eq.js           # 127-band slider generation, state & playback handlers
│   ├── mp3-eq.js       # Web Audio API 127-band filter chain & audio player
│   ├── audio.js        # Sine-wave frequency generator
│   ├── chart.js        # Chart.js logarithmic response graph
│   ├── utils.js        # File load/download, copy & smoothing helpers
│   └── undo-redo.js    # Undo/redo history module
├── EQs/                # Sample Wavelet GraphicEQ preset files (.txt)
├── assets/             # Animated SVG visuals used in this README
└── README.md
```

</details>

<img src="./assets/divider.svg" alt="" width="100%" />

## 👤 Author

**Arun Balakrishnan**

- GitHub: [@Dev-Arun7](https://github.com/dev-arun7/eq)
- LinkedIn: [linkedin.com/in/dev-arun7](https://www.linkedin.com/in/dev-arun7/)

<br />

<img src="./assets/footer-wave.svg" alt="Animated audio wave footer" width="100%" />
