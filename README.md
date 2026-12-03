# Pengaruh Fitur Histogram dan HSV terhadap Klasifikasi Kekeruhan Air dengan Random Forest

# Ringkasan

Pemantauan kekeruhan air umumnya memerlukan turbidimeter sehingga kurang praktis untuk pengamatan cepat. Penelitian ini menguji apakah fitur warna sederhana dari citra sudah cukup untuk membedakan lima tingkat kekeruhan (200–800 NTU), serta fitur mana yang paling sesuai: **Histogram**, **HSV**, atau **gabungan keduanya**.

**Temuan utama**

- Skenario terbaik: **fitur HSV + 50 pohon** dengan akurasi uji **98,57%**, F1-score makro **0,9857**, dan akurasi validasi silang **99,11%**.
- Fitur gabungan (Histogram + HSV) menghasilkan akurasi uji yang sama dengan HSV, sehingga **hipotesis bahwa penggabungan fitur lebih baik tidak terbukti**.
- Fitur Histogram memberi hasil lebih rendah (akurasi uji 96,43%–97,14%).
- Jumlah pohon (50, 100, 200) berpengaruh sangat kecil; 50 pohon sudah cukup.
- Seluruh kesalahan prediksi terjadi antara **Kelas 3 (440–560 NTU)** dan **Kelas 4 (560–680 NTU)**.


# Dataset

Data sekunder dari dataset **Deep Learning-Driven of Turbidity Levels** (Trejo-Zúñiga *et al.*, 2024, *Big Data Cogn. Comput.*, doi: [10.3390/bdcc8080089](https://doi.org/10.3390/bdcc8080089)).

| Kelas | Rentang NTU | Jumlah citra | Data latih | Data uji |
| --- | --- | --- | --- | --- |
| Kelas 1 | 200–320 | 140 | 112 | 28 |
| Kelas 2 | 320–440 | 140 | 112 | 28 |
| Kelas 3 | 440–560 | 140 | 112 | 28 |
| Kelas 4 | 560–680 | 140 | 112 | 28 |
| Kelas 5 | 680–800 | 140 | 112 | 28 |
| **Total** | | **700** | **560** | **140** |

- Pembagian data 80:20, berlapis (*stratified*) terhadap kelas dan seri pengambilan foto, `random_state = 42`.
- Label dan nomor foto dibaca dari berkas `Base_NTU.xlsx`, lalu dicocokkan dengan nama berkas citra `DSC_xxxx` (format RAW `.NEF`).