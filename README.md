# Analisis Pembebanan, Susut Teknis & Process Safety — Metering Alas–Taliwang

**Evaluasi Safe Operating Envelope, Indeks Susut Teknis, dan Anomali Operasi Sistem 70 kV**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/elzebrejv87/analisis_susut_load_profile/blob/main/metering_alas_taliwang.ipynb)

- **Penyusun:** Farid Azhar (NPM: 2506564121)
- **Program Studi:** Manajemen Keselamatan Proses — S2 Teknik Kimia, Universitas Indonesia
- **Mata Kuliah:** Analisa Data dan Keselamatan Proses (ADKP)

---

Repositori ini berisi dataset *load profile* interval 15-menit penghantar Alas–Taliwang (`Load_Profile_Alas_Taliwang.csv`) serta *notebook* analisis Python (`metering_alas_taliwang.ipynb`) untuk mengevaluasi pembebanan, menghitung parameter susut teknis, dan memantau indikator *Process Safety* / integritas aset kelistrikan berbasis data *metering* interval.

Seluruh kode analisis dan visualisasi tersimpan dalam [`metering_alas_taliwang.ipynb`](metering_alas_taliwang.ipynb) dan dapat dijalankan langsung melalui Google Colab.

---

## 1. Tujuan

1. **Validasi Integritas Data Metering:** Melakukan rekonsiliasi antara selisih stand register kumulatif (`kWh del`, `kWh rec`) dengan akumulasi energi interval 15-menit (`kWh del int`, `kWh rec int`).
2. **Evaluasi Pembebanan & Indikator Susut Teknis:** Menghitung *Load Factor* ($LF$), *Loss Load Factor* ($LLF$), faktor daya tertimbang ($\cos\varphi$), serta indeks kuadrat arus ($\sum I^2 \cdot \Delta t$) sebagai basis estimasi susut teknis penghantar dan transformator.
3. **Pemantauan Process Safety (*Safe Operating Envelope*):** Mengidentifikasi pelanggaran batas operasi aman sistem 70 kV, meliputi lonjakan stres termal (`kVA tot`), *undervoltage*, pemadaman (*outage*), ketidakseimbangan arus antar-fasa (*phase unbalance*), serta aliran daya balik (*reverse power flow*).

---

## 2. Data & Pra-Pemrosesan

- **Sumber Data:** Ekspor *Load Profile* AMR/ION Metering titik ukur (Penghantar Alas–Taliwang, sistem 70 kV).
- **Ukuran Dataset:** 3.072 baris × 17 kolom (periode `01/10/2026 00:15:00` s.d. `02/11/2026 00:00:00`, durasi total 32 hari / 768 jam).
- **Pembersihan Data (*Data Cleaning*):**

| Tahapan Pembersihan | Detail Perlakuan | Alasan Teknis |
| :--- | :--- | :--- |
| **Pemisahan Kolom *Fixed-Width*** | Memisahkan 17 kolom berdasarkan lebar karakter tetap (16 karakter per kolom numerik) | Mencegah pergeseran kolom akibat angka register besar (`kWh del`, `kWh rec`) yang menempel tanpa spasi. |
| **Standardisasi Format Numerik** | Menghapus pemisah ribuan titik (`.`) dan mengubah koma desimal (`,`) menjadi titik (`.`) | Memastikan seluruh kolom pengukuran terbaca langsung sebagai tipe numerik (`float64`) di `pandas`. |
| **Penanganan Nilai Kosong (`NaN`)** | Mempertahankan nilai kosong pada `PF lag tot` dan `Freq` saat kondisi *outage*/ekspor | Menjaga integritas baris tanpa menimbulkan galat interpolasi palsu saat bay tidak bertegangan. |

### Deskripsi Kolom Dataset
- `Date/Time`: Stempel waktu akhir interval pengukuran 15-menit.
- `kWh del int`, `kVARh del int`: Energi aktif dan reaktif kirim (*import*) per interval 15-menit.
- `kWh rec int`, `kVARh rec int`: Energi aktif dan reaktif terima (*export/reverse*) per interval 15-menit.
- `kWh del`, `kWh rec`: Stand register energi kumulatif kirim dan terima.
- `I a`, `I b`, `I c`: Arus per fasa (Ampere).
- `Vln a`, `Vln b`, `Vln c`: Tegangan fasa-netral per fasa (Volt).
- `PF lag tot`: Faktor daya tertinggal total (%).
- `Freq`: Frekuensi sistem (Hz).
- `kVAR tot`, `kVA tot`: Daya reaktif total (kVAR) dan daya semu total (kVA).

---

## 3. Metodologi & Formulasi Matematis

### a. Parameter Pembebanan & Susut Teknis
Rugi daya variabel pada penghantar tiga fasa berbanding lurus dengan kuadrat arus tiap fasa, sedangkan rasio susut rata-rata terhadap susut puncak direpresentasikan oleh *Load Factor* ($LF$) dan *Loss Load Factor* ($LLF$):

$$LF = \frac{S_{\text{avg}}}{S_{\max}}, \qquad LLF = \frac{\frac{1}{N}\sum_{t=1}^{N} S_t^2}{S_{\max}^2}$$

Indeks energi rugi tembaga (*copper loss index*) dihitung secara eksak dari arus tiap fasa per interval $\Delta t = 0{,}25\text{ jam}$:

$$I^2 t_{\text{3-fasa}} = \sum_{t=1}^{N} \left(I_{a,t}^2 + I_{b,t}^2 + I_{c,t}^2\right) \cdot \Delta t \quad [\text{A}^2\cdot\text{jam}]$$

Estimasi susut energi penghantar ($E_{\text{loss,line}}$) untuk resistansi per fasa $R_{\text{fasa}}$ ($\Omega$):

$$E_{\text{loss,line}} = \frac{R_{\text{fasa}} \cdot I^2 t_{\text{3-fasa}}}{1000} \quad [\text{kWh}]$$

### b. Indikator Process Safety (*Safe Operating Envelope* 70 kV)
Mengacu pada tegangan nominal sistem 70 kV ($V_{LN,\text{nom}} = \frac{70}{\sqrt{3}} = 40{,}41\text{ kV}$), batas toleransi tegangan Grid Code ($+5\%$ s.d. $-10\%$), serta standar ketidakseimbangan arus fasa (NEMA/IEC):

$$V_{LN,\min} = 0{,}90 \times 40{,}41\text{ kV} = 36{,}37\text{ kV}$$

$$I_{\text{unbalance}}(\%) = \frac{\max\left(\vert{}I_a - I_{\text{avg}}\vert{}, \vert{}I_b - I_{\text{avg}}\vert{}, \vert{}I_c - I_{\text{avg}}\vert{}\right)}{I_{\text{avg}}} \times 100\% \quad (\text{untuk } I_{\text{avg}} > 2\text{ A})$$

---

## 4. Hasil Analisis & Visualisasi

### a. Ringkasan Pembebanan & Indikator Susut Teknis (768 Jam)

| Parameter Pembebanan & Susut | Nilai Hasil Perhitungan | Keterangan & Implikasi Teknis |
| :--- | :--- | :--- |
| **Total Energi Kirim (`kWh del int`)** | `725.683,54 kWh` (`725,68 MWh`) | Selaras dengan selisih stand register kumulatif (`725.099,0 kWh` pasca titik awal). |
| **Total Energi Terima (`kWh rec int`)** | `88.521,39 kWh` (`88,52 MWh`) | Selaras dengan selisih stand register kumulatif (`88.521,0 kWh`). |
| **Beban Semu Puncak ($S_{\max}$)** | `6.800,46 kVA` | Terjadi pada `31/10/2026 pukul 11:45` ($I_{\max} = 64{,}01\text{ A}$ pada Fasa C). |
| **Beban Semu Rata-rata ($S_{\text{avg}}$)** | `1.186,92 kVA` | Utilisasi kapasitas rata-rata selama periode 32 hari pengamatan. |
| **Load Factor ($LF$)** | `17,45%` | Fluktuasi beban sangat tinggi dengan puncak beban sesaat yang tajam. |
| **Loss Load Factor ($LLF$)** | `4,66%` | Faktor pengali rugi daya puncak terhadap total durasi pengamatan. |
| **Indeks Rugi Tembaga Total ($I^2 t_{\text{3-fasa}}$)** | `388.427,52 A²·jam` | Puncak harian terjadi pada `31/10/2026` sebesar `72,53 × 10³ A²·jam` (`18,7%` total bulanan). |
| **Faktor Daya Tertimbang ($\cos\varphi$)** | `0,8932` | Kenaikan rugi saluran akibat daya reaktif sebesar `+25,3%` dibanding $\cos\varphi = 1$. |

![Visualisasi Pembebanan & Parameter Susut Teknis](Images/beban_dan_susut_MW-1503A798-02.png)

### b. Ringkasan Indikator Process Safety (*Safe Operating Envelope*)

| Indikator Process Safety | Batas Operasi Aman | Hasil Pengamatan | Risiko Integritas Aset |
| :--- | :--- | :--- | :--- |
| **Stres Termal Puncak (`kVA tot`)** | P95: `2.744,09 kVA`<br>P99: `4.355,49 kVA` | **Maks: `6.800,46 kVA`** (`31/10 11:45`, berlangsung ~4 jam > `5.000 kVA`) | Percepatan penuaan termal isolasi kertas & ekspansi minyak transformator (*hot-spot*). |
| **De-energized / Outage** | $V_{LN} \ge 30{,}00\text{ kV}$ | **8 interval (`2,00 jam`)** pada `20/10/2026 09:30–11:15` | *Lagging indicator* pemadaman; perlu pengawasan *inrush current* saat *re-energizing*. |
| **Undervoltage Operasional** | $V_{LN} \ge 36{,}37\text{ kV}$ ($-10\%$ nominal) | **10 interval (`2,50 jam`)**, minimum `35,65 kV` (Fasa A) | Terjadi bersamaan dengan beban puncak; meningkatkan arus tarik beban & pemanasan belitan. |
| **Ketidakseimbangan Arus Fasa** | $\le 10\%$ (Peringatan)<br>$\le 20\%$ (Kritis) | **> 10%: 1.499 interval (`48,8%`)**<br>**> 20%: 256 interval** (Maks `44,40%`) | Pemanasan lokal (*stray flux heating*) pada tangki/bushing & arus urutan nol netral. |
| **Aliran Daya Balik (*Reverse Flow*)** | `kWh rec int == 0` | **901 interval (`225,25 jam`)**, puncak `628,19 kWh/15m` (`19/10 06:45`) | Perubahan siklus gradien termal belitan & pengujian koordinasi proteksi arah. |

![Analisis Process Safety & Integritas Aset Listrik](Images/process_safety_load_profile.png)

---

## 5. Keterbatasan Analisis

1. **Data Satu Sisi Pengukuran (*Single-End Metering*):** Dataset berasal dari satu titik ukur Penghantar 70 kV Alas-Taliwang, sehingga perhitungan susut penghantar menggunakan pendekatan indeks kuadrat arus ($\sum I^2 \cdot \Delta t$) dan parameter resistansi konduktor ($R_{\text{fasa}}$), bukan selisih langsung energi kirim–terima dua gardu induk.
2. **Parameter Fisik Transformator & Penghantar:** Nilai resistansi saluran ($R_{\text{fasa}}$), rugi inti ($P_0$), dan rugi beban penuh ($P_{cu}$) pada *notebook* bersifat parametrik dan perlu disesuaikan dengan data *nameplate* / hasil uji aset aktual di lapangan.
3. **Resolusi Interval 15-Menit:** Transien cepat berdurasi sub-detik hingga beberapa detik (seperti *inrush current* saat *energizing* atau *voltage sag* sesaat) teragregasi dalam rata-rata interval 15-menit.

---

## 6. Cara Menjalankan

1. Klik lencana **Open in Colab** di bagian atas halaman ini, atau buka [`metering_alas_taliwang.ipynb`](metering_alas_taliwang.ipynb) di Google Colab.
2. Pilih Runtime → Run all untuk menjalankan seluruh perhitungan pembebanan, indikator susut, dan grafik Process Safety.
   Pustaka Python yang digunakan: pandas, numpy, matplotlib, seaborn (seluruhnya sudah terpasang secara bawaan di Google Colab).

---

## 7. Struktur repository
```
├── metering_alas_taliwang.ipynb          # Notebook utama (pra-pemrosesan, perhitungan susut & process safety)
├── Load_Profile_Alas_Taliwang.csv        # Dataset load profile bersih interval 15-menit (3.072 baris)
├── Images/                               # Folder grafik hasil analisis untuk dokumentasi README
│   ├── beban_dan_susut_MW-1503A798-02.png
│   └── process_safety_load_profile.png
└── README.md                             # Dokumentasi proyek
```
---

## 8. Referensi
1. IEEE Std C57.91-2011, IEEE Guide for Loading Mineral-Oil-Immersed Transformers and Step-Voltage Regulators.
2. IEC 60076-7:2018, Power transformers — Part 7: Loading guide for mineral-oil-immersed power transformers.
3. NEMA MG 1-2016 / IEC 61000-4-30, Electromagnetic Compatibility (EMC) — Part 4-30: Testing and measurement techniques — Power quality measurement methods.
4. Peraturan Menteri ESDM No. 20 Tahun 2020, Aturan Jaringan Sistem Tenaga Listrik (Grid Code).
5. SPLN D3.005 / SPLN T6.001, Standar Perusahaan Umum Listrik Negara — Pedoman Perhitungan Susut Teknis dan Non-Teknis Jaringan Tenaga Listrik.
6. Center for Chemical Process Safety (CCPS), Guidelines for Asset Integrity Management & Process Safety Leading and Lagging Metrics.
