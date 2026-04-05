# ⚡ VN ToolKit — Project Planning

> Reverse engineering tools untuk visual novel binary formats  
> Platform: Android · Termux · Python · ARM64

---

## 📋 Daftar Isi

1. [Gambaran Proyek](#gambaran-proyek)
2. [Teknologi yang Digunakan](#teknologi-yang-digunakan)
3. [Struktur Folder](#struktur-folder)
4. [Arsitektur Sistem](#arsitektur-sistem)
5. [Modul & Penjelasan](#modul--penjelasan)
6. [API Endpoint](#api-endpoint)
7. [Rencana Pengembangan](#rencana-pengembangan)
8. [Cara Menjalankan](#cara-menjalankan)

---

## Gambaran Proyek

VN ToolKit adalah aplikasi web berbasis Python yang berjalan di Android (Termux) untuk melakukan reverse engineering pada file-file binary visual novel — terutama format KiriKiri2 dan BGI/Buriko.

**Target pengguna:** Developer & modder VN Indonesia  
**Platform:** Android ARM64 via Termux  
**Akses:** Browser lokal `http://127.0.0.1:8080`

### Fitur Utama

| Fitur | Deskripsi | Status |
|---|---|---|
| Archive Extractor | Dekripsi & ekstrak file dari archive custom KiriKiri2 | ✅ Selesai |
| PSB Parser | Parse file PSB menjadi struktur data Python | 🔄 In Progress |
| XOR Analyzer | Deteksi pola XOR dan key derivasi dalam binary | 🔄 In Progress |
| Hex Viewer | Tampilkan isi file dalam format hexadecimal | 📋 Planned |
| Script Injector | Inject terjemahan ke dalam file script VN | 📋 Planned |

---

## Teknologi yang Digunakan

### Backend
```
Python 3.11+        → bahasa utama
Bottle              → web framework ringan (tanpa dependency berat)
```

### Frontend
```
HTML5               → struktur halaman
CSS3 (murni)        → styling, animasi, dark theme
JavaScript (vanilla)→ fetch API, DOM manipulation, real-time update
```

### Library Python
```
struct              → baca/tulis binary data (built-in)
os, pathlib         → file system operations (built-in)
json                → serialisasi data (built-in)
hashlib             → hash functions FNV-1a (built-in)
```

> **Catatan:** Semua library yang dipakai adalah **built-in Python** — tidak perlu pip install apapun selain Bottle.

### Tools Development
```
Termux              → terminal Android
nano / vim          → text editor di Termux
Browser Android     → testing UI
```

---

## Struktur Folder

```
vntoolkit/
│
├── app.py                      ← entry point, routes Bottle
│
├── templates/
│   └── index.html              ← UI utama (HTML + CSS + JS)
│
├── core/                       ← logic utama RE tools
│   ├── __init__.py
│   ├── psb_parser.py           ← parser file PSB
│   ├── xor_analyzer.py         ← deteksi XOR key
│   ├── dacapek_extractor.py    ← extract archive dacapek
│   ├── hex_viewer.py           ← baca file sebagai hex
│   └── utils.py                ← helper functions bersama
│
├── engines/                    ← handler per engine VN
│   ├── __init__.py
│   ├── kirikiri2.py            ← KiriKiri2 format handler
│   ├── bgi.py                  ← BGI/Buriko format handler
│   └── rpgmaker.py             ← RPG Maker MV handler
│
├── crypto/                     ← algoritma enkripsi/dekripsi
│   ├── __init__.py
│   ├── fnv.py                  ← FNV-1a hash
│   ├── lcg.py                  ← Linear Congruential Generator
│   └── xor.py                  ← XOR operations
│
├── output/                     ← hasil ekstraksi disimpan di sini
│   └── .gitkeep
│
├── tests/                      ← unit test
│   ├── test_psb.py
│   ├── test_xor.py
│   └── test_extract.py
│
├── requirements.txt            ← daftar dependency
└── README.md                   ← dokumentasi proyek
```

---

## Arsitektur Sistem

```
Browser (HP)
    │
    │  HTTP Request (fetch API)
    ▼
┌─────────────────────────────────┐
│           app.py                │
│         (Bottle Web Server)     │
│                                 │
│  Route /          → index.html  │
│  Route /api/info  → JSON        │
│  Route /api/run   → JSON        │
└────────────┬────────────────────┘
             │
             │  import & call
             ▼
┌─────────────────────────────────┐
│           core/                 │
│                                 │
│  dacapek_extractor.py           │
│  psb_parser.py                  │
│  xor_analyzer.py                │
│  hex_viewer.py                  │
└────────────┬────────────────────┘
             │
             │  import
             ▼
┌─────────────────────────────────┐
│     crypto/ + engines/          │
│                                 │
│  fnv.py  lcg.py  xor.py         │
│  kirikiri2.py  bgi.py           │
└─────────────────────────────────┘
```

---

## Modul & Penjelasan

### `app.py` — Web Server

File utama yang menjalankan server dan mendefinisikan semua route HTTP.

```python
# Tanggung jawab:
# - Inisialisasi Bottle app
# - Definisi semua route (/, /api/info, /api/run, dll)
# - Import dan panggil fungsi dari core/
# - Return JSON response ke browser
```

---

### `core/dacapek_extractor.py` — Archive Extractor

Modul untuk mendekripsi dan mengekstrak archive format ARCH custom KiriKiri2 (dacapek).

```python
# Algoritma enkripsi yang di-reverse:
# Layer 1: XOR dengan key dari FNV-1a
# Layer 2: Byte shuffle
# Layer 3: Reversed XOR
# Key derivasi: FNV-1a hash + LCG dari passphrase "RajaSawit"

def extract_archive(arch_path, out_dir, passphrase="RajaSawit"):
    """
    Parameter:
        arch_path  (str) : path ke file archive .xp3 / .dat
        out_dir    (str) : folder output hasil ekstraksi
        passphrase (str) : passphrase untuk key derivasi
    Return:
        dict: { total, success, failed, skipped }
    """
    pass
```

---

### `core/psb_parser.py` — PSB Parser

Modul untuk membaca dan mem-parse format file PSB (format resource KiriKiri2).

```python
# PSB = format binary khusus KiriKiri2
# Berisi: gambar, audio, script, metadata dalam satu file

def parse_psb(filepath):
    """
    Parameter:
        filepath (str): path ke file .psb
    Return:
        dict: {
            magic, version, entry_count,
            encrypted, resources: [ {name, type, size} ]
        }
    """
    pass
```

---

### `core/xor_analyzer.py` — XOR Analyzer

Modul untuk mendeteksi pola XOR dan menemukan key enkripsi dalam file binary.

```python
# Metode deteksi:
# 1. Frequency Analysis  → analisis distribusi byte
# 2. Known Plaintext     → bandingkan dengan header yang diketahui
# 3. Brute Force         → coba semua kemungkinan key

def analyze_xor(filepath, key_length=16, method="frequency"):
    """
    Parameter:
        filepath   (str) : path ke file binary
        key_length (int) : panjang key yang dicari (byte)
        method     (str) : metode deteksi
    Return:
        dict: { key_hex, key_ascii, confidence, pattern, offset }
    """
    pass
```

---

### `crypto/fnv.py` — FNV-1a Hash

Implementasi algoritma FNV-1a (Fowler–Noll–Vo) yang dipakai sebagai key derivasi.

```python
FNV_PRIME    = 0x01000193
FNV_OFFSET   = 0x811c9dc5

def fnv1a_32(data: bytes) -> int:
    """Hitung FNV-1a 32-bit dari bytes"""
    hash_val = FNV_OFFSET
    for byte in data:
        hash_val ^= byte
        hash_val  = (hash_val * FNV_PRIME) & 0xFFFFFFFF
    return hash_val
```

---

### `crypto/lcg.py` — Linear Congruential Generator

Implementasi LCG yang dipakai untuk generate key stream dari seed FNV-1a.

```python
# Formula: X(n+1) = (a * X(n) + c) mod m

def lcg_stream(seed, length):
    """
    Generate stream byte dari LCG
    Parameter:
        seed   (int): seed awal (dari FNV-1a)
        length (int): jumlah byte yang di-generate
    Return:
        bytes: key stream
    """
    pass
```

---

### `core/utils.py` — Helper Functions

Kumpulan fungsi utilitas yang dipakai bersama oleh semua modul.

```python
def read_bytes(filepath, offset=0, length=None):
    """Baca file binary dari offset tertentu"""
    pass

def bytes_to_hex(data, sep=" "):
    """Konversi bytes ke string hex"""
    pass

def detect_engine(filepath):
    """Deteksi engine VN dari magic bytes header file"""
    pass

def safe_mkdir(path):
    """Buat folder jika belum ada"""
    pass
```

---

## API Endpoint

### `GET /`
Menampilkan halaman UI utama.

---

### `POST /api/info`
Membaca informasi archive tanpa mengekstrak.

**Request:**
```json
{
  "path": "/sdcard/game/dacapek.xp3"
}
```

**Response:**
```json
{
  "ok": true,
  "info": {
    "filename": "dacapek.xp3",
    "size_mb": 128.4,
    "format": "ARCH (KiriKiri2 custom)",
    "encryption": "Triple-layer XOR",
    "key_method": "FNV-1a + LCG",
    "total_files": 695
  }
}
```

---

### `POST /api/run`
Menjalankan tool yang dipilih.

**Request:**
```json
{
  "tool": "extract",
  "arch_path": "/sdcard/game/dacapek.xp3",
  "out_dir": "/sdcard/output/",
  "passphrase": "RajaSawit",
  "overwrite": true
}
```

**Response:**
```json
{
  "ok": true,
  "result": {
    "total": 695,
    "success": 695,
    "failed": 0,
    "skipped": 0
  },
  "elapsed": 4.2,
  "out_dir": "/sdcard/output/"
}
```

---

### `POST /api/analyze`
Analisis file binary (XOR, hex, dll).

**Request:**
```json
{
  "tool": "xor",
  "filepath": "/sdcard/game/data/version.dll",
  "key_length": 16,
  "method": "frequency"
}
```

**Response:**
```json
{
  "ok": true,
  "result": {
    "key_hex": "52 61 6A 61 53 61 77 69 74",
    "key_ascii": "RajaSawit",
    "confidence": 0.94,
    "pattern": "Triple-layer",
    "offset": "0x0000-0x0200"
  }
}
```

---

## Rencana Pengembangan

### Phase 1 — Core Tools ✅ (Sekarang)
- [x] Archive Extractor (dacapek)
- [x] Web UI dengan Bottle
- [x] FNV-1a + LCG crypto
- [ ] PSB Parser (sedang dikerjakan)
- [ ] XOR Analyzer (sedang dikerjakan)

### Phase 2 — Expand Tools 📋
- [ ] Hex Viewer
- [ ] Script Injector (untuk injeksi terjemahan)
- [ ] BGI format handler
- [ ] RPG Maker MV handler
- [ ] Batch processing (proses banyak file sekaligus)

### Phase 3 — Polish 🔮
- [ ] Log system (simpan history operasi ke file)
- [ ] Settings page (simpan konfigurasi)
- [ ] Export hasil analisis ke .txt / .json
- [ ] Dark/light theme toggle
- [ ] Drag & drop file path

### Phase 4 — Advanced 🚀
- [ ] APK build (Kivy + GitHub Actions)
- [ ] Support engine lain (Ren'Py, Unity)
- [ ] Auto-detect engine dari file
- [ ] Online update checker

---

## Cara Menjalankan

### Install
```bash
# Install Bottle (satu-satunya dependency)
pip install bottle --break-system-packages
```

### Jalankan Server
```bash
cd vntoolkit/
python app.py
```

### Akses di Browser
```
http://127.0.0.1:8080
```

### Struktur Perintah Termux
```bash
# Clone / buat folder project
mkdir -p ~/vntoolkit
cd ~/vntoolkit

# Jalankan
python app.py

# Jalankan di background (server tetap jalan walau terminal ditutup)
nohup python app.py &
```

---

## Catatan Teknis

### Kenapa Bottle, bukan Flask?
Bottle adalah single-file framework tanpa dependency eksternal. Di Termux ARM64, Flask membutuhkan kompilasi banyak package (pyarrow, rpds-py) yang sering error karena masalah build tool (maturin, CMake). Bottle install dengan satu perintah tanpa kompilasi apapun.

### Kenapa tidak pakai Streamlit/Gradio?
Kedua framework tersebut memiliki dependency chain yang berat dan membutuhkan Rust/C++ compiler saat install di ARM64 — sering gagal di Termux. Bottle + HTML/CSS/JS murni memberikan kontrol penuh dengan ukuran dependency minimal.

### Encoding Binary
Semua operasi baca file menggunakan mode `rb` (read binary) untuk menghindari masalah encoding. Konversi ke string hanya dilakukan saat diperlukan untuk output.

```python
# Selalu pakai mode binary
with open(filepath, 'rb') as f:
    data = f.read()
```

---

*Dokumen ini akan diupdate seiring perkembangan project.*  
*Last updated: 2025 · Arif · Termux ARM64*
