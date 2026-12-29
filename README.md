# Instavision Master Archiver & Local NVR Ecosystem

![Version](https://img.shields.io/badge/Version-3.31_Production-38bdf8?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows_PowerShell_%7C_PWA-34d399?style=flat-square)
![Target](https://img.shields.io/badge/Roadmap-v4.0_Local_NVR_%26_AI_Vision-fbbf24?style=flat-square)

A high-efficiency, local video archiving pipeline and interactive Progressive Web App (PWA) documentation system engineered to eliminate cloud subscription dependencies, automate Daylight Saving Time (DST) chapter indexing, and prepare for full hardware takeover in **v4.0**.

---

## 📁 Repository Structure

%%LMDX_PARSER_PROTECT%%```text
instavision-archiver-docs/
├── Instavision_Archiver_v3.31.ps1   # Single-pass .TS archive compiler & hybrid GPU/CPU compressor
├── index.html                       # Self-contained interactive System Design PWA & Speed Estimator
└── README.md                        # System architecture documentation & v4.0 upgrade blueprint
%%LMDX_PARSER_PROTECT%%```

---

## 🏗️ Current Architecture (v3.31)

### 1. Pipeline Data Flow
%%LMDX_PARSER_PROTECT%%```text
[Camera UTC Folders (.YYYY_MM_DD/HH)]
       │
       ├──► [Pre-Flight Smart Disk Space Guard] ──► (Pauses if Free Space < Peak + 0.5 GB)
       │
       ▼
[In-Memory Manifest Indexer + Auto-DST Engine]
  • Parses #EXTINF durations directly from .m3u8 playlists (0 ffprobe overhead)
  • Converts UTC folder timestamps to Central Time (CDT UTC-5 / CST UTC-6)
  • Outputs concat_list.txt & ffmetadata.txt
       │
       ▼
[Phase 1: Single-Pass Direct .TS Stream Copy]
  • Runs `ffmpeg -f concat -c copy` in ONE sequential O(N) disk write
  • Zero intermediate hourly .mkv files (0 MB temp video scratch)
       │
       ├──► (Mode 2: Lossless Copy Only) ──► [Final Master Archive .MKV]
       │
       ▼ (Mode 1 & 3: Hybrid Compression)
[Phase 2: Hardware GPU HEVC + Adaptive CPU Bridge]
  • Encodes via NVIDIA NVENC / AMD AMF / Intel QuickSync (CQ/QP 33, -bf 0)
  • 15-tick stall watchdog detects corrupted frames or driver freezes
  • Deploys 60s libx265 CRF 32 CPU bridge over stream anomalies & resumes GPU
  • Append-AndPruneSegment() glues chunks & deletes raw master early
       │
       ▼
[Phase 3: Metadata Injection & Disk Telemetry Report]
  • Injects searchable CDT/CST hourly chapters
  • Outputs Source GB, Final GB (% saved), Peak Scratch GB, and Net Disk Consumed
%%LMDX_PARSER_PROTECT%%```

### 2. Version Evolution Matrix

| Feature / Subsystem | v3.27 (Legacy) | v3.30 (Rolling Append) | v3.31 (Current Production) |
| :--- | :--- | :--- | :--- |
| **Phase 1 Disk I/O** | 2x full copy (Hourly MKVs + Concat) | $O(N^2)$ repeated master rewrites | **1x single sequential pass ($O(N)$)** |
| **Temp Scratch Space** | 24 hourly `.mkv` files (~100% overhead) | 1 rolling `.mkv` (~100% overhead) | **0 temp video files (0 MB scratch)** |
| **Timezone & DST** | Static `-5` hours (off in winter) | Auto Central Time (`CDT`/`CST`) | **Auto Central Time (`CDT`/`CST`)** |
| **Chapter Indexing** | `ffprobe` on every hourly `.mkv` | `ffprobe` on every hourly `.mkv` | **Instant in-memory `.m3u8` parsing** |
| **Disk Space Safety** | None (fails mid-run if full) | Interactive pause & re-check | **Interactive pause + tighter threshold** |

---

## 🚀 Quick Start & Usage

### Running the Archiver Script (`v3.31`)
Execute from **Command Prompt (CMD)** or **PowerShell**:
%%LMDX_PARSER_PROTECT%%```cmd
powershell.exe -NoExit -ExecutionPolicy Bypass -File "Instavision_Archiver_v3.31.ps1"
%%LMDX_PARSER_PROTECT%%```

* **Mode 1 (`RUNNING ALL`):** Single-pass lossless stitch + hybrid GPU/CPU HEVC compression (~65% file size reduction) + automatic raw master purge.
* **Mode 2 (`Running copy`):** Single-pass lossless stream copy (`-c copy`) with searchable `CDT`/`CST` chapters. Purely disk-I/O bound (~15–25s per 24h day on NVMe SSD).
* **Mode 3 (`Running conversion`):** Compresses an existing `_temp_raw_master.mkv` timeline.

### Installing the Interactive System Design PWA
1. Host `index.html` over **HTTPS** (e.g., GitHub Pages via **Settings → Pages → Branch: `main`**).
2. Open `https://<username>.github.io/instavision-archiver-docs/` on your mobile browser:
   * **Android (Chrome/Edge):** Tap **Install Mobile App** in the header (or **⋮ → Install app**).
   * **iOS (Safari):** Tap **Share → Add to Home Screen**.

---

## 🛠️ Roadmap: Version 4.0 (Full Local Control & AI Vision)

The primary objective for **v4.0** is bypassing the locked, white-label outbound TLS 1.3 vendor cloud ecosystem to achieve 100% local hardware ownership, real-time RTSP streaming, and self-hosted machine-learning object detection.

### Milestone 1: Hardware Teardown & Bootloader Access
- [ ] **PCB & SoC Identification:** Open camera housing to document main SoC markings (e.g., Ingenic T31/T40, Anyka AK3918, SigmaStar SSC337/338, HiSilicon/Goke), image sensor model, and SPI NOR/NAND flash chip.
- [ ] **UART Serial Console:** Solder/probe `TX`, `RX`, and `GND` pads using a **3.3V USB-to-TTL adapter** (`115200` baud) to capture U-Boot and kernel boot logs.
- [ ] **Full SPI Flash Backup:** Interrupt U-Boot at power-on (or use a **CH341A** SOIC8 programmer clip) to dump a bit-for-bit backup of all MTD partitions (`boot`, `kernel`, `rootfs`, `config`, `factory`).

### Milestone 2: Firmware Reverse Engineering & Open-Source OS
- [ ] **Binary Analysis:** Extract stock `.bin` / flash dump using `binwalk -e` to inspect `/etc/init.d/rcS`, sensor `.ko` drivers, and Wi-Fi modules.
- [ ] **Open-Source Firmware Migration:** Evaluate compatibility with **Thingino** or **OpenIPC** for the identified SoC/sensor pair to enable root SSH, local WebUI, and native RTSP/WebRTC streaming without outbound vendor cloud calls.

### Milestone 3: Local Stream Broker & AI Microservices
- [ ] **MediaMTX / go2rtc Ingestion:** Route local camera RTSP streams into **MediaMTX** to serve zero-latency WebRTC/RTSP/HLS feeds across the LAN and to the v4.0 mobile PWA dashboard.
- [ ] **Local Computer Vision Pipeline:** Deploy Dockerized **Frigate NVR** or a custom Python **YOLOv8 / OpenCV** inference microservice on local GPU/CPU hardware to detect **persons, packages, and animals** with local SQLite event logging and webhook alerts—eliminating all recurring SaaS fees.
- [ ] **Optional Native Wrapper (Capacitor / Tauri):** Wrap the PWA frontend only if direct low-level hardware access (BLE provisioning, raw UDP subnet discovery, or USB serial flashing) is required for open-source community distribution.
