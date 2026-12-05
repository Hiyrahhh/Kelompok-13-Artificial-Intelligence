# IMPLEMENTATION PLAN

## Joint Inversion of Rayleigh-Wave Phase Velocity and Attenuation (MASW) for Shear-Wave Velocity and Damping Ratio Profiles

### 1. Paper Acuan

| Komponen | Keterangan |
|---|---|
| Judul | Novel techniques for in situ estimation of shear-wave velocity and damping ratio through MASW testing part II: a Monte Carlo algorithm for the joint inversion of phase velocity and phase attenuation |
| Penulis | Mauro Aimar, Sebastiano Foti, dan Brady R. Cox |
| Tahun | 2024 |
| Jurnal | Geophysical Journal International |
| Volume / Halaman | 237(1), 525–539 |
| DOI | https://doi.org/10.1093/gji/ggae050 |

### 2. Tujuan Implementasi

Mengimplementasikan algoritma inversi gabungan (*joint inversion*) berbasis Monte Carlo untuk memetakan kurva dispersi $V_R(\omega)$ dan kurva atenuasi fase $\alpha_R(\omega)$ gelombang Rayleigh menjadi profil kecepatan gelombang geser $V_S$ dan rasio redaman $D_S$ terhadap kedalaman.

Inti algoritma adalah pemanfaatan sifat penskalaan (*scaling properties*) solusi masalah nilai eigen Rayleigh pada medium viskoelastik linear. Sifat ini digunakan untuk memodifikasi model bumi acak sehingga lebih cocok dengan data, sehingga jumlah model uji yang dibutuhkan dapat dikurangi.

### 3. Metode yang Diimplementasikan

1. **Inversi Monte Carlo (pencarian global).** Model bumi diambil secara acak dari distribusi prior seragam multivariat. Setiap model dinilai dengan fungsi misfit, dan model dengan misfit terendah dipilih sebagai solusi.

2. **Fungsi misfit.** Data diasumsikan berdistribusi lognormal, dan korelasi antara $V_R$ dan $\alpha_R$ dianggap tidak signifikan, sehingga:

   $$S(\mathbf{m}) = \frac{1}{2RW} \sum_{r=0}^{R-1} \sum_{w=1}^{W} \left[ \frac{(\ln V_{e} - \ln V_{t})^2}{\sigma^2_{\ln V}} + \frac{(\ln \alpha_{e} - \ln \alpha_{t})^2}{\sigma^2_{\ln \alpha}} \right]$$

   dengan subskrip $e$ = data eksperimen, $t$ = data teoretis, $R$ = jumlah mode, dan $W$ = jumlah sampel frekuensi. Model dengan $S < 1$ cocok dengan data dalam satu standar deviasi atau kurang, rata-rata.

3. **Sifat penskalaan masalah nilai eigen Rayleigh (medium viskoelastik).**
   - Penskalaan $V_S$ dengan faktor $c$: frekuensi dan kecepatan fase pada kurva dispersi ikut diskala, sedangkan pada kurva atenuasi hanya frekuensi yang diskala.
   - Penskalaan ketebalan $H$: pada kurva dispersi hanya frekuensi yang diskala, pada kurva atenuasi frekuensi dan atenuasi fase diskala.
   - Penskalaan $D_S$: kurva dispersi tidak berubah, atenuasi fase diskala. Hubungan ini bersifat pendekatan (error dianggap dapat diabaikan pada medium dengan disipasi rendah).

4. **Penerapan penskalaan pada model acak.** Tiga koefisien $c_f$, $c_{V_R}$, $c_{\alpha_R}$ dicari lewat optimasi lokal yang meminimalkan $S(\mathbf{m})$, lalu dikonversi menjadi faktor skala parameter model (persamaan 10 paper):

   $$c_H = \frac{c_{V_R}}{c_f}, \quad c_{V_S} = c_{V_R}, \quad c_{D_S} = \frac{c_{V_R}}{c_f} c_{\alpha_R}$$

   Faktor ini dikalikan ke $H$, $V_S$ (serta $V_P$), dan $D_S$ (serta $D_P$) pada setiap model uji.

5. **Masalah maju (*forward problem*).** Paper menyelesaikan masalah nilai eigen Rayleigh viskoelastik dengan toolbox MATLAB *ElastoDynamics Toolbox* (EDT), yang memakai metode matriks transfer.

### 4. Data yang Dibutuhkan

- Kurva dispersi eksperimen $V_R(\omega)$ beserta variabilitasnya (log-standar deviasi).
- Kurva atenuasi fase eksperimen $\alpha_R(\omega)$ beserta variabilitasnya.
- Rentang pencarian (batas prior) untuk $H$, $V_S$, $D_S$, serta nilai atau rentang $\rho$, $V_P$ (atau $\nu$), dan $D_P$.
- Jumlah lapisan model (skema pelapisan tetap).
- Informasi geologi atau survei independen untuk menyempitkan rentang, bila tersedia.

Pengujian menurut paper:

| Data | Keterangan |
|---|---|
| SW1 (sintetis) | Model normal dispersif, 3 lapisan; 30 frekuensi log-spaced 5–100 Hz ($\lambda$ = 2–80 m) |
| SW2 (sintetis) | Model dengan zona kecepatan rendah, 2 lapisan; 20 frekuensi log-spaced 6–40 Hz ($\lambda$ = 5–50 m) |
| GVDA (lapangan) | Garner Valley Downhole Array; data hasil metode CFDBFa pada paper Part I; frekuensi log-spaced 5–35 Hz ($\lambda$ = 5–90 m) |

Data sintetis dibuat dari kurva teoretis yang diberi derau Gaussian dengan distribusi lognormal. Log-standar deviasi $V_R$ adalah 0,05 untuk frekuensi di atas 10 Hz dan 0,1 untuk frekuensi di bawahnya, sedangkan log-standar deviasi $\alpha_R$ adalah lima kali nilai $V_R$.

Data GVDA diperoleh dari proyek NSF CMMI-1931162 dan tersedia melalui layanan IRIS (http://service.iris.edu/ph5ws/). Kode dan data gelombang sintetis penulis tersedia atas permintaan kepada penulis.

### 5. Langkah-Langkah Implementasi

1. **Persiapan data:** menyiapkan kurva $V_R(\omega)$ dan $\alpha_R(\omega)$ beserta log-standar deviasinya pada frekuensi log-spaced.

2. **Definisi prior:** menentukan rentang seragam untuk setiap parameter. Paper menyatakan hasil inversi paling sensitif terhadap $H$, $V_S$, dan $D_S$, sedangkan $\rho$, $V_P$ (atau $\nu$), dan $D_P$ lebih kecil pengaruhnya.

3. **Pembangkitan model acak:** membangkitkan 10.000 model bumi uji (jumlah yang dipakai paper) dari distribusi seragam.

4. **Masalah maju viskoelastik:** menghitung $V_R(\omega)$ dan $\alpha_R(\omega)$ mode fundamental untuk setiap model.

5. **Optimasi koefisien skala:** mencari $c_f$, $c_{V_R}$, $c_{\alpha_R}$ yang meminimalkan $S(\mathbf{m})$.

6. **Penskalaan model:** menghitung $c_H$, $c_{V_S}$, $c_{D_S}$ lalu memodifikasi parameter model dan data teoretisnya.

7. **Perhitungan misfit:** menghitung $S(\mathbf{m})$ untuk model yang telah diskala.

8. **Pemilihan model:** memilih sejumlah model dengan misfit terendah (paper menampilkan 30 model terbaik) sebagai kumpulan solusi yang mewakili ketidakpastian.

9. **Evaluasi dan visualisasi:** menampilkan kecocokan kurva teoretis dan data, profil $V_S$ dan $D_S$, serta kedalaman maksimum yang dapat diselidiki $z \approx \lambda_{max}/2$.

### 6. Pengujian

Program akan diuji dalam dua tahap:

- **Data sintetis (SW1 dan SW2):** profil hasil inversi dibandingkan dengan profil teoretis menggunakan galat relatif rata-rata

  $$\bar{\varepsilon}_{VD} = \frac{1}{Z} \sum_{z=1}^{Z} \left( \frac{|V_{S,e} - V_S|}{V_S} + \frac{|D_{S,e} - D_S|}{D_S} \right)$$

  dihitung pada rentang kedalaman $\lambda_{max}/2$ dengan grid kedalaman 0,5 m.

- **Data lapangan (GVDA):** hasil dibandingkan dengan estimasi in situ lain (log suspensi PS, uji *downhole* dan gelombang permukaan, interferometri seismik) serta model redaman laboratorium Darendeli (2001) dan model $D_S$ dari studi *downhole array*.

Pembanding dari paper:

| Skenario | Monte Carlo standar | Algoritma usulan (dengan penskalaan) | Inversi tak-terkopel |
|---|---:|---:|---:|
| SW1 | 0,46 | 0,12 | 0,19 |
| SW2 | 0,24 | 0,062 | 0,075 |

Nilai di atas adalah $\bar{\varepsilon}_{VD}$ model dengan misfit terendah menurut paper, bukan hasil implementasi ini.

### 7. Luaran yang Diharapkan

Program Python yang mampu:

- Membaca dan menyiapkan kurva dispersi dan atenuasi eksperimen.
- Membangkitkan model bumi acak dari prior seragam.
- Menghitung kurva dispersi dan atenuasi teoretis (masalah maju viskoelastik).
- Menghitung misfit gabungan $S(\mathbf{m})$.
- Mencari koefisien skala dan menerapkan penskalaan pada model.
- Memilih model dengan misfit terendah.
- Menampilkan kurva teoretis versus data, serta profil $V_S$ dan $D_S$ terhadap kedalaman.
- Menghitung galat relatif rata-rata $\bar{\varepsilon}_{VD}$ pada data sintetis.

### 8. Catatan dan Keterbatasan Implementasi

- Paper memakai EDT (MATLAB) untuk masalah maju. Pemecah masalah maju untuk Python perlu dibuat atau dicari sendiri dan ditandai sebagai asumsi implementasi.
- Paper hanya menyebut optimasi lokal untuk koefisien skala tanpa merinci algoritmanya, sehingga pilihan algoritma merupakan asumsi implementasi.
- Pada paper, waktu komputasi 10.000 model viskoelastik sekitar 12–24 jam, sehingga program perlu menyediakan mode ringan dengan jumlah model lebih sedikit.
- Paper menyatakan $D_S$ lebih tidak pasti daripada $V_S$, terutama pada kedalaman besar.
- Pemilihan kumpulan model terbaik pada paper adalah strategi sederhana, dan belum ada metode baku untuk memilih sampel statistik dari inversi gabungan kecepatan dan atenuasi.
- Penskalaan $D_S$ bersifat pendekatan yang mengabaikan hubungan kausalitas antara $V_S$ dan $D_S$.
- Paper menguji fondasi algoritma hanya untuk mode fundamental.

### 9. Referensi

Aimar, M., Foti, S., & Cox, B. R. (2024). Novel techniques for in situ estimation of shear-wave velocity and damping ratio through MASW testing part II: a Monte Carlo algorithm for the joint inversion of phase velocity and phase attenuation. *Geophysical Journal International, 237*(1), 525–539. https://doi.org/10.1093/gji/ggae050
