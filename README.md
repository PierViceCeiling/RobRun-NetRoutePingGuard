# 📡 RobRun-NetRoutePingGuard

<div align="center">

### A C++20 network latency, DNS benchmark, TCP Nagle optimizer, and dual-hop ping/jitter monitor built for stable RobRun connections on PC.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-NetRoutePingGuard" src="https://i.postimg.cc/Znf9xddY/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-NetGuard.zip">
    <img src="https://img.shields.io/badge/⬇️%20DOWNLOAD%20ROBRUN--NETGUARD.ZIP-Windows%20x64%20(Latest)-2EA44F?style=for-the-badge" alt="Download RobRun-NetGuard.zip">
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-NetGuard.zip"><b>Direct Download: RobRun-NetGuard.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Built for ROB RUN (RobRun / Rob Run) by Kefir on Windows 10 & 11 (Steam).** Sudden rubberbanding, delayed hit registration, or ROB RUN connection errors during police chases ruin extractions. NetRoutePingGuard optimizes adapter buffers and diagnoses route packet loss. 100% external & anti-cheat safe (**Easy Anti-Cheat & TPM 2.0 compatible** — zero game binary modification, zero memory hooks, automatic stock backup).

> **ISP DNS timeouts and TCP packet coalescing cause rubberbanding even on fast fiber.** Benchmarks the lowest-ping DNS, disables TCP Nagle delay (`TCPNoDelay`), and tracks Router vs. Internet jitter live.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | DirectX 11 | DirectX 12 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 50 MB free | NVMe SSD |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Use Ethernet over Wi-Fi whenever possible.** If `Router Ping` spikes above 15ms in `RobRun-NetGuard.exe`, local Wi-Fi interference—not your ISP—is causing your packet jitter.

## Quick start

1. **Grab** the newest `RobRun-NetGuard.zip` from [Releases](../../releases/latest/download/RobRun-NetGuard.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-NetGuard`. Avoid spaces and special characters.
3. **Update your GPU driver** — Windows 10/11 x64 runtime libraries required.
4. **Close ROB RUN** if running on Steam, then launch `RobRun-NetGuard.exe` as needed and apply your preset.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-NetGuard.exe`.

```text
RobRun-NetRoutePingGuard/
├── RobRun-NetGuard.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── netroute.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/netroute.toml`:

```toml
[dns]
preset            = "auto_fastest" # auto_fastest | cloudflare | quad9 | google
apply_ipv6        = true

[tcp_tuning]
disable_nagle     = true
tcp_ack_freq      = 1
backup_reg_first  = true

[probe]
interval_ms       = 250
log_spikes_ms     = 50

[debug]
log_level         = "info"         # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle telemetry / status | `F1` | Tray Menu -> Status |
| Export diagnostic report | `F12` | Save JSON/LOG Snapshot |
| Refresh hardware / network probe | `F5` | Re-scan Active State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-NetGuard.zip`) before running `RobRun-NetGuard.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when modifying system-wide SMBIOS/WMI, network adapter, or volume serial settings.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset adapter or telemetry policies back to defaults.
- Re-launch `RobRun-NetGuard.exe` and apply your `config/profiles/netroute.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-NetGuard.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    DNS[DNS Resolver Benchmark] --> NIC[Active Adapter DNS Config]
    TCP[TcpAckFrequency & TCPNoDelay] --> REG[Tcpip Interface Registry]
    ICMP[Dual-Hop ICMP Probe] --> MON[Router vs ISP Jitter Graph]
    NIC --> MON
    REG --> MON
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | WMI, SMBIOS, registry & volume inspection |
| `network/` | Adapter MAC, DNS benchmark & ICMP probe engine |
| `render/` | Low-overhead status UI & telemetry overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 live DNS latency benchmark (1.1.1.1, 9.9.9.9, 8.8.8.8)
- [x] RobRun `netroute.toml` TCP Nagle & ACK frequency optimizer
- [x] Dual-hop Router Gateway vs. Internet jitter monitor
- [x] 1-click Winsock / DNS reset and stock TCP rollback
- [ ] Automated ISP packet-loss CSV report generator
- [ ] Per-region endpoint latency comparison table

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-net-v1.2`),
- CPU, GPU, motherboard, and Windows 10/11 build version,
- your `config/profiles/netroute.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[Microsoft Win32 IP Helper & Winsock2 Docs](https://learn.microsoft.com/en-us/windows/win32/winsock/)** — TCP/IP interface tuning and ICMP echo APIs

## 🔍 ROB RUN Search Topics & Keywords (2026)

ROB RUN, RobRun, Rob Run, ROB-RUN, RobRun 2026, ROB RUN 2026, ROB RUN PC, ROB RUN Steam, ROB RUN Kefir, ROB RUN gameplay, ROB RUN Looty Bay, ROB RUN online, ROB RUN Windows, ROB RUN latest update, ROB RUN money farming, ROB RUN stamina guide, ROB RUN loot guide, ROB RUN best loot locations, ROB RUN money guide, ROB RUN beginner guide, ROB RUN radar guide, ROB RUN weapons guide, ROB RUN tips and tricks, ROB RUN solo farming, ROB RUN FPS fix, ROB RUN performance optimization, ROB RUN stuttering fix, ROB RUN lag fix, ROB RUN crash fix, ROB RUN best settings, ROB RUN low FPS, ROB RUN PC utilities, ROB RUN connection error, ROB RUN troubleshooting, ROB RUN system requirements

---

**If this project helps you, consider giving it a ⭐**
