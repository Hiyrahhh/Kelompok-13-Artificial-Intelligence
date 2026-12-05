# **IMPLEMENTATION PLAN**

## Monte Carlo Joint Inversion of Rayleigh Wave Phase Velocity and Phase Attenuation for $V_S$ and $D_S$ Profiles (MASW)

### 1. Paper Acuan

| Komponen | Keterangan |
|---|---|
| Judul | Novel techniques for in situ estimation of shear-wave velocity and damping ratio through MASW testing part II: a Monte Carlo algorithm for the joint inversion of phase velocity and phase attenuation |
| Penulis | Mauro Aimar, Sebastiano Foti, dan Brady R. Cox |
| Tahun | 2024 |
| Jurnal | Geophysical Journal International |
| Volume | 237(1), hlm. 525–539 |
| DOI | https://doi.org/10.1093/gji/ggae050 |
| Makalah pendamping (Part I) | Aimar, Foti, & Cox (2024), metode CFDBFa untuk ekstraksi $V_R(\omega)$ dan $\alpha_R(\omega)$, DOI 10.1093/gji/ggae051 |

### 2. Tujuan Implementasi

Mengimplementasikan algoritma inversi gabungan (*joint inversion*) kecepatan fase dan atenuasi fase gelombang Rayleigh menggunakan Python, untuk memperoleh profil kecepatan gelombang geser ($V_S$) dan rasio redaman ($D_S$) terhadap kedalaman. Algoritma berbasis pencarian global Monte Carlo yang diperbaiki dengan memanfaatkan **sifat penskalaan (*scaling properties*)** dari masalah nilai eigen Rayleigh pada medium viskoelastik linear, sehingga hasil yang andal dapat dicapai dengan jumlah model uji yang terbatas (sekitar 10.000 model).

### 3. Metode yang Diimplementasikan

Implementasi berfokus pada lima komponen utama:

1. **Model maju (*forward problem*):** tanah dimodelkan sebagai tumpukan lapisan viskoelastik linear homogen isotropik dengan parameter tiap lapisan: ketebalan $H$ (kecuali *half-space*), densitas $\rho$, $V_S$, $V_P$ (atau rasio Poisson $\nu$), $D_S$, dan $D_P$. Persamaan model-data adalah $\mathbf{d}=g(\mathbf{m})$, dengan $\mathbf{d}$ berupa $V_R(\omega)$ dan $\alpha_R(\omega)$ per moda. Masalah nilai eigen Rayleigh diselesaikan dengan *transfer matrix method* (Thomson-Haskell) dengan bilangan gelombang kompleks; $V_R$ dan $\alpha_R$ diperoleh dari bilangan gelombang kompleks tersebut. Hubungan dengan rasio redaman fase: $D_R \approx \alpha_R V_R/(2\pi f)$.

2. **Distribusi prior dan pendekatan Bayesian:** prior $\pi_p(\mathbf{m})$ berupa distribusi seragam multivariat (batas bawah dan atas tiap parameter), sehingga posterior $\sigma(\mathbf{m}) \propto \pi_p(\mathbf{m})\,L(\mathbf{d}|\mathbf{m})$ ditentukan oleh likelihood $L \propto e^{-S(\mathbf{m})}$. Model terbaik adalah model dengan $S(\mathbf{m})$ minimum.

3. **Fungsi *misfit* (jarak Mahalanobis untuk data lognormal):**

   $$S(\mathbf{m})=\frac{1}{2RW}\sum_{r=0}^{R-1}\sum_{w=1}^{W}\left[\frac{(\ln V^{w,R_r}_{e}-\ln V^{w,R_r}_{t})^2}{\sigma^2_{\ln V,w,R_r}}+\frac{(\ln \alpha^{w,R_r}_{e}-\ln \alpha^{w,R_r}_{t})^2}{\sigma^2_{\ln \alpha,w,R_r}}\right]$$

   dengan subskrip $e$ = data eksperimen (median), $t$ = data teoretis, $R$ = jumlah moda, dan $W$ = jumlah sampel frekuensi. Nilai $S=1$ berarti rata-rata selisih data teoretis dan eksperimen sebesar satu simpangan baku.

4. **Sifat penskalaan masalah eigen Rayleigh (inti algoritma):**

   | Penskalaan parameter | Efek pada kurva dispersi | Efek pada kurva atenuasi |
   |---|---|---|
   | $V_S \times c$ | $V_R \times c$ dan $f \times c$ | $\alpha_R$ tetap, $f \times c$ |
   | $H \times c$ | hanya $f \times 1/c$ | $\alpha_R \times 1/c$ dan $f \times 1/c$ |
   | $D_S \times c$ | tidak berubah (aproksimasi) | $\alpha_R \times c$ |

   Penskalaan $D_S$ bersifat aproksimasi karena perubahan $D_S$ juga sedikit mengubah frekuensi dan kecepatan fase serta tidak sepenuhnya linear; galat ini kecil pada medium disipasi rendah.

5. **Algoritma Monte Carlo dengan penskalaan (Algorithm 1 pada paper):** untuk tiap model acak $\mathbf{m}_n$:
   - hitung kurva teoretis $V_t$ dan $\alpha_t$ dengan model maju;
   - cari tiga koefisien skala $\{c_f, c_{V_R}, c_{\alpha_R}\}$ dengan optimasi lokal yang meminimalkan $S(\mathbf{m}_n)$, dengan kurva terskala $V_t \leftarrow c_{V_R}V_t(c_f\omega)$ dan $\alpha_t \leftarrow c_{\alpha_R}\alpha_t(c_f\omega)$;
   - ubah menjadi faktor skala parameter model: $c_H = c_{V_R}/c_f$, $c_{V_S}=c_{V_R}$, dan $c_{D_S}$ (lihat catatan di bagian 8);
   - perbarui model: $H \leftarrow c_H H$, $V_S \leftarrow c_{V_S}V_S$, $V_P \leftarrow c_{V_S}V_P$, $D_S \leftarrow c_{D_S}D_S$, $D_P \leftarrow c_{D_S}D_P$ ($\rho$ tetap);
   - hitung ulang $S(\mathbf{m}_n)$ pada model terskala.

   Setelah semua model diproses, dipilih sejumlah model dengan *misfit* terendah (30 model terbaik pada paper) untuk merepresentasikan hasil dan ketidakpastiannya.

Sebagai evaluasi kualitas pada data sintetis digunakan galat relatif rata-rata terhadap profil teoretis (Eq. 11 paper):

$$\bar{\varepsilon}_{VD}=\frac{1}{Z}\sum_{z=1}^{Z}\left[\frac{|V_{S,e}-V_S|}{V_S}+\frac{|D_{S,e}-D_S|}{D_S}\right]$$

dihitung pada rentang kedalaman 0 hingga $\lambda_{max}/2$ dengan grid kedalaman 0,5 m.

### 4. Data yang Dibutuhkan

**a. Data target inversi** (untuk tiap moda dan tiap frekuensi): median dan simpangan baku logaritmik dari $V_R(\omega)$ dan $\alpha_R(\omega)$.

**b. Data sintetis (pengujian utama, dibuat sendiri):**
- Dua model acuan seperti pada paper: **SW1** (profil normal dispersif, model tiga lapis) dan **SW2** (profil dengan zona kecepatan rendah, model dua lapis). Parameter "benar" tiap model dijelaskan pada Part I, bukan pada makalah ini.
- Data target dibangkitkan dari kurva teoretis moda fundamental (R0) yang dikotori derau lognormal: $\sigma_{\ln V}=0{,}05$ untuk $f>10$ Hz dan $0{,}1$ untuk $f\le 10$ Hz; $\sigma_{\ln\alpha}=5\times\sigma_{\ln V}$.
- SW1: 30 frekuensi log-spasi 5–100 Hz. SW2: 20 frekuensi log-spasi 6–40 Hz.

**c. Batas ruang parameter (prior seragam):**

| Model | $H$ (m) | $V_S$ (m/s) | $D_S$ (%) | Parameter tetap |
|---|---|---|---|---|
| SW1 (3 lapis) | 1–15 | 100–600 | 1–7 | $\rho=2000$ kg/m³, $\nu=0{,}3$, $D_P=D_S$ |
| SW2 (2 lapis) | 1,5–10 | 100–500 | 0,5–7 | $\rho=2000$ kg/m³, $\nu=0{,}3$, $D_P=D_S$ |

Batas yang sama dipakai untuk semua lapisan pada SW1 dan SW2.

**d. Data nyata (opsional): Garner Valley Downhole Array (GVDA)**
- Data target R0 diperoleh dengan metode CFDBFa (Part I), frekuensi 5–35 Hz ($\lambda \approx$ 5–90 m), dengan statistik dari beberapa *offset* sumber.
- Model empat lapis dengan batas parameter sebagai berikut:

| Lapisan | $H$ (m) | $\rho$ (kg/m³) | $V_S$ (m/s) | $V_P$ (m/s) | $\nu$ | $D_S$ (%) | $D_P$ |
|---|---|---|---|---|---|---|---|
| 1 | 1–3 | 1600 | 150–250 | 300–500 | 0,25–0,40 | 1–3 | = $D_S$ |
| 2 | 3–5 | 1600 | 160–260 | 320–520 | 0,25–0,40 | 0,05–5 | = $D_S$ |
| 3 | 5–15 | 1750 | 170–280 | 1350–1650 | 0,43–0,49 | 0,03–5 | = $D_S$ |
| Half-space | – | 2000 | 350–1000 | 1800–3000 | 0,43–0,49 | 0,03–2 | = $D_S$ |

- Data mentah GVDA tersedia di http://service.iris.edu/ph5ws/ (proyek NSF 3D ANT, CMMI-1931162). Data sintetis dan kode penulis tersedia atas permintaan. Karena kurva $V_R$ dan $\alpha_R$ hasil olahan tidak dicantumkan sebagai tabel pada makalah ini, pengujian data nyata hanya dapat dilakukan jika data tersebut diperoleh dari penulis atau diproses ulang dengan metode Part I.

### 5. Langkah-Langkah Implementasi

1. **Persiapan data target:** menyusun struktur data (frekuensi, median dan $\sigma_{\ln}$ untuk $V_R$ dan $\alpha_R$, per moda). Untuk data sintetis, membangkitkan kurva dari model benar dengan model maju lalu menambahkan derau lognormal.
2. **Analisis awal data (pseudo-depth):** mengubah data ke domain $1{,}1 \times V_R$ terhadap $\lambda/2{,}5$ dan $D_R$ terhadap $\lambda/2{,}5$ untuk memperkirakan struktur kecepatan dan redaman, kedalaman investigasi maksimum ($\lambda_{max}/2$), dan ketebalan lapisan minimum ($\lambda_{min}/3$) sebagai dasar penentuan batas prior.
3. **Definisi prior:** menetapkan jumlah lapisan dan batas parameter ($H$, $V_S$, $D_S$, serta $\rho$, $\nu$/$V_P$, $D_P$) sesuai Tabel di bagian 4.
4. **Pembangkitan sampel prior:** menarik $N=10.000$ model acak dari distribusi seragam (dengan *random seed* tetap agar dapat direproduksi).
5. **Solver model maju viskoelastik:** mengimplementasikan solver nilai eigen Rayleigh viskoelastik (*transfer matrix*, bilangan gelombang kompleks, pelacakan moda) yang menghasilkan $V_R(\omega)$ dan $\alpha_R(\omega)$. Paper menggunakan *ElastoDynamics Toolbox* (MATLAB). Untuk implementasi Python tersedia dua opsi: menulis solver sendiri, atau memanggil EDT dari MATLAB.
6. **Optimasi koefisien skala:** untuk tiap model, mencari $\{c_f, c_{V_R}, c_{\alpha_R}\}$ yang meminimalkan $S(\mathbf{m}_n)$ dengan optimasi lokal pada ruang logaritmik (kurva terskala dievaluasi melalui interpolasi pada frekuensi terskala).
7. **Pembaruan model:** menghitung $c_H$, $c_{V_S}$, $c_{D_S}$, menerapkannya pada parameter model, lalu menghitung ulang $S(\mathbf{m}_n)$ untuk kurva terskala.
8. **Pemilihan model terbaik:** mengurutkan seluruh model berdasarkan *misfit* dan mengambil 30 model terbaik sebagai himpunan solusi.
9. **Evaluasi kualitas (data sintetis):** menghitung $\bar{\varepsilon}_{VD}$ untuk model *misfit* terendah, kemudian membandingkan tiga skema pada himpunan model awal yang sama:
   - algoritma usulan (Monte Carlo dengan penskalaan, inversi gabungan);
   - Monte Carlo "standar" tanpa penskalaan;
   - inversi tak-terkopel (*uncoupled*): $V_R$ diinversi lebih dulu, lalu profil $V_S$ terbaik dipakai sebagai acuan untuk inversi $\alpha_R$.
10. **Aplikasi data nyata (opsional):** menjalankan inversi pada data GVDA dan membandingkan profil $V_S$ dan $D_S$ dengan hasil studi lain (PS logging, *downhole*, SASW, interferometri seismik) serta model redaman laboratorium Darendeli (2001).
11. **Visualisasi hasil:**
    - kurva uji sifat penskalaan (pengaruh skala $V_S$, $H$, $D_S$ pada kurva dispersi dan atenuasi);
    - data target dengan *error bar* dan kurva teoretis;
    - kurva data teoretis terhadap data target untuk model terbaik;
    - profil $V_S$ dan $D_S$ terhadap kedalaman, diwarnai menurut *misfit*, dengan garis batas $z=\lambda_{max}/2$ dan profil teoretis sebagai pembanding;
    - perbandingan dengan studi lain (data nyata).
12. **Efisiensi komputasi:** memparalelkan loop atas $N$ model (*multiprocessing*), karena model maju viskoelastik memakan waktu sekitar 0,9 detik per model untuk moda fundamental pada 82 frekuensi (paper melaporkan sekitar 12–24 jam untuk 10.000 model).

### 6. Pengujian

Pengujian dilakukan melalui empat tahap:

- **Uji solver model maju:** pada batas $D \to 0$, kurva dispersi harus sama dengan solusi elastik yang sudah dikenal (misalnya dibandingkan dengan perangkat lunak dispersi Rayleigh yang tersedia). Untuk *half-space* homogen dengan $D_P=D_S$, $D_R$ yang dihasilkan harus mendekati $D_S$.
- **Uji sifat penskalaan:** mengalikan $V_S$, $H$, dan $D_S$ dengan konstanta $c$, lalu memeriksa bahwa kurva yang dihitung ulang sesuai dengan tabel penskalaan di bagian 3 (galat untuk $D_S$ diharapkan kecil tetapi tidak nol).
- **Data sintetis SW1 dan SW2:** menjalankan inversi dan memeriksa bahwa profil $V_S$ terbaik berkelompok rapat di sekitar profil benar, bahwa profil $D_S$ memiliki sebaran lebih besar yang bertambah terhadap kedalaman, dan bahwa $\bar{\varepsilon}_{VD}$ pada skema usulan jauh lebih kecil dibanding Monte Carlo standar.
- **Data nyata (GVDA):** membandingkan pola hasil dengan temuan paper dan studi acuan.

Nilai acuan dari paper:

| Kasus | Monte Carlo standar | Inversi tak-terkopel | Algoritma usulan |
|---|---|---|---|
| SW1, $\bar{\varepsilon}_{VD}$ | 0,46 | 0,19 | 0,12 |
| SW2, $\bar{\varepsilon}_{VD}$ | 0,24 | 0,075 | 0,062 |

Kriteria keberhasilan: $\bar{\varepsilon}_{VD}<0{,}15$ pada kedua kasus (deviasi rata-rata sekitar 15%) dan skema usulan memberi galat terkecil dari ketiga skema.

| Hasil kualitatif acuan | Nilai pada paper |
|---|---|
| *Misfit* 30 model terbaik | sekitar 0,46–0,66 (SW1) dan 0,40–0,52 (SW2), terbaca dari skala warna gambar |
| GVDA, $V_S$ lapisan dangkal | sekitar 200 m/s |
| GVDA, $V_S$ di bawah sekitar 18 m (batuan lapuk) | 450–500 m/s |
| GVDA, $D_S$ dekat permukaan | sekitar 5% |
| GVDA, $D_S$ lapisan di bawahnya | sekitar 1% |

Karena parameter SW1 dan SW2 ada pada Part I, replikasi angka secara tepat memerlukan makalah tersebut. Tanpanya, profil sintetis serupa dapat dibuat sendiri dan yang dibandingkan adalah pola dan urutan galat antar-skema, bukan angka yang identik.

### 7. Luaran yang Diharapkan

Program Python yang mampu:
- Mendefinisikan model berlapis viskoelastik dan menghitung kurva dispersi dan atenuasi moda Rayleigh (model maju).
- Membangkitkan data target sintetis berderau lognormal dan menyimpan data target eksperimen.
- Membangkitkan sampel prior seragam dan menghitung fungsi *misfit* gabungan $V_R$ dan $\alpha_R$.
- Menerapkan penskalaan ($c_f$, $c_{V_R}$, $c_{\alpha_R}$) untuk memperbarui model uji.
- Memilih himpunan model dengan *misfit* terendah dan menampilkan profil $V_S$ dan $D_S$ beserta sebarannya.
- Menghitung $\bar{\varepsilon}_{VD}$ dan membandingkan tiga skema inversi.
- Menampilkan hasil dalam bentuk tabel dan visualisasi.

### 8. Catatan Asumsi dan Risiko

- **Faktor skala $D_S$.** Dari sifat penskalaan di bagian 3 (kombinasi skala $V_S$, $H$, dan $D_S$), diperoleh $c_{\alpha_R}=c_{D_S}/c_H$, sehingga $c_{D_S}=c_{\alpha_R}\,c_{V_R}/c_f$. Ini turunan saya karena rumus Eq. (10) pada teks PDF terbaca kurang jelas, jadi perlu diverifikasi dengan rumus pada paper asli sebelum diimplementasikan.
- **Solver viskoelastik adalah bagian tersulit** dan paling menentukan: konvensi modulus kompleks (hubungan $D$ dengan kecepatan kompleks), pelacakan moda, dan kecepatan komputasi. Disarankan memverifikasinya lebih dulu sebelum membangun loop inversi.
- **Pemilihan model terbaik** pada paper sengaja sederhana (30 model dengan *misfit* terendah), dan penulis menyatakan belum ada metode baku untuk memilih himpunan sampel statistik pada inversi gabungan $V_R$–$\alpha_R$. Hasil ini bukan estimasi posterior yang lengkap.
- **Hanya moda fundamental (R0)** yang diinversi pada paper, walaupun formulasinya dapat diperluas ke multimoda.
- **Ketidakpastian $D_S$ lebih besar daripada $V_S$**, terutama di kedalaman, akibat variabilitas tinggi data atenuasi dan sensitivitas $\alpha_R$ yang rendah terhadap $D_S$ pada kedalaman besar.

### 9. Referensi

Aimar, M., Foti, S., & Cox, B. R. (2024). Novel techniques for in situ estimation of shear-wave velocity and damping ratio through MASW testing part II: a Monte Carlo algorithm for the joint inversion of phase velocity and phase attenuation. *Geophysical Journal International, 237*(1), 525–539. https://doi.org/10.1093/gji/ggae050

Aimar, M., Foti, S., & Cox, B. R. (2024). Novel techniques for in-situ estimation of shear-wave velocity and damping ratio through MASW testing - I: A beamforming procedure for extracting Rayleigh-wave phase velocity and phase attenuation. *Geophysical Journal International*. https://doi.org/10.1093/gji/ggae051
