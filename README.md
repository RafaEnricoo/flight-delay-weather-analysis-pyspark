# Analisis Pengaruh Cuaca dan Jadwal terhadap Keterlambatan Penerbangan AS 2023 dengan PySpark

![Apache Spark](https://img.shields.io/badge/Apache%20Spark-3.5.6-E25A1C?logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

Analisis dan prediksi keterlambatan **6,7 juta penerbangan** domestik Amerika Serikat tahun 2023, digabungkan dengan data cuaca harian tiap bandara. Data diolah dengan PySpark, divisualisasikan dengan Seaborn dan Matplotlib, lalu diprediksi dengan Spark MLlib.

Final Project mata kuliah Big Data, kelas TI-3C, Politeknik Negeri Semarang.

**[Buka notebook lengkap](analisis-keterlambatan-penerbangan-2023.ipynb)** · **[Dataset di Kaggle](https://www.kaggle.com/datasets/bordanova/2023-us-civil-flights-delay-meteo-and-aircraft)**

## Daftar Isi

- [Ringkasan Hasil](#ringkasan-hasil)
- [Latar Belakang](#latar-belakang)
- [Dataset](#dataset)
- [Alur Pengolahan Data](#alur-pengolahan-data)
- [Hasil Analisis](#hasil-analisis)
- [Model Prediksi](#model-prediksi)
- [Rekomendasi](#rekomendasi)
- [Keterbatasan](#keterbatasan)
- [Cara Menjalankan](#cara-menjalankan)
- [Struktur Repositori](#struktur-repositori)
- [Anggota Kelompok](#anggota-kelompok)

## Ringkasan Hasil

Dari 6.743.369 penerbangan yang tiba, **1.386.697 (20,56%) terlambat**.

| Pertanyaan bisnis | Jawaban |
| :--- | :--- |
| Maskapai mana yang paling sering terlambat? | Frontier (31,43%). Paling tepat waktu: Republic Airways (13,07%) |
| Bandara asal mana yang paling rawan? | Fort Lauderdale (31,25%). Paling tepat waktu: Boise (14,96%) |
| Kapan paling sering terlambat? | Evening (28,45%), dua kali lipat dari Morning (14,01%). Bulan tertinggi: Juli (28,6%) |
| Seberapa besar pengaruh cuaca? | Terlambat 35,43% saat hujan lebat, 18,08% saat tidak hujan |
| Apakah pesawat tua lebih sering terlambat? | Tidak, korelasinya mendekati nol (0,013) |
| Apa penyebab utamanya? | Pesawat sebelumnya terlambat (40,03% dari total menit keterlambatan) |
| Bisakah diprediksi sebelum berangkat? | Bisa sebagai indikasi risiko, dengan AUC 0,6765 |

## Latar Belakang

Keterlambatan merugikan penumpang, misalnya karena tertinggal penerbangan lanjutan, dan menambah biaya maskapai untuk bahan bakar, kru, dan kompensasi. Satu pesawat biasanya menjalani beberapa penerbangan dalam sehari, sehingga satu keterlambatan dapat merembet ke penerbangan berikutnya.

Data satu tahun berisi jutaan baris dan perlu digabungkan dengan cuaca harian di bandara asal dan tujuan. Apache Spark dipakai karena membagi pemrosesan ke banyak partisi secara paralel.

Penerbangan disebut **terlambat** jika tiba **15 menit atau lebih** setelah jadwal, sama dengan batas yang dipakai Departemen Transportasi AS (US DOT).

## Dataset

[US 2023 Civil Flights, Delays, Meteo and Aircrafts](https://www.kaggle.com/datasets/bordanova/2023-us-civil-flights-delay-meteo-and-aircraft) dari Kaggle. Data penerbangan berasal dari US Bureau of Transportation Statistics (BTS), dan data cuaca dari Meteostat.

| File | Baris | Kolom | Isi |
| :--- | ---: | ---: | :--- |
| `US_flights_2023.csv` | 6.743.404 | 24 | Penerbangan yang tiba di tujuan |
| `Cancelled_Diverted_2023.csv` | 104.488 | 23 | Penerbangan yang dibatalkan atau dialihkan |
| `weather_meteo_by_airport.csv` | 132.860 | 10 | Cuaca harian di 364 bandara |
| `airports_geolocation.csv` | 364 | 7 | Nama dan koordinat bandara |

## Alur Pengolahan Data

```mermaid
flowchart LR
    A[4 file CSV] --> B[Eksplorasi]
    B --> C[Cleansing]
    C --> D[Join cuaca<br/>dan koordinat]
    D --> E[(Parquet)]
    E --> F[Spark SQL<br/>dan visualisasi]
    E --> G[Spark MLlib]
```

1. **Eksplorasi:** memeriksa tipe data, statistik deskriptif, nilai kosong, dan nilai kategori yang janggal.
2. **Cleansing:** menghapus 35 baris, terdiri dari 31 duplikat, 3 penerbangan dengan data pesawat yang keliru, dan 1 penerbangan berdurasi 0 menit. Nama kolom, spasi tersembunyi, dan label jarak juga diseragamkan.
3. **Transformasi:** membuat kolom bulan, label terlambat, serta kategori hujan, salju, dan angin.
4. **Enrichment:** menggabungkan cuaca di bandara asal dan tujuan serta koordinat bandara dengan *left join*. Semua penerbangan mendapat pasangannya.
5. **Penyimpanan:** hasil disimpan sebagai Parquet agar query berikutnya tidak perlu membaca dan menggabungkan ulang file CSV.

## Hasil Analisis

### Sebaran keterlambatan

Rata-rata selisih tiba 6,63 menit, tetapi mediannya -6 menit. Lebih dari separuh penerbangan tiba lebih awal, sedangkan rata-ratanya terangkat oleh sebagian kecil penerbangan yang sangat terlambat.

![Distribusi selisih waktu tiba](images/distribusi-keterlambatan.png)

### Maskapai

Frontier (31,43%), JetBlue (31,18%), dan Spirit (29,14%) paling sering terlambat. Di antara maskapai besar, Delta paling baik (16,37%).

![Persentase terlambat per maskapai](images/maskapai.png)

### Bandara asal

Dari 66 bandara dengan minimal 20.000 penerbangan, empat dari sepuluh yang terburuk berada di Florida: Fort Lauderdale, Orlando, Miami, dan West Palm Beach. Bandara sibuk tidak selalu buruk. Atlanta, yang tersibuk, hanya 19,46%.

![Bandara paling sering terlambat dan paling tepat waktu](images/bandara.png)

![Peta keterlambatan per bandara asal](images/peta-bandara.png)

### Waktu

Keterlambatan meningkat dari pagi ke sore, dan yang tertinggi adalah Minggu Evening (32,1%). Juni dan Juli menjadi bulan yang paling rawan.

![Persentase terlambat menurut hari dan bagian hari](images/hari-dan-bagian-hari.png)

![Persentase terlambat per bulan](images/bulan.png)

Hari terburuk adalah 11 Januari (61,74% terlambat), dan hari terbaik 23 November (4,68%). Tanggal 11 Januari bertepatan dengan [gangguan sistem NOTAM milik FAA](https://www.faa.gov/newsroom/faa-notam-statement) yang sempat menghentikan keberangkatan domestik.

![Kalender persentase terlambat tiap hari sepanjang 2023](images/kalender-harian.png)

### Cuaca

Makin buruk cuaca di bandara asal, makin tinggi keterlambatan dan pembatalannya. Saat hujan lebat, pembatalan mencapai 5,05%, dibandingkan 0,80% saat tidak hujan. Angka ini menunjukkan hubungan, bukan bukti sebab-akibat langsung.

![Pengaruh cuaca terhadap keterlambatan dan pembatalan](images/pengaruh-cuaca.png)

### Penyebab

Efek berantai dari pesawat sebelumnya menyumbang 40,03% dari total menit keterlambatan, disusul faktor maskapai (36,43%) dan sistem navigasi udara (18,09%).

![Porsi menit keterlambatan per penyebab](images/penyebab.png)

## Model Prediksi

Model memprediksi apakah suatu penerbangan akan terlambat (klasifikasi biner).

- **Fitur:** jadwal, maskapai, bandara, kelompok jarak, umur pesawat, dan cuaca. Kolom seperti `Dep_Delay` tidak dipakai karena baru diketahui setelah pesawat berangkat (*data leakage*).
- **Pembagian data:** berdasarkan tanggal, yaitu 292 hari untuk latih dan 73 hari untuk uji, supaya model tidak menghafal cuaca pada hari yang sama. Dari tiap bagian diambil sampel 10%: 540.884 baris latih dan 133.891 baris uji.
- **Kelas tidak seimbang:** ditangani dengan bobot kelas yang dihitung dari data latih.

| Algoritma | Praproses | Parameter |
| :--- | :--- | :--- |
| Logistic Regression | StringIndexer, OneHotEncoder, StandardScaler | `maxIter=50`, `regParam=0.01` |
| Random Forest | StringIndexer | `numTrees=50`, `maxDepth=10`, `maxBins=400`, `seed=42` |

### Evaluasi

| Model | Accuracy | Precision | Recall | F1 | AUC |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Baseline (selalu tepat waktu) | 0,7963 | 0 | 0 | 0 | 0,5 |
| Logistic Regression tanpa cuaca | 0,6185 | 0,2893 | 0,5989 | 0,3901 | 0,6518 |
| Logistic Regression + cuaca | 0,6360 | 0,3047 | **0,6142** | 0,4074 | 0,6757 |
| Random Forest tanpa cuaca | 0,6386 | 0,2974 | 0,5682 | 0,3904 | 0,6558 |
| **Random Forest + cuaca** | 0,6704 | **0,3216** | 0,5570 | **0,4078** | **0,6765** |

- Baseline unggul di akurasi, tetapi tidak menemukan satu pun penerbangan yang terlambat. Karena itu akurasi tidak dijadikan ukuran utama.
- Data cuaca menaikkan AUC kedua model.
- Kemampuan model tergolong sedang. Dari 100 penerbangan yang diprediksi terlambat oleh Random Forest, sekitar 32 benar terlambat.

![Perbandingan AUC model](images/perbandingan-auc.png)

![Confusion matrix kedua model dengan cuaca](images/confusion-matrix.png)

Bagian hari menjadi fitur paling berpengaruh (0,276), dan seluruh fitur cuaca menyumbang 30,3%.

![Tingkat kepentingan fitur Random Forest](images/kepentingan-fitur.png)

## Rekomendasi

- **Penumpang:** pilih penerbangan pagi, terutama pada musim panas dan saat diperkirakan hujan lebat.
- **Maskapai:** beri jeda lebih panjang antarpenerbangan pada sore hari, dan siapkan pesawat cadangan saat prakiraan cuaca buruk.
- **Bandara:** siapkan kapasitas tambahan pada bulan Juni dan Juli, terutama di Florida.

## Keterbatasan

- Data hanya mencakup tahun 2023, sehingga pola tahun lain bisa berbeda.
- Waktu keberangkatan hanya berupa empat kelompok, bukan jam pasti.
- Data cuaca bersifat harian, dan model memakai cuaca yang benar-benar terjadi, bukan prakiraan.
- Alasan pembatalan tidak tersedia.
- Dataset tidak memiliki nilai kosong, dan pembuatnya tidak menjelaskan cara pembersihannya.
- Model dilatih dan diuji dengan sampel 10% data.

## Cara Menjalankan

Notebook dijalankan di [minilake](https://github.com/datalearns247/minilake) (Spark 3.5.6, Python 3.11). Spark memakai memori 4 GB yang diatur dari dalam notebook.

1. Unduh dataset dari [Kaggle](https://www.kaggle.com/datasets/bordanova/2023-us-civil-flights-delay-meteo-and-aircraft), lalu ekstrak. Dataset tidak disertakan di repositori ini karena ukurannya 1,1 GB.
2. Buat folder baru di dalam `notebooks/` milik minilake dengan susunan berikut:

   ```
   notebooks/
   └── flight-delays-2023/
       ├── analisis-keterlambatan-penerbangan-2023.ipynb
       └── dataset/
           ├── US_flights_2023.csv
           ├── Cancelled_Diverted_2023.csv
           ├── weather_meteo_by_airport.csv
           └── airports_geolocation.csv
   ```

3. Jalankan minilake, buka http://localhost:8888, lalu pilih **Restart & Run All**.

## Struktur Repositori

```
.
├── analisis-keterlambatan-penerbangan-2023.ipynb   # notebook lengkap beserta hasilnya
├── images/                                         # grafik yang diekspor dari notebook
├── .gitignore
└── README.md
```

## Anggota Kelompok

- Muhammad Hikmal Alfaridzy B.
- Muhammad Rafa Enrico
- Rajaba Hamim Maududi
