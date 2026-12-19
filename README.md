# Analisis Keterlambatan Penerbangan AS 2015 dengan PySpark

Analisis dan prediksi keterlambatan **5.819.079 penerbangan** domestik Amerika Serikat tahun 2015. Data diolah dengan PySpark, divisualisasikan dengan Seaborn, dan diprediksi dengan Spark MLlib.

Final Project mata kuliah Big Data, kelas TI-3C, Politeknik Negeri Semarang.

Notebook: [analisis-keterlambatan-penerbangan.ipynb](analisis-keterlambatan-penerbangan.ipynb)

## Hasil Utama

Penerbangan disebut terlambat jika tiba 15 menit atau lebih setelah jadwal. Secara keseluruhan, 18,61% penerbangan terlambat.

| Pertanyaan | Jawaban |
| :--- | :--- |
| Maskapai mana yang paling sering terlambat? | Spirit (29,71%). Paling tepat waktu: Hawaiian (11,33%) |
| Bandara asal mana yang paling rawan? | Chicago O'Hare (24,10%). Paling tepat waktu: Honolulu (10,80%) |
| Kapan paling sering terlambat? | Pukul 20 (26,32%). Paling rendah pukul 05 (7,27%) |
| Apa penyebab utamanya? | Pesawat sebelumnya terlambat (39,84% dari total menit keterlambatan) |
| Bisakah diprediksi sebelum berangkat? | Sebagai indikasi risiko, dengan AUC 0,647 |

![Persentase terlambat per jam berangkat](images/jam-berangkat.png)

![Peta keterlambatan per bandara asal](images/peta-bandara.png)

![Persentase terlambat per maskapai](images/maskapai.png)

![Penyebab keterlambatan dan pembatalan](images/penyebab.png)

## Model Prediksi

Model hanya memakai informasi yang diketahui sebelum pesawat berangkat: bulan, hari, jam, maskapai, bandara asal dan tujuan, jarak, dan durasi terjadwal. Kolom seperti `DEPARTURE_DELAY` tidak dipakai karena membocorkan jawaban.

| Model | Accuracy | Precision | Recall | F1 | AUC |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Baseline (selalu tepat waktu) | 0,8069 | 0 | 0 | 0 | 0,5 |
| Logistic Regression | 0,5923 | 0,2661 | 0,6323 | 0,3746 | 0,6474 |
| Random Forest | 0,6023 | 0,2686 | 0,6152 | 0,3739 | 0,6457 |

Baseline unggul di akurasi, tetapi tidak menemukan satu pun penerbangan yang terlambat.

## Cara Menjalankan

Notebook dijalankan di [minilake](https://github.com/datalearns247/minilake) (Spark 3.5.6, Python 3.11).

1. Unduh dataset dari [Kaggle: 2015 Flight Delays and Cancellations](https://www.kaggle.com/datasets/usdot/flight-delays), lalu ekstrak.
2. Simpan notebook dan dataset di folder `notebooks/` milik minilake:

   ```
   notebooks/
   ├── analisis-keterlambatan-penerbangan.ipynb
   └── dataset/
       ├── flights.csv
       ├── airlines.csv
       └── airports.csv
   ```

3. Jalankan minilake, buka http://localhost:8888, lalu pilih **Restart & Run All**.

Spark memakai memori 4 GB yang diatur dari dalam notebook.

## Keterbatasan

- Data hanya mencakup tahun 2015.
- Data Oktober tidak ikut dalam analisis bandara dan model karena kode bandaranya berupa angka.
- Model dilatih dengan sampel 8% data, diuji dengan 2% data, dan belum memakai data cuaca.

## Anggota Kelompok

- Muhammad Hikmal Alfaridzy B.
- Muhammad Rafa Enrico
- Rajaba Hamim Maududi
