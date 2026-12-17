<p align="center">
  <img src="./docs/cover.jpg" alt="MoneyMaker Financial Intelligence Banner" width="100%" />
</p>

<h1 align="center">MoneyMaker</h1>

<p align="center">
  <strong>Corporate Valuation &amp; Quantitative Market Analysis</strong><br />
  Sistem analisis laporan keuangan korporasi, valuasi intrinsik saham, dan pemrosesan data pasar modal terstruktur untuk Bursa Efek Indonesia (IDX) serta pasar global.
</p>

<p align="center">
  <a href="#gambaran-umum">Gambaran Umum</a>
  &nbsp;&middot;&nbsp;
  <a href="#arsitektur-alur-analisis">Arsitektur</a>
  &nbsp;&middot;&nbsp;
  <a href="#tumpukan-teknologi">Teknologi</a>
  &nbsp;&middot;&nbsp;
  <a href="#panduan-menjalankan-secara-lokal">Instalasi</a>
  &nbsp;&middot;&nbsp;
  <a href="./LICENSE">Lisensi MIT</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12%2B-071121?style=flat-square&logo=python&logoColor=10B981" alt="Python 3.12+" />
  <img src="https://img.shields.io/badge/Package%20Manager-uv-071121?style=flat-square&logo=astral&logoColor=D4AF37" alt="uv" />
  <img src="https://img.shields.io/badge/Workflow-LangGraph-0D223D?style=flat-square&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/License-MIT-D4AF37?style=flat-square" alt="Lisensi MIT" />
</p>

---

## Gambaran Umum

**MoneyMaker** dibangun sebagai kerangka kerja riset pasar modal dan keuangan korporasi berbasis Python modern dengan manajemen dependensi deterministik (`uv`). Sistem ini memadukan ekstraksi dokumen laporan keuangan (PDF dan Excel), komputasi statistik kuantitatif, indikator teknikal, serta orkestrasi alur analisis bertingkat untuk menghasilkan ringkasan tesis investasi yang sistematis.

### Pilar Modul Analisis

1. **Orkestrator Analisis Utama:** Mengoordinasikan seluruh modul spesialis, menyatukan hasil fundamental dan teknikal, menghitung valuasi intrinsik (DCF, kelipatan pasar, serta kualitas keunggulan kompetitif), lalu merangkum tesis keputusan akhir.
2. **Modul Fundamental & Keuangan Korporasi:** Menganalisis laporan laba rugi, neraca, arus kas, rasio profitabilitas, likuiditas, solvabilitas, dan kualitas laba emiten.
3. **Modul Kuantitatif & Teknikal:** Menghitung indikator momentum dan tren (`ta`), regresi faktor dan beta (`statsmodels`), serta distribusi volatilitas dan risiko portofolio (`scipy` dan `scikit-learn`).
4. **Pengurai Dokumen Laporan Keuangan:** Mengekstrak tabel angka dan catatan kaki dari laporan tahunan maupun kuartalan berformat PDF dan Excel (`pdfplumber`, `pypdf`, `openpyxl`).

---

## Arsitektur Alur Analisis

```mermaid
flowchart LR
    A[Data Pasar & Laporan PDF Excel] --> B[Pengurai Dokumen & Pengambil Data]
    B --> C[Modul Fundamental & Rasio]
    B --> D[Modul Teknikal & Kuantitatif]
    C --> E[Orkestrator Valuasi & Sintesis]
    D --> E
    E --> F[Ringkasan Tesis Investasi & Risiko]
```

---

## Tumpukan Teknologi

| Kategori | Pustaka Utama | Fungsi dalam Sistem |
| :--- | :--- | :--- |
| Runtime & Manajemen Paket | Python 3.12+, `uv`, Hatchling | Lingkungan eksekusi modern dengan penguncian dependensi deterministik (`uv.lock`) |
| Orkestrasi Alur Kerja | `langgraph`, `langgraph-checkpoint-sqlite`, `google-genai` | Pengelolaan status graf analisis dan persistensi checkpoint lokal |
| Data Pasar & Kuantitatif | `yfinance`, `pandas`, `numpy`, `scipy`, `ta`, `statsmodels`, `scikit-learn` | Pengambilan data historis, indikator teknikal, regresi statistik, dan pemodelan risiko |
| Pengurai Dokumen | `pdfplumber`, `pypdf`, `openpyxl` | Ekstraksi tabel dan teks laporan keuangan emiten |
| Validasi & Pengujian | `pydantic`, `pytest`, `pytest-asyncio`, `ruff` | Validasi skema data ketat, pengujian otomatis, dan pemeriksaan kualitas kode |

---

## Struktur Direktori

```text
MoneyMaker/
├── docs/
│   └── cover.jpg                    # Cover banner repositori
├── src/
│   └── moneymaker/                  # Kode sumber utama paket Python
├── tests/
│   └── test_environment.py          # Uji verifikasi lingkungan & dependensi
├── .env.example                     # Templat konfigurasi kunci API lokal
├── .python-version                  # Pin versi Python proyek
├── pyproject.toml                   # Konfigurasi paket, pytest, dan ruff
├── uv.lock                          # Kunci versi dependensi deterministik
├── LICENSE                          # Lisensi MIT
└── README.md                        # Dokumentasi utama proyek
```

---

## Panduan Menjalankan Secara Lokal

1. Kloning repositori ke perangkat lokal:

```bash
git clone https://github.com/YerikhoArfensiasEffendi/MoneyMaker.git
cd MoneyMaker
```

2. Pasang seluruh dependensi secara deterministik menggunakan `uv`:

```bash
uv sync --frozen
```

3. Salin templat variabel lingkungan dan lengkapi kunci API pada `.env` (jangan pernah mengirim berkas `.env` ke Git):

```bash
cp .env.example .env
```

4. Jalankan pengujian dan pemeriksaan kualitas kode:

```bash
uv run pytest
uv run ruff check .
```

---

## Pengembang dan Lisensi

Dikembangkan oleh **[Yerikho Arfensias Effendi](https://github.com/YerikhoArfensiasEffendi)**.

Proyek ini didistribusikan di bawah ketentuan **MIT License**. Informasi lengkap tersedia pada berkas [LICENSE](./LICENSE).

Hak cipta &copy; 2026 **Yerikho Arfensias Effendi**.
