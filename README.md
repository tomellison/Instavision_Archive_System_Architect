# Instavision Master Archiver & Local NVR Ecosystem

**Version:** 3.31 Production | **Platform:** Windows PowerShell + PWA | **Target:** v4.0 Local NVR & AI Vision

A high-efficiency, local video archiving pipeline and interactive Progressive Web App (PWA) documentation system engineered to eliminate cloud subscription dependencies, automate Daylight Saving Time (DST) chapter indexing, and prepare for full hardware takeover in **v4.0**.

---# Instavision Master Archiver & Local NVR Ecosystem

**Version:** 3.31 Production | **Platform:** Windows PowerShell + PWA | **Target:** v4.0 Local NVR & AI Vision

A high-efficiency, local video archiving pipeline and interactive Progressive Web App (PWA) documentation system engineered to eliminate cloud subscription dependencies, automate Daylight Saving Time (DST) chapter indexing, and prepare for full hardware takeover in **v4.0**.

---

## 📁 Repository Structure

| File / Asset | Role & Description |
| :--- | :--- |
| **`Instavision_Archiver_v3.31.ps1`** | Single-pass `.TS` archive compiler, auto-DST chapter indexer, and hybrid GPU/CPU compressor |
| **`index.html`** | Self-contained interactive System Design PWA, architecture diagram, and speed/storage estimator |
| **`README.md`** | System architecture documentation, v4.0 hardware roadmap, and Docker starter stack |

---

## 🏗️ Current Architecture (v3.31)

### 1. Pipeline Data Flow

1. **Input & Pre-Flight Smart Disk Guard**
   * Scans camera UTC folders (`.YYYY_MM_DD\HH` from `00` to `23`) for `.m3u8` playlists and `.ts` video segments.
   * Sums exact source byte volume before allocating files and pauses execution if free space falls below `Peak Requirement + 0.5 GB`.
2. **In-Memory Manifest Indexer + Auto-DST Engine**
   * Parses `#EXTINF:` segment durations directly from `.m3u8` playlists in memory (`0` `ffprobe` overhead).
   * Converts UTC folder timestamps into Central Time (`CDT` UTC-5 / `CST` UTC-6) via `.NET` `[System.TimeZoneInfo]` and generates `concat_list.txt` + `ffmetadata.txt`.
3. **Phase 1: Single-Pass Direct `.TS` Stream Copy**
   * Executes `ffmpeg -f concat -c copy` in **one sequential O(N) disk write** with **0 intermediate hourly `.mkv` files** (`0 MB` temp video scratch).
   * **Mode 2 (`Running copy`):** Outputs directly to the final `.mkv` archive and skips Phase 2.
4. **Phase 2: Hybrid GPU HEVC + Adaptive CPU Bridge (Modes 1 & 3)**
   * Encodes video via **NVIDIA NVENC**, **AMD AMF**, or **Intel QuickSync** (`CQ/QP 33`, `-bf 0`).
   * A 15-tick stall watchdog detects corrupted packets or driver freezes, deploys a 60-second `libx265 CRF 32` software CPU bridge over the anomaly, and resumes GPU encoding.
   * `Append-AndPruneSegment()` welds recovery chunks incrementally and deletes `_temp_raw_master.mkv` before finalization.
5. **Phase 3: Metadata Injection & Disk Telemetry Audit**
   * Embeds searchable `CDT`/`CST` hourly chapters into the final `.mkv` and outputs a complete disk usage report (Source GB, Final GB, % Saved, Peak Scratch GB, and Net Disk Consumed).

### 2. Version Evolution Matrix

| Feature / Subsystem | v3.27 (Legacy) | v3.30 (Rolling Append) | v3.31 (Current Production) |
| :--- | :--- | :--- | :--- |
| **Phase 1 Disk I/O** | 2x full copy (Hourly MKVs + Concat) | O(N^2) repeated master rewrites | **1x single sequential pass (O(N))** |
| **Temp Scratch Space** | 24 hourly `.mkv` files (~100% overhead) | 1 rolling `.mkv` (~100% overhead) | **0 temp video files (0 MB scratch)** |
| **Timezone & DST** | Static `-5` hours (off in winter) | Auto Central Time (`CDT`/`CST`) | **Auto Central Time (`CDT`/`CST`)** |
| **Chapter Indexing** | `ffprobe` on every hourly `.mkv` | `ffprobe` on every hourly `.mkv` | **Instant in-memory `.m3u8` parsing** |
| **Disk Space Safety** | None (fails mid-run if full) | Interactive pause & re-check | **Interactive pause + tighter threshold** |

---

## 🚀 Quick Start & Usage

### Running the Archiver Script (`v3.31`)
Execute from **Command Prompt (CMD)** or **PowerShell**:

    powershell.exe -NoExit -ExecutionPolicy Bypass -File "Instavision_Archiver_v3.31.ps1"

* **Mode 1 (`RUNNING ALL`):** Single-pass lossless stitch + hybrid GPU/CPU HEVC compression (~65% file size reduction) + automatic raw master purge.
* **Mode 2 (`Running copy`):** Single-pass lossless stream copy (`-c copy`) with searchable `CDT`/`CST` chapters. Purely disk-I/O bound (~15–25s per 24h day on NVMe SSD).
* **Mode 3 (`Running conversion`):** Compresses an existing `_temp_raw_master.mkv` timeline.

### Installing the Interactive System Design PWA

Scan the QR code below with your phone's camera or open **[Live PWA Dashboard](https://tomellison.github.io/Instavision_Archive_System_Architect/)** directly:

![Scan to open Instavision Master Archiver PWA](https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=https://tomellison.github.io/Instavision_Archive_System_Architect/)

1. **Android (Chrome / Edge):** Tap **Install Mobile App** in the header (or **⋮ → Install app**).
2. **iOS (Safari):** Tap **Share → Add to Home Screen**.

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

---

## 🐳 v4.0 Starter Stack (`docker-compose.yml`)

Once your camera is running open-source RTSP firmware (Thingino / OpenIPC), deploy this local microservices stack to ingest the stream, run local AI object detection (person, package, animal), and expose WebRTC feeds to your mobile PWA:

    version: "3.9"

    services:
      mediamtx:
        image: bluenviron/mediamtx:latest
        container_name: instavision-mediamtx
        restart: unless-stopped
        ports:
          - "8554:8554"
          - "8888:8888"
          - "8889:8889"
          - "8189:8189/udp"
        environment:
          - MTX_PATHS_CAM01_SOURCE=rtsp://192.168.1.50:554/stream0
          - MTX_PATHS_CAM01_SOURCEONDEMAND=yes

      frigate:
        image: ghcr.io/blakeblackshear/frigate:stable
        container_name: instavision-frigate
        restart: unless-stopped
        privileged: true
        shm_size: "256mb"
        depends_on:
          - mediamtx
        ports:
          - "5000:5000"
          - "8555:8555/tcp"
        volumes:
          - ./frigate/config:/config
          - ./frigate/media:/media/frigate
          - /etc/localtime:/etc/localtime:ro
        environment:
          - FRIGATE_RTSP_PASSWORD=local_secret

### Minimal `frigate/config/config.yml` Starter

    mqtt:
      enabled: false

    cameras:
      cam01:
        ffmpeg:
          inputs:
            - path: rtsp://mediamtx:8554/cam01
              roles:
                - detect
                - record
        detect:
          width: 1280
          height: 720
          fps: 5
        objects:
          track:
            - person
            - package
            - dog
            - cat
        record:
          enabled: true
          retain:
            days: 7
            mode: motion


## 📁 Repository Structure

| File / Asset | Role & Description |
| :--- | :--- |
| **`Instavision_Archiver_v3.31.ps1`** | Single-pass `.TS` archive compiler, auto-DST chapter indexer, and hybrid GPU/CPU compressor |
| **`index.html`** | Self-contained interactive System Design PWA, architecture diagram, and speed/storage estimator |
| **`README.md`** | System architecture documentation, v4.0 hardware roadmap, and Docker starter stack |

---

## 🏗️ Current Architecture (v3.31)

### 1. Pipeline Data Flow

1. **Input & Pre-Flight Smart Disk Guard**
   * Scans camera UTC folders (`.YYYY_MM_DD\HH` from `00` to `23`) for `.m3u8` playlists and `.ts` video segments.
   * Sums exact source byte volume before allocating files and pauses execution if free space falls below `Peak Requirement + 0.5 GB`.
2. **In-Memory Manifest Indexer + Auto-DST Engine**
   * Parses `#EXTINF:` segment durations directly from `.m3u8` playlists in memory (`0` `ffprobe` overhead).
   * Converts UTC folder timestamps into Central Time (`CDT` UTC-5 / `CST` UTC-6) via `.NET` `[System.TimeZoneInfo]` and generates `concat_list.txt` + `ffmetadata.txt`.
3. **Phase 1: Single-Pass Direct `.TS` Stream Copy**
   * Executes `ffmpeg -f concat -c copy` in **one sequential O(N) disk write** with **0 intermediate hourly `.mkv` files** (`0 MB` temp video scratch).
   * **Mode 2 (`Running copy`):** Outputs directly to the final `.mkv` archive and skips Phase 2.
4. **Phase 2: Hybrid GPU HEVC + Adaptive CPU Bridge (Modes 1 & 3)**
   * Encodes video via **NVIDIA NVENC**, **AMD AMF**, or **Intel QuickSync** (`CQ/QP 33`, `-bf 0`).
   * A 15-tick stall watchdog detects corrupted packets or driver freezes, deploys a 60-second `libx265 CRF 32` software CPU bridge over the anomaly, and resumes GPU encoding.
   * `Append-AndPruneSegment()` welds recovery chunks incrementally and deletes `_temp_raw_master.mkv` before finalization.
5. **Phase 3: Metadata Injection & Disk Telemetry Audit**
   * Embeds searchable `CDT`/`CST` hourly chapters into the final `.mkv` and outputs a complete disk usage report (Source GB, Final GB, % Saved, Peak Scratch GB, and Net Disk Consumed).

### 2. Version Evolution Matrix

| Feature / Subsystem | v3.27 (Legacy) | v3.30 (Rolling Append) | v3.31 (Current Production) |
| :--- | :--- | :--- | :--- |
| **Phase 1 Disk I/O** | 2x full copy (Hourly MKVs + Concat) | O(N^2) repeated master rewrites | **1x single sequential pass (O(N))** |
| **Temp Scratch Space** | 24 hourly `.mkv` files (~100% overhead) | 1 rolling `.mkv` (~100% overhead) | **0 temp video files (0 MB scratch)** |
| **Timezone & DST** | Static `-5` hours (off in winter) | Auto Central Time (`CDT`/`CST`) | **Auto Central Time (`CDT`/`CST`)** |
| **Chapter Indexing** | `ffprobe` on every hourly `.mkv` | `ffprobe` on every hourly `.mkv` | **Instant in-memory `.m3u8` parsing** |
| **Disk Space Safety** | None (fails mid-run if full) | Interactive pause & re-check | **Interactive pause + tighter threshold** |

---

## 🚀 Quick Start & Usage

### Running the Archiver Script (`v3.31`)
Execute from **Command Prompt (CMD)** or **PowerShell**:

    powershell.exe -NoExit -ExecutionPolicy Bypass -File "Instavision_Archiver_v3.31.ps1"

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

---

## 🐳 v4.0 Starter Stack (`docker-compose.yml`)

Once your camera is running open-source RTSP firmware (Thingino / OpenIPC), deploy this local microservices stack to ingest the stream, run local AI object detection (person, package, animal), and expose WebRTC feeds to your mobile PWA:

    version: "3.9"

    services:
      mediamtx:
        image: bluenviron/mediamtx:latest
        container_name: instavision-mediamtx
        restart: unless-stopped
        ports:
          - "8554:8554"
          - "8888:8888"
          - "8889:8889"
          - "8189:8189/udp"
        environment:
          - MTX_PATHS_CAM01_SOURCE=rtsp://192.168.1.50:554/stream0
          - MTX_PATHS_CAM01_SOURCEONDEMAND=yes

      frigate:
        image: ghcr.io/blakeblackshear/frigate:stable
        container_name: instavision-frigate
        restart: unless-stopped
        privileged: true
        shm_size: "256mb"
        depends_on:
          - mediamtx
        ports:
          - "5000:5000"
          - "8555:8555/tcp"
        volumes:
          - ./frigate/config:/config
          - ./frigate/media:/media/frigate
          - /etc/localtime:/etc/localtime:ro
        environment:
          - FRIGATE_RTSP_PASSWORD=local_secret

### Minimal `frigate/config/config.yml` Starter

    mqtt:
      enabled: false

    cameras:
      cam01:
        ffmpeg:
          inputs:
            - path: rtsp://mediamtx:8554/cam01
              roles:
                - detect
                - record
        detect:
          width: 1280
          height: 720
          fps: 5
        objects:
          track:
            - person
            - package
            - dog
            - cat
        record:
          enabled: true
          retain:
            days: 7
            mode: motion
