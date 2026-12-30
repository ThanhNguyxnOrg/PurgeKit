# Changelog

All notable changes to this project will be documented in this file.

## [1.4.0] - 2026-11-14

### 🧹 Leftover & Autoruns Coverage
* Remnant scans now cover four additional ASEP surfaces beside Run/RunOnce, services, scheduled tasks, firewall rules and COM/MSI orphans: Active Setup `Installed Components` (`StubPath`, HKLM + Wow6432Node), Winlogon `Shell`/`Userinit`/`TaskMan`/`AppSetup` overrides, `AppInit_DLLs` lists and `BootExecute` (`REG_MULTI_SZ`).
* A shared `remnant_score` matcher (install-directory hit outranks a name-token hit; tokens must be ≥3 characters) keeps the new sources consistent with the existing scoring.

### 🔬 Leftover Matching
* Fuzzy name matching gains a transposition-tolerant **Sift4** tier — a char-indexed port validated against the reference implementation's vectors. A swapped character pair now costs about one edit, so `obsstudoi` matches `obsstudio`; the ≥6-character gate and the strict mode for personal folders are preserved.

### 📦 App Inventory & Store
* Installer-family detection on ARP entries: `{GUID}` keys or `WindowsInstaller=1` → **MSI**; `"Inno Setup:"` value names → **InnoSetup**; `"Steam App "` keys → **Steam**; `uninst.exe` / `uninst64.exe` / `uninsNNN.exe` → **NSIS**; Store rows report **Appx**. The family participates in the derived-cache fingerprint (bumped to v4) and shows as a badge on app rows.
* Store rows gained an **Open in Store** action; the backend `open_store_page` command validates the package family name and launches `ms-windows-store://pdp/?PFN=...`, so the webview can never open arbitrary URIs.

### 📡 Active Tracker
* USN records are gated by reason: only creations, unnamed/named data writes and renames are recorded (handle-close and metadata-only noise is dropped; deletes stay excluded).
* `RENAME_OLD_NAME` / `RENAME_NEW_NAME` records pair by file id and report the rename once under its **new** path; an unpaired old name is flushed instead of being dropped.

### 🐚 CLI (`purgekit-cli`)
* New documented commands: `wsl list|compact|sparse`, `cache prune [tools...] [--all]` and `clean-path [--prune-broken]`.
* The WSL shrinker and the dev-cache pipeline were split into AppHandle-free cores (`compact_vhdx_core`, `prune_dev_tool_cache`, …) so the CLI and the UI share one implementation; the Tauri commands remain thin event-emitting wrappers.
* `clean` flags now match the shipped interface (`--dry-run`, `--min-score`, `-y/--yes`); failures exit non-zero for scripting.

### ⚙️ Settings
* Machine-wide overrides via `HKLM\SOFTWARE\PurgeKit\ConfigOverride` (WizTree-style): `scan_level`, `backup_before_delete`, `create_restore_point`, `enable_undocumented_force_unlock` and `project_scan_paths` (semicolon list) are applied on load and win over `settings.json`; unknown or invalid values are ignored.

### 🛡️ Safety & Verification
* All new scanners keep the shared safety gates (path/registry allowlists, quarantine policy, scan-bound deletion) and the CLI stays admin-required.
* CI (windows-latest `cargo check` + frontend `svelte-check`) is green for this release; new unit tests cover the Sift4 port (reference vectors incl. Unicode), the Sift4 tier, USN reason gating and rename pairing, installer classification, cache-path containment and override parsing.

### 📚 Documentation
* Synced `CLI.md`, `INSTALLATION.md`, `DEVELOPMENT.md`, `STARTUP_MANAGER.md`, `CONFIGURATION.md`, `FEATURES.md`, `ACTIVE_TRACKER.md` and `SECURITY_UAC.md` with the shipped behavior, and documented the registry overrides.

## [1.3.1] - 2026-11-10

### Bug Fixes and Performance

- adapt MFT parsing to current crate API ([e4f1721](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/e4f1721535189bedcab5321e5eea95d1c9aec248))
- copy MFT metadata before iterator borrow ends ([48df668](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/48df6687cd3eee8347a05217c35ad1eba175f26e))

## [1.3.0] - 2026-10-29

### 💽 Disk Space & WizTree Parity
* Nested treemap with labels, allocated/logical weighting, free-space tile, small-file grouping, breadcrumbs, double-click zoom and Up navigation.
* Largest-files, file-types and duplicate views; name/path filtering, extension filters, include/exclude paths and configurable result limits.
* CSV/TSV import plus CSV/TSV export with current-view/all-matches scope, direct folder totals, created/last-accessed dates, parent %, MFT record numbers and drive-size information.
* Full file-types CSV export, treemap PNG and self-contained HTML reports.
* Versioned `.pkmft` dumps and read-only WizTree `.MFT` import, including raw MFT records, the `VOLDATA2` footer, volume metadata and folder-subtree selection.

### ⚡ MFT Performance & Reliability
* Parallel MFT record parsing for file dumps (64 MB chunks) and live volume reads (4 MB chunks).
* 64 KB aligned volume reader fixes `ERROR_INVALID_PARAMETER` on raw NTFS handles.
* Breadth-first tree budgeting keeps all top-level folders visible on large scans.
* A 3.15 GB WizTree dump loads in about 52 seconds in the debug UI (down from 184 s); a live `C:\Windows` folder scan completes in 51 seconds.
* Live elevated C: dump and `C:\Windows` folder scans were validated end-to-end.

### 🎨 Application Inventory & UI
* Unified desktop, Store, CLI, toolchain and portable inventory with source/category filters and bulk actions.
* 137/138 app rows now resolve logos; only the `vs_CoreEditorFonts` font component has no application icon.
* 12/15 Startup entries resolve logos; the remaining three are stale targets and are flagged with a warning.
* Removed app-name icon special cases; GitHub CLI and Go now resolve through the generic DisplayIcon/shortcut/install-folder/PATH pipeline.
* Environment variables are expanded in Startup commands before target and icon resolution.
* Install dates for 137/138 rows via registry dates and install-folder/uninstaller creation fallback.
* Semantic light/dark contrast tokens, readable action colors, icon frames for white/transparent logos and responsive 900x600 layouts.

### 🔐 Safety & Data Integrity
* Project Sweeper deletion is bound to the last scan result; unscanned paths are rejected.
* Elevated uninstallers, startup entries, quarantine restores, toolchain/CLI removals and MFT volume reads retain their path, signature and allowlist gates.
* Imported disk dumps remain read-only until a live rescan; quarantine is disabled for imported views.
* Raw `.MFT` and `.pkmft` dumps are git-ignored to prevent accidental repository bloat.

### 📚 Documentation & Tests
* Added the Disk Space/MFT guide and synchronized README, FEATURES, ARCHITECTURE, CHANGELOG and release workflow documentation.
* `cargo test --lib`: 120 passed, 4 ignored; `cargo check --bins`, `svelte-check` and production build remain clean.
* Light/dark/narrow UI passes and Markdown link checks completed with no broken relative links.

## [1.2.1] - 2026-10-07

### 🐛 Bug Fixes & Reliability Enhancements
* **🚀 CI/CD Release Pipeline Recovery**:
  - Fixed syntax error in `.github/workflows/release-windows.yml` by explicitly setting `shell: bash` on the `Ensure Git Tag Exists` step, preventing PowerShell parser failures on `windows-latest` runners.
* **🔎 Quoted Paths Parsing in PATH Cleaner**:
  - Sanitized double-quoted directory paths (e.g., `"C:\Program Files\Git\cmd"`) in `path_cleaner.rs` prior to `Path::is_dir()` validation, fixing false-positive "Directory does not exist" detections and preventing accidental deletion of valid system paths.
* **🛡️ Canonical Machine-Wide System PATH Priority**:
  - Prioritized reading System PATH (`HKLM`) before User PATH (`HKCU`), ensuring machine-wide paths are treated as canonical and only redundant user-scoped entries are flagged for deduplication cleanup.
* **🔒 Admin Elevation Pre-flight Gate**:
  - Enforced administrative privilege pre-flight validation in `PathCleanerTab.svelte` before persisting changes, preventing partial state mutations where User PATH is saved but System PATH fails with Access Denied.
* **📁 Boundary Hardening in Project Sweeper**:
  - Normalized path delimiters and blocked direct scanning and sweeping inside `Program Files`, `Program Files (x86)`, `ProgramData`, and `Windows` system roots in both `ProjectSweeperTab.svelte` and `project_sweeper.rs` to protect installed application binaries (`bin`, `obj`, `node_modules`).
* **⚙️ Uninstaller Exit Code Verification**:
  - Added strict child exit status checks for both UWP `Remove-AppxPackage` and standard Win32 uninstallers in `commands.rs`, ensuring uninstallation errors are properly bubbled up to the user.

---

## [1.2.0] - 2026-10-07

### 🔒 Enterprise Security Hardening & Fail-Safe Defaults
* **🛡️ Centralized Win32 Safety Primitives (`winutil.rs`)**:
  - Centralized all Win32 safety primitives (canonicalization, environment variable expansion, protected paths blacklist, critical service protection, and executable path extraction).
  - Enforced strict case-insensitive path comparisons and extended prefix canonicalization (`\\?\`) preventing TOCTOU and directory traversal bypasses.
* **🚧 System PATH Zeroing Defense**:
  - Implemented fail-safe guards in both backend (`path_cleaner.rs`) and frontend (`PathCleanerTab.svelte`) that strictly forbid wiping the Windows System PATH completely.
* **🛡️ Uninstaller Privilege Escalation Bypass Prevention**:
  - Pre-expanded environment variables (`%VAR%`) in uninstaller command strings prior to inspecting user-writable locations and checking Authenticode file signatures (`WinVerifyTrust`).
* **💉 Shell Injection Defense in DevTools Rules**:
  - Added strict character whitelisting and command validation to `devtools_rules.json` execution (`scan_dev_tools` and `get_single_dynamic_cache_path`) to eliminate arbitrary command injection vectors.
* **📁 Insecure Path Fallback Remediation**:
  - Replaced fallback to current working directory (`.`) or shared temp folder with secure user profile roaming directories (`%USERPROFILE%\AppData\Roaming` / `Local` or `C:\Users\Public`), isolating SQLite databases and settings.

### ⚡ Performance & Reliability Optimizations
* **🚀 Fast Locker Direct Branching**:
  - Optimized file/folder deletion in `locker.rs` by checking `path_buf.is_dir()` directly before attempting deletion, eliminating failing `remove_file` system call roundtrips on directories.
* **🧩 Robust Quotes & Arguments Parsing in Autoruns**:
  - Replaced ad-hoc whitespace splitting in `autoruns.rs` (which erroneously truncated paths like `"C:\Program Files\App\app.exe" --arg` to `C:\Program`) with robust centralized `extract_executable_path`.
* **💾 Database & Snapshot Synchronization**:
  - Aligned database schema columns (`reg_count`, `file_count`) across SQLite and JSON snapshot records, preventing schema mismatches in the snapshot engine.
* **📦 Quarantine Sandbox Containment**:
  - Added strict canonical path boundary checks in quarantine restoration and permanent deletion to ensure items strictly reside within the designated quarantine directory.
  - Skipped symlinks and directory junctions during quarantine directory copying to avoid recursion leaks.

---

## [1.1.0] - 2026-06-14

### 🔒 Security Hardening & LPE Prevention
* **🛡️ Secure PATH Utility**: Implemented a centralized secure system PATH lookup querying admin-writable `HKLM` hives, overriding the PATH variable in all spawned process executions (PowerShell, CMD, WSL, DiskPart, XCopy, Registry Export) to block path hijacking attacks.
* **🚧 Confinement & Safety Gates**:
  - Integrated `winutil::is_safe_to_delete` checks into dev tool cache purging and CLI package uninstallation workflows.
  - Added strict path confinement (`is_in_startup_dir` and `is_in_tasks_dir`) to restrict file operations in Startup Manager to valid directories, returning `Access Denied` on unauthorized paths.
  - Safe Unicode and UWP package name parsing to prevent crashes/panics on multi-byte characters in uninstall strings.
* **📂 Dotfolder Repository Protection**: Remnants scans now strictly ignore dotfolders/dotfiles (like `.git`, `.vscode`, `.idea`, `.gradle`) inside sensitive user directories (`Desktop`, `Documents`, `Downloads`), protecting local code repos and IDE configurations from accidental cleanup.

### ⚙️ Dynamic Developer Tools Rules
* **📝 Data-Driven Configuration**: Dev tools definitions are now loaded dynamically from `%LOCALAPPDATA%\PurgeKit\devtools_rules.json` (auto-created with 16 defaults if missing).
* **⚡ Template Resolution**: Supports environment templates (`{APPDATA}`, `{LOCALAPPDATA}`, `{USERPROFILE}`) and dynamic cache command resolution.
* **🛡️ Safe Fallback Purging**: Custom user rules bypass command execution entirely to prevent LPE. Instead, they trigger secure direct directory purging using safe deletion gates.

### 🚀 Advanced Startup Manager & Scheduled Tasks
* **🔍 Registry Hives Expansion**: Expanded Startup Manager scanning to cover `Wow6432Node` user run keys and legacy `RunServices`/`RunServicesOnce` hives under both `HKCU` and `HKLM`.
* **⏰ Logon & Boot Scheduled Tasks**:
  - Recursively scans `C:\Windows\System32\Tasks` for Scheduled Tasks triggered at boot/logon.
  - Parses XML task actions safely for `<Command>`, `<Arguments>`, and COM `<ClassId>` actions.
  - Supports enabling/disabling tasks by appending/removing `.disabled` to task files under strict Admin validation.

### 🐛 GitHub Integration & Reporting
* **📝 Dynamic Bug Reporting**: Split reports into dedicated Bug Reports (automatically gathers OS version, Admin status, and app version for GitHub pre-population) and Feature Suggestions.

---

## [1.0.0] - 2026-06-11

### 🎉 Welcome to PurgeKit v1.0.0! 🚀

We are thrilled to announce the first stable release of **PurgeKit** – the ultimate developer-focused system uninstaller and deep cleaner built for Windows 10 & 11! 🛡️💻

PurgeKit is specifically designed to go beyond typical Windows uninstallers, ensuring that developer caches, build directories, compilers, virtual disks, and broken environment variables are surgically cleaned from your machine.

---

### 🔥 Major Feature Showcases

#### 🧹 1. Apps Manager & Bulk Silent Uninstaller
* **📦 Complete App Registry Crawlers**: Detects standard Win32 applications and UWP Windows Store packages with elevated registry scans.
* **⚡ Silent Uninstallation**: Automates uninstallation using silent/quiet flags so you don't have to click "Next" repeatedly.
* **🔍 Remnant Deep Scan**: Scans standard directories (`AppData`, `ProgramFiles`, `ProgramData`) and registry keys (`HKLM`, `HKCU`) to purge leftovers automatically.

#### 🗂️ 2. Universal Project Sweeper
* **📂 Directory Crawling**: Instantly scans your workspace folders for bulky dependencies (`node_modules`, `target`, `venv`, `.vs`, etc.).
* **📈 Size Estimation**: Visualizes exactly how much disk space is wasted on build artifacts before cleaning.
* **🎥 Live Events Stream**: Outputs real-time Tauri/Rust walkdir log events directly to the UI.

#### 🐋 3. WSL2 Virtual Disk Shrinker
* **💾 VHDX Compaction**: Safely shrinks bloated Windows Subsystem for Linux (WSL2) `ext4.vhdx` virtual disks using native Windows `diskpart`.
* **⚙️ Sparse Mode Toggle**: Easily enables/disables the NTFS sparse property on your WSL disks to restrict auto-bloat.
* **📜 Compact Log Viewer**: Live stdout stream of the compaction process in a retro-terminal UI.

#### 🛠️ 4. Toolchain Version Sweeper
* **🦀 Rustup Manager**: Scans and uninstalls unused/obsolete toolchains, target architectures, and cargo build directories.
* **🟢 Node.js Version Sweeper**: Detects and purges unused NVM or FNM Node.js runtimes.

#### 🖥️ 5. PATH Environment Cleaner
* **🔗 Broken Link Auto-Detect**: Identifies invalid, non-existent directory paths clogging your User and System `PATH`.
* **✨ Deduplication**: Instantly highlights and removes duplicate entries to clean up Windows environment variables safely.

---

### 📸 Technical Underpinnings

* **💾 Snapshot Diff Engine**: Takes a system-wide baseline snapshot of your Registry and filesystem, runs the app installer, and compares the differences (powered by SQLite and HashSets) to track every file added.
* **📡 Active Installation Tracker**: Hooks into the NTFS USN Journal using Win32 FFI to capture real-time file creation events as they occur.
* **🛡️ Quarantine Safe-Guard**: Every registry key deleted is exported to a `.reg` file, and files are copied to a secure Local AppData quarantine folder before erasure. Easily restore anything with one click.
* **🔐 UAC Manifest Elevation**: Includes Windows elevation manifests to ensure registry/diskpart actions run under secure Admin privileges.

---

### 🔧 Fixes & Optimizations
* **📱 Interface Responsiveness**: Fully responsive, liquid-grid dashboard supporting compact multi-tasking modes.
* **⚡ Rust Performance**: Low-overhead Win32 API interactions for ultra-fast NTFS USN tracking.
* **🛠️ Bugfix**: Resolved invalid nesting in Svelte Dev Tools dashboard wrapper.

---

### 📥 Installation Guide
1. Download `PurgeKit_x64_en-US.msi` or `PurgeKit_x64-setup.exe` from the assets below.
2. Run the installer and grant **Administrator Privileges** when prompted (required for DiskPart & Registry operations).
3. Open PurgeKit from the Start Menu and start cleaning! 🚀

---
<sub>Made with ❤️ by the **ThanhNguyxnOrg** team. Feel free to open issues or contribute!</sub>

## [1.4.1] - 2026-11-21

### Bug Fixes and Performance

- keep the quarantine copy when directory removal fails (#60) ([11e2e04](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/11e2e04b17ee2ac4cf5a376f3b78daf2d0c058c9))
- refuse per-user uninstall commands when elevated and allowlist msiexec (#62) ([3e9fec3](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/3e9fec3dda8b66193da86e406f28f9c408afc5a0))

## [1.5.0] - 2026-11-23

### Features

- verify duplicate contents before quarantine (#61) ([3ca38d8](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/3ca38d8101b86fca552aeb212c1edd00234723aa))

### Other changes

- ci: run Rust safety tests on Windows against temporary data (#63) ([ec17974](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/ec17974acceb838c6763d287b6861589d422dbf0))
- docs: use real purgekit-cli binary name and lead CLI section with --dry-run (#64) ([4c30505](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/4c30505913045784cb61d821185cca1dd295c3ea))

## [1.5.1] - 2026-12-09

### Other changes

- build(deps): bump the frontend-dependencies group with 4 updates (#67) ([00954cb](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/00954cbc6d0ef79ce4a1a747f05b23c0ee047cd2))
- build(deps): bump the rust-dependencies group (#66) ([819e21e](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/819e21e5b9ffb3b363781dac50cffb293f961895))
- build(deps): bump cookie from 0.18.1 to 0.18.3 in /src-tauri (#68) ([7e9a11a](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/7e9a11adb92618f382412d96cd17aad942fa8799))
- build(deps): bump the frontend-dependencies group with 7 updates (#70) ([4d0945d](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/4d0945d3d43eece12a63be82d07b121cc4c0fcfe))
- build(deps): bump the rust-dependencies group (#69) ([258b8af](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/258b8afeacf174489f133eaea1b7eff85241f15b))
- Upgrade SvelteKit and resolve peer dependencies ([a76ce95](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/a76ce95e1cea534eeb2fdb5a8f2b335d5daffdbd))
- build(deps): bump the frontend-dependencies group with 5 updates (#72) ([c4f93c7](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/c4f93c7671d33d359fb989e4388441957f460226))
- build(deps): bump the rust-dependencies group (#73) ([c1fca09](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/c1fca093e017aa992faefbf8d2f0637a6ac7ae59))

## [1.5.2] - 2026-12-17

### Other changes

- build(deps): bump the frontend-dependencies group with 7 updates (#76) ([99cad60](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/99cad60e1319123a382d925badb070265887076c))
- build(deps): bump the rust-dependencies group (#75) ([ef565f0](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/ef565f0a5722ebed7b91e64b8d55acf77fc064d2))

## [1.5.3] - 2026-12-23

### Other changes

- build(deps): bump walkdir in /src-tauri in the rust-dependencies group (#78) ([091162b](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/091162bc73c4d3195d80bd5d8373c61b6dc8a4d8))
- build(deps): bump the frontend-dependencies group with 5 updates (#79) ([408d857](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/408d857a449a997d225d24c496e439b459ab47be))

## [1.5.4] - 2026-12-30

### Other changes

- build(deps): bump the rust-dependencies group (#81) ([c8e6c3b](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/c8e6c3be807113f06c4fdfa4ac5dd814ac98d5a9))
- build(deps): bump the frontend-dependencies group with 7 updates (#82) ([be0a53b](https://github.com/ThanhNguyxnOrg/PurgeKit/commit/be0a53b7e293d8ca2d5f902646c431874b943960))

