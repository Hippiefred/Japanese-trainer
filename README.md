# Modal COBALT8 / COBALT8M Web MIDI Editor (5-Pin DIN)

A lightweight, single-file browser-based MIDI controller and sound design editor for the **Modal COBALT8** and **COBALT8M** synthesizers. Built with the Web MIDI API, it allows real-time parameter editing over a standard **5-pin MIDI DIN** connection without needing to install official desktop software.


## Demo

- https://youtu.be/5uFwRjXqOA4

## Features
- **Zero-Install Single-File App:** Runs directly in the browser (`index.html`) with no build tools or external dependencies.
- **5-Pin MIDI DIN Workflow:** Designed to communicate through any class-compliant USB-to-MIDI DIN interface.
- **Comprehensive CC Control:** Covers Oscillators, Algorithms, Filter, Envelopes (FEG/AEG/MEG), LFOs 1–3, FX, Arpeggiator/Sequencer controls, and the 8-slot Modulation Matrix.
- **Secondary & Shift Parameters:** Direct access to CC-mapped Shift functions (LFO MIDI Sync/Modes, Delay Sync, Filter/EG types, Seq/Arp toggles).

## Requirements & Browser Compatibility
- **Hardware:**
  - Modal COBALT8 or COBALT8M
  - Class-compliant USB-to-5-Pin-DIN MIDI interface (or audio interface with 5-pin MIDI ports)
  - Standard 5-pin MIDI DIN cable
- **Supported Browsers:**
  - **Desktop (Windows, macOS, Linux, ChromeOS):** Google Chrome, Microsoft Edge, Brave, Opera
  - **Mobile:** Chrome on Android (via USB OTG adapter)
  - *Note: iOS and iPadOS browsers do not natively support the Web MIDI API.*

## Setup & Usage

### 1. Host or Serve Over HTTPS / Localhost
Browsers block the Web MIDI API if you open `index.html` directly as a local file (`file://`). Use one of the following methods:
- **GitHub Pages (Recommended):**
  1. Go to your repository's **Settings → Pages**.
  2. Under **Build and deployment**, select the `main` branch and click **Save**.
  3. Open the generated `https://<your-username>.github.io/<repo-name>/` URL in Chrome.
- **Local Development Server:**
  Run a quick local server in the project folder (e.g., `python3 -m http.server 8000` or VS Code Live Server) and open `http://localhost:8000`.

### 2. Hardware & Synth Configuration
1. Connect your USB-to-MIDI interface's **MIDI Out** to the COBALT8M's **MIDI In** (5-pin DIN).
2. On the COBALT8M, verify your MIDI settings under **Settings → MIDI**:
   - **Channel:** Match the channel selected in the web app (or enable **Omni**).
   - **DIN In:** Ensure CC messages are not filtered out.
3. Open the web app, allow **MIDI devices** when prompted by Chrome, and select your MIDI interface from the output dropdown.

## Firmware Updates Note
This editor uses standard MIDI CC messages for sound design and performance control. **Firmware updates** for the COBALT8/8M still require a direct USB connection and the official **MODALapp**.

## License
MIT License — feel free to fork, modify, and adapt for your own studio setup.
