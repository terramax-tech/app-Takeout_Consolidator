# app-Takeout_Consolidator
Google Colab GUI for cloud-to-cloud extraction, deduplication, SHA-256 integrity verification, and audit reporting of multi-part Google Takeout archives directly within Google Drive.


### GitHub Repository Description

> **Google Colab GUI for cloud-to-cloud extraction, deduplication, SHA-256 integrity verification, and audit reporting of multi-part Google Takeout archives directly within Google Drive.**

-----

### `README.md` File Content

``` markdown
# 📦 TakeoutConsolidator

A high-performance, cloud-native Google Colab GUI application designed to merge, deduplicate, verify, and consolidate multi-part Google Takeout archives directly within Google Drive without requiring local file downloads or re-uploads.

---

## 🌟 Key Features

- **Cloud-to-Cloud Execution:** Operates entirely on Google’s cloud servers—no local bandwith usage, disk space overhead, or file transfers required.
- **Interactive GUI Interface:** Built with `ipywidgets` to provide path entry, dynamic controls, pre-flight checks, and execution status without editing code.
- **Pre-Flight Storage & Quota Analysis:** Calculates total compressed and uncompressed archive payloads before extraction and verifies against remaining Google Drive quota.
- **File-Level Deduplication Engine:** Uses SHA-256 hashing to compare incoming archive files against existing destination items, skipping exact duplicates and preserving storage.
- **Cryptographic Integrity Verification:** Verifies extracted disk files against computed in-memory SHA-256 hashes to guarantee corruption-free extractions.
- **Automated Audit Reporting:** Generates comprehensive CSV and HTML manifest reports detailing processed files, skipped duplicates, bytes saved, and file hashes.
- **Opt-In Source Archive Cleanup:** Offers a secondary, double-confirmed cleanup phase to safely remove original `.zip` archives after verification succeeds.

---

## 🚀 Quick Start

### 1. Open in Google Colab
Click the badge below or open [Google Colab](https://colab.research.google.com/) and create a new notebook.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

### 2. Add Code
Copy the contents of `Takeout_Consolidator_Pro.py` into a notebook cell.

### 3. Run the Cell
Press `Ctrl + Enter` (or click the **Play** button). Follow the on-screen UI:
1. **Set Paths:** Specify your source directory containing `.zip` Takeout files and target destination directory.
2. **Inspect:** Click **1. Inspect Path & Storage Quota** to validate available storage space.
3. **Consolidate:** Click **2. Start Consolidation** to execute extraction, deduplication, and verification.
4. **Clean Up (Optional):** Enable the cleanup checkbox and click **3. Delete Original Source Archives** to remove source `.zip` files once verification completes.

---

## 🛠️ System Workflow & Architecture

```

\[ Google Takeout .zip Files \]
│
▼
┌──────────────────────┐
│ 1. Storage Inspection│ ──► Verify storage quota & estimate uncompressed size
└──────────────────────┘
│
▼
┌──────────────────────┐
│ 2. Stream Extraction │ ──► Read archive files stream-by-stream
└──────────────────────┘
│
▼
┌──────────────────────┐
│ 3. Deduplication     │ ──► Compute SHA-256; skip identical files
└──────────────────────┘
│
▼
┌──────────────────────┐
│ 4. Disk Verification │ ──► Validate disk hash vs memory hash
└──────────────────────┘
│
▼
┌──────────────────────┐
│ 5. Audit Reporting   │ ──► Output HTML & CSV manifest logs
└──────────────────────┘
│
▼
┌──────────────────────┐
│ 6. Source Cleanup    │ ──► Opt-in deletion of source .zip archives
└──────────────────────┘

``` 

---

## 📊 Audit Reports

After consolidation completes, the tool generates two audit reports in the destination directory:

- **`Consolidation_Report_YYYYMMDD_HHMMSS.csv`**: A structured raw manifest listing file paths, verification statuses, byte sizes, SHA-256 hashes, and source archive names.
- **`Consolidation_Report_YYYYMMDD_HHMMSS.html`**: A formatted visual report featuring summary statistics and a filterable color-coded file breakdown.

---

## 🔒 Security & Data Privacy

- **Zero Exfiltration:** The script runs entirely within your personal Google Colab runtime and interacts exclusively with your mounted Google Drive instance.
- **Non-Destructive Defaults:** Source archive deletion is strictly opt-in and disabled by default. Deletion buttons remain inactive until extraction succeeds without errors.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

```
