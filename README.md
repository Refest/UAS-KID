# UAS Keamanan dan Integritas Data — Kelompok 10

Repositori ini berisi implementasi proyek UAS mata kuliah **Keamanan dan Integritas Data**. Proyek mendemonstrasikan pemeriksaan integritas, enkripsi terautentikasi, tanda tangan digital, verifikasi dokumen, dan pengemasan dokumen menggunakan data uji sintetis.

## Identitas kelompok

- **Kelompok:** 10
- **Anggota kelompok:**
  - TODO — M. Haekal Fallah Ar-rahma / 25031554061
  - TODO — Muhammad Refi Setyawan / 25031554159
  - TODO — Arya Bima Nugraha / 25031554238

Lengkapi daftar anggota sebelum repositori dipublikasikan.

## Struktur repositori

```text
uas-kid-kelompok-10/
├── README.md
├── .gitignore
├── UAS_KID_Notebook_Kelompok_10.ipynb
├── kunci/
│   ├── kunci_publik_Kelompok_10.pem
│   └── kunci_publik_openpgp_Kelompok_10.asc   # ditambahkan setelah ekspor Kleopatra
├── data_uji/
│   ├── surat.txt
│   ├── surat.txt.sig
│   ├── surat.txt.sha256
│   ├── nilai.csv
│   ├── nilai.csv.sig
│   ├── nilai.csv.sha256
│   ├── transkrip.pdf
│   ├── transkrip.pdf.sig
│   └── transkrip.pdf.sha256
└── docs/
    └── diagram_alur.png                       # opsional
```

Folder `kunci/` hanya boleh berisi kunci publik. Folder `data_uji/` berisi file uji sintetis dan artefak tanda tangan/hash yang berasal dari Final Run yang sama.

## Ruang lingkup implementasi

| Bagian | Materi |
|---|---|
| A | SHA-256 dan avalanche effect |
| B | Enkripsi dan dekripsi AES-GCM |
| C | Tanda tangan digital Ed25519 |
| D | Verifikator tanda tangan dan skenario serangan |
| E | Paket dokumen dengan urutan sign-then-encrypt dan metadata |
| F | Ringkasan lima skenario dan self-check |
| G | Ekspor kunci publik untuk GitHub |
| H | OpenPGP/Kleopatra untuk pengiriman laporan (manual) |
| I | Challenge blockchain dan ML-DSA (tidak wajib) |

## Teknologi

- Python 3.10+
- `hashlib`
- `cryptography`
- `dilithium-py` (khusus Challenge 3)
- Google Colab
- Kleopatra / OpenPGP

## Fingerprint kunci publik

### Ed25519

Fingerprint SHA-256 dari raw public key Ed25519 yang tercetak pada output notebook terbaru:

```text
3f147c05cc450ca10d3cdf286597ecb8f672478e22d4a8486e91e96acdb0da32
```

Kunci publik yang sesuai bernama `kunci_publik_Kelompok_10.pem`. Pastikan file `.pem`, tanda tangan `.sig`, dan notebook yang dipublikasikan berasal dari Final Run yang sama.

### OpenPGP

Fingerprint yang diberikan oleh kelompok:

```text
724FF1DF3A25444C6387DE3FA6FF2626971982F5
```

Fingerprint ini belum diverifikasi terhadap file sertifikat OpenPGP `.asc`. Setelah file diekspor dari Kleopatra, cocokkan fingerprint pada detail sertifikat dengan nilai di atas sebelum mengunggahnya.

## Ringkasan hasil pada output notebook terbaru

Angka berikut dibaca dari output tersimpan pada file notebook yang diserahkan. Ini merupakan hasil pada notebook tersebut; jalankan ulang dari runtime Colab bersih dan periksa kembali sebelum menyatakan pengumpulan final.

| Pengujian | Hasil pada output tersimpan |
|---|---|
| File uji | 3 file: TXT, CSV, PDF |
| SHA-256 | 3 hash berhasil dihitung |
| Avalanche effect | 131 dari 256 bit berubah (51,2%) |
| AES-GCM | 3 file berhasil didekripsi identik dengan aslinya |
| Overhead AES-GCM | 28 byte per file (nonce 12 byte + tag 16 byte) |
| Tanda tangan Ed25519 | 3 tanda tangan, masing-masing 64 byte |
| Verifikasi dokumen asli | 3 dari 3 valid |
| Uji ketahanan verifikator | 7 dari 7 sesuai ekspektasi |
| Paket dokumen normal | 3 dari 3 sah dan isi identik |
| Matriks uji paket E-T1–E-T8 | 9 dari 9 sesuai ekspektasi |
| Uji metadata/kunci E-T9–E-T13 | 5 dari 5 sesuai ekspektasi |
| Self-check | `SEMUA PEMERIKSAAN LULUS` |

### Challenge

- **Blockchain:** menunjukkan bahwa perubahan dokumen dan manipulasi rantai dapat dideteksi. Pengujian juga menunjukkan rantai hash tanpa jangkar tepercaya dapat dihitung ulang oleh penyerang sehingga tampak konsisten.
- **ML-DSA-65:** output notebook menunjukkan verifikasi berhasil dan pesan yang diubah ditolak. Benchmark menggunakan `dilithium-py` Python murni; hasil waktunya tidak boleh digeneralisasi sebagai perbandingan performa implementasi produksi.

## Cara menjalankan notebook

1. Buka `UAS_KID_Notebook_Kelompok_10.ipynb` di Google Colab.
2. Gunakan runtime bersih.
3. Jalankan seluruh cell dari awal sampai akhir.
4. Siapkan file PDF sintetis `transkrip.pdf` untuk diunggah ketika diminta.
5. Masukkan passphrase kunci privat langsung pada prompt `getpass`; jangan membagikannya.
6. Pastikan self-check menampilkan `SEMUA PEMERIKSAAN LULUS`.
7. Unduh `kunci_publik_Kelompok_10.pem` dari Bagian G.
8. Salin tiga file uji, tiga `.sig`, dan tiga `.sha256` ke `data_uji/`.
9. Pastikan semua artefak tersebut berasal dari Final Run yang sama.

## Pengiriman laporan

Laporan final dikirim melalui Kleopatra dengan pengaturan:

- **Penerima:** sabrinaamelialevi@unesa.ac.id
- **Subjek:** `UAS_KID_Kelompok_10`
- **Encrypt for others:** kunci publik dosen
- **Sign as:** kunci privat OpenPGP Kelompok 10

Sebelum mengenkripsi, cocokkan fingerprint kunci publik dosen dengan fingerprint resmi yang diberikan dosen. Jangan mengirim private key kelompok kepada dosen melalui GitHub.

## Kebijakan keamanan

Jangan pernah mengunggah:

- Kunci privat Ed25519 (`kunci_privat.pem`).
- Secret/private key OpenPGP.
- Password atau passphrase.
- Kunci AES.
- File sementara terenkripsi (`.enc`, `.pkg`, `.gpg`, `.pgp`).
- Laporan plaintext yang belum dienkripsi.

Repositori hanya memuat kunci publik. `.gitignore` sengaja tidak mengabaikan seluruh ekstensi `.pem` atau `.asc`, karena file kunci publik dengan ekstensi tersebut memang boleh dipublikasikan.

## Penggunaan AI

TODO — Cantumkan penggunaan bantuan AI sesuai aturan dosen dan kontribusi aktual kelompok, jika diwajibkan.
