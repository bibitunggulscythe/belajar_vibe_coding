Bagus! Ini skill penting — prompt yang baik = hasil kode yang lebih akurat dan relevan. Khusus untuk project kamu, ini panduannya:
Formula Dasar Prompt Coding
[KONTEKS] + [TUGAS SPESIFIK] + [BATASAN] + [FORMAT OUTPUT]
Makin lengkap informasinya, makin sedikit bolak-balik koreksi.
1. Prompt Konteks Project (Pakai di Awal Sesi)
Selalu mulai sesi baru dengan ini — tempel sekali, lalu lanjut kerja:
Aku sedang mengerjakan project Python bernama VN ToolKit.
Berikut konteksnya:

PLATFORM   : Android ARM64, Termux, Python 3.11+
FRAMEWORK  : Bottle (web server ringan)
TUJUAN     : Reverse engineering visual novel binary formats
ENGINE     : KiriKiri2, BGI/Buriko

STRUKTUR FOLDER:
```
vntoolkit/
├── app.py
├── templates/index.html
├── core/
│   ├── psb_parser.py
│   ├── xor_analyzer.py
│   ├── dacapek_extractor.py
│   └── utils.py
├── crypto/
│   ├── fnv.py
│   ├── lcg.py
│   └── xor.py
└── engines/
    └── kirikiri2.py
```

ATURAN KODE:
- Semua baca file pakai mode 'rb' (binary)
- Tidak boleh pakai library eksternal kecuali Bottle
- Semua fungsi harus ada docstring
- Gunakan type hints Python

Sekarang aku mau mengerjakan: [TUGAS KAMU]
2. Template Prompt per Situasi
Saat Minta Buat Fungsi Baru
Buatkan fungsi Python untuk [nama fungsi] di file core/[nama_file].py

Fungsi ini harus:
- Menerima parameter: [sebutkan parameter + tipe datanya]
- Melakukan: [jelaskan logikanya]
- Mengembalikan: [tipe dan isi return value]

Contoh input: [berikan contoh data nyata jika ada]
Contoh output yang diharapkan: [tunjukkan hasil yang diinginkan]

Batasan:
- Jangan pakai library eksternal
- Harus berjalan di Python 3.11 ARM64
Contoh nyata:
Buatkan fungsi Python untuk membaca header file PSB
di file core/psb_parser.py

Fungsi ini harus:
- Menerima parameter: filepath (str)
- Melakukan: baca 8 byte pertama, validasi magic bytes "PSB\0",
  baca versi (2 byte little-endian)
- Mengembalikan: dict { magic, version, valid }

Contoh input: "/sdcard/game/bg_forest.psb"
Contoh output: { "magic": "PSB\0", "version": 3, "valid": True }

Batasan:
- Pakai struct untuk baca binary
- Handle FileNotFoundError dan InvalidFormatError
Saat Ada Bug / Error
Aku dapat error ini di file [nama_file.py] baris [nomor]:

ERROR:
[paste error lengkap]

KODE YANG ERROR:
[paste kode yang bermasalah]

KONTEKS:
- Fungsi ini dipanggil dari: [di mana dipanggilnya]
- Input yang diberikan: [data inputnya apa]
- Yang diharapkan terjadi: [hasil yang seharusnya]

Tolong jelaskan penyebabnya dan berikan fix-nya.
Saat Minta Review Kode
Tolong review kode ini dari core/dacapek_extractor.py:

[paste kode]

Yang aku ingin dicek:
1. Apakah logika dekripsi sudah benar?
2. Ada memory leak atau file handle yang tidak ditutup?
3. Edge case apa yang belum di-handle?
4. Apakah sudah efisien untuk file besar (>100MB)?

Konteks: Fungsi ini jalan di Android ARM64 dengan RAM terbatas.
Saat Minta Sambungkan Modul ke UI
Aku sudah punya fungsi ini di core/psb_parser.py:

[paste fungsinya]

Sekarang aku mau:
1. Tambah route POST /api/parse di app.py yang memanggil fungsi ini
2. Request body JSON: { "filepath": str }
3. Response JSON: { "ok": bool, "result": dict, "error": str }

Tolong buatkan kode untuk app.py-nya saja,
jangan ubah core/psb_parser.py.
Saat Minta Lanjut dari Sesi Sebelumnya
Melanjutkan project VN ToolKit.

Yang sudah selesai:
- [x] dacapek_extractor.py — extract archive dacapek
- [x] crypto/fnv.py — FNV-1a hash
- [x] Route /api/extract di app.py

Yang mau dikerjakan sekarang:
- [ ] core/xor_analyzer.py — fungsi analyze_xor()

Berikut kode yang sudah ada sebagai referensi:
[paste kode relevan]

Lanjutkan dengan membuat fungsi analyze_xor().
3. Prinsip Prompt yang Bagus
Spesifik, Bukan Umum
❌ Buruk:
"Buatkan fungsi untuk baca file binary"

✅ Bagus:
"Buatkan fungsi read_psb_header(filepath: str) -> dict
 yang baca 16 byte pertama file PSB, validasi magic bytes b'PSB\x00',
 dan return dict {magic, version, flags} menggunakan struct.unpack"
Kasih Contoh Data Nyata
❌ Buruk:
"Fungsi ini harus bisa baca key dari passphrase"

✅ Bagus:
"Passphrase: 'RajaSawit' (9 byte)
 Proses: encode ke bytes → FNV-1a hash → jadi seed LCG
 Output yang diharapkan: key stream 32 byte
 Contoh: b'RajaSawit' → hash: 0x5F3A2B1C → stream: [0x52, 0x61, ...]"
Sebutkan Batasan Eksplisit
✅ Selalu sebutkan:
- "Jangan pakai library eksternal"
- "Harus berjalan di Python 3.11 ARM64 (Termux)"
- "File bisa berukuran >100MB, jangan load semua ke RAM sekaligus"
- "Gunakan with open() agar file handle otomatis ditutup"
Minta Format Output yang Jelas
✅ Contoh format yang jelas:
"Berikan responmu dalam format:

1. Penjelasan singkat algoritmanya
2. Kode Python lengkap dengan docstring
3. Contoh cara pakainya
4. Edge case yang perlu diperhatikan"
4. Prompt Siap Pakai — Copy & Edit
Simpan ini di Termux sebagai file referensi:
nano ~/vntoolkit/PROMPT_TEMPLATE.md
## Template 1 — Buat Fungsi Baru
Aku kerja di VN ToolKit (Python, Bottle, Termux ARM64).
Buatkan fungsi [NAMA] di [FILE].
Input: [PARAMETER]
Output: [RETURN VALUE]
Contoh: [CONTOH NYATA]
Batasan: tidak boleh pakai library eksternal.

## Template 2 — Debug Error
Error di [FILE] baris [N]:
[PASTE ERROR]
Kode: [PASTE KODE]
Input: [DATA INPUT]
Harapan: [HASIL YANG SEHARUSNYA]

## Template 3 — Sambung ke UI
Fungsi sudah ada di [FILE]:
[PASTE FUNGSI]
Tambah route [METHOD] [PATH] di app.py.
Request: [FORMAT JSON]
Response: [FORMAT JSON]

## Template 4 — Review Kode
Review kode ini dari [FILE]:
[PASTE KODE]
Cek: logika, error handling, performa, edge case.
Konteks: ARM64, RAM terbatas, file bisa >100MB.
Ringkasan
Prompt bagus = Konteks + Spesifik + Contoh + Batasan + Format

Konteks  → platform, struktur project, file yang terlibat
Spesifik → nama fungsi, tipe parameter, return value
Contoh   → data input nyata + output yang diharapkan
Batasan  → no external lib, ARM64, RAM terbatas
Format   → minta penjelasan + kode + contoh pakai
Semakin sering kamu pakai pola ini, semakin cepat kamu dapat kode yang langsung jalan tanpa banyak revisi. 🔥