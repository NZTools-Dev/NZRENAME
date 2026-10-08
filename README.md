# 📁 NZRENAME 2026 (Smart Media & Batch File Renamer)

[![Version](https://img.shields.io/badge/Version-v3.20.26.930-blue.svg)](https://github.com/)
[![Windows 11 / 10 Ready](https://img.shields.io/badge/Windows-11%20%7C%2010%20(x64)-0078D4?logo=windows)](https://github.com/)
[![License: 100% Free](https://img.shields.io/badge/License-100%25%20Free%20%26%20Clean-brightgreen)](https://github.com/)
[![Built with Delphi Native](https://img.shields.io/badge/Engine-Delphi%20Native%20x64-red)](https://github.com/)
[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Certified%20App-00a4ef?logo=microsoft)](https://github.com/)

> **A 24-Year Legacy Reborn (2002–2026)**  
> **NZRENAME** is a zero-latency, high-performance native Windows batch-renaming ecosystem. First launched in 2002 and completely re-engineered from the ground up for modern 64-bit Windows 11, it brings professional-grade **Multi-Provider Geocoding**, deep native multimedia header inspection, and enterprise-grade file safety mechanisms.

<p align="center">
  <img width="850" alt="NZRENAME Main Interface" src="https://github.com/user-attachments/assets/631b1c1f-5a3e-4fb5-a1f2-49ec2c36b1d2" />
</p>

---

## ⚡ The Ultimate Renamer Comparison

| Feature | **NZRENAME 2026** | Bulk Rename Utility | PowerToys PowerRename | Advanced Renamer |
| :--- | :---: | :---: | :---: | :---: |
| **GPS Geocoding Providers** | **Offline DB + 5 Web APIs**<br>*(Kakao, Naver, VWorld, Google, OSM)* | ❌ (Raw coords only) | ❌ None | ⚠️ Google only (Paid API) |
| **Intelligent Distance Clustering** | ✅ **Built-in (Haversine Cap)** | ❌ None | ❌ None | ❌ None |
| **Media Parsing Engine** | ⚡ **Pure Native Binaries**<br>*(EXIF, IPTC, XMP, Video, Audio)* | ⚠️ External DLLs | ⚠️ Basic Shell only | ⚠️ Partial |
| **Namespace Conflict Safety** | 🛡️ **2-Pass Safe Staging**<br>*(Circular / A⇄B Swap Safe)* | ⚠️ Risk on swaps | ❌ Collision error | ⚠️ Basic |
| **Sidecar File Sync (.xmp, .srt, .lrc)** | ✅ **Automatic Sync** | ❌ Manual | ❌ None | ⚠️ Script needed |
| **Automation Ecosystem** | **GUI + CLI (NZC) + Watcher (NZR Watch)** | GUI only | Context menu only | GUI + CLI (Paid) |
| **Architecture & Memory Footprint** | ⚡ **Native x64 (< 10MB exe)** | ⚡ Native C++ | 🐢 Sluggish WinUI | ⚡ Native |
| **Pricing & License** | 🟢 **100% Free / Clean** | 🟡 Paid for Commercial | 🟢 Free | 🟡 Nag Screen / Paid |

---

## 🚀 Key Architectural Highlights

### 1. 📍 Multi-Provider Reverse Geocoding & Smart Cost-Cap
* **5 Major Map APIs Supported:** Fully integrates Kakao Local, Naver Cloud Maps, Korean Spatial VWorld 2.0, Google Maps, and OpenStreetMap (OSM).
* **Offline Fallback DB:** Includes built-in regional databases (`Cities.db`) so location tagging works even without internet access.
* **Haversine Distance Clustering:** Automatically groups photos taken within 10m to 100m into a single lookup cluster, cutting external API requests by **80% to 90%**.
* **Safety Cap & SQLite Cache:** Protects against unexpected API billing with hard daily request limits and zero-delay local caching (`NZR_GeoDB.sqlite`).

### 2. ⚡ Pure Native Binary Media Inspection (No Bloated Codecs)
* **Photos & RAW:** Extracts EXIF 2.3, IPTC (13 tags), and Adobe XMP (ratings, color labels) directly from JPG, CR2, PSD, and TIFF.
* **Videos (<V_>):** Native binary parser for MP4, MOV, MKV, WebM, AVI, and WMV. Reads true dimensions, standard classes (FHD/4K/8K), rotation angles, and video/audio codecs without external filters.
* **Audio (<A_>):** Fast header parser for ID3v1/v2, FLAC, OGG, APE, and AAC (Title, Artist, Album, BPM, Track/Disc total).
* **Smart Fallback (<M_>):** Universal media tag that probes Native EXIF/Audio/Video first, gracefully falling back to Windows Property System for missing tags.

### 3. 🛡️ Industrial-Strength File Operation Safety
* **2-Pass Conflict-Free Staging:** Renames `A ➔ B` and `B ➔ A` (mutual swap) or shifts numbered sequences without collision errors via temporary namespace isolation.
* **Sidecar File Preservation:** Automatically pairs and renames subtitle files (`.srt`, `.smi`), audio lyrics (`.lrc`), and camera metadata (`.xmp`).
* **Deepest-First Directory Traversal:** CLI and GUI engines process directory trees from the deepest subfolder upward, eliminating path detachment bugs.
* **Instant LIFO Undo Recovery:** Automatically outputs emergency batch scripts (`NZRENAME_UNDO.BAT`) for 1-click rollback even if the application closes.

---

## 💻 Ecosystem Components

* **`NZRENAME.exe`**: High-density interactive GUI workbench with virtualized grid rendering (tested up to 100,000 files).
* **`NZC.exe`**: Ultra-fast headless console runner featuring zero-allocation parameter parsing and UTF-8 output.
* **`NZR Watch`**: Lightweight background system tray sentinel that monitors directories and renames incoming files automatically according to preset rules.
* **Explorer Context Shell**: Windows 11 modern context menu integration supporting instant presets, filename swapping, and multi-file grouping.

---

## ⌨️ Practical Pattern Tag Examples

* **Travel & Location:** `[<P_CITY2>_<P_PLACE>]_<P_DATE>-<N>` ➔ `[Seoul_Gangnam]_20261008-IMG_0001.jpg`
* **Dynamic Conditional Formatting:** `<DF:yyyy-mm-dd,<M_DT>><IFE:<P_MODEL>,_[,]>` ➔ `2026-10-08_[EOS R5].jpg`
* **Smart Auto-Digits Counter:** `<AGC:M_CITY3>_<N>` ➔ Groups and counts sequentially per city with auto-fitted padding.

---

## 📜 Development Heritage (2002 ~ 2026)

* **2002 ~ 2007 (v0.96 ~ v1.6):** The classic era of Windows NT/2000/XP. Introduced Explorer context menu extensions, EXIF parsing, and zero-dependency Pascal architectures.
* **2025 ~ 2026 (v2.0 ~ v3.20):** Complete modern re-engineering for Windows 11 x64. Replaced deprecated subsystems with high-performance native engines, 5-provider geocoding, SQLite caching, Pascal scripting engine, and Microsoft Store certification.

---

## 📥 Download

* **Microsoft Store:** Search for `NZRENAME` in the Store for verified, sandbox-secured installation.
* **GitHub Releases:** 
  * `NZRENAME_Setup.exe` (Full installer with Explorer Shell Menu & NZR Watch)
  * `NZRENAME_Portable.zip` (Clean, zero-registry standalone package)

---

## 🇰🇷 한국어 안내 (Korean Summary)

**NZRENAME 2026 (v3.20)**은 2002년 첫 공개 이후 24년의 노하우를 집약하여, 윈도우 11 64비트 환경에 맞춰 전면 재설계된 **초고속 국산 일괄 파일명 변경(Batch Renamer) 종합 솔루션**입니다.

* **5대 지도 API & 오프라인 하이브리드 지오코딩:** 카카오, 네이버 클라우드, 공공데이터 VWorld, 구글, OSM을 모두 지원하며, Haversine 거리 클러스터링을 통해 외부 API 호출을 90% 이상 절감합니다.
* **무설치 네이티브 미디어 분석:** 무거운 외부 코덱 DLL 없이 순수 바이너리 파서로 대용량 동영상, 음원, 고해상도 RAW 사진의 메타데이터를 즉각 읽어옵니다.
* **절대 안전 2-Pass 파이프라인:** 파일 이름 맞교환(A⇄B)이나 연쇄 번호 밀기 작업 시 발생할 수 있는 덮어쓰기 충돌을 원천 차단하며, 작업 즉시 100% 원복 가능한 Undo 배치를 생성합니다.
* **풍부한 제품군 구성:** 대용량 GUI 본체, 터미널 자동화를 위한 CLI 도구(`NZC`), 백그라운드 실시간 폴더 감시 도구(`NZR Watch`)를 함께 제공합니다.

* **공식 블로그:** https://nztool.blogspot.com/
* **라이선스:** 개인/기업 누구나 제약 없이 사용 가능한 100% 무료 소프트웨어
