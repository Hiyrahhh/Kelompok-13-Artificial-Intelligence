<div align="center">

# **SKILLS**

</div>

## **PAPER 1**
## **LINEAR STRESS INVERSION AND FAULT INSTABILITY ANALYSIS FOR SUBSURFACE FAULT PLANE IDENTIFICATION**

## **1. Paper Acuan**

Penelitian yang digunakan sebagai acuan dalam proyek ini berjudul *Identifying Subsurface Fault Planes via a Stress Inversion of Earthquake Focal Mechanisms*, yang ditulis oleh Chandong Chang (2024).


![Halaman pertama jurnal Identifying Subsurface Fault Planes](attachment:image.png)

| Komponen | Keterangan |
|---|---|
| Judul | Identifying subsurface fault planes via a stress inversion of earthquake focal mechanisms |
| Penulis | Chandong Chang |
| Tahun | 2024 |
| Jurnal | *Geophysical Journal International* |
| Volume | 236 |
| Edisi | 2 |
| Halaman | 1106–1124 |
| DOI | https://doi.org/10.1093/gji/ggad474 |

## **2. Skills**

Skills merupakan kemampuan geofisika, matematis, dan komputasi yang diperlukan untuk menerapkan metode penelitian acuan menggunakan Python.

Solusi mekanisme fokus gempa menghasilkan dua bidang nodal yang secara matematis sama-sama dapat menjelaskan radiasi gelombang seismik. Akan tetapi, hanya salah satunya yang merupakan bidang sesar tempat pergeseran benar-benar terjadi. Karena bidang yang aktif tidak selalu dapat ditentukan hanya dari mekanisme fokus, Chang (2024) menggabungkan *linear stress inversion* dengan tiga pendekatan pemilihan bidang: *misfit-angle*, *instability*, dan *slip-tendency*. 

Pengembangan keterampilan pada bagian ini memprioritaskan *instability method*. Metode tersebut memilih bidang nodal yang memiliki nilai instabilitas lebih tinggi, kemudian mengulang inversi dan pemilihan bidang sampai pilihan bidang tidak berubah. Dua pendekatan lain dibahas sebatas pembanding agar posisi metode utama dapat dipahami.

### **2.1 Earthquake Focal Mechanism and Nodal Plane**

Mekanisme fokus gempa menggambarkan orientasi dan arah gerak sumber gempa berdasarkan pola radiasi gelombang seismik. Solusinya dinyatakan melalui dua bidang nodal (*nodal planes*) yang masing-masing memiliki parameter *strike*, *dip*, dan *rake*.

- Strike: arah garis perpotongan bidang sesar dengan bidang horizontal.
- Dip: sudut kemiringan bidang terhadap horizontal.
- Rake: sudut yang menyatakan arah pergeseran pada bidang.

Dua bidang nodal tersebut adalah fault plane dan auxiliary plane. *Fault plane* merupakan bidang tempat pergeseran gempa benar-benar terjadi, sedangkan *auxiliary plane* adalah bidang pasangan yang menghasilkan solusi mekanisme fokus yang sama. Oleh karena itu, mekanisme fokus saja belum cukup untuk memastikan bidang sesar aktual.

**Keterkaitan dengan Chang (2024).** Penelitian ini berangkat dari ambiguitas tersebut. Setiap mekanisme fokus menyediakan dua kandidat bidang, kemudian metode inversi tegasan digunakan untuk membantu memilih bidang yang lebih mungkin menjadi bidang sesar.

**Kompetensi inti:** mampu membaca parameter *strike–dip–rake*, mengenali pasangan nodal plane, dan menjelaskan alasan pemilihan bidang sesar diperlukan.

### **2.2 Fault Geometry and Stress on a Plane**

Orientasi bidang sesar dapat dinyatakan menggunakan vektor normal satuan $\mathbf{n}$. Jika keadaan tegasan dinyatakan oleh tensor $\boldsymbol{\sigma}$, vektor traksi pada bidang adalah:

$$\mathbf{T}=\boldsymbol{\sigma}\mathbf{n}.$$

Traksi tersebut dapat diuraikan menjadi komponen normal dan geser. Tegasan normal pada bidang dirumuskan:

$$\sigma_n=\mathbf{n}^{T}\boldsymbol{\sigma}\mathbf{n}.$$

Komponen traksi geser adalah:

$$\boldsymbol{\tau}=\mathbf{T}-\sigma_n\mathbf{n}, \qquad
\tau=\|\boldsymbol{\tau}\|.$$

Keterangan:
- $\mathbf{n}$: vektor normal satuan bidang.
- $\boldsymbol{\sigma}$: tensor tegasan.
- $\mathbf{T}$: vektor traksi pada bidang.
- $\sigma_n$: tegasan normal.
- $\boldsymbol{\tau}$: vektor tegasan geser.
- $\tau$: magnitudo tegasan geser.

**Keterkaitan dengan Chang (2024).** Geometri kedua nodal plane menentukan orientasi vektor normalnya. Dari orientasi tersebut, komponen tegasan normal dan geser pada masing-masing bidang dapat dievaluasi untuk proses inversi dan analisis instabilitas.

**Kompetensi inti:** memahami vektor normal, operasi matriks-vektor, serta perbedaan tegasan normal dan tegasan geser.

### **2.3 Linear Stress Inversion**

*Linear stress inversion* digunakan untuk memperkirakan keadaan tegasan deviatorik dari data orientasi bidang dan arah slip sejumlah mekanisme fokus. Metode ini didasarkan pada asumsi bahwa bidang-bidang mengalami pergeseran dalam medan tegasan yang relatif seragam dan arah slip sejajar dengan arah tegasan geser maksimum pada bidang, sesuai hipotesis Wallace–Bott (Chang, 2024).

Hubungan tegasan pada bidang dinyatakan:

$$|\tau|\vec{\tau}
=\vec{T}-\sigma_n\vec{n}
=\boldsymbol{\sigma}\vec{n}
-\left(\boldsymbol{\sigma}\vec{n}\cdot\vec{n}\right)\vec{n}.$$

Dalam inversi linier, magnitudo tegasan geser pada bidang-bidang diasumsikan konstan dan umumnya dinormalisasi menjadi satu. Tensor tegasan hasil inversi kemudian ditransformasikan ke sumbu utama untuk memperoleh orientasi tiga tegasan utama dan nilai rasio tegasan.

Rasio tegasan didefinisikan sebagai:

$$R=\frac{\sigma_1-\sigma_2}{\sigma_1-\sigma_3}.$$

Keterangan:
- $\boldsymbol{\sigma}$: tensor tegasan.
- $\vec{n}$: vektor normal satuan bidang.
- $\vec{T}$: vektor traksi.
- $\sigma_n$: tegasan normal.
- $\vec{\tau}$: arah satuan tegasan geser.
- $|\tau|$: magnitudo tegasan geser.
- $\sigma_1,\sigma_2,\sigma_3$: tegasan utama maksimum, intermediat, dan minimum.
- $R$: rasio tegasan yang menyatakan posisi relatif $\sigma_2$ terhadap rentang tegasan utama maksimum–minimum.

**Keterkaitan dengan Chang (2024).** Inversi linier menyediakan estimasi medan tegasan yang diperlukan untuk membandingkan dua nodal plane. Hasil inversi berupa orientasi tegasan utama dan $R$, bukan magnitudo tegasan absolut.

**Kompetensi inti:** memahami hipotesis Wallace–Bott, tensor tegasan, normalisasi magnitudo tegasan geser, dan makna parameter $R$.

### **2.4 Fault Instability and Coulomb Friction**

*Fault instability* menggambarkan tingkat kemudahan suatu bidang untuk mengalami slip berdasarkan kondisi tegasan yang bekerja dan kekuatan gesek bidang tersebut. Secara konseptual, Chang (2024) menyatakan instabilitas sebagai:

$$I=\tau-\tau_c,$$

dengan $\tau$ sebagai tegasan geser pada bidang dan $\tau_c$ sebagai tegasan geser kritis yang diperlukan agar bidang mengalami slip.

Tegasan geser kritis mengikuti hukum gesekan Coulomb:

$$\tau_c=c+\mu(\sigma_n-P).$$

Keterangan:
- $I$: instabilitas sesar.
- $\tau$: tegasan geser yang bekerja.
- $\tau_c$: tegasan geser kritis.
- $c$: kohesi bidang.
- $\mu$: koefisien gesekan.
- $\sigma_n$: tegasan normal.
- $P$: tekanan pori.
- $\sigma_n-P$: tegasan normal efektif.

Untuk tensor tegasan tereduksi yang dinormalisasi dengan $\sigma_1=1$ dan $\sigma_3=-1$, Chang (2024), mengikuti Vavryčuk (2014), menggunakan:

$$I=\frac{\tau-\mu(\sigma_n-1)}
{\mu+\sqrt{1+\mu^2}}.$$

Pada formulasi tereduksi ini, $I$ berada antara 0 dan 1: nilai mendekati 0 menunjukkan bidang lebih stabil, sedangkan nilai mendekati 1 menunjukkan bidang lebih tidak stabil. Bidang dengan nilai instabilitas lebih tinggi dipilih sebagai kandidat *fault plane*.

**Keterkaitan dengan Chang (2024).** Nilai instabilitas dihitung untuk kedua nodal plane pada medan tegasan yang sama. Nodal plane dengan nilai $I$ lebih tinggi dipilih karena secara relatif lebih mudah mengalami slip menurut kriteria yang digunakan.

**Kompetensi inti:** memahami kriteria Coulomb, pengaruh tegasan normal efektif dan tekanan pori, serta interpretasi nilai instabilitas.

### **2.5 Iterative Fault Plane Selection and Model Evaluation**

Pemilihan bidang sesar dan estimasi tegasan saling bergantung. Karena itu, Chang (2024) menerapkan inversi tegasan secara iteratif melalui tiga tahap konseptual:

1. Mengestimasi tegasan awal menggunakan pilihan awal nodal plane dari setiap mekanisme fokus.
2. Menghitung dan membandingkan parameter pemilihan pada kedua nodal plane; pada metode instabilitas, bidang dengan nilai $I$ lebih tinggi dipilih.
3. Melakukan inversi ulang menggunakan bidang terpilih, kemudian mengulangi evaluasi sampai pilihan bidang tidak berubah.

Untuk menilai perbedaan instabilitas kedua bidang, digunakan *instability ratio*:

$$IR=\frac{I_{\textit{fault}}}{I_{\textit{aux}}}.$$

$I_{\textit{fault}}$ adalah instabilitas bidang yang dipilih, sedangkan $I_{\textit{aux}}$ adalah instabilitas bidang nodal pasangannya. Karena bidang dengan instabilitas lebih tinggi dipilih, nilai $IR$ seharusnya lebih besar dari 1. Nilai yang mendekati 1 menunjukkan perbedaan instabilitas kedua bidang kecil sehingga pemilihannya kurang tegas. Chang (2024) menemukan bahwa kesalahan pemilihan lebih sering terjadi ketika $IR$ berada di bawah sekitar 1,4; angka tersebut merupakan kecenderungan dari pengujian artikel, bukan ambang universal.

Konvergensi ditandai ketika kumpulan bidang yang terpilih tidak berubah pada iterasi berikutnya. Namun, konvergensi tidak menjamin seluruh bidang yang dipilih pasti benar. Chang (2024) juga menunjukkan bahwa variasi tekanan pori yang besar dapat menurunkan keandalan pemilihan bidang karena bidang dengan orientasi lebih beragam dapat teraktivasi.

**Kompetensi inti:** menjelaskan hubungan timbal balik inversi dan pemilihan bidang, memahami konvergensi, menafsirkan $IR$, serta mengevaluasi keterbatasan hasil.

### **2.6 Computational Skills Required**

Penerapan metode memerlukan pemahaman komputasi numerik, terutama:
- **Operasi vektor dan matriks:** untuk merepresentasikan tensor tegasan, vektor normal, dan traksi.
- **Aljabar linear:** untuk memahami penyelesaian inversi dan dekomposisi eigen guna memperoleh tegasan utama.
- **Pengelolaan data:** untuk membaca dan menata parameter mekanisme fokus serta hasil perhitungan.
- **Visualisasi:** untuk menyajikan orientasi tegasan, perbandingan instabilitas, dan evaluasi hasil.

| Pustaka Python | Fungsi dan Kegunaan |
|---|---|
| **NumPy** | Melakukan operasi numerik, perhitungan vektor dan matriks, serta manipulasi array. |
| **SciPy** | Mendukung komputasi aljabar linear, penyelesaian sistem persamaan, dan dekomposisi eigen. |
| **Pandas** | Mengelola dan mengolah data mekanisme fokus gempa serta menyusun hasil perhitungan dalam bentuk tabel. |
| **Matplotlib** | Membuat visualisasi data, grafik perbandingan instabilitas, dan hasil analisis inversi tegasan. |

Penguasaan pustaka tersebut diperlukan untuk mendukung penerapan metode *Linear Stress Inversion* dan *Fault Instability Analysis*. Penggunaan serta tahapan penerapannya akan dijelaskan lebih lanjut pada bagian *Implementation Plan* dan *Report*.

---

## **PAPER 2**
## **MAGNETIC RADIAL INVERSION FOR 3D SOURCE GEOMETRY ESTIMATION**

## **1. Paper Acuan**

Penelitian yang digunakan sebagai acuan dalam proyek ini berjudul *Magnetic Radial Inversion for 3-D Source Geometry Estimation*, yang ditulis oleh Leonardo B. Vital, Vanderlei C. Oliveira Jr., dan Valéria C. F. Barbosa (2021).

| Komponen | Keterangan |
|---|---|
| Judul | Magnetic radial inversion for 3-D source geometry estimation |
| Penulis | Leonardo B. Vital, Vanderlei C. Oliveira Jr., dan Valéria C. F. Barbosa |
| Tahun | 2021 |
| Jurnal | *Geophysical Journal International* |
| Volume | 226 |
| Edisi | 3 |
| Halaman | 1824–1846 |
| DOI | https://doi.org/10.1093/gji/ggab195 |

## **2. Skills**

### **2.1 Magnetic Anomaly and Potential Field Theory**

#### **2.1.1 Konsep Dasar Anomali Magnetik**

Metode magnetik merupakan salah satu metode geofisika yang memanfaatkan variasi medan magnet bumi untuk mengidentifikasi perbedaan sifat kemagnetan batuan di bawah permukaan. Variasi tersebut dapat disebabkan oleh perbedaan suseptibilitas magnetik maupun magnetisasi remanen pada material geologi. Dalam eksplorasi geofisika, pengukuran medan magnet digunakan untuk memperoleh informasi mengenai distribusi dan karakteristik sumber anomali di bawah permukaan.

Medan magnet yang terukur di suatu lokasi merupakan gabungan antara medan magnet utama bumi dan medan magnet yang dihasilkan oleh sumber bawah permukaan. Secara sederhana, hubungan tersebut dapat dinyatakan sebagai:

$$
\mathbf{B}=\mathbf{B}_0+\mathbf{B}_a
$$

dengan:

- $\mathbf{B}$ = medan magnet total yang terukur;
- $\mathbf{B}_0$ = medan magnet utama bumi;
- $\mathbf{B}_a$ = medan magnet anomali yang dihasilkan oleh sumber bawah permukaan.

Apabila medan magnet anomali relatif kecil dibandingkan medan magnet utama bumi, anomali medan magnet total dapat didekati dengan proyeksi medan anomali terhadap arah medan magnet utama bumi:

$$
\Delta T \approx \hat{\mathbf{B}}_0 \cdot \mathbf{B}_a
$$

dengan $\Delta T$ merupakan anomali medan magnet total dan $\hat{\mathbf{B}}_0$ adalah vektor satuan yang menunjukkan arah medan magnet utama bumi.

Persamaan tersebut merupakan pendekatan umum dalam teori medan potensial magnetik. Nilai anomali yang diperoleh selanjutnya digunakan sebagai data pengamatan dalam proses pemodelan dan inversi.

#### **2.1.2 Magnetisasi Batuan**

Respons magnetik suatu batuan dipengaruhi oleh magnetisasi yang dimilikinya. Magnetisasi dapat terbentuk melalui dua mekanisme utama, yaitu magnetisasi induksi dan magnetisasi remanen.

Magnetisasi induksi terjadi ketika material batuan mengalami pengaruh medan magnet eksternal, sedangkan magnetisasi remanen merupakan magnetisasi yang masih tersimpan pada batuan meskipun pengaruh medan magnet eksternal telah berubah atau dihilangkan.

Magnetisasi induksi dapat dinyatakan sebagai:

$$
\mathbf{M}_i=\chi \mathbf{H}_0
$$

dengan:

- $\mathbf{M}_i$ = magnetisasi induksi;
- $\chi$ = suseptibilitas magnetik batuan;
- $\mathbf{H}_0$ = medan magnet utama bumi.

Sementara itu, magnetisasi total merupakan penjumlahan antara magnetisasi induksi dan magnetisasi remanen:

$$
\mathbf{M}=\mathbf{M}_i+\mathbf{M}_r
$$

dengan $\mathbf{M}_r$ merupakan magnetisasi remanen.

Intensitas magnetisasi total dinyatakan sebagai:

$$
m_0=|\mathbf{M}|
$$

Dalam metode *Magnetic Radial Inversion*, arah magnetisasi total diasumsikan telah diketahui dan bernilai konstan. Sementara itu, intensitas magnetisasi $m_0$ diperlakukan sebagai nilai percobaan yang diuji dalam beberapa kombinasi pemodelan. Dengan demikian, intensitas magnetisasi tidak dioptimasi secara bebas bersama parameter geometri pada setiap proses inversi.

#### **2.1.3 Karakteristik Medan Potensial Magnetik**

Medan magnet termasuk dalam kelompok medan potensial yang dipengaruhi oleh distribusi sumber di bawah permukaan. Respons magnetik yang terukur pada permukaan bumi merupakan hasil interaksi antara sifat kemagnetan sumber, bentuk geometri, ukuran, kedalaman, serta arah magnetisasi sumber tersebut.

Salah satu karakteristik utama metode magnetik adalah sifat inversinya yang tidak unik. Artinya, beberapa konfigurasi sumber bawah permukaan dapat menghasilkan respons anomali magnetik yang relatif serupa. Kondisi ini menyebabkan penentuan geometri sumber tidak dapat hanya mengandalkan kecocokan antara data pengamatan dan data hasil pemodelan.

Oleh karena itu, diperlukan pendekatan inversi yang mempertimbangkan kecocokan data sekaligus kestabilan dan keteraturan model. Prinsip tersebut menjadi dasar penggunaan regularisasi dalam metode *Magnetic Radial Inversion*.


### **2.2 Three-Dimensional Source Geometry Representation**

#### **2.2.1 Representasi Geometri Sumber Tiga Dimensi**

Metode *Magnetic Radial Inversion* yang dikembangkan oleh Vital et al. (2021) merepresentasikan sumber magnetik bawah permukaan menggunakan sekumpulan prisma tegak (*right prisms*) yang disusun secara vertikal.

Setiap prisma memiliki penampang horizontal berbentuk poligon dengan jumlah titik sudut yang sama. Prisma-prisma tersebut memiliki ketebalan yang seragam dan diasumsikan mempunyai vektor magnetisasi total yang sama.

Representasi tersebut memungkinkan bentuk sumber bawah permukaan yang tidak beraturan didekati menggunakan sejumlah prisma dengan geometri yang dapat dikontrol melalui parameter inversi.

#### **2.2.2 Parameterisasi Radial**

Geometri penampang horizontal setiap prisma direpresentasikan menggunakan pendekatan radial. Pendekatan ini menggunakan titik pusat atau *origin* sebagai acuan, kemudian jarak dari titik pusat menuju setiap titik sudut poligon dinyatakan sebagai jari-jari.

Untuk prisma ke-$k$, posisi titik sudut ke-$j$ dapat dinyatakan menggunakan koordinat polar:

$$
x_j^k=x_0^k+r_j^k\cos\theta_j
$$

$$
y_j^k=y_0^k+r_j^k\sin\theta_j
$$

dengan:

- $x_j^k$ = koordinat horizontal pertama titik sudut ke-$j$ pada prisma ke-$k$;
- $y_j^k$ = koordinat horizontal kedua titik sudut ke-$j$ pada prisma ke-$k$;
- $x_0^k$ = koordinat horizontal pertama titik pusat prisma ke-$k$;
- $y_0^k$ = koordinat horizontal kedua titik pusat prisma ke-$k$;
- $r_j^k$ = jarak radial dari titik pusat menuju titik sudut ke-$j$;
- $\theta_j$ = sudut posisi titik sudut ke-$j$.

Apabila jumlah titik sudut poligon adalah $V$, sudut antar titik dapat ditentukan dengan:

$$
\Delta\theta=\frac{2\pi}{V}
$$

Sehingga sudut setiap titik sudut dapat dituliskan sebagai:

$$
\theta_j=(j-1)\Delta\theta
$$

Persamaan tersebut menunjukkan bahwa bentuk poligon dikendalikan oleh nilai jari-jari pada setiap titik sudut. Perubahan nilai jari-jari akan mengubah bentuk penampang horizontal prisma, sehingga memungkinkan variasi geometri sumber dimodelkan secara fleksibel.

#### **2.2.3 Parameter Geometri Sumber**

Dalam pendekatan ini, parameter geometri yang dioptimasi meliputi jari-jari setiap titik sudut, koordinat titik pusat setiap prisma, dan ketebalan prisma.

Secara umum, vektor parameter model dapat dinyatakan sebagai:

$$
\mathbf{p}=
\begin{bmatrix}
r_1^1 & \cdots & r_V^1 &
x_0^1 & y_0^1 &
\cdots &
r_1^L & \cdots & r_V^L &
x_0^L & y_0^L &
dz
\end{bmatrix}^{T}
$$

dengan:

- $L$ = jumlah prisma;
- $V$ = jumlah titik sudut setiap prisma;
- $r_j^k$ = jari-jari titik sudut ke-$j$ pada prisma ke-$k$;
- $x_0^k,y_0^k$ = koordinat titik pusat prisma ke-$k$;
- $dz$ = ketebalan setiap prisma.

Jumlah keseluruhan parameter geometri yang dioptimasi adalah:

$$
M=L(V+2)+1
$$

Selain parameter tersebut, terdapat parameter kedalaman bagian atas sumber ($z_0$) dan intensitas magnetisasi total ($m_0$). Kedua parameter ini tidak diperlakukan sebagai parameter bebas yang dioptimasi secara bersamaan dalam setiap proses inversi. Sebaliknya, keduanya diuji melalui kombinasi nilai percobaan yang telah ditentukan.

Dalam sistem koordinat model, kedalaman umumnya dinyatakan positif ke arah bawah. Dengan demikian, representasi geometri tiga dimensi dapat dibangun berdasarkan posisi horizontal, kedalaman, dan ketebalan prisma.


### **2.3 Magnetic Forward Modeling**

#### **2.3.1 Konsep Pemodelan ke Depan**

Pemodelan ke depan (*forward modeling*) merupakan proses menghitung respons medan magnet yang dihasilkan oleh suatu model sumber bawah permukaan dengan parameter geometri dan sifat kemagnetan tertentu.

Dalam metode magnetik, respons sumber dipengaruhi oleh bentuk, ukuran, posisi, kedalaman, serta arah dan intensitas magnetisasi. Oleh karena itu, perubahan pada parameter model akan menghasilkan perubahan pada respons anomali magnetik yang dihitung.

Secara umum, hubungan antara parameter model dan data hasil pemodelan dapat dinyatakan sebagai:

$$
\mathbf{d}^{cal}=\mathcal{F}(\mathbf{p};m_0,z_0,\hat{\mathbf{M}})
$$

dengan:

- $\mathbf{d}^{cal}$ = data anomali magnetik hasil perhitungan;
- $\mathcal{F}$ = operator pemodelan ke depan;
- $\mathbf{p}$ = vektor parameter geometri;
- $m_0$ = intensitas magnetisasi total;
- $z_0$ = kedalaman bagian atas sumber;
- $\hat{\mathbf{M}}$ = arah magnetisasi total.

Operator $\mathcal{F}$ menggambarkan hubungan matematis antara model sumber magnetik dan respons anomali yang dihasilkan pada titik-titik pengamatan.

#### **2.3.2 Prinsip Superposisi Respons Magnetik**

Dalam pendekatan prisma, sumber magnetik direpresentasikan sebagai gabungan beberapa prisma. Respons magnetik total dari model diperoleh melalui penjumlahan kontribusi setiap prisma terhadap titik pengamatan.

Secara konseptual, hubungan tersebut dapat dituliskan sebagai:

$$
\mathbf{d}^{cal}=\sum_{k=1}^{L}\mathbf{d}_k
$$

dengan:

- $\mathbf{d}^{cal}$ = respons magnetik total;
- $\mathbf{d}_k$ = kontribusi respons magnetik dari prisma ke-$k$;
- $L$ = jumlah prisma penyusun sumber.

Persamaan tersebut menunjukkan bahwa respons keseluruhan model merupakan hasil penjumlahan respons dari seluruh prisma penyusun sumber. Perubahan geometri salah satu prisma akan memengaruhi respons total yang dihasilkan oleh model.

Persamaan ini merupakan gambaran umum prinsip superposisi dalam pemodelan medan magnet. Perhitungan numerik yang sebenarnya mengikuti formulasi medan magnet prisma yang digunakan dalam metode acuan.

#### **2.3.3 Perbandingan Data Pengamatan dan Hasil Pemodelan**

Hasil pemodelan ke depan perlu dibandingkan dengan data anomali magnetik pengamatan. Perbandingan tersebut dilakukan untuk mengetahui sejauh mana model yang dibangun mampu merepresentasikan respons magnetik yang terukur.

Data pengamatan dapat dituliskan sebagai:

$$
\mathbf{d}^{obs}=
\begin{bmatrix}
d_1^{obs} & d_2^{obs} & \cdots & d_N^{obs}
\end{bmatrix}^{T}
$$

Sedangkan data hasil pemodelan dinyatakan sebagai:

$$
\mathbf{d}^{cal}=
\begin{bmatrix}
d_1^{cal} & d_2^{cal} & \cdots & d_N^{cal}
\end{bmatrix}^{T}
$$

dengan $N$ merupakan jumlah titik pengamatan.

Perbedaan antara kedua data tersebut disebut sebagai residual:

$$
\mathbf{e}=\mathbf{d}^{obs}-\mathbf{d}^{cal}
$$

Residual digunakan untuk mengukur perbedaan antara respons magnetik hasil pemodelan dan data pengamatan. Nilai residual yang semakin kecil menunjukkan bahwa respons model semakin mendekati data pengamatan, meskipun kecocokan data saja belum menjamin bahwa geometri sumber yang diperoleh merupakan solusi yang paling realistis secara geologi.


### **2.4 Nonlinear Inverse Problem and Parameter Estimation**

#### **2.4.1 Konsep Inversi Nonlinear**

Inversi geofisika merupakan proses penentuan parameter model bawah permukaan berdasarkan data pengamatan yang tersedia. Berbeda dengan pemodelan ke depan yang menghitung respons dari suatu model, inversi bekerja dengan mencari model yang mampu menghasilkan respons mendekati data pengamatan.

Hubungan antara data pengamatan dan parameter model dapat dinyatakan secara umum sebagai:

$$
\mathbf{d}^{obs}=\mathbf{g}(\mathbf{p})+\boldsymbol{\epsilon}
$$

dengan:

- $\mathbf{d}^{obs}$ = data pengamatan;
- $\mathbf{g}(\mathbf{p})$ = respons model berdasarkan parameter $\mathbf{p}$;
- $\boldsymbol{\epsilon}$ = kesalahan pengukuran atau gangguan data.

Pada metode *Magnetic Radial Inversion*, hubungan antara parameter geometri dan respons magnetik bersifat nonlinear. Hal tersebut terjadi karena perubahan bentuk, posisi, dan ukuran sumber akan memengaruhi distribusi medan magnet secara tidak linear.

Oleh karena itu, proses inversi dilakukan secara iteratif untuk memperoleh parameter geometri yang menghasilkan respons magnetik paling sesuai dengan data pengamatan.

#### **2.4.2 Fungsi Objektif Inversi**

Proses inversi dilakukan dengan meminimalkan perbedaan antara data pengamatan dan data hasil pemodelan. Secara umum, fungsi ketidakcocokan data dapat dinyatakan sebagai:

$$
\phi(\mathbf{p})=
\sum_{i=1}^{N}
\left(d_i^{obs}-d_i^{cal}\right)^2
$$

dengan:

- $\phi(\mathbf{p})$ = fungsi ketidakcocokan data;
- $d_i^{obs}$ = data pengamatan pada titik ke-$i$;
- $d_i^{cal}$ = data hasil pemodelan pada titik ke-$i$;
- $N$ = jumlah titik pengamatan.

Persamaan tersebut merupakan bentuk umum fungsi kuadrat residual. Dalam penerapan inversi, fungsi ketidakcocokan dapat disesuaikan dengan formulasi pembobotan dan normalisasi yang digunakan pada metode acuan.

Pada penelitian Vital et al. (2021), fungsi objektif tidak hanya mempertimbangkan kecocokan data, tetapi juga melibatkan sejumlah kendala regularisasi untuk mengontrol bentuk dan kestabilan geometri sumber.

Secara umum, fungsi objektif yang digunakan dapat dituliskan sebagai:

$$
\Gamma(\mathbf{p})=
\phi(\mathbf{p})+
\sum_{\ell=1}^{7}\alpha_{\ell}\varphi_{\ell}(\mathbf{p})
$$

dengan:

- $\Gamma(\mathbf{p})$ = fungsi objektif total;
- $\phi(\mathbf{p})$ = fungsi ketidakcocokan data;
- $\varphi_{\ell}(\mathbf{p})$ = fungsi kendala regularisasi ke-$\ell$;
- $\alpha_{\ell}$ = bobot regularisasi ke-$\ell$.

#### **2.4.3 Algoritma Levenberg–Marquardt**

Untuk menyelesaikan permasalahan inversi nonlinear, Vital et al. (2021) menggunakan algoritma Levenberg–Marquardt (LM). Algoritma ini merupakan metode optimasi nonlinear berbasis kuadrat terkecil yang menggabungkan karakteristik metode Gauss–Newton dan pendekatan penurunan gradien.

Secara konseptual, pembaruan parameter dalam algoritma LM dapat dinyatakan sebagai:

$$
\left(\mathbf{J}^{T}\mathbf{J}+\lambda\mathbf{I}\right)
\Delta\mathbf{p}
=
\mathbf{J}^{T}\mathbf{e}
$$

Sehingga pembaruan parameter model dilakukan melalui:

$$
\mathbf{p}_{k+1}=\mathbf{p}_k+\Delta\mathbf{p}
$$

dengan:

- $\mathbf{J}$ = matriks Jacobian yang berisi turunan respons model terhadap parameter;
- $\lambda$ = parameter damping;
- $\mathbf{I}$ = matriks identitas;
- $\Delta\mathbf{p}$ = perubahan parameter model;
- $\mathbf{e}$ = residual antara data pengamatan dan hasil pemodelan.

Matriks Jacobian menggambarkan sensitivitas perubahan data terhadap perubahan setiap parameter model. Informasi tersebut digunakan untuk menentukan arah dan besar perubahan parameter selama proses iterasi.

Parameter damping $\lambda$ berfungsi mengontrol kestabilan pembaruan model. Ketika nilai damping relatif besar, pembaruan parameter cenderung lebih terkendali. Sebaliknya, ketika nilai damping lebih kecil, pendekatan pembaruan mendekati metode Gauss–Newton.

Persamaan tersebut merupakan bentuk konseptual pembaruan LM. Implementasi pada metode acuan juga memperhatikan batas parameter melalui strategi pembaruan atau transformasi parameter agar nilai geometri tetap berada dalam rentang yang diperbolehkan.

#### **2.4.4 Parameter yang Terlibat dalam Proses Inversi**

Parameter dalam metode *Magnetic Radial Inversion* dapat dikelompokkan berdasarkan fungsinya dalam proses pemodelan.

| Parameter | Keterangan | Perlakuan dalam inversi |
|---|---|---|
| $L$ | Jumlah prisma penyusun sumber | Ditentukan |
| $V$ | Jumlah titik sudut setiap prisma | Ditentukan |
| $r_j^k$ | Jari-jari titik sudut prisma | Dioptimasi |
| $x_0^k,y_0^k$ | Koordinat titik pusat prisma | Dioptimasi |
| $dz$ | Ketebalan prisma | Dioptimasi |
| $z_0$ | Kedalaman bagian atas sumber | Diuji melalui nilai percobaan |
| $m_0$ | Intensitas magnetisasi total | Diuji melalui nilai percobaan |
| $\hat{\mathbf{M}}$ | Arah magnetisasi total | Diasumsikan diketahui dan konstan |

Pengelompokan tersebut penting untuk membedakan parameter geometri yang dicari melalui optimasi dengan parameter fisik yang diuji melalui beberapa kombinasi nilai percobaan.

### **2.5 Tikhonov Regularization and Model Stabilization**

#### **2.5.1 Konsep Regularisasi**

Permasalahan inversi geofisika sering kali memiliki banyak kemungkinan solusi karena sifat hubungan antara parameter model dan data pengamatan yang tidak unik. Kondisi tersebut dapat menyebabkan model hasil inversi memiliki bentuk yang tidak stabil atau terlalu kompleks meskipun mampu menghasilkan kecocokan data yang baik.

Regularisasi merupakan pendekatan matematis yang digunakan untuk mengendalikan permasalahan tersebut dengan menambahkan kendala tertentu ke dalam fungsi objektif. Pada metode *Magnetic Radial Inversion*, regularisasi digunakan untuk menjaga keteraturan bentuk geometri sumber dan mengurangi perubahan parameter yang tidak diperlukan.

Secara umum, fungsi objektif dengan regularisasi Tikhonov dapat dinyatakan sebagai:

$$
\Gamma(\mathbf{p})=
\phi(\mathbf{p})+
\sum_{\ell=1}^{7}\alpha_{\ell}\varphi_{\ell}(\mathbf{p})
$$

Regularisasi yang digunakan mencakup pendekatan orde nol (*zeroth-order*) dan orde pertama (*first-order*). Kedua pendekatan tersebut memiliki fungsi yang berbeda dalam mengontrol parameter model.

#### **2.5.2 Zeroth-Order Regularization**

Regularisasi orde nol digunakan untuk mengendalikan besar nilai parameter model secara langsung. Dalam metode yang dikembangkan oleh Vital et al. (2021), kendala orde nol digunakan untuk mengontrol nilai jari-jari dan ketebalan prisma.

Secara konseptual, kendala terhadap jari-jari dapat dituliskan sebagai:

$$
\varphi_6=
\sum_{k=1}^{L}
\sum_{j=1}^{V}
\left(r_j^k\right)^2
$$

Sementara itu, kendala terhadap ketebalan prisma dapat dinyatakan sebagai:

$$
\varphi_7=(dz)^2
$$

Kedua kendala tersebut digunakan untuk mengontrol besarnya parameter geometri agar tidak menghasilkan ukuran sumber yang berlebihan atau tidak sesuai dengan batasan model.

#### **2.5.3 First-Order Regularization**

Regularisasi orde pertama digunakan untuk mengontrol perubahan antarparameter yang saling berhubungan. Dalam metode *Magnetic Radial Inversion*, pendekatan ini diterapkan untuk menjaga keteraturan bentuk penampang prisma serta hubungan geometri antarprisma yang tersusun secara vertikal.

Secara umum, kendala orde pertama mencakup tiga aspek utama.

**1. Keteraturan jari-jari dalam satu prisma**

Kendala ini mengontrol perubahan nilai jari-jari antara titik sudut yang berdekatan pada penampang horizontal prisma. Secara konseptual, kendala tersebut dapat dinyatakan sebagai:

$$
\varphi_1=
\sum_{k=1}^{L}
\sum_{j=1}^{V}
\left(r_{j+1}^{k}-r_j^k\right)^2
$$

dengan indeks titik sudut bersifat siklik, sehingga:

$$
r_{V+1}^{k}=r_1^k
$$

Kendala ini bertujuan menghasilkan perubahan bentuk poligon yang lebih teratur dan mengurangi variasi jari-jari yang terlalu tajam antar titik sudut.

**2. Keteraturan jari-jari antarprisma**

Kendala ini digunakan untuk mengontrol perubahan nilai jari-jari pada titik sudut yang bersesuaian antara prisma yang tersusun secara vertikal.

Secara konseptual, hubungan tersebut dapat dituliskan sebagai:

$$
\varphi_2=
\sum_{k=1}^{L-1}
\sum_{j=1}^{V}
\left(r_j^{k+1}-r_j^k\right)^2
$$

Kendala tersebut membantu menjaga kesinambungan geometri sumber dari satu prisma ke prisma berikutnya.

**3. Keteraturan posisi titik pusat prisma**

Kendala ini mengontrol perubahan posisi horizontal titik pusat antarprisma. Secara konseptual, hubungan tersebut dapat dinyatakan sebagai:

$$
\varphi_3=
\sum_{k=1}^{L-1}
\left[
\left(x_0^{k+1}-x_0^k\right)^2+
\left(y_0^{k+1}-y_0^k\right)^2
\right]
$$

Kendala ini membantu menjaga perubahan posisi titik pusat agar tidak terlalu besar antara prisma yang berdekatan.

#### **2.5.4 Kendala Informasi Awal (*A Priori Constraints*)**

Selain kendala keteraturan geometri, metode ini juga melibatkan dua kendala informasi awal yang dinyatakan sebagai $\varphi_4$ dan $\varphi_5$.

Kedua kendala tersebut digunakan untuk memasukkan informasi awal mengenai geometri sumber ke dalam proses inversi. Informasi awal ini berperan sebagai batasan tambahan agar solusi yang diperoleh tidak hanya mengikuti kecocokan data, tetapi juga mempertimbangkan kondisi model yang telah ditentukan.

Secara umum, kedua kendala tersebut dapat dituliskan dalam fungsi objektif sebagai:

$$
\Gamma(\mathbf{p})=
\phi(\mathbf{p})+
\alpha_4\varphi_4(\mathbf{p})+
\alpha_5\varphi_5(\mathbf{p})+
\sum_{\ell\in\{1,2,3,6,7\}}
\alpha_{\ell}\varphi_{\ell}(\mathbf{p})
$$

Bentuk matematis terperinci dari $\varphi_4$ dan $\varphi_5$ mengikuti formulasi informasi awal yang digunakan dalam paper acuan. Oleh karena itu, keduanya tidak disamakan dengan kendala penghalusan geometri maupun kendala orde nol.

#### **2.5.5 Peran Bobot Regularisasi**

Setiap fungsi kendala memiliki bobot regularisasi yang mengatur pengaruhnya terhadap fungsi objektif. Bobot yang lebih besar menunjukkan bahwa kendala tersebut memiliki pengaruh lebih kuat dalam proses optimasi.

Secara umum, keseimbangan antara kecocokan data dan regularisasi dapat dipahami melalui persamaan:

$$
\Gamma(\mathbf{p})=
\underbrace{\phi(\mathbf{p})}_{\text{Kecocokan data}}
+
\underbrace{\sum_{\ell=1}^{7}
\alpha_{\ell}\varphi_{\ell}(\mathbf{p})}_{\text{Kendala regularisasi}}
$$

Apabila pengaruh regularisasi terlalu kecil, model berpotensi menghasilkan geometri yang tidak teratur. Sebaliknya, apabila pengaruh regularisasi terlalu besar, model dapat menjadi terlalu halus sehingga tidak mampu menggambarkan variasi geometri sumber secara memadai.

Dengan demikian, pemilihan bobot regularisasi menjadi bagian penting untuk memperoleh model yang stabil, sesuai dengan data, dan tetap memiliki karakteristik geometri yang masuk akal.


### **2.6 Model Selection and Inversion Strategy**

#### **2.6.1 Strategi Pengujian Parameter**

Dalam metode *Magnetic Radial Inversion*, kedalaman bagian atas sumber ($z_0$) dan intensitas magnetisasi total ($m_0$) diuji melalui beberapa kombinasi nilai percobaan. Strategi ini dilakukan karena kedua parameter tersebut memiliki pengaruh terhadap respons magnetik yang dihasilkan oleh model.

Untuk setiap kombinasi nilai $z_0$ dan $m_0$, dilakukan proses optimasi terhadap parameter geometri sumber, yaitu jari-jari titik sudut, koordinat titik pusat prisma, dan ketebalan prisma.

Dengan demikian, proses inversi tidak dilakukan hanya untuk satu konfigurasi parameter fisik, tetapi melalui beberapa skenario pemodelan yang memungkinkan perbandingan hasil antarpercobaan.

#### **2.6.2 Proses Optimasi Geometri**

Pada setiap kombinasi parameter percobaan, algoritma Levenberg–Marquardt digunakan untuk memperbarui parameter geometri secara iteratif.

Secara umum, tahapan optimasi dapat dijelaskan sebagai berikut:

1. Menentukan konfigurasi awal geometri sumber.
2. Menentukan nilai percobaan untuk kedalaman bagian atas sumber ($z_0$) dan intensitas magnetisasi total ($m_0$).
3. Menghitung respons magnetik menggunakan pemodelan ke depan.
4. Membandingkan respons hasil pemodelan dengan data pengamatan.
5. Menghitung fungsi objektif yang mencakup ketidakcocokan data dan kendala regularisasi.
6. Memperbarui parameter geometri menggunakan algoritma Levenberg–Marquardt.
7. Mengulangi proses hingga memenuhi kriteria penghentian yang ditentukan.

Hasil optimasi pada setiap kombinasi nilai percobaan selanjutnya digunakan untuk mengevaluasi model yang paling sesuai.

#### **2.6.3 Pemilihan Model Terbaik**

Pemilihan model dilakukan dengan membandingkan hasil inversi dari berbagai kombinasi parameter percobaan. Model dengan nilai fungsi objektif yang lebih kecil menunjukkan keseimbangan yang lebih baik antara kecocokan data dan kendala regularisasi sesuai formulasi yang digunakan.

Secara umum, pemilihan model terbaik dapat dituliskan sebagai:

$$
\mathbf{p}^{*}=
\underset{\mathbf{p}}{\operatorname{argmin}}\,
\Gamma(\mathbf{p})
$$

dengan:

- $\mathbf{p}^{*}$ = parameter model terbaik;
- $\Gamma(\mathbf{p})$ = fungsi objektif total.

Meskipun demikian, nilai fungsi objektif tidak seharusnya menjadi satu-satunya dasar penentuan model terbaik. Hasil inversi juga perlu dievaluasi melalui kecocokan antara data pengamatan dan hasil pemodelan, kestabilan geometri, serta kesesuaiannya dengan informasi geologi yang tersedia.


### **2.7 Numerical Computation and Python Programming**

#### **2.7.1 Komputasi Numerik dalam Inversi Geofisika**

Komputasi numerik merupakan bagian penting dalam penyelesaian permasalahan inversi nonlinear. Proses inversi melibatkan perhitungan respons medan magnet, evaluasi fungsi objektif, perhitungan sensitivitas parameter, serta pembaruan model secara berulang.

Pada metode *Magnetic Radial Inversion*, komputasi numerik digunakan untuk membangun geometri prisma, menghitung respons magnetik, dan mengoptimasi parameter geometri berdasarkan data pengamatan.

Beberapa kemampuan komputasi yang diperlukan meliputi:

- Operasi vektor dan matriks untuk mengelola parameter model.
- Perhitungan koordinat titik sudut poligon berdasarkan parameter radial.
- Pemodelan respons magnetik dari geometri sumber.
- Perhitungan residual dan fungsi objektif.
- Perhitungan matriks Jacobian untuk mengevaluasi sensitivitas parameter.
- Optimasi nonlinear menggunakan algoritma Levenberg–Marquardt.
- Pengendalian batas parameter selama proses optimasi.
- Visualisasi hasil pemodelan dan geometri sumber tiga dimensi.

#### **2.7.2 Implementasi Menggunakan Python**

Python dapat digunakan untuk mengimplementasikan tahapan komputasi dalam metode *Magnetic Radial Inversion*. Beberapa pustaka yang dapat dimanfaatkan antara lain:

| Pustaka | Fungsi |
|---|---|
| NumPy | Operasi numerik, vektor, dan matriks |
| SciPy | Perhitungan ilmiah dan optimasi numerik |
| Matplotlib | Visualisasi data, anomali, dan hasil inversi |
| Pandas | Pengelolaan data pengamatan dalam bentuk tabel |
| SymPy | Pemeriksaan dan manipulasi persamaan matematis |

NumPy digunakan untuk menyusun parameter model dan melakukan operasi numerik. SciPy dapat membantu proses optimasi dan perhitungan numerik, sedangkan Matplotlib digunakan untuk menampilkan hasil pemodelan dalam bentuk grafik maupun visualisasi geometri.

Dalam implementasi algoritma Levenberg–Marquardt, pengaturan batas parameter perlu diperhatikan. Sebagai contoh, penggunaan `scipy.optimize.least_squares` dengan metode `lm` tidak mendukung batas parameter secara langsung. Oleh karena itu, penerapan batas geometri perlu disesuaikan dengan strategi transformasi parameter atau mekanisme pembaruan parameter yang digunakan.

#### **2.7.3 Tahapan Komputasi Program**

Secara umum, implementasi metode dalam Python dapat dibagi menjadi beberapa bagian utama:

1. **Persiapan data:** membaca dan mengelola data anomali magnetik serta koordinat titik pengamatan.
2. **Inisialisasi model:** menentukan jumlah prisma, jumlah titik sudut, parameter awal, dan batas parameter.
3. **Pembentukan geometri:** menghitung koordinat titik sudut setiap prisma berdasarkan nilai jari-jari dan posisi titik pusat.
4. **Forward modeling:** menghitung respons magnetik dari model geometri yang dibangun.
5. **Perhitungan fungsi objektif:** menghitung residual data dan kontribusi setiap kendala regularisasi.
6. **Optimasi parameter:** memperbarui parameter geometri menggunakan algoritma Levenberg–Marquardt.
7. **Pengujian kombinasi parameter:** mengulangi inversi untuk berbagai nilai percobaan $z_0$ dan $m_0$.
8. **Evaluasi hasil:** membandingkan fungsi objektif, residual, dan bentuk geometri hasil inversi.
9. **Visualisasi:** menampilkan perbandingan anomali pengamatan dan hasil pemodelan serta bentuk sumber tiga dimensi.

Kemampuan tersebut diperlukan agar proses inversi dapat dijalankan secara sistematis dan setiap tahapan perhitungan dapat dievaluasi.


### **2.8 Model Evaluation and Geological Interpretation**

#### **2.8.1 Evaluasi Hasil Pemodelan**

Evaluasi model dilakukan untuk mengetahui kemampuan hasil inversi dalam merepresentasikan data anomali magnetik pengamatan. Salah satu cara yang dapat digunakan adalah membandingkan kurva anomali hasil pengamatan dengan kurva anomali hasil pemodelan.

Selain membandingkan kedua kurva, residual juga dapat digunakan untuk mengetahui besarnya perbedaan antara data pengamatan dan hasil pemodelan.

Residual dinyatakan sebagai:

$$
e_i=d_i^{obs}-d_i^{cal}
$$

Untuk implementasi program, evaluasi tambahan dapat dilakukan menggunakan *Root Mean Square Error* (RMSE), yang dirumuskan sebagai:

$$
RMSE=
\sqrt{
\frac{1}{N}
\sum_{i=1}^{N}
\left(d_i^{obs}-d_i^{cal}\right)^2
}
$$

dengan:

- $RMSE$ = akar rata-rata kuadrat kesalahan;
- $d_i^{obs}$ = data pengamatan pada titik ke-$i$;
- $d_i^{cal}$ = data hasil pemodelan pada titik ke-$i$;
- $N$ = jumlah titik pengamatan.

Nilai RMSE yang lebih kecil menunjukkan bahwa hasil pemodelan memiliki perbedaan yang lebih kecil terhadap data pengamatan. Metrik ini dapat digunakan sebagai evaluasi tambahan dalam implementasi program, bukan sebagai pengganti fungsi objektif dan seluruh kriteria pemilihan model dalam paper acuan.

#### **2.8.2 Pemisahan Anomali Regional dan Residual**

Dalam penerapan metode pada data magnetik lapangan, pemisahan anomali regional dan residual dapat dilakukan untuk membantu mengidentifikasi respons magnetik yang berkaitan dengan sumber target.

Anomali regional umumnya menggambarkan variasi medan magnet dengan panjang gelombang relatif besar, sedangkan anomali residual menunjukkan variasi yang lebih lokal.

Pada penelitian Vital et al. (2021), pemisahan regional dan residual dilakukan menggunakan pendekatan polinomial orde pertama dengan metode *least squares*.

Secara umum, bidang regional polinomial orde pertama dapat dituliskan sebagai:

$$
T_{regional}(x,y)=a_0+a_1x+a_2y
$$

dengan:

- $T_{regional}$ = anomali regional;
- $a_0$ = konstanta;
- $a_1$ = koefisien arah koordinat $x$;
- $a_2$ = koefisien arah koordinat $y$.

Anomali residual kemudian dihitung menggunakan:

$$
T_{residual}(x,y)=T_{observed}(x,y)-T_{regional}(x,y)
$$

Pemisahan tersebut bertujuan mengurangi pengaruh variasi regional sehingga respons anomali yang berkaitan dengan sumber target dapat dianalisis lebih lanjut.

#### **2.8.3 Interpretasi Geometri Sumber Magnetik**

Hasil inversi berupa parameter geometri prisma dapat digunakan untuk membangun representasi tiga dimensi sumber magnetik bawah permukaan. Representasi tersebut memberikan informasi mengenai bentuk penampang horizontal, posisi sumber, kedalaman, dan ketebalan model.

Interpretasi geometri dilakukan dengan memperhatikan beberapa aspek berikut:

- **Bentuk penampang horizontal:** menunjukkan variasi ukuran dan bentuk sumber berdasarkan nilai jari-jari setiap titik sudut.
- **Posisi horizontal:** menggambarkan lokasi sumber berdasarkan koordinat titik pusat prisma.
- **Kedalaman sumber:** menunjukkan posisi bagian atas sumber terhadap permukaan pengamatan.
- **Ketebalan sumber:** menggambarkan dimensi vertikal model berdasarkan ketebalan prisma.
- **Kontinuitas geometri:** menunjukkan keteraturan hubungan bentuk dan posisi antarprisma.

Informasi tersebut dapat digunakan untuk memahami karakteristik geometri sumber magnetik dan hubungannya dengan kondisi geologi setempat.

#### **2.8.4 Hubungan Hasil Inversi dengan Kondisi Geologi**

Interpretasi geologi dilakukan dengan menghubungkan bentuk dan posisi sumber hasil inversi dengan informasi geologi yang tersedia, seperti struktur geologi, litologi, dan kondisi tektonik daerah penelitian.

Pada studi kasus Kompleks Alkalin-Karbonatit Anitápolis, Brasil, Vital et al. (2021) menerapkan metode *Magnetic Radial Inversion* pada data magnetik udara untuk memperkirakan geometri tiga dimensi sumber magnetik. Hasil pemodelan kemudian dibandingkan dengan informasi geologi daerah penelitian.

Interpretasi yang dihasilkan menunjukkan bahwa geometri sumber magnetik dapat memberikan informasi mengenai kemungkinan hubungan antara bentuk sumber dan struktur geologi setempat, termasuk pengaruh struktur berarah barat laut–tenggara (NW–SE).

Namun, hasil inversi magnetik tidak secara langsung menentukan jenis litologi atau komposisi batuan. Informasi geometri yang diperoleh perlu dikombinasikan dengan data geologi dan geofisika lainnya agar interpretasi bawah permukaan menjadi lebih kuat.

#### **2.8.5 Keterbatasan Metode**

Meskipun metode *Magnetic Radial Inversion* dapat digunakan untuk memperkirakan geometri sumber magnetik tiga dimensi, terdapat beberapa asumsi dan keterbatasan yang perlu diperhatikan.

Pertama, metode ini mengasumsikan bahwa arah magnetisasi total telah diketahui dan bernilai konstan. Apabila arah magnetisasi sebenarnya berbeda dari asumsi tersebut, hasil inversi dapat mengalami perubahan.

Kedua, representasi sumber menggunakan sekumpulan prisma dengan penampang poligonal. Oleh karena itu, ketelitian geometri yang dihasilkan dipengaruhi oleh jumlah prisma dan jumlah titik sudut yang digunakan.

Ketiga, proses inversi dipengaruhi oleh pemilihan parameter awal, batas parameter, dan bobot regularisasi. Pemilihan yang kurang tepat dapat menghasilkan model yang tidak stabil atau kurang sesuai dengan kondisi sumber sebenarnya.

Keempat, sifat inversi magnetik yang tidak unik menyebabkan beberapa model geometri berpotensi menghasilkan respons anomali yang relatif serupa. Oleh karena itu, hasil inversi perlu dievaluasi bersama informasi geologi pendukung.

Dengan mempertimbangkan asumsi dan keterbatasan tersebut, metode ini dapat digunakan sebagai pendekatan untuk memperkirakan geometri tiga dimensi sumber magnetik, bukan sebagai satu-satunya dasar untuk menentukan kondisi geologi bawah permukaan.

---

## **PAPER 3**
<div align="center">


</div>

# **PAPER — Monitoring Critically Saturated Conditions for Shallow Landslide Occurrence Using Electrical Resistivity Tomography**

> Dokumen ini memuat kompetensi konseptual, metodologis, geofisika, hidrologi, dan komputasi yang diperlukan untuk mengimplementasikan pendekatan Wicki dan Hauck (2022). Skills disusun sebagai daftar kemampuan yang harus dikuasai sebelum dan selama pengerjaan notebook. Dokumen ini bukan klaim bahwa seluruh kompetensi atau analisis telah selesai dilakukan.

## **1. Paper Acuan**

| Komponen | Keterangan |
|---|---|
| Judul | Monitoring critically saturated conditions for shallow landslide occurrence using electrical resistivity tomography |
| Penulis | Adrian Wicki dan Christian Hauck |
| Tahun | 2022 |
| Jurnal | *Vadose Zone Journal* |
| Volume | 21, artikel e20204 |
| DOI | https://doi.org/10.1002/vzj2.20204 |
| Metode utama | Automated Electrical Resistivity Tomography (ERT), inversi resistivitas, kalibrasi petrofisika menggunakan Archie’s law |
| Tujuan implementasi | Mengestimasi perubahan kelembapan/kejenuhan tanah dan menganalisis respons infiltrasi pada lereng |

## **2. Skills**

### **2.1 Electrical Resistivity and Geophysical Fundamentals**

#### **2.1.1 Konsep Dasar Resistivitas Listrik**

Metode resistivitas listrik memanfaatkan perbedaan kemampuan material bawah permukaan dalam menghantarkan arus listrik. Arus dialirkan melalui elektroda arus, sedangkan beda potensial diukur menggunakan elektroda potensial. Besarnya resistivitas dipengaruhi oleh porositas, kadar air, salinitas air pori, kandungan lempung, struktur pori, dan temperatur.

Hubungan dasar resistivitas semu adalah:

\[
\rho_a=K\frac{\Delta V}{I}
\]

dengan:
- \(\rho_a\) = resistivitas semu (Ω m);
- \(K\) = faktor geometri susunan elektroda (m);
- \(\Delta V\) = beda potensial (V);
- \(I\) = arus listrik (A).

Resistivitas semu bukan resistivitas sebenarnya pada satu titik. Nilai ini merupakan respons gabungan dari volume bawah permukaan yang dipengaruhi oleh konfigurasi elektroda. Karena itu, diperlukan proses inversi untuk memperoleh model distribusi resistivitas.

#### **2.1.2 Konfigurasi Elektroda**

Kompetensi yang diperlukan meliputi pemahaman susunan elektroda arus dan potensial, spasi elektroda, faktor geometri, kedalaman investigasi, sensitivitas, serta resolusi lateral dan vertikal.

Paper acuan menggunakan konfigurasi **Wenner–Schlumberger**, dengan 48 elektroda dan jarak antar elektroda 0,25 m pada masing-masing lintasan. Konfigurasi tersebut merupakan pilihan penelitian di Napf, bukan ketentuan universal untuk semua lokasi.

Hal yang harus dikuasai:
- membedakan elektroda current (A dan B) dan potential (M dan N);
- memahami pengaruh jarak elektroda terhadap kedalaman investigasi;
- membaca urutan datum dan konfigurasi akuisisi;
- memahami trade-off antara cakupan kedalaman dan resolusi;
- memeriksa kontak elektroda dan kualitas pengukuran.

#### **2.1.3 Apparent Resistivity dan True Resistivity**

Resistivitas semu diperoleh langsung dari pengukuran lapangan setelah memperhitungkan faktor geometri. Resistivitas hasil inversi merupakan model bawah permukaan yang diperkirakan mampu menjelaskan data pengukuran. Keduanya tidak boleh dianggap sebagai variabel yang sama.

Dalam implementasi, nama kolom, satuan, dan sumber setiap variabel harus dinyatakan jelas agar resistivitas semu tidak tertukar dengan resistivitas model inversi.

### **2.2 ERT Data Processing and Inversion**

#### **2.2.1 Data Quality Control**

Data ERT dapat mengandung kesalahan akibat tahanan kontak elektroda, gangguan kabel, noise listrik, perubahan kondisi permukaan, dan ketidakstabilan pengukuran. Karena itu, data perlu diperiksa sebelum inversi.

Kompetensi yang diperlukan:
- membaca file data ERT dan metadata akuisisi;
- memeriksa nilai kosong, nilai tidak fisik, dan duplikasi;
- memeriksa deviasi pengukuran berulang;
- mengidentifikasi outlier berdasarkan statistik dan konteks pengukuran;
- membuat catatan jumlah datum awal, datum valid, dan datum yang dihapus;
- menjaga agar proses filtering dapat diulang.

Paper menghapus pengukuran berulang dengan deviasi lebih dari 5%, nilai resistivitas semu ≤0 Ω m atau >1.000 Ω m, serta datum dengan deviasi relatif terhadap mean pada tingkat kedalaman yang sama lebih dari 0,8. Ambang tersebut harus dievaluasi kembali untuk dataset baru dan tidak otomatis diterapkan tanpa pemeriksaan.

#### **2.2.2 Electrical Resistivity Inversion**

Inversi ERT merupakan proses memperkirakan distribusi resistivitas bawah permukaan dari data resistivitas semu. Paper menggunakan RES2DINV dengan metode *smoothness-constrained least squares*.

Kompetensi yang harus dikuasai:
- memahami forward modelling dan inverse modelling;
- memahami regularisasi dan trade-off antara kecocokan data dan kehalusan model;
- membaca pseudosection data terukur dan hasil inversi;
- memahami pengaruh topografi;
- memeriksa RMS/RMSE dan perubahan error antariterasi;
- membandingkan hasil inversi antarwaktu;
- memahami bahwa model inversi bukan representasi unik dari kondisi bawah permukaan.

Ukuran sel, faktor damping, batas iterasi, dan kriteria penghentian harus dicatat. Paper menggunakan ukuran sel horizontal 0,125 m, maksimum lima iterasi, dan penghentian ketika perubahan persentase RMSE antariterasi kurang dari 5%.

#### **2.2.3 Time-Lapse ERT**

Time-lapse ERT adalah pengukuran berulang pada lintasan yang sama untuk memantau perubahan resistivitas terhadap waktu. Dalam kajian infiltrasi, perubahan resistivitas dapat digunakan untuk mengidentifikasi proses pembasahan dan pengeringan tanah.

Kompetensi yang diperlukan:
- menyelaraskan koordinat elektroda antarwaktu;
- menjaga konsistensi konfigurasi dan geometri pengukuran;
- mengelola timestamp dan interval pengukuran;
- membandingkan model resistivitas pada waktu berbeda;
- menghitung perubahan absolut dan relatif;
- membedakan perubahan hidrologi dari perubahan akibat temperatur atau kualitas data.

Paper mengukur lintasan secara harian dan meningkatkan frekuensi hingga setiap dua jam ketika hujan atau lelehan salju terjadi. Kedua lintasan paper diukur pada periode berbeda; implementasi baru harus mencatat jika desain pengukurannya juga tidak simultan.

### **2.3 Soil Physics and Hydrological Processes**

#### **2.3.1 Soil Moisture and Volumetric Water Content**

Volumetric water content (VWC) adalah perbandingan volume air terhadap volume total tanah:

\[
\theta_v=\frac{V_w}{V_t}
\]

dengan:
- \(\theta_v\) = volumetric water content;
- \(V_w\) = volume air;
- \(V_t\) = volume total tanah.

VWC berbeda dari derajat kejenuhan. VWC menggambarkan volume air per volume tanah, sedangkan derajat kejenuhan menggambarkan proporsi ruang pori yang terisi air.

#### **2.3.2 Porosity and Degree of Saturation**

Derajat kejenuhan dapat dinyatakan sebagai:

\[
S=\frac{V_w}{V_v}
\]

dengan \(V_v\) sebagai volume pori. Hubungan VWC, porositas, dan derajat kejenuhan adalah:

\[
\theta_v=\Phi S
\]

dengan \(\Phi\) sebagai porositas. Untuk tanah yang tidak mengalami perubahan volume besar, hubungan ini digunakan untuk menghubungkan VWC dan kejenuhan.

Kompetensi yang diperlukan:
- memahami porositas total dan porositas efektif;
- membedakan VWC, gravimetric water content, dan saturation;
- memahami pengaruh bulk density dan tekstur tanah;
- memeriksa nilai kejenuhan yang tidak masuk akal secara fisik;
- memahami variasi sifat tanah terhadap kedalaman.

#### **2.3.3 Infiltration and Wetting Front**

Infiltrasi adalah proses masuknya air dari permukaan ke dalam tanah. Pergerakan air dapat membentuk *wetting front* yang berkembang ke bawah dan menyamping. Laju serta kedalaman infiltrasi dipengaruhi intensitas hujan, kondisi kelembapan awal, tekstur, struktur tanah, kemiringan, vegetasi, dan lapisan pembatas.

Kompetensi yang diperlukan:
- mengolah data hujan dan waktu kejadian;
- mengenali respons pembasahan pada profil resistivitas;
- mengidentifikasi perubahan resistivitas dari permukaan ke kedalaman;
- membedakan infiltrasi dan pengeringan;
- menghubungkan perubahan resistivitas dengan sensor kelembapan dan tensiometer.

#### **2.3.4 Antecedent Saturation and Saturation Increase**

Dua parameter utama paper adalah:
- **Antecedent saturation:** derajat kejenuhan sebelum event infiltrasi.
- **Saturation increase:** kenaikan derajat kejenuhan selama event infiltrasi.

Secara operasional:

\[
S_{antecedent}=S(t_0)
\]

\[
\Delta S=S(t_{end})-S(t_0)
\]

Pemilihan \(t_0\) dan \(t_{end}\) harus konsisten dan didukung data hujan, ERT, serta sensor. Nilai tersebut dapat digunakan untuk membandingkan respons tanah pada kondisi awal yang berbeda.

### **2.4 Petrophysical Relationship and Archie’s Law**

#### **2.4.1 Hubungan Resistivitas dan Kejenuhan**

Archie’s law menghubungkan resistivitas bulk tanah/batuan dengan resistivitas fluida pori, porositas, dan derajat kejenuhan:

\[
\rho=\rho_w\Phi^{-m}S^{-n}
\]

Bentuk untuk kejenuhan:

\[
S=\left(\frac{\rho}{\rho_w\Phi^{-m}}\right)^{-1/n}
\]

dengan:
- \(\rho\) = resistivitas bulk atau resistivitas spesifik material sesuai definisi model;
- \(\rho_w\) = resistivitas air pori;
- \(\Phi\) = porositas;
- \(S\) = derajat kejenuhan;
- \(m,n\) = parameter empiris.

Archie’s law dikembangkan untuk material berpori yang konduksinya terutama melalui fluida pori. Kandungan lempung dapat menimbulkan konduksi permukaan sehingga hubungan sederhana tersebut dapat menyimpang.

#### **2.4.2 Parameter Calibration**

Parameter \(m\) dan \(n\) tidak boleh dipilih sembarang. Paper mengkalibrasi parameter tersebut menggunakan data VWC sensor sebagai pembanding, dengan 10.000 kombinasi acak. Rentang yang digunakan dalam studi Napf adalah \(m=1,3\)–3,0 dan \(n=0,1\)–4,0.

Kompetensi yang diperlukan:
- memahami makna parameter empiris;
- menentukan rentang pencarian yang dapat dipertanggungjawabkan;
- menyelaraskan data ERT dan sensor berdasarkan waktu serta kedalaman;
- menghitung prediksi VWC dari parameter kandidat;
- menghitung RMSE atau metrik objektif lain;
- menghindari overfitting dan kebocoran data validasi;
- menguji sensitivitas hasil terhadap parameter.

Nilai parameter hasil kalibrasi Napf tidak boleh langsung diterapkan pada lokasi lain tanpa pengujian.

#### **2.4.3 Pore Water Resistivity**

Resistivitas air pori dapat berubah menurut konduktivitas listrik fluida. Paper menggunakan pendekatan Hilhorst (2000) untuk memperkirakan resistivitas air pori dari pengukuran sensor. Kompetensi yang diperlukan adalah memahami electrical conductivity, dielectric permittivity, konversi satuan, serta asumsi sensor yang digunakan.

### **2.5 Temperature Correction and Environmental Effects**

Temperatur memengaruhi mobilitas ion dalam air pori sehingga dapat mengubah resistivitas terukur. Perubahan temperatur yang tidak dikoreksi dapat salah ditafsirkan sebagai perubahan kadar air.

Kompetensi yang diperlukan:
- membaca data temperatur tanah pada berbagai kedalaman;
- melakukan interpolasi atau estimasi temperatur untuk kedalaman yang tidak memiliki sensor;
- memahami koreksi resistivitas terhadap temperatur;
- memisahkan perubahan akibat temperatur dari perubahan akibat infiltrasi;
- mencatat sumber data dan asumsi koreksi.

Selain temperatur, faktor lain yang perlu dipertimbangkan adalah kandungan lempung, salinitas, perubahan kontak elektroda, vegetasi, dan heterogenitas tanah.

### **2.6 Statistical Analysis and Validation**

Analisis statistik diperlukan untuk menilai kesesuaian estimasi ERT terhadap sensor dan mengukur variasi spasial.

Kompetensi yang diperlukan:
- menghitung mean, median, standard deviation, RMSE, MAE, dan koefisien determinasi;
- membuat scatter plot ERT–sensor;
- mengevaluasi hasil per kedalaman, bukan hanya agregat;
- membandingkan antecedent saturation dan saturation increase;
- menyusun time series dan profil kedalaman;
- menghitung statistik untuk area fokus;
- mengidentifikasi outlier dan keterbatasan rentang data.

Koefisien determinasi tidak boleh digunakan sendirian. RMSE, bias, jumlah sampel, rentang nilai, dan distribusi residual juga perlu diperiksa.

### **2.7 Landslide Hydrology and Geotechnical Context**

Kejenuhan tanah berhubungan dengan tekanan air pori dan tegangan efektif. Pada kondisi tertentu, peningkatan tekanan air pori dapat mengurangi tegangan efektif dan kuat geser tanah. Namun, derajat kejenuhan saja bukan ukuran langsung faktor keamanan lereng.

Kompetensi yang diperlukan:
- memahami hubungan hujan, infiltrasi, tekanan air pori, dan longsor dangkal;
- memahami soil water potential dan tensiometer;
- membedakan kondisi hidrologi pemicu dari bukti kegagalan lereng;
- menginterpretasikan hasil ERT bersama kemiringan, geologi, tanah, dan data kejadian;
- menghindari klaim prediksi waktu longsor jika tidak ada model dan validasi yang memadai.

### **2.8 Computational Skills Required**

Implementasi dapat dilakukan menggunakan Python atau MATLAB. Jika menggunakan Python, pustaka yang relevan meliputi:

| Pustaka / perangkat | Fungsi |
|---|---|
| **NumPy** | Operasi array, perhitungan numerik, dan manipulasi matriks |
| **Pandas** | Membaca, membersihkan, menggabungkan, dan menyusun data tabular |
| **SciPy** | Optimasi, statistik, interpolasi, dan komputasi numerik |
| **Matplotlib** | Grafik time series, scatter plot, profil, dan visualisasi hasil |
| **Seaborn** | Visualisasi statistik tambahan, bila diperlukan |
| **xarray** | Pengelolaan data multidimensi dan data berbasis waktu/koordinat |
| **Rasterio / GeoPandas** | Pengelolaan data raster dan geospasial bila integrasi GIS diperlukan |
| **Jupyter Notebook** | Dokumentasi alur analisis, kode, tabel, grafik, dan interpretasi |
| **RES2DINV** | Inversi data ERT sebagaimana digunakan dalam paper; perangkat lunak eksternal |

Jika menggunakan MATLAB, kemampuan yang sepadan dapat diterapkan dengan `readtable`, `timetable`, `datetime`, `interp1`, `fminsearch`/`fmincon`, `corrcoef`, `rmse` atau perhitungan manual, serta fungsi plotting.

### **2.9 Reproducibility and Scientific Reporting**

Kompetensi akhir mencakup:
- menyimpan data mentah tanpa mengubah sumber aslinya;
- menyimpan data hasil filtering dan hasil inversi secara terpisah;
- mencatat parameter, versi perangkat lunak, dan tanggal pemrosesan;
- menetapkan random seed untuk kalibrasi berbasis sampling acak;
- membuat kode yang dapat dijalankan dari awal hingga akhir;
- membedakan angka dari paper dan angka implementasi;
- melaporkan keterbatasan, asumsi, dan ketidakpastian;
- menyimpan tabel dan gambar dengan nama file yang konsisten.

## **3. Core Competencies**

| Kelompok kompetensi | Hasil kemampuan yang diharapkan |
|---|---|
| Geofisika resistivitas | Memahami akuisisi, resistivitas semu, konfigurasi elektroda, dan inversi |
| Pemrosesan ERT | Melakukan QC, koreksi temperatur, inversi, dan time-lapse comparison |
| Fisika tanah | Memahami porositas, VWC, kejenuhan, infiltrasi, dan wetting front |
| Petrofisika | Mengimplementasikan dan mengkalibrasi Archie’s law |
| Hidrologi lereng | Menghubungkan respons tanah dengan hujan dan kondisi pemicu longsor |
| Statistik | Memvalidasi ERT dengan sensor dan mengevaluasi variasi spasial-temporal |
| Komputasi | Mengolah data, membuat visualisasi, dan menyimpan hasil yang reproducible |
| Penulisan ilmiah | Memisahkan hasil paper, hasil implementasi, dan interpretasi |

## **4. Expected Learning Outcomes**

Setelah seluruh kompetensi diterapkan, pengguna diharapkan mampu:

1. Menjelaskan prinsip pengukuran ERT dan interpretasi resistivitas bawah permukaan.
2. Menyiapkan data ERT untuk inversi dan memeriksa kualitas pengukuran.
3. Menghasilkan model resistivitas dari pengukuran berulang.
4. Mengoreksi pengaruh temperatur dan faktor lingkungan yang relevan.
5. Mengonversi resistivitas menjadi estimasi VWC atau kejenuhan menggunakan kalibrasi petrofisika.
6. Mengidentifikasi event infiltrasi dan menghitung antecedent saturation serta saturation increase.
7. Membandingkan estimasi ERT dengan sensor kelembapan/tensiometer.
8. Menyajikan distribusi kejenuhan secara spasial dan temporal.
9. Menilai ketidakpastian dan keterbatasan metode pada kondisi sangat jenuh.
10. Menyusun laporan ilmiah yang dapat ditelusuri dan diulang.

## **5. Scientific References**

- Archie, G. E. (1942). The electrical resistivity log as an aid in determining some reservoir characteristics. *Transactions of the AIME, 146*(1), 54–62. https://doi.org/10.2118/942054-G
- Hilhorst, M. A. (2000). A pore water conductivity sensor. *Soil Science Society of America Journal, 64*(6), 1922–1925. https://doi.org/10.2136/sssaj2000.6461922x
- Keller, G. V., & Frischknecht, F. C. (1966). *Electrical methods in geophysical prospecting*. Pergamon Press.
- Samouëlian, A., Cousin, I., Tabbagh, A., Bruand, A., & Richard, G. (2005). Electrical resistivity survey in soil science: A review. *Soil and Tillage Research, 83*(2), 173–193. https://doi.org/10.1016/j.still.2004.10.004
- Wicki, A., & Hauck, C. (2022). Monitoring critically saturated conditions for shallow landslide occurrence using electrical resistivity tomography. *Vadose Zone Journal, 21*, e20204. https://doi.org/10.1002/vzj2.20204


**Catatan:** Skills ini merupakan peta kompetensi untuk implementasi. Tidak semua tahap dapat dijalankan hanya dengan Python; inversi ERT memerlukan data akuisisi yang sesuai dan perangkat lunak/metode inversi yang tervalidasi. Jika data sensor pembanding tidak tersedia, kalibrasi Archie dan validasi kejenuhan harus dinyatakan sebagai keterbatasan.


---

## **PAPER 4**
<div align="center">


</div>

# PAPER — Local Earthquake Tomography of the Okmok Caldera

> Dokumen ini merangkum kompetensi yang dibutuhkan untuk memahami dan mengimplementasikan alur Kasatkina et al. (2022). Skills adalah daftar kemampuan target, bukan klaim bahwa seluruh proses inversi sudah dijalankan.

## 1. Paper Acuan

| Komponen | Keterangan |
|---|---|
| Judul | Multiple Magma Sources Beneath the Okmok Caldera as Inferred From Local Earthquake Tomography |
| Penulis | Kasatkina et al. |
| Tahun / jurnal | 2022, *Journal of Geophysical Research: Solid Earth* |
| DOI | https://doi.org/10.1029/2022JB024656 |
| Data dan kode | https://doi.org/10.5281/zenodo.6475984 |
| Metode | Local earthquake passive-source tomography |
| Perangkat utama paper | LOTOS (kode Fortran) |

## 2. Core Skills

### 2.1 Seismologi Dasar
- Memahami gelombang P dan S, waktu tiba, waktu asal, hiposenter, episenter, magnitudo, dan residual.
- Membedakan pick fase P dan S serta mengenali pick yang meragukan.
- Memahami hubungan kecepatan gelombang dengan elastisitas, densitas, komposisi, fluida, dan lelehan parsial.
- Memahami bahwa Vp/Vs merupakan parameter turunan dari dua model kecepatan.

### 2.2 Pengelolaan Katalog Gempa dan Pick Fase
- Membaca katalog gempa dan tabel waktu tiba.
- Menghubungkan event ID, stasiun, fase, waktu tiba, dan koordinat.
- Memeriksa missing value, duplikasi, format waktu, satuan, dan konsistensi ID.
- Menghitung jumlah pick per event.
- Menghitung jarak horizontal event–stasiun.
- Memeriksa residual waktu tiba dan menerapkan kriteria seleksi yang transparan.

Kriteria artikel Okmok yang perlu dapat direproduksi:
- minimal 8 pick per event;
- jarak horizontal ke stasiun terdekat <20 km;
- residual P <0,5 s;
- residual S <0,85 s.

### 2.3 Geometri Jaringan Seismik dan Ray Coverage
- Memetakan lokasi stasiun dan sebaran hiposenter.
- Memahami azimut, jarak, distribusi stasiun, dan cakupan lintasan sinar.
- Menilai area di dalam dan di luar jaringan stasiun.
- Memahami pengaruh geometri jaringan terhadap resolusi horizontal dan vertikal.
- Menyajikan peta lokasi stasiun, peta seismisitas, dan penampang kedalaman.

### 2.4 Travel-Time Modelling dan Ray Tracing
- Memahami waktu tempuh teoritis sebagai integral slowness sepanjang ray path.
- Memahami ray tracing straight-ray dan bending method.
- Memahami relokasi hiposenter ketika model kecepatan diperbarui.
- Memahami trade-off antara parameter lokasi sumber dan struktur kecepatan.
- Mengetahui bahwa waktu tiba terukur dan waktu tiba teoritis harus menggunakan definisi waktu dan satuan yang konsisten.

### 2.5 Tomographic Inversion
- Memahami forward problem dan inverse problem.
- Memahami parameterisasi node 3D.
- Memahami matriks sensitivitas/Jacobian dan residual.
- Memahami least squares, QR factorization, LSQR, damping, dan flattening.
- Memahami iterasi relokasi sumber dan pembaruan model.
- Memahami averaging dari beberapa orientasi grid.
- Mencatat parameter inversi dan perubahan residual pada setiap iterasi.

Paper menggunakan LOTOS; notebook Python tidak mengimplementasikan ulang solver LOTOS. Eksekusi reproduksi tomografi harus dilakukan dengan paket LOTOS yang disediakan penulis.

### 2.6 Kecepatan Gelombang dan Interpretasi Petrofisika
- Membaca model Vp dan Vs dalam km/s atau anomali persen.
- Memastikan apakah data berisi kecepatan absolut atau anomali relatif.
- Menghitung Vp/Vs hanya dari Vp dan Vs absolut yang kompatibel.
- Memahami interpretasi Vp relatif tinggi, Vs relatif rendah, dan Vp/Vs tinggi.
- Menghindari interpretasi satu parameter secara terpisah sebagai bukti pasti magma.

### 2.7 Synthetic Tests dan Resolusi
- Memahami checkerboard test.
- Menyusun anomali sintetis dengan amplitudo dan ukuran yang diketahui.
- Membandingkan model awal dan model hasil pemulihan.
- Menilai smearing, pelemahan amplitudo, dan area tanpa resolusi.
- Membedakan resolusi horizontal dan vertikal.
- Mengkomunikasikan batas interpretasi pada kedalaman dan area tepi model.

### 2.8 Statistical and Computational Skills
- Menggunakan Python: `pandas`, `numpy`, `matplotlib`, `scipy`, `pathlib`, `zipfile`.
- Menggunakan Jupyter Notebook untuk dokumentasi proses yang dapat diulang.
- Menghitung residual, statistik pick, distribusi kedalaman, dan ringkasan model.
- Membuat peta sebaran stasiun/event dan penampang Vp, Vs, Vp/Vs.
- Menyimpan tabel CSV dan gambar PNG.
- Menangani file LOTOS dan hasil ekspor dengan metadata serta satuan.

### 2.9 Scientific Interpretation and Reporting
- Memisahkan hasil yang dilaporkan artikel dari hasil olahan ulang.
- Mengaitkan anomali dengan lokasi kerucut dan riwayat erupsi.
- Melaporkan ketidakpastian, cakupan ray, dan batas resolusi.
- Tidak menyamakan anomali kecepatan dengan observasi langsung magma.
- Menyertakan sumber data, DOI, versi kode, dan parameter pemrosesan.

## 3. Expected Learning Outcomes

Setelah menyelesaikan implementasi, pengguna diharapkan mampu:
1. Menjelaskan dataset gempa lokal Okmok dan kriteria seleksi.
2. Membuat ringkasan katalog event, pick P/S, stasiun, dan hiposenter.
3. Memeriksa data waktu tiba dan residual.
4. Menjalankan workflow LOTOS sesuai README resmi dataset.
5. Memahami parameterisasi model dan inversi kecepatan 3D.
6. Menghitung serta memvisualisasikan Vp/Vs dari model absolut.
7. Mengevaluasi hasil checkerboard dan keterbatasan resolusi.
8. Menginterpretasikan konduit dan reservoir magma secara hati-hati.
9. Menyusun laporan yang dapat ditelusuri dari data hingga gambar.

## 4. Kompetensi dan Output

| Kompetensi | Output yang harus dikuasai |
|---|---|
| Katalog gempa | Tabel event bersih dan ringkasan jumlah pick |
| Seleksi fase | Daftar event lolos/tidak lolos kriteria |
| Jaringan stasiun | Peta stasiun dan sebaran hiposenter |
| Tomografi | Model Vp, Vs, dan residual |
| Rasio kecepatan | Grid Vp/Vs yang dihitung dari model absolut |
| Resolusi | Gambar checkerboard dan catatan interpretasi |
| Visualisasi | Peta, penampang horizontal/vertikal, grafik QC |
| Pelaporan | Notebook dan laporan hasil dengan sumber serta batasan |

## 5. Batasan Kompetensi

- Notebook pendamping tidak menggantikan LOTOS.
- Data keluaran harus diperiksa formatnya sebelum dibaca.
- Jika hanya tersedia model anomali persen, jangan menghitung rasio Vp/Vs seolah-olah anomali tersebut adalah kecepatan absolut.
- Jika tidak tersedia ray coverage atau hasil synthetic test, interpretasi struktur pada area tersebut harus diberi batasan.
- Klasifikasi anomali sebagai reservoir/konduit adalah interpretasi geofisika, bukan observasi langsung magma.

## 6. Referensi

Kasatkina, E., et al. (2022). *Multiple magma sources beneath the Okmok caldera as inferred from local earthquake tomography*. JGR: Solid Earth, 127, e2022JB024656. https://doi.org/10.1029/2022JB024656

Koulakov, I. (2009). LOTOS code for local earthquake tomographic inversion: Benchmarks for testing tomographic algorithms. *BSSA, 99*, 194–214. https://doi.org/10.1785/0120080013

---

## **PAPER 5**
<div align="center">


</div>

# **PAPER — Novel Techniques for In Situ Estimation of Shear-Wave Velocity and Damping Ratio through MASW Testing Part II: A Monte Carlo Algorithm for the Joint Inversion of Phase Velocity and Phase Attenuation**

## Tujuan
Menerapkan alur komputasi ilmiah untuk demonstrasi inversi gabungan data MASW sintetis, dengan mengacu pada Aimar et al. (2024).

## Kompetensi yang digunakan
1. Membaca dan merangkum paper ilmiah: mengidentifikasi tujuan, parameter, data, persamaan misfit, algoritma, dan batasan.
2. Python dasar: menggunakan NumPy untuk perhitungan numerik, Pandas untuk tabel, dan Matplotlib untuk visualisasi.
3. Pemodelan bawah permukaan berlapis: mendefinisikan ketebalan, \(V_S\), dan \(D_S\) tiap lapisan.
4. Pembuatan data sintetis: menghasilkan kurva target kecepatan fase dan atenuasi fase dari model referensi serta menambahkan noise.
5. Inversi Monte Carlo: mengambil sampel parameter dari rentang prior, menghitung respons model, dan memilih model dengan misfit gabungan terkecil.
6. Evaluasi hasil: membandingkan model referensi dan model hasil inversi serta menilai kurva prediksi terhadap data target.
7. Dokumentasi ilmiah: mencatat asumsi, parameter, seed acak, hasil, dan keterbatasan.

## Perangkat dan pustaka
- Python 3
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

## Batas kemampuan implementasi
Notebook ini memakai forward model pendekatan untuk pembelajaran. Implementasi tidak menyelesaikan persoalan eigen Rayleigh viskoelastik dan tidak menjalankan *smart sampling* fisika penuh seperti pada paper. Untuk reproduksi penuh diperlukan solver forward yang sesuai, data dispersi-atenuasi hasil pengukuran, serta parameterisasi dan prosedur penskalaan yang lebih lengkap.
