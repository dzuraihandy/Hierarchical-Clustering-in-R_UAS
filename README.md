# Hierarchical Clustering in R — UAS

<p align="center">
  <img src="https://img.shields.io/badge/R-Statistical%20Computing-276DC3?logo=r&logoColor=white" alt="R">
  <img src="https://img.shields.io/badge/Topic-Hierarchical%20Clustering-2E8B57" alt="Hierarchical Clustering">
  <img src="https://img.shields.io/badge/Project-UAS-blue" alt="UAS">
</p>

Repository ini berisi dokumentasi tugas Ujian Akhir Semester (UAS) mengenai **Hierarchical Clustering menggunakan R**. File utama berupa dokumen laporan yang memuat pengerjaan dan pembahasan analisis.

Project ini disusun sebagai dokumentasi pembelajaran untuk memahami penerapan metode clustering hierarkis dalam analisis data. Hierarchical clustering merupakan metode unsupervised learning yang mengelompokkan objek berdasarkan kemiripan karakteristik tanpa memerlukan label kelas sebagai target.

## 📑 Daftar Isi

- [Tujuan](#-tujuan)
- [Gambaran Metode](#-gambaran-metode)
- [Alur Analisis](#-alur-analisis)
- [Struktur Repository](#-struktur-repository)
- [Dokumen Tugas](#-dokumen-tugas)
- [Catatan](#-catatan)
- [Author](#-author)

## 🎯 Tujuan

Dokumentasi ini bertujuan untuk:
1. Memahami konsep dasar hierarchical clustering.
2. Menjelaskan proses pengelompokan data berdasarkan kemiripan.
3. Memahami hubungan antarobjek dan pembentukan cluster secara bertahap.
4. Mendokumentasikan proses pengerjaan serta hasil analisis dalam laporan UAS.

## 🧠 Gambaran Metode

Hierarchical clustering membentuk struktur kelompok secara bertingkat. Hasil pengelompokan umumnya dapat divisualisasikan menggunakan **dendrogram**, yaitu diagram yang menunjukkan proses penggabungan atau pemisahan cluster.

Dua pendekatan yang umum dikenal:

- **Agglomerative (bottom-up):** setiap observasi dimulai sebagai cluster tersendiri, kemudian cluster yang berdekatan digabung secara bertahap.
- **Divisive (top-down):** seluruh observasi dimulai dalam satu kelompok, kemudian kelompok tersebut dibagi menjadi kelompok yang lebih kecil.

Hasil clustering dapat dipengaruhi oleh ukuran jarak (*distance measure*) dan metode penggabungan (*linkage method*) yang digunakan. Pemilihan jumlah cluster juga perlu mempertimbangkan struktur dendrogram dan tujuan analisis.

## 🔄 Alur Analisis

Secara umum, penerapan hierarchical clustering dapat mencakup tahapan berikut:

1. Memahami dataset dan variabel yang dianalisis.
2. Memeriksa kualitas data serta menyiapkan variabel yang diperlukan.
3. Melakukan standardisasi apabila skala antarvariabel berbeda dan analisis menggunakan ukuran jarak yang sensitif terhadap skala.
4. Menghitung jarak antarobservasi.
5. Menerapkan metode hierarchical clustering.
6. Membaca dendrogram untuk memahami struktur pengelompokan.
7. Menentukan jumlah cluster dan menginterpretasikan hasilnya.

> Catatan: rincian dataset, parameter, visualisasi, dan hasil yang benar-benar digunakan dalam tugas mengacu pada dokumen laporan. Daftar tahapan di atas merupakan gambaran umum metode, bukan pengganti hasil perhitungan pada laporan.

## 📂 Struktur Repository

```text
Hierarchical-Clustering-in-R_UAS/
├── README.md
└── UAS_Hierarchical_Clustering.docx
```

| File | Keterangan |
|---|---|
| [UAS_Hierarchical_Clustering.docx](./UAS_Hierarchical_Clustering.docx) | Dokumen utama yang berisi pengerjaan tugas UAS dan pembahasan analisis. |
| [README.md](./README.md) | Dokumentasi repository, pengantar metode, dan informasi file. |

## 📄 Dokumen Tugas

**[Buka atau unduh laporan UAS — UAS_Hierarchical_Clustering.docx](./UAS_Hierarchical_Clustering.docx)**

Untuk melihat detail pengerjaan, termasuk data, proses analisis, output, dan kesimpulan, silakan merujuk langsung ke dokumen tersebut.

## ⚠️ Catatan

- README ini memberikan pengantar mengenai topik dan struktur repository.
- Nilai hasil, jumlah cluster terpilih, jenis linkage, dataset, serta kesimpulan tidak dicantumkan secara spekulatif; seluruh detail tersebut mengikuti isi laporan tugas.
- Hierarchical clustering termasuk metode unsupervised learning. Label cluster yang dihasilkan merupakan penanda kelompok, bukan peringkat atau kategori yang otomatis memiliki makna tertentu.

## 👤 Author

**Dzu Fadli Raihandy**

---

<p align="center">
  <i>Final Examination Project — Hierarchical Clustering in R</i>
</p>
