# HAND OVER: Implementation Plan Joint Inversion MASW

**Untuk:** anggota kelompok / dosen
**Paper acuan:** Aimar, M., Foti, S., & Cox, B. R. (2024). *Geophysical Journal International, 237*(1), 525-539. https://doi.org/10.1093/gji/ggae050

---

## 1. Ringkasan

Tugas ini membuat Implementation Plan untuk paper Aimar dkk. (2024) tentang inversi gabungan (joint inversion) kecepatan fase $V_R(\omega)$ dan atenuasi fase $\alpha_R(\omega)$ gelombang Rayleigh pada metode MASW. Algoritma berbasis Monte Carlo dengan penskalaan (scaling) model acak. Target akhirnya program Python yang menghasilkan profil kecepatan gelombang geser $V_S$ dan rasio redaman $D_S$ terhadap kedalaman.

## 2. Yang sudah ada

- Dokumen Implementation Plan lengkap: paper acuan, tujuan, metode, data, 9 langkah implementasi, skema pengujian, luaran, dan keterbatasan.
- Isi plan sudah dicocokkan dengan paper asli (rumus misfit, aturan penskalaan, 10.000 model, 30 model terbaik, waktu komputasi, angka galat) dan konsisten.

## 3. Yang perlu dikerjakan

- [ ] Menulis kode Python sesuai daftar luaran:
  - pembacaan dan persiapan kurva $V_R$ dan $\alpha_R$ beserta log-standar deviasinya
  - pembangkit model acak dari prior seragam
  - masalah maju viskoelastik (kurva dispersi dan atenuasi teoretis)
  - misfit gabungan $S(\mathbf{m})$
  - optimasi koefisien skala dan penerapan penskalaan
  - seleksi model misfit terendah
  - plot kurva teoretis vs data serta profil $V_S$ dan $D_S$
  - hitung galat $\bar{\varepsilon}_{VD}$ untuk data sintetis
- [ ] Membuat atau mencari solver masalah maju viskoelastik untuk Python.
- [ ] Menyiapkan mode ringan (jumlah model jauh lebih sedikit dari 10.000).
- [ ] Menguji pada data sintetis SW1 dan SW2, lalu GVDA jika datanya bisa diakses.

## 4. Asumsi implementasi (wajib diketahui penerus)

- Paper memakai **EDT (ElastoDynamics Toolbox, MATLAB)** dengan metode matriks transfer untuk masalah maju. Solver Python adalah pengganti buatan sendiri dan harus ditandai sebagai asumsi.
- Algoritma optimasi lokal untuk koefisien skala $c_f$, $c_{V_R}$, $c_{\alpha_R}$ tidak dirinci paper, jadi pilihan algoritma bebas dan harus dicatat.
- Strategi seleksi model (misalnya 30 model terbaik) adalah pilihan sederhana paper. Boleh dipakai sama, tetapi dicatat sebagai keterbatasan.

## 5. Parameter kunci dari paper

| Item | Nilai |
|---|---|
| Jumlah model uji | 10.000 |
| Model ditampilkan | 30 model misfit terendah |
| Log-std $V_R$ (sintetis) | 0,05 (> 10 Hz), 0,1 (< 10 Hz) |
| Log-std $\alpha_R$ (sintetis) | 5 kali log-std $V_R$ |
| SW1 | 3 lapisan; 30 frekuensi 5-100 Hz; prior $H$ 1-15 m, $V_S$ 100-600 m/s, $D_S$ 1-7% |
| SW2 | 2 lapisan; 20 frekuensi 6-40 Hz; prior $H$ 1,5-10 m, $V_S$ 100-500 m/s, $D_S$ 0,5-7% |
| Tetap (sintetis) | $\rho$ = 2000 kg/m³, $\nu$ = 0,3, $D_P = D_S$ |
| GVDA | 4 lapisan (3 + half-space); 5-35 Hz |
| Kedalaman investigasi | $z \approx \lambda_{max}/2$, grid 0,5 m untuk $\bar{\varepsilon}_{VD}$ |

## 6. Target pembanding (dari paper, bukan hasil kita)

| Skenario | MC standar | Usulan (skala) | Tak-terkopel |
|---|---:|---:|---:|
| SW1 | 0,46 | 0,12 | 0,19 |
| SW2 | 0,24 | 0,062 | 0,075 |

Nilai di atas adalah $\bar{\varepsilon}_{VD}$ model misfit terendah menurut paper. Hasil implementasi kita boleh dibandingkan dengan angka ini, tetapi **jangan disajikan sebagai hasil kita**.

## 7. Hal yang harus diwaspadai

- **Ketersediaan data:** kode dan data gelombang sintetis penulis hanya tersedia atas permintaan ke penulis. Data GVDA ada di layanan IRIS (http://service.iris.edu/ph5ws/, proyek NSF CMMI-1931162). Data kurva GVDA yang sudah diproses berasal dari paper Part I (metode CFDBFa).
- **Waktu komputasi:** 10.000 model viskoelastik butuh sekitar 12-24 jam di paper. Forward viskoelastik 5-6 kali lebih lambat dari elastik.
- **Ketidakpastian $D_S$:** lebih besar daripada $V_S$, terutama di kedalaman. Jangan menafsirkan profil $D_S$ dalam secara berlebihan.
- **Pendekatan penskalaan $D_S$:** berlaku baik untuk medium disipasi rendah dan mengabaikan kausalitas $V_S$-$D_S$.
- **Cakupan:** fondasi algoritma diuji hanya untuk mode fundamental.
- **Penafsiran $D_S$ in situ:** bisa lebih besar dari redaman material karena atenuasi geometris dan hamburan.

## 8. Catatan untuk presentasi

- Klaim "galat turun faktor 5" di paper dari angkanya sebenarnya sekitar 3,8-3,9 kali. Aman disebut "sekitar 4-5 kali".
- Alasan penggunaan distribusi lognormal: jawab sesuai paper (variabilitas data dimodelkan lognormal dan konsisten dengan literatur), jangan menambahkan alasan di luar paper.

## 9. Referensi

Aimar, M., Foti, S., & Cox, B. R. (2024). Novel techniques for in situ estimation of shear-wave velocity and damping ratio through MASW testing part II: a Monte Carlo algorithm for the joint inversion of phase velocity and phase attenuation. *Geophysical Journal International, 237*(1), 525-539. https://doi.org/10.1093/gji/ggae050
