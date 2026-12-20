# SkripsiMatch

### Sistem Rekomendasi Topik Skripsi Mahasiswa Informatika

## 1. Deskripsi Sistem

SkripsiMatch merupakan sistem informasi berbasis web yang dirancang untuk membantu mahasiswa dalam menemukan dan menentukan topik skripsi berdasarkan kompetensi, kemampuan, serta bidang minat yang dimiliki.

Sistem ini memberikan rekomendasi topik skripsi dengan mempertimbangkan profil kompetensi mahasiswa dan informasi publikasi ilmiah. Selain itu, SkripsiMatch menyediakan fasilitas pengajuan topik dan validasi oleh dosen pembimbing sehingga proses pemilihan topik skripsi menjadi lebih terarah.

## 2. Latar Belakang

Mahasiswa sering mengalami kesulitan dalam menentukan topik skripsi yang sesuai dengan kemampuan dan minat mereka. Kurangnya informasi mengenai tren penelitian serta banyaknya pilihan bidang penelitian membuat proses penentuan topik menjadi tidak mudah.

Oleh karena itu, dikembangkan SkripsiMatch sebagai solusi untuk membantu mahasiswa memperoleh rekomendasi topik skripsi yang lebih sesuai dengan kompetensi dan minat akademik mereka.

## 3. Tujuan Sistem

Tujuan pengembangan SkripsiMatch adalah:

1. Membantu mahasiswa menemukan ide dan topik skripsi.
2. Memberikan rekomendasi berdasarkan kompetensi dan minat mahasiswa.
3. Menyediakan informasi mengenai tren penelitian dan publikasi ilmiah.
4. Mempermudah proses pengajuan topik skripsi.
5. Mendukung proses validasi topik oleh dosen pembimbing.

## 4. Fitur Utama

### A. Mahasiswa
- Login dan pengelolaan akun.
- Pengisian dan pengelolaan profil kompetensi.
- Pengelolaan bidang minat penelitian.
- Melihat rekomendasi topik skripsi.
- Melihat informasi tren penelitian.
- Mengajukan topik skripsi.
- Melihat status pengajuan dan catatan revisi.

### B. Dosen Pembimbing
- Login ke sistem.
- Melihat pengajuan topik mahasiswa.
- Memeriksa kesesuaian topik.
- Memberikan persetujuan atau penolakan.
- Memberikan catatan revisi.

### C. Admin Program Studi
- Mengelola data pengguna.
- Mengelola data referensi topik.
- Mengelola data publikasi ilmiah.
- Memantau informasi pengajuan topik.

## 5. Pengguna Sistem

SkripsiMatch memiliki tiga jenis pengguna utama:

| Pengguna | Hak Akses |
|---|---|
| Mahasiswa | Mengelola profil, melihat rekomendasi, mengajukan topik |
| Dosen Pembimbing | Memeriksa dan memvalidasi pengajuan |
| Admin Prodi | Mengelola data dan referensi sistem |

## 6. Teknologi dan Arsitektur

Sistem dirancang menggunakan pendekatan Layered Architecture atau N-tier Architecture yang membagi sistem ke dalam beberapa lapisan:

1. Presentation Layer: tampilan antarmuka pengguna.
2. Application Layer: pengolahan proses bisnis dan layanan sistem.
3. Domain/Business Layer: aturan rekomendasi, kompetensi, dan pengajuan topik.
4. Data Access Layer: pengelolaan akses data.
5. Persistence and External Layer: penyimpanan database dan integrasi layanan eksternal.

Komponen teknologi yang direncanakan meliputi:
- Web UI / Dashboard.
- PostgreSQL Database.
- Repository / ORM.
- Kafka Message Broker.
- External Publication API.
- Scheduler untuk sinkronisasi data.

Catatan: Teknologi tersebut merupakan rancangan arsitektur dan penggunaannya disesuaikan dengan implementasi program.

## 7. Struktur Repository

```text
SkripsiMatch/
│
├── Diagram/
│   ├── BPMN_As-Is.png
│   ├── BPMN_To-Be.png
│   ├── User_Persona.png
│   ├── Use_Case_Diagram.png
│   ├── Activity_Diagram.png
│   ├── Sequence_Diagram.png
│   ├── Class_Diagram.png
│   ├── ERD.png
│   ├── C4_System_Context.png
│   ├── C4_Container.png
│   ├── C4_Component.png
│   └── Diagram_Arsitektur_Sistem.png
│
├── Dokumen/
│   ├── SRS_SkripsiMatch.pdf
│   ├── Use_Case_Specification.pdf
│   ├── RTM_SkripsiMatch.pdf
│   └── Laporan_Final_UTS.pdf
│
├── README.md
└── Source_Code/
    └── (Kode program jika tersedia)
```

## 8. Cara Menjalankan atau Membuka Sistem

Apabila menggunakan prototipe desain:
1. Buka tautan prototipe yang disediakan kelompok.
2. Gunakan browser seperti Google Chrome.
3. Ikuti alur penggunaan dari halaman login hingga fitur rekomendasi topik.

Apabila menggunakan aplikasi berbasis kode:
1. Unduh atau clone repository SkripsiMatch.
2. Buka folder proyek menggunakan editor kode.
3. Instal dependensi sesuai konfigurasi proyek.
4. Konfigurasikan koneksi database apabila diperlukan.
5. Jalankan aplikasi sesuai petunjuk pada source code.

**Tautan Prototipe:** [Masukkan tautan Figma atau prototipe di sini]

**Tautan Repository:** [Masukkan tautan GitHub di sini]

## 9. Anggota Kelompok

| No. | Nama | NIM |
|---|---|---|
| 1 | Lathifah Ufaira | 24343095 |
| 2 | Hafith Mujahid Nabil | 24343093 |
| 3 | Syadza Hidayatul Fajriyah  | 24343126 |
| 4 | Muhammad Vicky Amanullah  | 24343119 |
| 5 | Muhammad Athif Al-Fathan  | 24343097 |

## 10. Kontributor

Proyek SkripsiMatch dikembangkan secara berkelompok sebagai bagian dari tugas perkuliahan Analisis dan Perancangan Sistem.

Seluruh anggota kelompok berkontribusi dalam proses analisis kebutuhan, perancangan sistem, dokumentasi, serta pengembangan atau penyusunan prototipe.

---

**SkripsiMatch – Membantu Mahasiswa Menemukan Topik Skripsi yang Sesuai dengan Kompetensinya.**
