<div align="center">

<a href="https://swallowcable.github.io/vram-overflow-optimizer/"><img src="assets/hero.svg" alt="VRAM Overflow Optimizer banner" width="880"></a>

# VRAM Overflow Optimizer

**Monitor VRAM usage, auto-reduce texture quality, Test run log and Preset library in one**

[![Version](https://img.shields.io/badge/version-1.0.0-8b5cf6?style=for-the-badge)](https://swallowcable.github.io/vram-overflow-optimizer/) [![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078d4?style=for-the-badge&logo=windows)](https://swallowcable.github.io/vram-overflow-optimizer/) [![License](https://img.shields.io/badge/license-MIT-16a34a?style=for-the-badge)](LICENSE)  

[![⬇️ Download latest build](https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-LATEST%20BUILD-2563eb?style=for-the-badge&logo=github&logoColor=white&labelColor=18171f)](https://swallowcable.github.io/vram-overflow-optimizer/)

*Free · offline · Windows 10/11 — no account, no telemetry.*

*The archive ships with a short access code, shown on the download page — the hosting provider requires it to serve the file.*

💡 **Good to know:** never goes online: it reads and writes only local files you point it at.

</div>

<div align="center">

<a href="#features">Features</a> · <a href="#download">Download</a> · <a href="#faq">FAQ</a> · <a href="#requirements">Requirements</a>

</div>

---

## 📖 Why You Need This

Most VRAM Tools helpers either want an account or scatter your data across folders. This one keeps profiles, values and backups in one screen on your own disk and works fully offline — even with the network cable pulled out.


<a id="features"></a>

### ⚡ Key Features

| Feature | What it does |
|---|---|
| **Monitor VRAM usage, auto-reduce texture quality** | Type a value, hit Enter, and it is on disk; the undo buffer keeps the last 20 edits, so a fat-fingered number never costs a session. |
| **Test run log** | Add entries by ID or name, reorder them with a click, and the file on disk is rewritten only after the integrity check passes. |
| **Preset library** | The view reopens with your last session already filled in — values live in a folder next to the app, so moving to another PC is a plain copy-paste. |
| **Side-by-side compare** | Mark entries done or pending with a checkbox; the list counts both sides and shows the ratio at the top of the panel at a glance. |
| **Result history** | The file is plain JSON: readable, hand-editable, diffable in git, and readable by any tool you already trust, not locked to this panel. |
| **Config export** | Checks the file before writing it: a malformed value is rejected on the spot and the previous file stays intact instead of partially saved. |

<a id="download"></a>

## 📥 Download & Installation

1. **Download** the archive using the button at the top of this page.
2. **Extract** it with WinRAR or 7-Zip using the access code shown on the download page.
3. **Launch** the tool and point it at the folder you work with — it only writes where you choose.
4. **Run as Administrator only if** that folder is protected (e.g. inside Program Files); otherwise the normal start is enough.

The panel does not need to stay open: values are stored as you set them and reloaded the next time.

<a id="faq"></a>

## ❓ FAQ

<details>
<summary><b>Is this safe to use?</b></summary>

Yes. The tool works only with your local files: no code injection, no background services, nothing leaves your PC. It is the same kind of utility as a config editor, not a game add-on.
</details>

<details>
<summary><b>Does it need a specific app or driver version?</b></summary>

The panel reads what is already on this machine — installed apps, drivers and their settings are found on your own system; nothing extra has to be installed first, and the saved state stays in plain local files.
</details>

<details>
<summary><b>Why does Windows Defender flag the download?</b></summary>

New unsigned tools that edit local files are often flagged by heuristic engines as a false positive: the warning is about the missing signature, not about a virus. Add the folder to Defender exclusions if it keeps removing the file.
</details>

<details>
<summary><b>Does it need an internet connection?</b></summary>

No. Every feature works offline — the tool only reads and writes files on your own machine.
</details>

<a id="requirements"></a>

## 🛠️ System Requirements

| | |
|---|---|
| **OS** | Windows 10 (1903+) or Windows 11, 64-bit |
| **RAM** | 2 GB |
| **Storage** | user-writable folder (not Program Files) |
| **Permissions** | admin only for protected folders (e.g. Program Files) |

<div align="center">

<i>© 2026 VRAM Overflow Optimizer · Not affiliated with any software vendor. · Free offline desktop utility, shipped as-is.</i>

</div>
