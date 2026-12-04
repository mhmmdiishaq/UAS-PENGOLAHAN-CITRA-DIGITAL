# Pengaruh Fitur Histogram dan HSV terhadap Klasifikasi Kekeruhan Air dengan Random Forest

# Ringkasan

Pemantauan kekeruhan air umumnya memerlukan turbidimeter sehingga kurang praktis untuk pengamatan cepat. Penelitian ini menguji apakah fitur warna sederhana dari citra sudah cukup untuk membedakan lima tingkat kekeruhan (200–800 NTU), serta fitur mana yang paling sesuai: **Histogram**, **HSV**, atau **gabungan keduanya**.

**Temuan utama**

- Skenario terbaik: **fitur HSV + 50 pohon** dengan akurasi uji **98,57%**, F1-score makro **0,9857**, dan akurasi validasi silang **99,11%**.
- Fitur gabungan (Histogram + HSV) menghasilkan akurasi uji yang sama dengan HSV, sehingga **hipotesis bahwa penggabungan fitur lebih baik tidak terbukti**.
- Fitur Histogram memberi hasil lebih rendah (akurasi uji 96,43%–97,14%).
- Jumlah pohon (50, 100, 200) berpengaruh sangat kecil; 50 pohon sudah cukup.
- Seluruh kesalahan prediksi terjadi antara **Kelas 3 (440–560 NTU)** dan **Kelas 4 (560–680 NTU)**.


# Dataset: Deep Learning-Driven of Turbidity Levels

# Informasi Dataset

| Item | Keterangan |
| Nama | Deep Learning-Driven of Turbidity Levels Dataset |
| Pembuat | Iván Trejo-Zúñiga, Martin Moreno, Rene Francisco Santana-Cruz, Fidel Meléndez-Vázquez |
| Penerbit | Zenodo (CERN) |
| Versi | 1.0 (dipublikasikan 3 Juli 2024) |
| DOI | [10.5281/zenodo.12631882](https://doi.org/10.5281/zenodo.12631882) |
| Halaman dataset | <https://zenodo.org/records/12631882> |
| Lisensi | [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/legalcode) |
| Ukuran total | sekitar 2,1 GB |
| Artikel pendamping | Trejo-Zúñiga *et al.*, "Deep-Learning-Driven Turbidity Level Classification," *Big Data Cogn. Comput.*, vol. 8, no. 8, 2024, doi: [10.3390/bdcc8080089](https://doi.org/10.3390/bdcc8080089) |

> Halaman Zenodo menandai bahwa **ada versi yang lebih baru** dari record ini. Tautan di dokumen ini menunjuk ke versi 1.0 yang disitasi pada artikel pendamping. Bila ingin memakai versi terbaru, buka <https://zenodo.org/records/12631882/latest> dan periksa perbedaan isinya.

# Isi Dataset

Dataset berisi citra sampel air dalam wadah silinder transparan yang diambil dalam kondisi pencahayaan terkendali, lengkap dengan nilai NTU yang diukur memakai turbidimeter. Citra dikelompokkan ke dalam lima kelas.

| Kelas | Rentang NTU | Tingkat kekeruhan |
| --- | --- | --- |
| Kelas 1 | 200–320 | Rendah |
| Kelas 2 | 320–440 | Sedang |
| Kelas 3 | 440–560 | Menengah |
| Kelas 4 | 560–680 | Tinggi |
| Kelas 5 | 680–800 | Sangat tinggi |

Pada penelitian ini seluruh citra yang cocok dengan label digunakan, yaitu **700 citra** (140 citra per kelas, seimbang).

# Berkas yang tersedia di Zenodo

| Berkas | Ukuran | MD5 | Fungsi |
| `Base NTU.xlsx` | 22,1 kB | `ee9e1c91cc213048528df416f54a2f42` | Label: nama berkas citra, nilai NTU, dan kelas |
| `Fotos NTU-20240703T053605Z-004.zip` | 2,1 GB | `53f013a31627c5e8cf756c9fc0b2aaa6` | Kumpulan foto sampel |

# Format data

- **Citra:** format RAW Nikon **`.NEF`** dengan nama berkas `DSC_xxxx`. Format ini tidak bisa dibuka oleh banyak pustaka gambar biasa, jadi perlu pustaka seperti [`rawpy`](https://pypi.org/project/rawpy/).
- **Label:** berkas Excel `.xlsx`. Pada penelitian ini berkas tersebut juga dipakai untuk membaca nomor foto, nilai NTU, rentang NTU tiap kelas, dan penanda seri pengambilan foto (seri 1 sampai 7).

# Kondisi pengambilan citra (menurut artikel pendamping)

- Kamera Nikon D3300 dengan lensa tetap 35 mm, ISO tetap 100.
- Sampel diletakkan di tengah *photo lightbox* Puluz dengan lampu LED difus untuk meminimalkan bayangan dan pantulan.
- Nilai NTU diukur dengan Hach 2100P Portable Turbidimeter.

---

# Cara Mengunduh

Pastikan ruang penyimpanan kosong minimal **± 5 GB** (berkas zip 2,1 GB, ditambah ruang untuk hasil ekstraksi).

# Opsi 1: Lewat browser (paling mudah)

1. Buka <https://zenodo.org/records/12631882>.
2. Gulir ke bagian **Files**.
3. Klik **Download** pada `Base NTU.xlsx` dan `Fotos NTU-20240703T053605Z-004.zip`.

# Opsi 2: Lewat terminal dengan `wget`

```bash
mkdir -p data && cd data

wget -O "Base NTU.xlsx" \
  "https://zenodo.org/records/12631882/files/Base%20NTU.xlsx?download=1"

wget -O "Fotos NTU-20240703T053605Z-004.zip" \
  "https://zenodo.org/records/12631882/files/Fotos%20NTU-20240703T053605Z-004.zip?download=1"
```

# Opsi 3: Lewat terminal dengan `curl`

```bash
mkdir -p data && cd data

curl -L -o "Base NTU.xlsx" \
  "https://zenodo.org/records/12631882/files/Base%20NTU.xlsx?download=1"

curl -L -o "Fotos NTU-20240703T053605Z-004.zip" \
  "https://zenodo.org/records/12631882/files/Fotos%20NTU-20240703T053605Z-004.zip?download=1"
```

Untuk berkas besar, `wget -c` atau `curl -C -` dapat melanjutkan unduhan yang terputus.

# Opsi 4: Lewat Python

```python
import os
import requests

BASE = "https://zenodo.org/records/12631882/files"
FILES = [
    "Base NTU.xlsx",
    "Fotos NTU-20240703T053605Z-004.zip",
]

os.makedirs("data", exist_ok=True)

for name in FILES:
    url = f"{BASE}/{requests.utils.quote(name)}?download=1"
    out = os.path.join("data", name)
    print("Mengunduh:", name)
    with requests.get(url, stream=True, timeout=60) as r:
        r.raise_for_status()
        with open(out, "wb") as f:
            for chunk in r.iter_content(chunk_size=1024 * 1024):
                f.write(chunk)
print("Selesai.")
```

### Opsi 5: Google Colab

```python
!mkdir -p /content/data
!wget -O "/content/data/Base NTU.xlsx" "https://zenodo.org/records/12631882/files/Base%20NTU.xlsx?download=1"
!wget -O "/content/data/Fotos NTU-20240703T053605Z-004.zip" "https://zenodo.org/records/12631882/files/Fotos%20NTU-20240703T053605Z-004.zip?download=1"
!unzip -q "/content/data/Fotos NTU-20240703T053605Z-004.zip" -d /content/data/fotos
```

---

# Verifikasi Unduhan

Bandingkan checksum MD5 dengan nilai pada tabel di atas.

**Linux / macOS**

```bash
md5sum "data/Base NTU.xlsx" "data/Fotos NTU-20240703T053605Z-004.zip"
# macOS: gunakan `md5 -r` sebagai pengganti `md5sum`
```

**Windows (PowerShell)**

```powershell
Get-FileHash "data\Base NTU.xlsx" -Algorithm MD5
Get-FileHash "data\Fotos NTU-20240703T053605Z-004.zip" -Algorithm MD5
```

# Ekstraksi

```bash
unzip "data/Fotos NTU-20240703T053605Z-004.zip" -d data/fotos
```

Nama berkas zip memuat akhiran `-004`, yang menandakan zip ini adalah hasil ekspor sebagian dari layanan penyimpanan awan. Setelah diekstrak, periksa struktur folder dan jumlah berkas `.NEF` sebelum memprosesnya, karena susunan folder di dalam zip tidak dijelaskan pada halaman Zenodo.

```bash
find data/fotos -iname "*.nef" | wc -l
```

---

# Membaca Dataset

Instal pustaka yang dibutuhkan:

```bash
pip install pandas openpyxl rawpy opencv-python numpy
```

Membaca label (periksa dulu nama kolomnya karena tidak didokumentasikan di halaman Zenodo):

```python
import pandas as pd

df = pd.read_excel("data/Base NTU.xlsx")
print(df.shape)
print(df.columns.tolist())
print(df.head())
```

Membaca satu foto RAW `.NEF` dan mengubah ukurannya, sesuai prapemrosesan pada penelitian ini (white balance bawaan kamera, setengah resolusi, tanpa penyesuaian kecerahan otomatis, ukuran akhir 256×256):

```python
import cv2
import rawpy

path = "data/fotos/DSC_0001.NEF"  # ganti dengan berkas yang ada

with rawpy.imread(path) as raw:
    rgb = raw.postprocess(
        use_camera_wb=True,
        half_size=True,
        no_auto_bright=True,
    )

rgb = cv2.resize(rgb, (256, 256), interpolation=cv2.INTER_AREA)
print(rgb.shape)  # (256, 256, 3)
```