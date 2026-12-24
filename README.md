# Analisis Pengaruh Cuaca dan Jadwal terhadap Keterlambatan Penerbangan AS 2023 dengan PySpark

Analisis dan prediksi keterlambatan **6,7 juta penerbangan** domestik Amerika Serikat tahun 2023, digabungkan dengan data cuaca harian tiap bandara. Data diolah dengan PySpark, divisualisasikan dengan Seaborn, dan diprediksi dengan Spark MLlib.

Final Project mata kuliah Big Data, kelas TI-3C, Politeknik Negeri Semarang.

- **Notebook:** [analisis-keterlambatan-penerbangan-2023.ipynb](analisis-keterlambatan-penerbangan-2023.ipynb)
- **Dataset:** [US 2023 Civil Flights, Delays, Meteo and Aircrafts (Kaggle)](https://www.kaggle.com/datasets/bordanova/2023-us-civil-flights-delay-meteo-and-aircraft)

## Hasil Utama

Penerbangan disebut terlambat jika tiba 15 menit atau lebih setelah jadwal. Dari 6.743.369 penerbangan yang tiba, 20,56% terlambat.

| Pertanyaan | Jawaban |
| :--- | :--- |
| Maskapai mana yang paling sering terlambat? | Frontier (31,43%). Paling tepat waktu: Republic Airways (13,07%) |
| Bandara asal mana yang paling rawan? | Fort Lauderdale (31,25%). Paling tepat waktu: Boise (14,96%) |
| Kapan paling sering terlambat? | Evening (28,45%), dua kali lipat dari Morning (14,01%). Bulan tertinggi: Juli (28,6%) |
| Seberapa besar pengaruh cuaca? | Terlambat 35,43% saat hujan lebat, 18,08% saat tidak hujan |
| Apakah pesawat tua lebih sering terlambat? | Tidak, korelasinya mendekati nol (0,013) |
| Apa penyebab utamanya? | Pesawat sebelumnya terlambat (40,03% dari total menit keterlambatan) |
| Bisakah diprediksi sebelum berangkat? | Sebagai indikasi risiko, dengan AUC 0,6765 |

![Pengaruh cuaca terhadap keterlambatan dan pembatalan](images/pengaruh-cuaca.png)

![Peta keterlambatan per bandara asal](images/peta-bandara.png)

![Persentase terlambat per maskapai](images/maskapai.png)

![Persentase terlambat menurut hari dan bagian hari](images/hari-dan-bagian-hari.png)

Hari terburuk adalah 11 Januari (61,74% terlambat), dan hari terbaik 23 November (4,68%).

![Kalender persentase terlambat tiap hari sepanjang 2023](images/kalender-harian.png)

## Model Prediksi

Model hanya memakai informasi yang dapat diketahui sebelum pesawat berangkat: jadwal, maskapai, bandara, umur pesawat, dan cuaca. Kolom seperti `Dep_Delay` tidak dipakai karena membocorkan jawaban. Data latih dan data uji dipisah berdasarkan tanggal supaya model tidak menghafal cuaca pada hari yang sama.

| Model | Accuracy | Precision | Recall | F1 | AUC |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Baseline (selalu tepat waktu) | 0,7963 | 0 | 0 | 0 | 0,5 |
| Logistic Regression tanpa cuaca | 0,6185 | 0,2893 | 0,5989 | 0,3901 | 0,6518 |
| Logistic Regression + cuaca | 0,6360 | 0,3047 | 0,6142 | 0,4074 | 0,6757 |
| Random Forest tanpa cuaca | 0,6386 | 0,2974 | 0,5682 | 0,3904 | 0,6558 |
| Random Forest + cuaca | 0,6704 | 0,3216 | 0,5570 | 0,4078 | 0,6765 |

Baseline unggul di akurasi, tetapi tidak menemukan satu pun penerbangan yang terlambat. Penambahan data cuaca menaikkan AUC kedua model.

![Perbandingan AUC model](images/perbandingan-auc.png)

## Cara Menjalankan

Notebook dijalankan di [minilake](https://github.com/datalearns247/minilake) (Spark 3.5.6, Python 3.11).

1. Unduh dataset dari [Kaggle](https://www.kaggle.com/datasets/bordanova/2023-us-civil-flights-delay-meteo-and-aircraft), lalu ekstrak.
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

Spark memakai memori 4 GB yang diatur dari dalam notebook. Dataset tidak disertakan di repo karena ukurannya 1,1 GB.

## Keterbatasan

- Data hanya mencakup tahun 2023.
- Waktu keberangkatan hanya berupa empat kelompok, bukan jam pasti.
- Data cuaca bersifat harian, dan model memakai cuaca yang benar-benar terjadi, bukan prakiraan.
- Alasan pembatalan tidak tersedia.
- Dataset tidak memiliki nilai kosong, dan pembuatnya tidak menjelaskan cara pembersihannya.
- Model dilatih dan diuji dengan sampel 10% data.

## Anggota Kelompok

- Muhammad Hikmal Alfaridzy B.
- Muhammad Rafa Enrico
- Rajaba Hamim Maududi
