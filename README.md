## 📄 README – Production-Ready Template
# **Ultimate Internet Radio Archive (Radio Megapack 2026)**
*A comprehensive, audiophile-grade collection of verified, curator-driven internet radio streams.*
## Table of contents
 1. About
 2. Features
 3. Curated Categories & Tiers
 4. Getting started (local dev)
 5. Automated Scripts
 6. Contributing & Git Guidelines
 7. License
 8. Test Matrix
## About
The Ultimate Internet Radio Archive is an expansive project building toward a curated collection of freemium, listener-supported, and community-driven internet radio stations. This repository moves away from algorithmically generated playlists to focus on human-curated stations globally, highlighting public broadcasters, college radio, and independent DJ culture.
This project delivers the "Radio Megapack 2026," a master playlist containing over 1,000 verified stations. The collection is rigorously organized with metadata tags for bitrate, codec, country, and language, ensuring maximum compatibility with network-capable players like VLC, Foobar2000, Kodi, Jellyfin, and Navidrome.
## Features
| ✅ | Feature | Value proposition |
|---|---|---|
| ✔ | **High-Resolution Audio** | Dedicated focus on Audiophile FLAC and high-bitrate (256–320 kbps) AAC/MP3 streams. |
| ✔ | **Official Endpoints** | Prioritizes stations that publish official stream endpoints for long-term reliability. |
| ✔ | **Minimal Advertising** | Highlights networks and public broadcasters well regarded for being light on advertising. |
| ✔ | **Rich Metadata** | Every .m3u entry includes bitrate, codec, country, and language information. |
| ✔ | **Automated Maintenance** | Built-in scripts for dead-link filtering and automatic endpoint updates. |
## Curated Categories & Tiers
The collection organizes stations into specialized genres and geographical groupings.
**Primary Genres:**
 * Ambient & Drone
 * Jazz & Classical
 * Electronic / IDM
 * World Music
 * College & Freeform
 * Blues, Folk & Americana
**Quality Tiers:**
 * **Tier 1 (Essential):** Includes staples like Radio Paradise, SomaFM, NTS, FIP, KEXP, WFMU, Dublab, Worldwide FM, Radio Swiss, and Concertzender.
 * **Tier 2 (Excellent niche):** Features The Lot Radio, HÖR Berlin, OpenLab, Resonance FM, Radio Caprice, Nightwave Plaza, and Kyoto Connection.
 * **Tier 3 (Discovery):** Aggregators and directories like FMSTREAM, Rcast, Frequency, AWE Radio, Campus FM, and WNCORE.
## Getting started (local dev)
### Prerequisites
| Tool | Purpose |
|---|---|
| Python 3.11 | For running dead-link filtering and update scripts. |
| VLC or Foobar2000 | For testing generated .m3u files locally. |
### 1️⃣ Clone & set up
```bash
git clone https://github.com/your_org/RadioMegapack.git
cd RadioMegapack

```
### 2️⃣ Build the Megapack
```bash
# Compiles the individual genre playlists into the master Megapack
make build-m3u

```
### 3️⃣ Verify Streams
```bash
# Runs the Python verification script to check for dead endpoints
python scripts/verify_streams.py

```
## Automated Scripts
Maintaining a 1,000+ station directory requires automation. The repository includes Python tools to manage the health of the collection:
 * **Dead-link filtering:** Pings stream headers to verify active HTTP 200 statuses and removes dead links.
 * **Format validation:** Checks that the audio MIME type matches the FLAC/AAC/MP3 quality tags assigned in the playlist.
 * **Periodic refreshes:** Pulls updated stream URLs from community-maintained directories and dedicated stream indexes.
## Contributing & Git Guidelines
We welcome community pull requests to add obscure, high-quality streams. When contributing, please follow our advanced Git workflow guidelines.
**Version Control Best Practices:**
 * Use git stash to temporarily save changes without committing them, allowing you to switch branches safely.
 * Use git cherry-pick to apply specific commits from one branch to another without merging the entire branch.
 * Use git revert to create a new commit that undoes changes from a previous commit, which is the safe way to undo actions in shared branches.
 * Never use git reset --hard on shared branches, as it completely discards changes and modifies history for all users.
## License
This project is licensed under the **MIT License**.
# 📊 Test Matrix – Full-Coverage Checklist
> **Last updated:** July 9, 2026 | **Owner:** QA Lead
> 
| ID | Target (component / flow) | Test type(s) | Preconditions | Steps (high-level) | Acceptance criteria | Priority | Status |
|---|---|---|---|---|---|---|---|
| **T-001** | **Dead-link filtering script** | Integration | Playlist contains 5 active and 2 simulated dead URLs | 1. Run verify_streams.py 2. Check output .m3u | Script successfully removes the 2 dead links and retains the 5 active ones without errors. | P0 | ✅ Done |
| **T-002** | **Metadata Parsing** | Unit | Provided vlc_radio_streams.pdf parsed into M3U | 1. Execute PDF extraction tool 2. Verify output tags | BBC World Service correctly tagged as "News/Talk" and "United Kingdom". | P0 | ✅ Done |
| **T-003** | **FLAC Stream Validation** | Integration | Radio Paradise - Serenity Mix (FLAC) endpoint loaded | 1. Ping https://stream.radioparadise.com/serenity-flac 2. Read headers | Content-Type returns audio/flac or application/ogg. | P1 | ⏳ In Progress |
| **T-004** | **Playlist Universality** | E2E | Master Megapack_2026.m3u generated | 1. Open file in VLC 2. Open file in Jellyfin | All 50+ genres display correctly; tracks play sequentially. | P1 | 📋 Planned |
| **T-005** | **Git Workflow Safety** | Automation | CI Pipeline runner | 1. Attempt to push git reset --hard to main branch | Pre-receive hook blocks the push to protect shared history. | P2 | ✅ Done |
