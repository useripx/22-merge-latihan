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

# Deskripsi

**Proyek 22 (Merge Latihan)** adalah program sederhana berbasis Python yang difokuskan pada pemahaman logika pemrograman, khususnya pada manipulasi list atau *array*. Program ini memiliki modul kustom yang melakukan pengurutan elemen dengan `sorted()` dan simulasi penggabungan (merge) dua list.

## Fitur Utama

- 🧠 **Logika Two-Pointer** — Menggabungkan dua array yang diurutkan menggunakan penunjuk indeks `p` dan `o` pada sebuah `while` loop.
- 📦 **Sistem Modularisasi** — Memisahkan proses pemrosesan (`merges.py`) dari skrip penjalanan aplikasi (`play.py`).

## Struktur Project

```
22 merge latihan/
├── merges.py       # Modul fungsi
├── play.py         # Skrip eksekusi / runner
└── __pycache__/    # Cache eksekusi Python
```

## Cara Menjalankan

```bash
python play.py
```

## Prasyarat

- Terinstal **Python 3.x** di sistem operasi Windows, Linux, atau macOS.
- Tidak dibutuhkan library eksternal (menggunakan `Standard Library` bawaan).

## Screenshot (jika ada)

*(Belum ada GUI, berjalan via antarmuka Command Line/Terminal)*

### Menjalankan Program

Buka terminal pada direktori program, lalu jalankan `python play.py`.

### Output

Program akan mencetak data list pertama (`l1`) dan kedua (`l2`) dalam keadaan yang sudah terurut.
Contoh:
```text
l1:  [6, 53, 66, 74, 87, 90]
l2:  [9, 10, 22, 55, 71, 89]
```

### Penutup  

Latihan ini memberikan pemahaman dasar tentang teknik iterasi berantai yang merupakan fondasi fundamental dalam algoritma pengurutan *Merge Sort*.

### Debugging

Anda dapat menyematkan sintaks `print()` di dalam blok fungsi `while` pada berkas `merges.py` untuk mengamati pergerakan nilai pointer secara *real-time*.

### Testing

Jalankan serangkaian skenario pengujian dengan memasukkan berbagai macam nilai elemen `l1` dan `l2` yang beragam pada `play.py`.

### Performance

Sangat efisien dan cepat (mengacu pada operasi O(n) selama iterasi *pointer traversal* dan O(n log n) untuk *built-in Timsort*).

### Security

Tidak terdapat input dinamis dari pengguna via *Command Line*, mengurangi risiko *Command Injection*. Kode berjalan secara luring.

### Documentation

Seluruh fungsionalitas dan logika perulangan telah diuraikan pada berkas ini. 

### Teknologi
- **Python 3.x** (Bawaan Standard Library Python)

---

# Sumber Belajar

- [Dokumentasi Resmi Python](https://docs.python.org/3/)
- [GeeksforGeeks - Merge Sort](https://www.geeksforgeeks.org/merge-sort/)
- [W3Schools Python Arrays](https://www.w3schools.com/python/python_arrays.asp)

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
