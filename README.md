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
| `README.md` | Dokumentasi struktur data, ringkasan metrik teknis, dan panduan penggunaan. |

---

## 2. Ringkasan Metrik Teknis & Process Safety (768 Jam Pengamatan)

### A. Pembebanan & Parameter Susut Teknis
* **Total Energi Kirim (`kWh del int`):** `725.683,54 kWh` (`725,68 MWh`) — tervalidasi selaras dengan selisih register kumulatif (`725.099,0 kWh` pasca titik awal).
* **Total Energi Terima (`kWh rec int`):** `88.521,39 kWh` (`88,52 MWh`) — tervalidasi selaras dengan selisih register kumulatif (`88.521,0 kWh`).
* **Beban Semu Puncak ($S_{\max}$):** `6.800,46 kVA` (terjadi pada `31/10/2026 pukul 11:45`).
* **Beban Semu Rata-rata ($S_{\text{avg}}$):** `1.186,92 kVA`.
* **Load Factor ($LF$):** `17,45%`
* **Loss Load Factor ($LLF$):** `4,66%`
* **Indeks Rugi Tembaga Total ($\sum (I_a^2+I_b^2+I_c^2)\Delta t$):** `388.427,52 A²·jam` (puncak harian pada `31/10/2026` sebesar `72,53 × 10³ A²·jam` atau `18,7%` dari total bulanan).
* **Faktor Daya Tertimbang ($\cos\varphi$):** `0,8932`

### B. Indikator Process Safety & Safe Operating Envelope (70 kV)
* **De-energized / Outage ($V_{LN} < 30\text{ kV}$):** `8 interval` (`2,00 jam`) pada `20/10/2026 pukul 09:30–11:15`.
* **Undervoltage Operasional ($V_{LN} < 36,37\text{ kV}$ / $-10\%$ nominal):** `10 interval` (`2,50 jam`), minimum `35,65 kV` pada Fasa A saat beban puncak `31/10/2026`.
* **Ketidakseimbangan Arus Fasa ($I_{\text{unbalance}} > 10\%$ saat $I_{\text{avg}} > 2\text{ A}$):** `1.499 interval` (`48,8%` waktu operasi), dengan nilai ekstrem `> 20%` sebanyak `256 interval` (maksimum `44,40%`).
* **Aliran Daya Balik (*Reverse Power Flow*):** `901 interval` (`225,25 jam`), puncak `628,19 kWh/15-menit` (`19/10/2026 pukul 06:45`).

---

## 3. Cara Menjalankan di Google Colab

Pengguna lain dapat langsung memuat dataset dari repositori ini ke dalam Google Colab tanpa perlu mengunggah file secara manual:

```python
import pandas as pd

url_csv = "[https://raw.githubusercontent.com/USERNAME/analisis_susut_load_profile/main/Load_Profile_MW-1503A798-02.csv](https://raw.githubusercontent.com/USERNAME/analisis_susut_load_profile/main/Load_Profile_MW-1503A798-02.csv)"
df = pd.read_csv(url_csv)
df['Date/Time'] = pd.to_datetime(df['Date/Time'], format='%d/%m/%Y %H:%M:%S.%f')

df.head()
