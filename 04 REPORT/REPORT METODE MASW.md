# REPORT

## 1. Ringkasan

Paper Aimar, Foti, dan Cox (2024) membahas estimasi kecepatan gelombang geser $V_S$ dan rasio redaman $D_S$ in situ pada regangan kecil dari pengujian *Multichannel Analysis of Surface Waves* (MASW). Fokus paper adalah inversi gabungan (*joint inversion*) kecepatan fase $V_R(\omega)$ dan atenuasi fase $\alpha_R(\omega)$ gelombang Rayleigh menjadi profil $V_S$ dan $D_S$ terhadap kedalaman.

Inversi memakai algoritma pencarian global Monte Carlo dengan prosedur *smart sampling*. Prosedur ini memanfaatkan sifat penskalaan solusi masalah nilai eigen Rayleigh pada medium viskoelastik untuk memodifikasi model bumi acak, sehingga hasil yang andal dapat diperoleh dengan jumlah model uji yang terbatas. Algoritma diuji pada dua data sintetis dan data lapangan di Garner Valley Downhole Array (GVDA).

Paper melaporkan bahwa profil $V_S$ hasil inversi terdefinisi dengan baik, sedangkan profil $D_S$ memiliki ketidakpastian lebih besar. Model hasil inversi sesuai dengan estimasi in situ lain dan data geologi.

**Catatan:** Angka hasil pengujian program mandiri belum dicantumkan karena belum tersedia keluaran eksekusi yang dapat diverifikasi. Nilai yang disebutkan pada laporan ini merupakan hasil penelitian asli, bukan hasil replikasi program.

## 2. Latar Belakang dan Tujuan

Estimasi $V_S$ dan $D_S$ regangan kecil diperlukan dalam rekayasa kegempaan geoteknik, misalnya untuk studi amplifikasi gerakan tanah atau pemodelan getaran yang merambat di tanah, karena keduanya berperan dalam respons tegangan-regangan tanah akibat beban dinamik.

MASW mengukur beda fase spasial dan atenuasi gelombang Rayleigh sepanjang susunan linear dengan sumber aktif. Data tersebut menghasilkan kurva dispersi dan kurva atenuasi, yang kemudian diinversi menjadi profil $V_S$ dan $D_S$.

Inversi merupakan masalah yang nonlinear, *mixed-determined*, dan *ill-posed*, sehingga beberapa model bumi dapat cocok dengan data yang sama (solusi tidak unik). Metode pencarian lokal sensitif terhadap model awal, sedangkan metode pencarian global tidak memerlukan model awal dan memungkinkan studi ketidakpastian, tetapi umumnya lebih mahal secara komputasi.

Tujuan implementasi:

1. Memahami inversi gabungan kecepatan fase dan atenuasi fase gelombang Rayleigh.
2. Memahami sifat penskalaan masalah nilai eigen Rayleigh pada medium viskoelastik.
3. Memahami algoritma Monte Carlo dengan penskalaan untuk mengestimasi profil $V_S$ dan $D_S$.
4. Menilai kualitas hasil inversi pada data sintetis dan data lapangan.
5. Memahami sumber ketidakpastian pada estimasi $D_S$.

## 3. Metode

### 3.1 Masalah Inversi

Hubungan data dan model dinyatakan sebagai $\mathbf{d} = g(\mathbf{m})$, dengan $\mathbf{d}$ adalah kumpulan $V_R(\omega)$ dan $\alpha_R(\omega)$ eksperimen, $\mathbf{m}$ adalah parameter model, dan $g$ adalah masalah nilai eigen Rayleigh. Tanah dimodelkan sebagai tumpukan lapisan viskoelastik linear yang homogen dan isotropik. Parameter tiap lapisan adalah ketebalan $H$, kerapatan $\rho$, $V_S$, $V_P$ (atau rasio Poisson $\nu$), $D_S$, dan $D_P$.

Pendekatan Bayesian digunakan untuk distribusi posterior:

$$\sigma(\mathbf{m}) \propto \pi_p(\mathbf{m})\, L(\mathbf{d}|\mathbf{m}), \qquad L(\mathbf{d}|\mathbf{m}) \propto e^{-S(\mathbf{m})}$$

### 3.2 Sifat Penskalaan

Berdasarkan prinsip korespondensi, sifat penskalaan solusi elastik diperluas ke medium viskoelastik linear.

| Parameter diskala | Efek pada kurva dispersi | Efek pada kurva atenuasi |
|---|---|---|
| $V_S$ (faktor $c$) | Frekuensi dan $V_R$ diskala | Hanya frekuensi diskala |
| $H$ (faktor $c$) | Hanya frekuensi diskala (invers) | Frekuensi dan $\alpha_R$ diskala (invers) |
| $D_S$ (faktor $c$) | Tidak berubah | $\alpha_R$ diskala |

Penskalaan $D_S$ bersifat pendekatan, karena perubahan $D_S$ sebenarnya juga sedikit mengubah frekuensi dan kecepatan fase, serta perubahan atenuasinya sedikit nonlinear. Paper menyatakan galat pendekatan dapat diabaikan pada medium dengan disipasi rendah.

### 3.3 Prior dan Fungsi Misfit

Prior diasumsikan seragam multivariat, sehingga posterior ditentukan terutama oleh fungsi misfit. Misfit memakai jarak Mahalanobis dengan data lognormal:

$$S(\mathbf{m}) = \frac{1}{2RW} \sum_{r=0}^{R-1} \sum_{w=1}^{W} \left[ \frac{(\ln V_{e} - \ln V_{t})^2}{\sigma^2_{\ln V}} + \frac{(\ln \alpha_{e} - \ln \alpha_{t})^2}{\sigma^2_{\ln \alpha}} \right]$$

Nilai $S = 1$ berarti jarak rata-rata antara data teoretis dan eksperimen sebesar satu standar deviasi.

### 3.4 Algoritma Monte Carlo dengan Penskalaan

| Langkah | Keterangan |
|---|---|
| 1 | Menentukan rentang parameter (prior) |
| 2 | Membangkitkan model acak seragam (10.000 model) |
| 3 | Menghitung $V_R(\omega)$ dan $\alpha_R(\omega)$ teoretis dengan masalah nilai eigen Rayleigh (EDT, metode matriks transfer) |
| 4 | Mencari $c_f$, $c_{V_R}$, $c_{\alpha_R}$ dengan optimasi lokal untuk meminimalkan $S$, lalu menskala model |
| 5 | Menghitung misfit model yang telah diskala |
| 6 | Memilih sejumlah model dengan misfit terendah (30 model terbaik pada gambar paper) |

Faktor skala parameter dihitung dari persamaan (10) paper:

$$c_H = \frac{c_{V_R}}{c_f}, \quad c_{V_S} = c_{V_R}, \quad c_{D_S} = \frac{c_{V_R}}{c_f} c_{\alpha_R}$$

### 3.5 Data yang Digunakan

| Data | Keterangan |
|---|---|
| SW1 | Sintetis, model normal dispersif 3 lapisan; 30 frekuensi 5–100 Hz |
| SW2 | Sintetis, model dengan zona kecepatan rendah 2 lapisan; 20 frekuensi 6–40 Hz |
| GVDA | Data lapangan MASW, mode fundamental, frekuensi 5–35 Hz ($\lambda$ = 5–90 m), diekstraksi dengan metode CFDBFa (paper Part I) |

Pada data sintetis, $\rho$ ditetapkan 2000 kg/m³, $\nu$ = 0,3, dan $D_P = D_S$. Log-standar deviasi $V_R$ adalah 0,05 (di atas 10 Hz) dan 0,1 (di bawah 10 Hz), sedangkan log-standar deviasi $\alpha_R$ adalah lima kali nilai tersebut.

Rentang pencarian pada data sintetis:

| Model | $H$ (m) | $V_S$ (m/s) | $D_S$ (%) |
|---|---|---|---|
| SW1 | 1–15 | 100–600 | 1–7 |
| SW2 | 1,5–10 | 100–500 | 0,5–7 |

Rentang pencarian pada data GVDA (model empat lapisan, termasuk *half-space*):

| Lapisan | $H$ (m) | $\rho$ (kg/m³) | $V_S$ (m/s) | $V_P$ (m/s) | $\nu$ | $D_S$ (%) |
|---|---|---:|---|---|---|---|
| 1 | 1–3 | 1600 | 150–250 | 300–500 | 0,25–0,40 | 1–3 |
| 2 | 3–5 | 1600 | 160–260 | 320–520 | 0,25–0,40 | 0,05–5 |
| 3 | 5–15 | 1750 | 170–280 | 1350–1650 | 0,43–0,49 | 0,03–5 |
| Half-space | – | 2000 | 350–1000 | 1800–3000 | 0,43–0,49 | 0,03–2 |

$D_P$ diasumsikan sama dengan $D_S$ pada semua lapisan.

## 4. Hasil

### 4.1 Kinerja Komputasi

Komputasi mode fundamental pada SW1 (82 frekuensi, 0,5–100 Hz) membutuhkan 0,15 s pada kondisi elastik dan 0,9 s untuk $V_R$ dan $\alpha_R$ pada kondisi viskoelastik. Untuk dua mode pertama, waktunya 0,45 s (elastik) dan 2,3 s (viskoelastik). Pemodelan viskoelastik karenanya sekitar 5–6 kali lebih lama.

Satu tahap inversi viskoelastik dengan 10⁴ model uji membutuhkan sekitar 12–24 jam. Inversi elastik biasanya memakai 10⁵–10⁷ model, jumlah yang tidak praktis untuk inversi viskoelastik, sehingga penskalaan menjadi penting untuk mengurangi jumlah model yang dibutuhkan.

### 4.2 Hasil pada Data Sintetis

Pada SW1 dan SW2, profil $V_S$ hasil inversi terkelompok rapat dengan struktur kecepatan yang jelas. Profil $D_S$ memiliki variabilitas lebih besar yang meningkat terhadap kedalaman, akibat tingginya variabilitas data atenuasi, tetapi trennya masih sesuai dengan profil teoretis, terutama pada model dengan misfit terendah.

Galat relatif rata-rata $\bar{\varepsilon}_{VD}$ model dengan misfit terendah:

| Skenario | Monte Carlo standar | Algoritma usulan | Inversi tak-terkopel |
|---|---:|---:|---:|
| SW1 | 0,46 | 0,12 | 0,19 |
| SW2 | 0,24 | 0,062 | 0,075 |

Galat rata-rata turun sekitar lima kali lipat dengan algoritma usulan dibandingkan Monte Carlo standar, dan nilainya di bawah 0,15 (deviasi rata-rata sekitar 15%) meskipun hanya 10.000 model uji yang dipakai. Inversi gabungan juga lebih baik daripada inversi terpisah, yang dikaitkan paper dengan amplifikasi galat pada skema berurutan dan kopling intrinsik antara $V_R$ dan $\alpha_R$ pada medium viskoelastik.

### 4.3 Hasil pada Data Lapangan GVDA

- Profil $V_S$ memiliki zona kecepatan rendah dekat permukaan dengan $V_S$ sekitar 200 m/s, kemudian naik tiba-tiba menjadi 450–500 m/s pada kedalaman sekitar 18 m. Kedalaman ini sesuai dengan batas aluvium dan batuan lapuk.
- Profil $D_S$ memiliki variabilitas lebih besar yang meningkat terhadap kedalaman. Trennya sekitar 5% pada lapisan dekat permukaan dan turun menjadi sekitar 1% pada lapisan di bawahnya.
- Nilai $D_S$ yang besar di dekat permukaan kemungkinan dipengaruhi heterogenitas bagian atas deposit yang menimbulkan hamburan gelombang dan peningkatan semu $D_S$.

### 4.4 Perbandingan dengan Studi Lain di GVDA

Hasil dibandingkan dengan log suspensi PS, uji *downhole* dan gelombang permukaan, serta interferometri seismik.

- $V_S$ sesuai dengan studi lain pada lapisan dekat permukaan, baik nilai maupun kedalaman perubahan impedansinya.
- Di bawah sekitar 20 m, $V_S$ paper ini sebesar 450–500 m/s, sedikit lebih rendah daripada studi sebelumnya (450–600 m/s). Paper menjelaskan selisih ini mungkin akibat variabilitas lateral di lokasi GVDA.
- $D_S$ sesuai dengan model laboratorium (Darendeli, 2001), terutama pada kedalaman menengah, tetapi pembandingan ini tidak menghasilkan kesimpulan kuat karena model laboratorium bukan spesifik lokasi.
- $D_S$ hasil inversi lebih rendah daripada model Bonilla dkk. (2002), Tao & Rathje (2019), dan Seylabi dkk. (2020), kecuali pada lapisan dangkal. Model-model tersebut berasal dari data *downhole array* pada rentang kedalaman lebih luas yang mencakup hamburan dan refleksi/refraksi pada batas lapisan.

## 5. Pembahasan

1. **Peran penskalaan.** Penskalaan memusatkan sampel acak pada zona berprobabilitas tinggi yang lebih dekat ke model sebenarnya, sehingga jumlah simulasi maju yang dibutuhkan berkurang dengan tambahan waktu komputasi yang dapat diabaikan.

2. **Keunggulan inversi gabungan.** Inversi gabungan memberi galat lebih kecil daripada inversi tak-terkopel karena menambah kendala dari hubungan antara kecepatan fase dan atenuasi pada medium viskoelastik.

3. **Ketidakpastian $D_S$.** Ketidakpastian $D_S$ yang lebih besar disebabkan oleh variabilitas data atenuasi yang tinggi, rentang panjang gelombang yang andal terbatas, dan sensitivitas atenuasi terhadap $D_S$ maupun $V_S$. Sensitivitas atenuasi terhadap $D_S$ rendah pada kedalaman besar.

4. **Ketergantungan $D_S$ pada $V_S$.** Estimasi $D_S$ yang andal membutuhkan model $V_S$ yang akurat.

5. **Redaman in situ.** Estimasi in situ cenderung lebih besar daripada redaman material karena adanya atenuasi geometrik dan hamburan, yang sulit dipisahkan dari atenuasi intrinsik.

6. **Keunggulan praktis.** Dibandingkan interpretasi data *borehole array*, MASW tidak memerlukan lubang bor berinstrumen sehingga lebih fleksibel untuk investigasi lapangan.

## 6. Keterbatasan

- Penskalaan $D_S$ merupakan pendekatan dan mengabaikan hubungan kausalitas antara $V_S$ dan $D_S$.
- Estimasi $D_S$ pada kedalaman besar tidak dapat dikendalikan dengan baik oleh data yang tersedia.
- Kumpulan model terbaik dengan jumlah tetap adalah deskripsi sederhana dari ketidakpastian data dan ketidakunikan solusi. Belum ada metode untuk memilih sampel statistik dari inversi gabungan kecepatan dan atenuasi.
- Pengujian terbatas pada mode fundamental. Manfaat data mode lebih tinggi pada inversi gabungan kecepatan dan atenuasi belum diteliti.
- Pada GVDA, variabilitas lateral dan perbedaan volume tanah yang disampel oleh tiap metode masih perlu dikaji.
- Pemodelan maju viskoelastik mahal secara komputasi.
- Pembandingan $D_S$ dengan model laboratorium tidak spesifik lokasi.

Paper menyarankan penggunaan data getaran ambien untuk memperoleh atenuasi pada frekuensi rendah dan pengembangan kriteria pemilihan sampel untuk inversi gabungan.

## 7. Kesimpulan

Aimar dkk. (2024) mengusulkan algoritma Monte Carlo untuk inversi gabungan kecepatan fase dan atenuasi fase gelombang Rayleigh yang memanfaatkan sifat penskalaan masalah nilai eigen Rayleigh pada kondisi viskoelastik. Pada data sintetis, algoritma ini menurunkan galat rata-rata sekitar lima kali lipat dibandingkan Monte Carlo standar dan menghasilkan galat di bawah 0,15 dengan 10.000 model uji.

Pada data GVDA, algoritma menghasilkan profil $V_S$ dan $D_S$ yang terdefinisi baik pada lapisan dekat permukaan dan konsisten dengan estimasi in situ lain serta data geologi, sementara ketidakpastian $D_S$ pada kedalaman besar masih besar. Hasil ini menunjukkan bahwa kekakuan dan redaman tanah dapat diestimasi bersama dari pengujian MASW sumber aktif.

**Status implementasi:** Laporan ini merangkum metode dan hasil paper acuan. Hasil eksekusi kode replikasi mandiri belum dimasukkan karena belum tersedia keluaran program yang dapat diverifikasi.

## 8. Kerangka Presentasi

| Slide | Isi |
|---|---|
| 1 | Judul, anggota kelompok, dan paper acuan |
| 2 | Latar belakang: $V_S$ dan $D_S$ in situ dan MASW |
| 3 | Masalah inversi: nonlinear, *ill-posed*, solusi tidak unik |
| 4 | Pendekatan Monte Carlo dan fungsi misfit |
| 5 | Sifat penskalaan masalah nilai eigen Rayleigh viskoelastik |
| 6 | Algoritma inversi gabungan dan faktor skala |
| 7 | Hasil data sintetis SW1 dan SW2 serta perbandingan galat |
| 8 | Hasil data lapangan GVDA |
| 9 | Pembahasan dan keterbatasan |
| 10 | Kesimpulan dan pengembangan lanjutan |

## 9. Referensi

Aimar, M., Foti, S., & Cox, B. R. (2024). Novel techniques for in situ estimation of shear-wave velocity and damping ratio through MASW testing part II: a Monte Carlo algorithm for the joint inversion of phase velocity and phase attenuation. *Geophysical Journal International, 237*(1), 525–539. https://doi.org/10.1093/gji/ggae050
