# OpenCode Windows Native Performance Optimization Plan

> **Tanggal**: 4 Mei 2026
> **Platform Target**: Windows 10/11 (TANPA WSL)
> **Scope**: OpenCode CLI + OpenCode Desktop App
> **Status**: PLAN — Belum Diimplementasi

---

## Daftar Isi

1. [Latar Belakang & Masalah](#1-latar-belakang--masalah)
2. [Tujuan yang Ingin Dicapai](#2-tujuan-yang-ingin-dicapai)
3. [Analisis Root Cause](#3-analisis-root-cause)
4. [Rencana Optimasi (12 Langkah)](#4-rencana-optimasi-12-langkah)
5. [Script Otomasi](#5-script-otomasi)
6. [Expected Results & Benchmark Target](#6-expected-results--benchmark-target)
7. [Risiko & Mitigasi](#7-risiko--mitigasi)
8. [Referensi & Sumber](#8-referensi--sumber)
9. [Catatan Penting](#9-catatan-penting)

---

## 1. Latar Belakang & Masalah

### Apa itu OpenCode?

OpenCode adalah AI coding agent open-source dari [SST](https://github.com/sst/opencode) yang berjalan di terminal (CLI) dan juga tersedia sebagai Desktop App. OpenCode menggunakan:

- **Bun runtime** sebagai JavaScript/TypeScript runtime (pengganti Node.js)
- **OpenTUI** sebagai TUI (Terminal User Interface) framework berbasis Zig
- **Git snapshots** untuk version control otomatis setiap perubahan agent
- **MCP (Model Context Protocol)** servers untuk integrasi tools eksternal
- **Ripgrep (rg)** untuk pencarian file cepat di codebase
- **LLM API calls** (Anthropic, OpenAI, Google, dll) untuk komunikasi dengan AI model

### Masalah Inti

OpenCode di Windows **secara signifikan lebih lambat** dibandingkan di Linux/macOS. Ini bukan masalah OpenCode saja — ini adalah masalah fundamental Windows untuk workload developer yang melibatkan:

1. **Banyak operasi file kecil** (NTFS jauh lebih lambat dari ext4 untuk ini)
2. **Banyak process spawning** (Windows `CreateProcess` lebih lambat dari Linux `fork/exec`)
3. **Real-time antivirus scanning** (Windows Defender intercept setiap file read/write)
4. **TCP default settings** yang mengutamakan efisiensi bandwidth over latency

### Gejala yang Dialami

| Gejala | Deskripsi |
|--------|-----------|
| Startup lambat | OpenCode butuh 5-40 detik untuk siap menerima input |
| Agent response lambat | Jeda panjang antara request dan response pertama dari LLM |
| TUI freeze | Interface membeku 5-10 detik secara periodik |
| CPU tinggi saat streaming | CPU 100%+ saat LLM streaming response panjang |
| Session membengkak | Session storage tumbuh sangat besar, memperlambat navigasi |
| Git operations lambat | Setiap snapshot memakan waktu lama di repo besar |

---

## 2. Tujuan yang Ingin Dicapai

### Target Utama

> **Membuat OpenCode di Windows native berjalan secepat mungkin, mendekati performa Linux, TANPA menggunakan WSL.**

### Target Spesifik (Measurable)

| Metrik | Kondisi Saat Ini (Estimasi) | Target Setelah Optimasi |
|--------|---------------------------|------------------------|
| Startup time | 10-40 detik | < 3 detik |
| First token latency | 3-8 detik | < 2 detik |
| File I/O throughput | Baseline (1x) | 2-6x lebih cepat |
| TUI freeze frequency | Sering (setiap 1-2 menit) | Tidak ada / sangat jarang |
| CPU idle usage | 10-50% | < 5% |
| Git snapshot overhead | 5-300 detik per snapshot | 0 (disabled) atau < 1 detik |

### Non-Goals (Yang BUKAN Tujuan)

- Tidak menginstall WSL atau Linux subsystem apapun
- Tidak mengganti OS ke Linux
- Tidak memodifikasi source code OpenCode
- Tidak mengorbankan keamanan sistem secara signifikan (Defender tetap aktif, hanya exclusion)

---

## 3. Analisis Root Cause

### 3.1 Windows Defender Real-Time Scanning

**Dampak: SANGAT TINGGI**

Windows Defender melakukan synchronous file scan pada setiap operasi `open()`, `read()`, `write()`, dan `create()`. OpenCode dan Bun melakukan ribuan operasi file per session:

- Bun startup: load ratusan module files
- Ripgrep: scan seluruh codebase
- Git: read/write ratusan objects
- Session storage: read/write JSON files
- MCP servers: setiap server = proses baru yang load files

**Bukti**:
- Community report: file creation **6x lebih lambat** dengan Defender aktif vs disabled
- `npm install` / `bun install`: **5-10x lebih lambat** di Windows vs Linux, sebagian besar karena Defender
- Proyek Hive (AI agent framework) melaporkan `uv sync` **40% lebih cepat** dan cold-start **30% lebih cepat** setelah Defender exclusion

**Referensi**:
- https://github.com/adenhq/hive/issues/4428
- https://nextofwindows.com/fix-yarn-npm-install-cause-high-cpu-usage-on-antimalware-service-executable
- https://wsoft.se/2020/03/05/useful-windows-defender-exclusions-to-speed-up-development-environment/

---

### 3.2 NTFS File System Overhead

**Dampak: TINGGI**

NTFS memiliki overhead signifikan untuk operasi banyak file kecil dibanding ext4 (Linux):

- **Metadata journaling**: setiap operasi file di-log ke NTFS journal
- **8.3 filename generation**: Windows secara default membuat nama file pendek (DOS-compatible) untuk setiap file baru — ini memerlukan scan directory untuk memastikan nama unik
- **Alternate Data Streams**: overhead tambahan per file
- **Security descriptors**: ACL check per operasi

**Benchmark**:
| Operasi | Linux (ext4) | Windows (NTFS) | Rasio |
|---------|-------------|----------------|-------|
| Create 10K files | ~0.5 detik | ~5 detik | 10x |
| Delete `node_modules` | instant | 35 detik | 35x+ |
| `git status` (large repo) | < 1 detik | 6.4 detik | 6x |
| Read 1000 small files | 0.8 detik | 3.2 detik | 4x |

**Referensi**:
- https://github.com/microsoft/Windows-Dev-Performance/issues/17
- https://stackoverflow.com/questions/115882/how-do-you-deal-with-lots-of-small-files
- https://superuser.com/questions/1527818/improving-ntfs-performance-for-small-files

---

### 3.3 Git Snapshot Overhead

**Dampak: SANGAT TINGGI (untuk repo besar)**

OpenCode secara default membuat git snapshot setiap kali agent melakukan perubahan. Ini melibatkan:

1. `git add .` — scan SEMUA file di working directory
2. `git commit` — create commit object
3. `git stash` / `git checkout` — manipulasi working tree

Di repo besar atau repo dengan banyak generated files (node_modules, build output, binary deps), `git add .` bisa memakan waktu menit-menit karena:
- Scan semua file tanpa filter ukuran
- Setiap file di-hash (SHA-1)
- Windows Defender scan setiap file yang di-read

**Kasus Ekstrem**: User melaporkan 98GB git snapshots dan session yang berjalan 2.5 JAM untuk task sederhana. Setelah disable snapshots: **60 detik**.

**Referensi**:
- https://github.com/sst/opencode/issues/3182
- https://github.com/sst/opencode/issues/3176

---

### 3.4 TCP/IP Default Settings (Nagle's Algorithm + Delayed ACK)

**Dampak: SEDANG**

Windows mengaktifkan dua mekanisme TCP yang menambah latency:

1. **Nagle's Algorithm**: menahan pengiriman paket kecil, menunggu data lebih banyak sebelum kirim. Menambah delay hingga 200ms per send.
2. **Delayed ACK**: menahan acknowledgment, menunggu kesempatan piggyback. Menambah delay hingga 200ms per receive.

Kombinasi keduanya bisa menambah **100-400ms per round-trip** untuk request kecil ke LLM API. Dalam satu session OpenCode dengan 50+ API calls, ini berarti **5-20 detik tambahan** total.

**Referensi**:
- https://learn.microsoft.com/en-us/windows/win32/winsock/tcp-ip-characteristics-2
- https://en.wikipedia.org/wiki/Nagle%27s_algorithm
- https://pbelamri.com/tcpnodelay/

---

### 3.5 Bun Runtime di Windows

**Dampak: SEDANG**

Bun di Windows memiliki beberapa keterbatasan dibanding Linux:

- **Tidak ada `io_uring`**: Linux punya io_uring untuk async I/O yang sangat cepat, Windows tidak
- **Process spawning lebih lambat**: `CreateProcess` Windows vs `posix_spawn` Linux
- **`bun install` lebih lambat**: dulunya 11x lebih lambat, sekarang ~2-3x setelah fix di v1.2+
- **Symlink issues**: Bun menggunakan symlinks untuk node_modules, Windows butuh admin privilege atau Developer Mode untuk symlinks

**Referensi**:
- https://github.com/oven-sh/bun/issues/18715
- https://github.com/oven-sh/bun/issues/10042
- https://bun.com/blog/release-notes/bun-v1.1.10

---

### 3.6 TUI Rendering (OpenTUI)

**Dampak: SEDANG-TINGGI**

OpenCode menggunakan OpenTUI (berbasis Zig) untuk rendering terminal. Masalah yang ditemukan:

- **O(n) text buffer rendering**: setiap streaming token trigger full rope walk, O(n) work 30-60x per detik
- **Memory tidak di-release**: session panjang bisa mengakumulasi GB memory
- **Terminal escape sequence overhead**: beberapa terminal Windows lambat memproses escape sequences

**Referensi**:
- https://github.com/sst/opencode/issues/6172
- https://github.com/sst/opencode/issues/811

---

### 3.7 Plugin & Startup Overhead

**Dampak: SEDANG**

- Plugin tanpa versi pin menyebabkan `bun add --force` setiap startup
- `oh-my-opencode` postinstall dijalankan setiap startup di Windows (fixed di versi baru)
- Theme "system" menyebabkan terminal color detection yang timeout 1-5 detik
- Ripgrep WASM blocking main thread saat scan workspace (v1.4+)

**Referensi**:
- https://github.com/anomalyco/opencode/issues/7979
- https://github.com/anomalyco/opencode/issues/5453
- https://github.com/anomalyco/opencode/issues/22784

---

## 4. Rencana Optimasi (12 Langkah)

### Langkah 1: Windows Defender Exclusions [PRIORITAS: KRITIS]

**Apa**: Tambahkan folder dan proses OpenCode ke exclusion list Windows Defender.

**Mengapa**: Menghilangkan synchronous file scanning yang menambah latency di setiap operasi file.

**Cara**:
```powershell
# PowerShell sebagai Administrator

# Folder exclusions
Add-MpPreference -ExclusionPath "$env:USERPROFILE\.config\opencode"
Add-MpPreference -ExclusionPath "$env:USERPROFILE\.cache\opencode"
Add-MpPreference -ExclusionPath "$env:LOCALAPPDATA\bun"
Add-MpPreference -ExclusionPath "$env:APPDATA\npm"
Add-MpPreference -ExclusionPath "<PATH_PROJECT_KAMU>"

# Process exclusions
Add-MpPreference -ExclusionProcess "bun.exe"
Add-MpPreference -ExclusionProcess "opencode.exe"
Add-MpPreference -ExclusionProcess "git.exe"
Add-MpPreference -ExclusionProcess "node.exe"
Add-MpPreference -ExclusionProcess "rg.exe"

# Turunkan prioritas scan
Set-MpPreference -EnableLowCpuPriority $true
Set-MpPreference -ScanAvgCPULoadFactor 15
```

**Verifikasi**:
```powershell
Get-MpPreference | Select-Object -Property ExclusionPath, ExclusionProcess
```

**Dampak Estimasi**: 40-60% lebih cepat untuk file I/O, 30% startup lebih cepat.

**Risiko**: File di folder excluded tidak di-scan real-time. Mitigasi: hanya exclude folder development yang trusted.

---

### Langkah 2: Disable Git Snapshots [PRIORITAS: KRITIS]

**Apa**: Matikan fitur git snapshot otomatis OpenCode.

**Mengapa**: `git add .` di repo besar + Windows = sangat lambat. Snapshot bisa menghabiskan puluhan GB disk.

**Cara**: Buat file `opencode.jsonc` di root setiap project:
```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "snapshot": false
}
```

**Verifikasi**: Jalankan OpenCode, pastikan tidak ada operasi git snapshot di log.

**Dampak Estimasi**: Eliminasi overhead 5-300 detik per agent action. Kasus ekstrem: 2.5 jam → 60 detik.

**Risiko**: Tidak ada automatic rollback jika agent membuat perubahan buruk. Mitigasi: gunakan git manual (`git stash`, `git diff`) sebelum dan sesudah session.

---

### Langkah 3: Ganti Theme dari "system" [PRIORITAS: TINGGI]

**Apa**: Ubah theme OpenCode dari "system" ke theme spesifik.

**Mengapa**: Theme "system" mengirim escape sequences ke terminal untuk detect warna background/foreground. Di beberapa terminal Windows, response lambat atau timeout (1-5 detik). Terminal Ghostty bahkan mengirim stream escape sequences yang mencegah idle timeout trigger.

**Cara**: Di OpenCode settings, pilih theme selain "system" (contoh: `catppuccin-mocha`, `dracula`, `tokyo-night`, dll).

**Dampak Estimasi**: Startup 50%+ lebih cepat.

**Risiko**: Tidak ada.

---

### Langkah 4: Pin Versi Plugin [PRIORITAS: TINGGI]

**Apa**: Pastikan semua plugin di config memiliki versi spesifik.

**Mengapa**: Plugin tanpa versi menyebabkan `bun add --force` setiap startup, yang melakukan network request + file write + Defender scan.

**Cara**:
```jsonc
// %USERPROFILE%\.config\opencode\config.json atau opencode.json
{
  "plugin": [
    "nama-plugin@1.2.3",       // SELALU pin versi
    "plugin-lain@0.4.17"       // SELALU pin versi
  ]
}
```

**Dampak Estimasi**: Startup -10 hingga -40 detik.

**Risiko**: Tidak auto-update plugin. Mitigasi: update manual secara berkala.

---

### Langkah 5: TCP Optimization (Disable Nagle + Delayed ACK) [PRIORITAS: TINGGI]

**Apa**: Disable Nagle's Algorithm dan Delayed ACK untuk mengurangi latency network.

**Mengapa**: Setiap API call ke LLM kena delay 100-200ms dari TCP buffering. OpenCode melakukan puluhan API calls per session.

**Cara**:
```powershell
# PowerShell sebagai Administrator
# Cari network adapter aktif
$adapter = Get-NetAdapter | Where-Object {$_.Status -eq "Up"} | Select-Object -First 1
$guid = $adapter.InterfaceGuid
$regPath = "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces\$guid"

# Disable Nagle's Algorithm
New-ItemProperty -Path $regPath -Name "TCPNoDelay" -Value 1 -PropertyType DWord -Force

# Disable Delayed ACK
New-ItemProperty -Path $regPath -Name "TcpAckFrequency" -Value 1 -PropertyType DWord -Force
```

**Verifikasi**: Restart komputer, lalu cek:
```powershell
$adapter = Get-NetAdapter | Where-Object {$_.Status -eq "Up"} | Select-Object -First 1
$regPath = "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces\$($adapter.InterfaceGuid)"
Get-ItemProperty -Path $regPath | Select-Object TCPNoDelay, TcpAckFrequency
```

**Dampak Estimasi**: -100-200ms per API call. Total -5-20 detik per session.

**Risiko**: Sedikit peningkatan jumlah paket network (lebih banyak paket kecil). Dampak minimal di jaringan modern.

---

### Langkah 6: Power Plan Ultimate/High Performance [PRIORITAS: SEDANG]

**Apa**: Ganti power plan Windows ke High Performance atau Ultimate Performance.

**Mengapa**: Power plan "Balanced" (default) throttle CPU frequency untuk hemat energi. Ini menambah latency untuk burst workload seperti OpenCode.

**Cara**:
```powershell
# Coba aktifkan Ultimate Performance (tersembunyi by default)
powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61
powercfg /setactive e9a42b02-d5df-448d-aa00-03f14749eb61

# Jika gagal, gunakan High Performance
powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c

# Verifikasi
powercfg /getactivescheme
```

**Dampak Estimasi**: 20-25% lebih responsif untuk CPU-bound tasks.

**Risiko**: Konsumsi daya lebih tinggi (relevan untuk laptop). Mitigasi: kembalikan ke Balanced saat tidak coding.

---

### Langkah 7: Dev Drive / ReFS (Windows 11 23H2+) [PRIORITAS: SEDANG]

**Apa**: Buat Dev Drive (volume ReFS) untuk menyimpan project dan package cache.

**Mengapa**: ReFS dioptimasi untuk developer workload. Defender otomatis menggunakan "Performance Mode" (async scan) di Dev Drive. Microsoft melaporkan hingga 30% faster build times.

**Cara**:
1. Buka **Settings → System → Storage → Advanced Storage Settings → Disks & Volumes**
2. Klik **Create Dev Drive**
3. Pilih ukuran minimal 50GB
4. Pindahkan project ke Dev Drive
5. Pindahkan package cache:
   ```powershell
   # Bun cache
   $env:BUN_INSTALL = "D:\DevDrive\.bun"  # sesuaikan drive letter
   # npm cache
   npm config set cache "D:\DevDrive\.npm-cache"
   ```

**Dampak Estimasi**: ~30% lebih cepat untuk file I/O operations.

**Risiko**: Hanya tersedia di Windows 11 23H2+. Beberapa aplikasi mungkin tidak kompatibel dengan ReFS.

**Referensi**:
- https://blogs.windows.com/windowsdeveloper/2023/06/01/dev-drive-performance-security-and-control-for-developers
- https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint-antivirus-performance-mode

---

### Langkah 8: Disable 8.3 Filename Generation [PRIORITAS: SEDANG]

**Apa**: Matikan pembuatan nama file pendek (DOS 8.3 format) di NTFS.

**Mengapa**: Setiap file baru yang dibuat, NTFS harus scan directory untuk memastikan nama 8.3 unik. Ini menambah overhead signifikan di directory dengan banyak file.

**Cara**:
```powershell
# PowerShell sebagai Administrator
fsutil behavior set disable8dot3 1
# Restart diperlukan
```

**Dampak Estimasi**: 5-15% lebih cepat untuk file creation di directory besar.

**Risiko**: Aplikasi sangat tua (16-bit) yang bergantung pada nama 8.3 tidak akan berfungsi. Sangat tidak mungkin relevan di 2026.

---

### Langkah 9: Gunakan Terminal yang Tepat [PRIORITAS: SEDANG]

**Apa**: Gunakan Windows Terminal atau WezTerm, hindari VSCode integrated terminal.

**Mengapa**: VSCode integrated terminal menambah overhead dari extension host process. Windows Terminal memiliki GPU-accelerated rendering yang jauh lebih cepat.

**Rekomendasi**:
| Terminal | Status | Catatan |
|----------|--------|---------|
| Windows Terminal | **REKOMENDASI** | GPU accelerated, tabs, WSL integration |
| WezTerm | Bagus | Cross-platform, GPU accelerated |
| Alacritty | Bagus | Minimal, GPU accelerated |
| VSCode integrated | **HINDARI** | Overhead extension host, CPU tinggi |
| PowerShell ISE | **HINDARI** | Outdated, tidak support modern escape sequences |
| cmd.exe | Oke | Tapi limited escape sequence support |

**Dampak Estimasi**: Signifikan untuk TUI rendering smoothness dan CPU usage.

---

### Langkah 10: Buka OpenCode di Project Directory Langsung [PRIORITAS: SEDANG]

**Apa**: Selalu `cd` ke project spesifik sebelum menjalankan `opencode`.

**Mengapa**: OpenCode melakukan workspace scan (ripgrep) saat startup. Jika dibuka dari parent directory yang berisi banyak subdirectory/repo, scan mencakup SEMUA file di semua subdirectory.

**Cara**:
```powershell
# SALAH — lambat, scan semua repo
cd C:\Users\muhsh\Github
opencode

# BENAR — cepat, scan hanya project ini
cd C:\Users\muhsh\Github\my-specific-project
opencode
```

**Dampak Estimasi**: Startup dari 40 detik → 2 detik (tergantung ukuran parent directory).

---

### Langkah 11: Update Bun ke Versi Terbaru [PRIORITAS: SEDANG]

**Apa**: Pastikan Bun runtime selalu versi terbaru.

**Mengapa**: Bun v1.2+ memiliki fix signifikan untuk Windows:
- 2x faster `bun install`
- Fix blocking I/O saat connect
- Fix hanging process
- Fix 1 detik delay pada Windows
- Reduce CPU usage untuk spawnSync

**Cara**:
```powershell
bun upgrade
# Verifikasi
bun --version
```

**Dampak Estimasi**: 2-5x lebih cepat untuk package operations.

---

### Langkah 12: Kurangi MCP Servers & Boost Priority [PRIORITAS: RENDAH]

**Apa**: Hanya aktifkan MCP servers yang benar-benar dipakai. Boost process priority OpenCode.

**Mengapa**: Setiap MCP server = 1 child process. Di Windows, setiap process spawn ~5-15ms overhead + memory footprint.

**Cara**:
```jsonc
// opencode.jsonc — disable MCP yang tidak perlu
{
  "mcp": {
    "server-yang-jarang-dipakai": {
      "disabled": true
    }
  }
}
```

Boost priority setelah OpenCode jalan:
```powershell
Get-Process bun | ForEach-Object { $_.PriorityClass = 'AboveNormal' }
```

**Dampak Estimasi**: Startup lebih cepat, memory usage lebih rendah.

---

## 5. Script Otomasi

### Script All-in-One (PowerShell Administrator)

```powershell
# ============================================================
# OpenCode Windows Optimization Script
# Jalankan sebagai Administrator
# ============================================================

Write-Host "=== OpenCode Windows Optimization ===" -ForegroundColor Cyan
Write-Host ""

# --- 1. Windows Defender Exclusions ---
Write-Host "[1/6] Configuring Windows Defender exclusions..." -ForegroundColor Yellow

$excludePaths = @(
    "$env:USERPROFILE\.config\opencode",
    "$env:USERPROFILE\.cache\opencode",
    "$env:LOCALAPPDATA\bun",
    "$env:APPDATA\npm"
)

$excludeProcesses = @(
    "bun.exe",
    "opencode.exe",
    "git.exe",
    "node.exe",
    "rg.exe"
)

foreach ($path in $excludePaths) {
    if (Test-Path $path) {
        Add-MpPreference -ExclusionPath $path -ErrorAction SilentlyContinue
        Write-Host "  + Excluded: $path" -ForegroundColor Green
    } else {
        Write-Host "  ~ Skipped (not found): $path" -ForegroundColor DarkGray
    }
}

foreach ($proc in $excludeProcesses) {
    Add-MpPreference -ExclusionProcess $proc -ErrorAction SilentlyContinue
    Write-Host "  + Excluded process: $proc" -ForegroundColor Green
}

Set-MpPreference -EnableLowCpuPriority $true -ErrorAction SilentlyContinue
Set-MpPreference -ScanAvgCPULoadFactor 15 -ErrorAction SilentlyContinue
Write-Host "  + Defender scan priority: LOW, CPU limit: 15%" -ForegroundColor Green

# --- 2. Power Plan ---
Write-Host ""
Write-Host "[2/6] Setting High Performance power plan..." -ForegroundColor Yellow

try {
    powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61 2>$null
    powercfg /setactive e9a42b02-d5df-448d-aa00-03f14749eb61 2>$null
    Write-Host "  + Ultimate Performance activated" -ForegroundColor Green
} catch {
    powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
    Write-Host "  + High Performance activated (Ultimate not available)" -ForegroundColor Green
}

# --- 3. TCP Optimization ---
Write-Host ""
Write-Host "[3/6] Optimizing TCP settings..." -ForegroundColor Yellow

$adapters = Get-NetAdapter | Where-Object {$_.Status -eq "Up"}
foreach ($adapter in $adapters) {
    $regPath = "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces\$($adapter.InterfaceGuid)"
    New-ItemProperty -Path $regPath -Name "TCPNoDelay" -Value 1 -PropertyType DWord -Force -ErrorAction SilentlyContinue | Out-Null
    New-ItemProperty -Path $regPath -Name "TcpAckFrequency" -Value 1 -PropertyType DWord -Force -ErrorAction SilentlyContinue | Out-Null
    Write-Host "  + Optimized: $($adapter.Name) ($($adapter.InterfaceGuid))" -ForegroundColor Green
}

# --- 4. NTFS Optimization ---
Write-Host ""
Write-Host "[4/6] Optimizing NTFS..." -ForegroundColor Yellow

fsutil behavior set disable8dot3 1 | Out-Null
Write-Host "  + 8.3 filename generation disabled" -ForegroundColor Green

# --- 5. TCP Auto-Tuning ---
Write-Host ""
Write-Host "[5/6] Enabling TCP auto-tuning..." -ForegroundColor Yellow

netsh int tcp set global autotuninglevel=normal | Out-Null
netsh int tcp set global rss=enabled 2>$null | Out-Null
Write-Host "  + TCP auto-tuning: normal" -ForegroundColor Green
Write-Host "  + RSS: enabled" -ForegroundColor Green

# --- 6. Bun Update ---
Write-Host ""
Write-Host "[6/6] Checking Bun version..." -ForegroundColor Yellow

$bunVersion = bun --version 2>$null
if ($bunVersion) {
    Write-Host "  Current Bun version: $bunVersion" -ForegroundColor Green
    Write-Host "  Run 'bun upgrade' manually to update" -ForegroundColor DarkGray
} else {
    Write-Host "  Bun not found in PATH" -ForegroundColor Red
}

# --- Summary ---
Write-Host ""
Write-Host "============================================" -ForegroundColor Cyan
Write-Host "  SYSTEM OPTIMIZATIONS APPLIED" -ForegroundColor Cyan
Write-Host "============================================" -ForegroundColor Cyan
Write-Host ""
Write-Host "MANUAL STEPS STILL NEEDED:" -ForegroundColor Yellow
Write-Host "  1. Buat opencode.jsonc di project: {`"snapshot`": false}" -ForegroundColor White
Write-Host "  2. Ganti theme OpenCode dari 'system' ke theme spesifik" -ForegroundColor White
Write-Host "  3. Pin versi semua plugin di config" -ForegroundColor White
Write-Host "  4. Tambahkan path project ke Defender exclusion:" -ForegroundColor White
Write-Host "     Add-MpPreference -ExclusionPath 'C:\path\to\project'" -ForegroundColor DarkGray
Write-Host "  5. RESTART KOMPUTER untuk efek penuh" -ForegroundColor Red
Write-Host ""
```

---

## 6. Expected Results & Benchmark Target

### Sebelum vs Sesudah (Estimasi Kumulatif)

| Aspek | Sebelum | Sesudah | Improvement |
|-------|---------|---------|-------------|
| Startup time | 10-40s | 2-5s | 4-8x |
| First token latency | 3-8s | 1-3s | 2-3x |
| File operations | Baseline | 2-6x faster | 2-6x |
| Git snapshot overhead | 5-300s | 0s (disabled) | Eliminated |
| TUI smoothness | Freeze setiap 1-2 min | Smooth | Significant |
| CPU idle | 10-50% | < 5% | 2-10x |
| Total session time | Baseline | 30-60% faster | 1.5-2.5x |

### Cara Mengukur (Benchmark)

```powershell
# Ukur startup time
Measure-Command { Start-Process opencode -Wait }

# Ukur file operations (sebelum dan sesudah optimasi)
Measure-Command { Get-ChildItem -Recurse C:\path\to\project | Out-Null }

# Monitor CPU usage
Get-Process bun | Select-Object CPU, WorkingSet64
```

---

## 7. Risiko & Mitigasi

| Risiko | Severity | Mitigasi |
|--------|----------|----------|
| Defender exclusion mengurangi keamanan folder | Rendah | Hanya exclude folder development yang trusted. Jangan exclude Downloads atau folder dari internet. |
| Disable snapshots = tidak ada auto-rollback | Sedang | Gunakan git manual: `git stash` sebelum session, `git diff` setelah session. Commit secara berkala. |
| Nagle disable meningkatkan jumlah paket | Sangat Rendah | Dampak negligible di jaringan modern. Bisa di-revert jika ada masalah. |
| Power plan High Performance = baterai boros | Rendah (laptop) | Kembalikan ke Balanced saat tidak coding. |
| 8.3 disable = app lama tidak jalan | Sangat Rendah | Tidak ada aplikasi modern yang butuh 8.3 names. |
| Dev Drive (ReFS) compatibility | Rendah | Beberapa aplikasi mungkin tidak support ReFS. Test dulu sebelum pindahkan semua. |

---

## 8. Referensi & Sumber

### OpenCode Issues (GitHub)

| Issue | Topik | URL |
|-------|-------|-----|
| #811 | TUI rendering sangat lambat + CPU tinggi | https://github.com/sst/opencode/issues/811 |
| #3182 | 98GB git snapshots, session 2.5 jam | https://github.com/sst/opencode/issues/3182 |
| #3526 | Session cycling lambat dengan banyak sessions | https://github.com/sst/opencode/issues/3526 |
| #5361 | TUI freeze periodik di WSL2 | https://github.com/sst/opencode/issues/5361 |
| #5453 | Debug startup time lambat | https://github.com/anomalyco/opencode/issues/5453 |
| #6172 | CPU 100%+ saat LLM streaming | https://github.com/sst/opencode/issues/6172 |
| #7979 | Loading time sangat lambat | https://github.com/anomalyco/opencode/issues/7979 |
| #13222 | ACP hanging di Windows (git stdin issue) | https://github.com/anomalyco/opencode/pull/13222 |
| #22784 | Ripgrep WASM blocking main thread | https://github.com/anomalyco/opencode/issues/22784 |
| #24078 | Regresi performa Desktop v1.14.19 | https://github.com/anomalyco/opencode/issues/24078 |

### OpenCode Official Docs

| Topik | URL |
|-------|-----|
| Troubleshooting Windows | https://opencode.ai/docs/troubleshooting |
| Windows WSL Guide | https://www.mintlify.com/anomalyco/opencode/windows-wsl |

### Windows Performance

| Topik | URL |
|-------|-----|
| Dev Drive announcement | https://blogs.windows.com/windowsdeveloper/2023/06/01/dev-drive-performance-security-and-control-for-developers |
| Defender Performance Mode | https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint-antivirus-performance-mode |
| Windows Dev Performance issues | https://github.com/microsoft/Windows-Dev-Performance/issues/17 |
| Defender exclusions for devs | https://wsoft.se/2020/03/05/useful-windows-defender-exclusions-to-speed-up-development-environment/ |
| TCP/IP optimization | https://learn.microsoft.com/en-us/windows/win32/winsock/tcp-ip-characteristics-2 |
| Nagle's Algorithm | https://en.wikipedia.org/wiki/Nagle%27s_algorithm |
| NTFS small files performance | https://superuser.com/questions/1527818/improving-ntfs-performance-for-small-files |

### Bun Runtime

| Topik | URL |
|-------|-----|
| bun install Windows 2x faster | https://bun.com/blog/release-notes/bun-v1.1.10 |
| bun install Windows slow | https://github.com/oven-sh/bun/issues/18715 |
| spawnSync performance | https://github.com/oven-sh/bun/issues/25839 |
| Spawn CPU usage fix | https://github.com/oven-sh/bun/pull/19105 |

### Benchmark & Perbandingan

| Topik | URL |
|-------|-----|
| Bun vs Node spawn performance | https://blog.val.town/blog/node-spawn-performance |
| Bun 1.3 vs Node 22 benchmark | https://mashblog.com/posts/bun-node-22 |
| Goose AI agent Windows optimization | https://dev.to/mohammed_thaha/boosting-goose-performance-on-windows-real-benchmarks-power-tweaks-and-results-54gf |
| Next.js local dev optimization | https://nextjs.org/docs/app/building-your-application/optimizing/local-development |

---

## 9. Catatan Penting

### Yang TIDAK Boleh Dilakukan

1. **JANGAN** set `%TEMP%` ke RAM Disk — menyebabkan OpenCode hang total ([Issue #11657](https://github.com/anomalyco/opencode/issues/11657))
2. **JANGAN** jalankan 2 instance OpenCode di directory yang sama — menyebabkan hang
3. **JANGAN** disable Windows Defender sepenuhnya — gunakan exclusion saja
4. **JANGAN** buka OpenCode dari parent directory yang berisi banyak repo
5. **JANGAN** gunakan plugin tanpa pin versi

### Yang HARUS Dilakukan Secara Berkala

1. Update OpenCode ke versi terbaru (performance fixes terus dirilis)
2. Update Bun ke versi terbaru (`bun upgrade`)
3. Bersihkan session storage lama jika mulai lambat
4. Monitor disk usage folder `.cache/opencode` dan `.config/opencode`
5. Restart OpenCode jika session sudah sangat panjang (memory leak issue)

### Versi OpenCode yang Relevan

| Versi | Fix Penting |
|-------|-------------|
| 0.2.25 | Awal support Windows |
| 0.3.21 | TUI performance improvements |
| 1.0.x | Migrasi ke OpenTUI (Zig-based) |
| 1.1.53+ | Fix oh-my-opencode postinstall di Windows |
| 1.4.x+ | Ripgrep WASM (bisa lambat di startup) |

---

> **Dokumen ini adalah PLAN. Implementasi dilakukan dengan menjalankan langkah-langkah di Section 4 secara berurutan, atau menggunakan script otomasi di Section 5.**
>
> **Terakhir diupdate**: 4 Mei 2026
