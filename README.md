<div align="center">

# 🔀 Merge Sorted Lists (Latihan)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Repo Size](https://img.shields.io/github/repo-size/useripx/22-Merge-Latihan?style=for-the-badge&color=blue)
![Version](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-Free-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Selesai-brightgreen?style=for-the-badge)
![Semester](https://img.shields.io/badge/Semester-1-blueviolet?style=for-the-badge)

**Latihan implementasi algoritma dasar untuk menggabungkan dua list (*array*) dengan teknik Merge.**

*Dibuat oleh Yogi Ario Pratama — NPM: 2313020004 — Proyek Semester 1*

---

</div>

## 📖 Deskripsi

**Proyek 22 (Merge Latihan)** adalah program sederhana Python yang berfokus melatih logika pemrograman terkait manipulasi list (*array*). Program ini memiliki modul kustom yang memuat fungsi `merge_list()` untuk mengurutkan (menggunakan fungsi standar Python `sorted()`) dan mensimulasikan proses penggabungan dari dua list terpisah menggunakan dua penunjuk indeks (pointer `p` dan `o`).

Meskipun pada kode sumber akhirnya yang di-*return* adalah masing-masing list yang telah terurut, logika di dalamnya sudah mendemonstrasikan proses *merge* elemen per elemen.

## ✨ Fitur Utama

- 🧠 **Logika Two-Pointer** — Menggunakan dua penunjuk indeks (`p` dan `o`) dengan *while-loop* untuk membandingkan nilai pada `list1` dan `list2`.
- 📦 **Sistem Modular** — Fungsi utama berada di `merges.py` yang kemudian diimpor (*import*) dan dipanggil dari skrip eksekusi `play.py`.
- 🧮 **Manipulasi List** — Mendemonstrasikan penggunaan kondisi `if/else`, penambahan item dengan `.append()`, dan pengurutan awal dengan `sorted()`.

## 📁 Struktur Proyek

```
22 merge latihan/
├── merges.py       # Modul utama berisi definisi fungsi merge_list
└── play.py         # Skrip eksekusi / runner untuk menguji modul
```

## 🚀 Cara Menjalankan

### Prasyarat
Proyek ini berjalan murni menggunakan standard library bawaan Python. Tidak diperlukan library eksternal. Pastikan Anda memiliki Python versi 3.x di komputer Anda.

### Menjalankan Program
1. Buka terminal atau Command Prompt.
2. Arahkan *working directory* ke folder proyek ini.
3. Eksekusi skrip `play.py` dengan perintah:

```bash
python play.py
```

### Penjelasan Output
Saat dieksekusi, terminal pertama-tama akan mencetak identitas pembuat (dari `merges.py`). Lalu, program akan memproses dua list acak:
- `l1 = [74, 53, 87, 66, 90, 6]`
- `l2 = [22, 55, 10, 9, 89, 71]`

Kemudian menampilkan list `l1` dan `l2` dalam keadaan terurut.

## 🛠️ Teknologi

| Komponen | Detail |
|----------|--------|
| Bahasa | Python 3.x |
| Algoritma | Merge Simulation (Two-pointer array traversal) |
| Konsep | Modular Programming (`import` mechanism) |

## 👤 Author & Kontak

**Yogi Ario Pratama**

Jika Anda memiliki pertanyaan seputar kode ini atau ingin berdiskusi, silakan hubungi saya melalui WhatsApp:
📱 **[Chat via WhatsApp (wa.me/6281358113087)](https://wa.me/6281358113087)**

---

### 💖 Donasi
Dukungan Anda sangat berarti agar saya dapat terus semangat belajar dan mengembangkan proyek-proyek open-source lainnya. Jika berkenan memberikan donasi/apresiasi, Anda dapat menyalurkannya melalui:

💳 **Bank Seabank**
- No Rekening: **901497113744**
- Atas Nama: **Yogi Ario Pratama**

<div align="center">
  <br>
  <em>Terima kasih atas kunjungannya. Proyek Mata Kuliah — Semester 1 — Teknik Informatika UNP</em>
</div>
