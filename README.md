# DrivePulse

**A steady check on your drives' health and your files' integrity.**

DrivePulse is a local, Windows-based toolkit for monitoring external storage. Like a pulse check in medicine, it gives a quick, reliable reading of whether your drives and data are in good condition. It brings together three independent applications that answer three different questions.

## Applications

| Application | Question it answers | What it does |
|---|---|---|
| **Scanning Tool** | Have my files changed? | Verifies file integrity against a stored baseline using BLAKE3 (via FastFileCheck in WSL), with an independent SHA-256 safe scanner, optional Diffoscope backup comparison, and a metadata-only offline ledger (PDF, HTML, CSV). |
| **Hard Drive Monitor** | Is the drive physically healthy? | Collects SMART data with `smartctl`, assesses health, runs a read-only full-disk bad-block scan and read-speed benchmark, and generates standalone HTML reports with history and trends. |
| **Hard Drive Dashboard** | How do my reports compare with the live drive? | Combines PDF report inventory (Windows OCR) with live Windows readings, matches reports to physical drives, compares values side by side, and exports to CSV. |

## Key Features

### Scanning Tool
- Discovers USB disks and volumes through PowerShell/CIM
- Full scan creates a baseline; Quick scan verifies against it
- Checkpoints allow interrupted baseline scans to continue
- Optional Diffoscope comparison of a changed file against a backup
- Independent SHA-256 safe scanner with append-only JSON Lines output
- Metadata-only file and folder listings in PDF, HTML, and CSV

### Hard Drive Monitor
- SMART collection with serial and capacity identity verification
- Health verdicts based on SMART results and confirmed read errors
- Read-only bad-block scan with resume after interruption
- Read-speed benchmark (kept separate from the health verdict)
- Temperature monitoring during scans
- Standalone HTML reports with comparison to previous checks

### Hard Drive Dashboard
- Local PDF report inventory with Windows OCR for disk ID
- Live Windows readings for connected USB disks
- Report-to-drive matching with confirmation for weak matches
- Side-by-side comparison, editing, search, and filtering
- Validated PDF upload and CSV export

## Design Principles

- **Read-only by design:** scanned source drives are never modified.
- **Conservative interpretation:** unknown stays *Unknown*, missing readings are never replaced with zero, and a stopped or errored scan is never reported as a clean verification.
- **Identity validation:** SMART data and reports are linked to a drive only through verified serial, capacity, or confirmed matches.
- **Local only:** no cloud uploads, no third-party services, no network exposure.
- **Secure boundaries:** per-process API tokens, path validation, and upload checks (name, type, signature, size, duplicates).

## Requirements

- Windows with PowerShell
- Python 3.9+ (standard library only for the Scanning Tool and Hard Drive Monitor)
- [`smartctl`](https://www.smartmontools.org/) from smartmontools (SMART access and surface scans require an elevated terminal)
- WSL Ubuntu with FastFileCheck (Scanning Tool, BLAKE3 hashing only)

## Documentation

📄 [Full Technical Documentation (PDF)](Three_Tools_Professional_Documentation.pdf)

Covers architecture, workflows, data handling, testing approach, and the technical challenge and response register for all three applications.

## Important Notes

- Quick scan is metadata-assisted and is **not** a full content reread. Use a Full scan for complete content verification.
- A passing SMART check does not guarantee a drive will not fail. These tools are **not a substitute for backups**.
- A file-integrity check, a drive-health check, and a report comparison are different things. Passing one does not prove the others.
- Live hardware readings depend on the drive, USB bridge, and Windows support. Unavailable values are shown as *Not reported*.

## Acknowledgements

Built with the help of FastFileCheck, [smartmontools](https://www.smartmontools.org/), and [Diffoscope](https://diffoscope.org/). Please check each project's license.

## Author
ManikandanF1
