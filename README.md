# A.S.E.P. — Installer Landing Page

Halaman landing page & distribusi one-line installer untuk **[A.S.E.P. (Audit Sistem & Evaluasi Proteksi)](https://github.com/A-S-E-P/Audit-Sistem-Evaluasi-Proteksi)**.

## Struktur Repositori

```text
asep.github.io/
├── index.html          # Landing page interaktif (OS auto-detect, copy-paste, referensi CLI & 17 modul OWASP)
├── install/
│   ├── install.ps1     # One-line installer Windows PowerShell
│   ├── install.cmd     # One-line installer Windows CMD
│   ├── install.bat     # Installer Windows lokal/remote
│   ├── install.sh      # One-line installer macOS & Linux
│   ├── uninstall.ps1   # Uninstaller Windows
│   └── uninstall.sh    # Uninstaller macOS & Linux
├── LICENSE             # Lisensi MIT
└── README.md
```

## Quick Install

- **Windows (PowerShell)**:
  ```powershell
  irm https://raw.githubusercontent.com/A-S-E-P/Audit-Sistem-Evaluasi-Proteksi/main/installers/install.ps1 | iex
  ```
- **Windows (CMD)**:
  ```cmd
  curl -fsSL https://raw.githubusercontent.com/A-S-E-P/Audit-Sistem-Evaluasi-Proteksi/main/installers/install.cmd -o install.cmd && install.cmd && del install.cmd
  ```
- **macOS & Linux**:
  ```bash
  curl -fsSL https://raw.githubusercontent.com/A-S-E-P/Audit-Sistem-Evaluasi-Proteksi/main/installers/install.sh | bash
  ```

## Mengaktifkan GitHub Pages

1. Buka **Settings → Pages** pada repositori ini.
2. Pilih **Source: Deploy from a branch**, lalu pilih branch **`main`** dan folder **`/ (root)`**.
3. Klik **Save**.

> **Catatan:** Karena nama organisasi GitHub adalah `A-S-E-P`, repositori bernama `asep.github.io` akan tayang di `https://a-s-e-p.github.io/asep.github.io/`. Jika ingin domain root `https://a-s-e-p.github.io/`, cukup ubah nama repositori menjadi `A-S-E-P.github.io`.
