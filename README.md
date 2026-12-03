# Analisis Pembebanan, Susut Teknis & Process Safety — Load Profile (`MW-1503A798-02`)

Repositori ini berisi dataset *load profile* interval 15-menit yang telah dibersihkan (`Load_Profile_MW-1503A798-02.csv`) serta *notebook* Google Colab untuk evaluasi integritas aset (*Process Safety*), profil pembebanan, dan perhitungan indikator susut teknis pada titik pengukuran **MW-1503A798-02** (sistem 70 kV).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/analisis_susut_load_profile/blob/main/NAMA_NOTEBOOK.ipynb)
*(Ganti `USERNAME` dan `NAMA_NOTEBOOK.ipynb` pada tautan lencana di atas setelah file notebook diunggah ke repositori ini).*

---

## 1. Struktur Repositori

| Nama Berkas | Keterangan |
| :--- | :--- |
| `Load_Profile_MW-1503A798-02.csv` | Dataset *load profile* bersih (3.072 baris, 17 kolom, format UTF-8 desimal titik) periode `01/10/2026 00:15` s.d. `02/11/2026 00:00`. |
| `NAMA_NOTEBOOK.ipynb` | *Notebook* Python (Google Colab) untuk memuat data langsung dari GitHub, menghitung KPI *Process Safety*, *Load Factor*, *Loss Load Factor*, dan menampilkan grafik evaluasi. |
| `process_safety_load_profile.png` | Grafik 4-panel evaluasi *Safe Operating Envelope* (tegangan, stres termal kVA, ketidakseimbangan arus, dan aliran daya dua arah). |
| `beban_dan_susut_MW-1503A798-02.png` | Grafik 3-panel profil pembebanan harian, indeks kontribusi susut tembaga ($\sum I^2 \cdot \Delta t$), dan *Load Duration Curve* (LDC). |
| `README.md` | Dokumentasi struktur data, ringkasan hasil analisis, grafik, dan referensi teknis. |

---

## 2. Visualisasi Grafik Hasil Analisis

### A. Dashboard Process Safety & Integritas Aset Listrik
![Analisis Process Safety & Integritas Aset Listrik](process_safety_load_profile.png)

### B. Visualisasi Pembebanan & Indeks Kontribusi Susut Teknis
![Visualisasi Pembebanan & Parameter Susut Teknis](beban_dan_susut_MW-1503A798-02.png)

*(Catatan: Pastikan file `process_safety_load_profile.png` dan `beban_dan_susut_MW-1503A798-02.png` sudah diunggah ke repositori ini agar gambar tampil otomatis).*

---

## 3. Tabel Hasil Perhitungan Pembebanan, Susut & Process Safety

### A. Ringkasan Indikator Pembebanan & Susut Teknis (3.072 Interval / 768 Jam)

| Parameter Pembebanan & Susut | Nilai Hasil Perhitungan | Keterangan & Implikasi Teknis |
| :--- | :--- | :--- |
| **Total Energi Kirim (`kWh del int`)** | `725.683,54 kWh` (`725,68 MWh`) | Selaras dengan selisih register kumulatif (`725.099,0 kWh` pasca titik awal). |
| **Total Energi Terima (`kWh rec int`)** | `88.521,39 kWh` (`88,52 MWh`) | Selaras dengan selisih register kumulatif (`88.521,0 kWh`). |
| **Beban Semu Puncak ($S_{\max}$)** | `6.800,46 kVA` | Terjadi pada `31/10/2026 pukul 11:45` ($I_{\max} = 64,01\text{ A}$ pada Fasa C). |
| **Beban Semu Rata-rata ($S_{\text{avg}}$)** | `1.186,92 kVA` | Tingkat utilisasi kapasitas rata-rata selama periode 32 hari. |
| **Load Factor ($LF = S_{\text{avg}} / S_{\max}$)** | `17,45%` | Fluktuasi beban tinggi dengan rasio puncak terhadap rata-rata yang tajam. |
| **Loss Load Factor ($LLF = \overline{S^2}/S_{\max}^2$)** | `4,66%` | Faktor pengali rugi daya puncak untuk estimasi susut energi variabel. |
| **Indeks Rugi Tembaga ($\sum (I_a^2+I_b^2+I_c^2)\Delta t$)** | `388.427,52 A²·jam` | Puncak harian pada `31/10/2026` sebesar `72,53 × 10³ A²·jam` (`18,7%` total bulanan). |
| **Faktor Daya Tertimbang ($\cos\varphi$)** | `0,8932` | Kenaikan rugi saluran akibat daya reaktif sebesar `+25,3%` terhadap kondisi $\cos\varphi = 1$. |

### B. Ringkasan Indikator Process Safety & Safe Operating Envelope (70 kV)

| Indikator Process Safety | Batas Operasi Aman | Hasil Pengamatan | Risiko Integritas Aset |
| :--- | :--- | :--- | :--- |
| **Stres Termal Puncak (`kVA tot`)** | P95: `2.744,09 kVA`<br>P99: `4.355,49 kVA` | **Maks: `6.800,46 kVA`** (`31/10 11:45`, berlangsung ~4 jam > `5.000 kVA`) | Percepatan penuaan termal isolasi kertas & ekspansi minyak transformator (*hot-spot*). |
| **De-energized / Outage** | $V_{LN} \ge 30,00\text{ kV}$ | **8 interval (`2,00 jam`)** pada `20/10/2026 09:30–11:15` | *Lagging indicator* pemadaman; perlu pengawasan *inrush current* saat *re-energizing*. |
| **Undervoltage Operasional** | $V_{LN} \ge 36,37\text{ kV}$ ($-10\%$ nominal $40,41\text{ kV}$) | **10 interval (`2,50 jam`)**, minimum `35,65 kV` (Fasa A) | Terjadi bersamaan dengan beban puncak; meningkatkan arus tarik beban & pemanasan belitan. |
| **Ketidakseimbangan Arus Fasa** | $\le 10\%$ (Peringatan)<br>$\le 20\%$ (Kritis) | **> 10%: 1.499 interval (`48,8%`)**<br>**> 20%: 256 interval** (Maks `44,40%`) | Pemanasan lokal (*stray flux heating*) pada tangki/bushing & arus urutan nol netral. |
| **Aliran Daya Balik (*Reverse Flow*)** | `kWh rec int == 0` | **901 interval (`225,25 jam`)**, puncak `628,19 kWh/15m` (`19/10 06:45`) | Perubahan siklus gradien termal belitan & pengujian koordinasi proteksi arah. |

---

## 4. Cara Menjalankan di Google Colab

Pengguna lain dapat langsung memuat dataset dari repositori ini ke dalam Google Colab tanpa perlu mengunggah file secara manual:

```python
import pandas as pd

url_csv = "[https://raw.githubusercontent.com/USERNAME/analisis_susut_load_profile/main/Load_Profile_MW-1503A798-02.csv](https://raw.githubusercontent.com/USERNAME/analisis_susut_load_profile/main/Load_Profile_MW-1503A798-02.csv)"
df = pd.read_csv(url_csv)
df['Date/Time'] = pd.to_datetime(df['Date/Time'], format='%d/%m/%Y %H:%M:%S.%f')

df.head()

IEEE Std C57.91-2011, IEEE Guide for Loading Mineral-Oil-Immersed Transformers and Step-Voltage Regulators — Acuan evaluasi batas stres termal, penuaan isolasi, dan suhu hot-spot akibat pembebanan puncak.IEC 60076-7:2018, Power transformers — Part 7: Loading guide for mineral-oil-immersed power transformers — Pedoman faktor pembebanan transien dan evaluasi integritas termal transformator tenaga.NEMA MG 1-2016 / IEC 61000-4-30, Electromagnetic Compatibility (EMC) — Part 4-30: Testing and measurement techniques — Power quality measurement methods — Definisi perhitungan ketidakseimbangan tegangan dan arus antar-fasa (phase unbalance).Peraturan Menteri ESDM No. 20 Tahun 2020, Aturan Jaringan Sistem Tenaga Listrik (Grid Code) — Ketentuan batas toleransi tegangan operasi sistem tegangan tinggi 70 kV ($+5\%$ hingga $-10\%$) dan kualitas daya sistem transmisi.SPLN D3.005 / SPLN T6.001, Standar Perusahaan Umum Listrik Negara — Pedoman Perhitungan Susut Teknis dan Non-Teknis Jaringan Tenaga Listrik — Metodologi rekonsiliasi energi metering dan perhitungan susut variabel berbasis Loss Load Factor ($LLF$) serta kuadrat arus ($\sum I^2 R \Delta t$).CCPS (Center for Chemical Process Safety), Guidelines for Asset Integrity Management & Process Safety Leading and Lagging Metrics — Kerangka pemantauan Safe Operating Envelope (SOE) dan indikator dini kegagalan peralatan berisiko tinggi.
