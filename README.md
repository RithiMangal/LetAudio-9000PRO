# Let Audio (LA-9000 PRO)

[![Linux](https://img.shields.io/badge/platform-Linux-blue?style=for-the-badge&logo=linux)
[![Rust](https://img.shields.io/badge/rust-1.80%2B-orange.svg)](https://www.rust-lang.org/)
[![egui](https://img.shields.io/badge/egui-0.32-blue.svg)](https://github.com/emilk/egui)
[![Rodio](https://img.shields.io/badge/audio-rodio%20%2F%20symphonia-green.svg)](https://github.com/RustAudio/rodio)
[![AppImage](https://img.shields.io/badge/appimage-%3C6.5MB-purple.svg)](https://appimage.org/)
[![License](https://img.shields.io/badge/license-GPL--3.0-green?style=for-the-badge)

• Strategic Recommendation: Frames Lubuntu as the primary native development environment for guaranteed stability.
• Technical Breakdown: Bullet points highlighting the streamlined configuration, low resource footprint, and its ability to revive older hardware with zero lag.
• Veteran Insight: Concludes with an engaging nod to the fun of managing multiple Linux environments.

**Let Audio (`LA-9000 PRO`)** is a high-performance desktop music player engineered from the ground up in Rust. Designed with an immersive retro-futuristic metallic "hi-fi rack" skin, precision analog-style VU meters, 64-band spectrum analyzer, and a zero-latency hardware DSP pipeline, it delivers uncompromising bit-perfect audio reproduction with modern reliability.

---

## Architecture & Tech Stack

Built for maximum efficiency, zero garbage collection pauses, and absolute thread safety:
- **GUI Engine:** [eframe / egui 0.32](https://github.com/emilk/egui) (immediate-mode rendering, forced 1:1 pixel crispness).
- **Audio Decoding & Playback:** [rodio 0.21](https://github.com/RustAudio/rodio) powered by [Symphonia](https://github.com/pdeljanov/Symphonia) (decodes MP3, FLAC, AAC, OGG/Vorbis, WAV, M4A, etc.).
- **Metadata & Tagging:** [lofty 0.22](https://github.com/Serial-ATA/lofty-rs) for robust ID3/Vorbis/MP4 tag reading/writing and lossless conversions.
- **Persistence:** Serde-powered JSON configuration compatible with original state structures (`~/.config/let-audio/config.json`).

---

## Core Features

### 🎛️ Immersive Metallic Hi-Fi Skin & Typography
- **Procedural Metallic Shaders:** Custom gradient faceplates, 3D bezel dials, and metallic tactile buttons.
- **Luminous Neon Typography:** Glowing red master title (`LET AUDIO`) paired with a vibrant green serif subtitle (*"Let Us Sing And Dance Together"*).
- **Precision Meters:** RMS Left/Right level meters and needle VU meters that cleanly decay to zero on stop/pause.
- **Balance Control:** Dedicated Left (◀ L) / Center (C) / Right (▶ R) quick chips and fine adjustment slider.

### 🔊 Professional DSP Signal Chain
- **10-Band Biquad Equalizer:** Includes 30 professional presets (Rock, Pop, Classical, Hip-Hop, Electronic, Acoustic, etc.).
- **X-Bass:** Low-shelf filter @ 120 Hz (0 to +12 dB).
- **X-Treble:** High-shelf filter @ 9 kHz (0 to +12 dB).
- **X-Wide:** Mid/Side stereo spatial widener.
- **Schroeder Reverb:** Room, Hall, and Stadium impulse simulation with adjustable wet mix.
- **AGC & Gapless:** Automatic Gain Control and pre-enqueued gapless playback.
- **Crossfade Engine:** Dual-sink overlapping crossfade with seamless track handoff.

### 📚 Library & Playlist Management
- Multi-tab library browser: Songs, Artists, Albums, Genres, Folders, ❤️ Favorites, and Recent.
- Instant search bar and sorting.
- A-B loop section repeat, repeat modes (Off, All, One, Shuffle), sleep timer, and drag-and-drop support.
- Built-in metadata editor and format converter (to MP3, FLAC, OGG, WAV).

---

## Installation & Usage

### Option 1: AppImage (Recommended)
Download the standalone AppImage (~6.5 MB):
```bash
chmod +x LetAudio-x86_64.AppImage
./LetAudio-x86_64.AppImage
```

### Option 2: Build from Source
Ensure Rust (1.80+) and ALSA development libraries (`libasound2-dev` on Debian/Ubuntu) are installed:
```bash
git clone https://github.com/RithiMangal/let-audio.git
cd let-audio
cargo build --release --offline
./target/release/let-audio
```

---

## Project Structure

| Module | Purpose |
| :--- | :--- |
| `src/main.rs` | Application state machine, playback bookkeeping, and immediate-mode egui UI |
| `src/audio.rs` | Rodio playback engine, custom DSP filter chain (`Source`), FFT spectrum analysis |
| `src/config.rs` | Persistent settings, EQ preset catalog, configuration migration |
| `src/tags.rs` | Metadata parsing (`lofty`), tag serialization, and ffmpeg format transcoding |
| `src/theme.rs` | Custom shaders, metallic panel faces, neon glow text rendering, and custom widgets |

---

## Contact & Author

Maintained by **Rithi Mangal**  
🔗 [GitHub Repositories](https://github.com/RithiMangal?tab=repositories)
