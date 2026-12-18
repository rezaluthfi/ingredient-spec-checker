# Ingredient Specification Checker

[English](README.md) | Bahasa Indonesia

Alat untuk mengecek apakah bahan baku makanan yang datang sesuai spesifikasi, dan untuk membandingkan sertifikat supplier (COA) dengan hasil lab.

**Tools:** Excel (Power Query, PivotTable), Power BI (DAX)  
**Data:** USDA FoodData Central (asli), batas Codex Alimentarius (asli), 266 lot bahan baku (simulasi)

![Lot Decisions](images/lot-decisions.png)

## Masalah

Lab, supplier, dan standar bisa menyebut tiga angka protein yang berbeda untuk bahan yang sama. Lab melaporkan produk apa adanya, supplier bisa menghitung tanpa air, dan standar bisa memakai dasar hitung yang lain lagi. Kalau angkanya tidak dikonversi dulu, lot yang bagus bisa ditolak dan masalah yang sebenarnya jadi sulit terlihat.

Proyek ini menjawab tiga pertanyaan:

1. Apakah lot memenuhi batas, dengan dasar hitung yang diminta standar?
2. Apakah sertifikat supplier cocok dengan hasil lab?
3. Supplier mana yang perlu dihubungi lebih dulu, dan soal apa?

## Temuan utama (data asli)

Dengan nilai rata-rata USDA, **3 dari 7 bahan yang punya batas protein akan salah ditolak** kalau dasar hitungnya diabaikan. Ketiganya lolos setelah nilainya dikonversi.

| Bahan | Protein apa adanya (%) | Dasar hitung yang diminta | Protein setelah dikonversi (%) | Minimum Codex (%) |
|---|---|---|---|---|
| Isolat protein kedelai | 88,32 | Berat kering | 92,95 | 90 |
| Konsentrat protein kedelai | 63,63 | Berat kering | 67,55 | 65 |
| Susu bubuk full cream | 26,32 | Padatan susu tanpa lemak | 37,16 | 34 |

## Isi dashboard (lot simulasi)

Hasil uji lot dan sertifikat yang asli bersifat rahasia, jadi data lot di sini simulasi. Tiga masalah supplier sengaja dimasukkan untuk menguji apakah alat ini bisa menemukannya dan mengarah ke tindakan yang tepat.

| Supplier | Yang terlihat | Tindakan |
|---|---|---|
| D, isolat dan konsentrat kedelai | Protein di sertifikat 3,8 sampai 4,7 poin di atas hasil lab, karena dihitung dari berat kering. Semua 28 lot memenuhi batas. | Minta supplier mencantumkan dasar hitung di sertifikat. Tidak ada alasan untuk menolak. |
| C, whey manis bubuk | Kadar air naik sampai 6,07% (batas 5%), sedangkan sertifikat tetap di sekitar 3,2% sejak pertengahan April. | Tahan lot baru, minta hasil uji per lot dan pemeriksaan proses pengeringan. |
| F, susu bubuk skim | Indeks kelarutan rata-rata 0,94 ml (batas 1,0), dan 3 dari 14 lot melewatinya. | Minta tindakan perbaikan dan uji setiap lot sampai membaik. |

Dari 266 lot, 219 diterima, 41 perlu ditinjau, dan 6 ditolak. Lot yang perlu ditindaklanjuti tetap 7 sampai 9 per bulan, dan 28 dari 47 berasal dari cara Supplier D melaporkan protein.

![Causes](images/causes.png)

## Cara keputusan dibuat

| Pengecekan | Hasil |
|---|---|
| Ada nilai di luar batas | **Reject** |
| Nilai di dalam batas, tetapi mepet | **Review** |
| Selisih sertifikat dan lab melebihi toleransi | **Review** |
| Tidak ada masalah di atas | **Accept** |

Nilai dikonversi dulu sebelum dibandingkan dengan batas:

- **Berat kering** = nilai / (100 - kadar air) x 100
- **Padatan susu tanpa lemak** = nilai / (100 - kadar air - lemak) x 100

Kalau sertifikat tidak cocok dengan hasil lab apa adanya, tetapi cocok setelah dikonversi, alat ini menandainya sebagai beda dasar hitung, bukan sertifikat yang salah.

## Isi repositori

| File | Isi |
|---|---|
| `ingredient-spec-checker.xlsx` | Form pengecekan, 32 batas untuk 11 bahan, hasil lab, keputusan per lot, dan pivot per supplier |
| `ingredient-dashboard.pbix` | Dashboard Power BI dua halaman |

Untuk mengecek satu lot, buka sheet **Checker** dan isi sel kuning. Batas, margin review, dan toleransi bisa diubah di sheet **Specifications**.

Nilai USDA ditarik langsung dari file CSV asli dengan Power Query (sheet **USDA_Data**). File CSV-nya tidak ikut di repo ini. Untuk me-refresh, unduh SR Legacy (CSV, April 2018) dari FoodData Central, lalu ubah lokasi folder di query (Data > Queries & Connections > USDA_Data > Edit > Advanced Editor).

Untuk me-refresh dashboard, isi parameter `FilePath` dengan lokasi file Excel (Transform data > Edit parameters).

## Asumsi dan keterbatasan

- **Lot simulasi:** nilainya bervariasi di sekitar rata-rata USDA dengan sebaran yang diasumsikan. Supplier A sampai F fiktif. Angka di atas menunjukkan cara kerja alat, bukan kondisi supplier sungguhan.
- **Rata-rata yang ditentukan sendiri:** untuk mentega, lemak susu anhidrat, kadar air gula, lemak susu bubuk full cream, pH, dan indeks kelarutan, nilai awalnya saya tentukan sendiri karena data USDA tidak tersedia atau terlalu dekat dengan batas.
- **Margin review dan toleransi** adalah asumsi. Tim sungguhan akan menentukannya dari ketidakpastian metode lab.
- **Susu dan whey bubuk:** Codex tidak menghitung air kristal laktosa. Alat ini memakai kadar air sesuai yang diisi.
- **Cakupan:** hanya komposisi, pH, dan kelarutan. Mikrobiologi, kontaminan, dan alergen tidak termasuk. Cek peraturan nasional yang berlaku sebelum memakai batas ini untuk keputusan nyata.

## Sumber

- [USDA FoodData Central](https://fdc.nal.usda.gov/download-datasets), SR Legacy, April 2018, domain publik
- [Codex Alimentarius](https://www.fao.org/fao-who-codexalimentarius/), standar CXS 105, 175, 207, 212, 279, 280, dan 289

## Penulis

Reza Luthfi Akbar, [rezaluthfi.space](https://rezaluthfi.space)
