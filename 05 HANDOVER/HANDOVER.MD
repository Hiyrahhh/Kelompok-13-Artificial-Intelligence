<div align="center">

# **PAPER NOTE**

</div>

# **PAPER 1 — Linear Stress Inversion and Fault Instability Analysis**

> **Tanggal pemeriksaan:** 7 Desember 2026. **Status singkat:** implementasi komputasi ada dan berjalan sebagian, tetapi **belum terverifikasi penuh**. Terdapat cacat reproduktibilitas dan cacat desain yang terbukti (lihat §8). Notebook yang diperiksa adalah versi **sebelum revisi**; paper note merujuk versi revisi yang tidak ada pada berkas ini (§8.4).
>
> **Cara membaca dokumen ini**
> - `cell N` = indeks sel **berbasis 0** pada JSON notebook (`nb["cells"][N]`), bukan nomor tampilan Jupyter. `exec=k` = `execution_count` yang tersimpan di berkas.
> - Label status: **[V]** terverifikasi (dieksekusi, output tersimpan, dan direproduksi pada uji Run All salinan); **[V-cacat]** berjalan dan dapat direproduksi tetapi memiliki cacat desain yang terbukti; **[TR]** tidak dapat direproduksi dari atas ke bawah; **[TV]** belum diverifikasi; **[BI]** belum diimplementasikan.
> - Sumber notebook **tidak diubah**. Seluruh uji dilakukan pada salinan.


## **1. Project Objective**

Proyek ini menerapkan **inversi tensor tegasan linear** dan **analisis instabilitas bidang sesar** untuk mengidentifikasi **bidang sesar sebenarnya** dari pasangan dua bidang nodal pada mekanisme fokus gempa. Prosedurnya iteratif: tensor tegasan diestimasi dari bidang yang sedang terpilih, instabilitas kedua bidang nodal dihitung, bidang dengan instabilitas lebih tinggi dipilih, lalu inversi diulang sampai pilihan stabil atau batas iterasi tercapai.

**Hubungan dengan Chang (2024).** Acuan: Chang, C. (2024), *Identifying subsurface fault planes via a stress inversion of earthquake focal mechanisms*, *Geophysical Journal International* 236(2), 1106–1124, https://doi.org/10.1093/gji/ggad474. Implementasi ini adalah **implementasi dan adaptasi terbatas pada data sintetik buatan sendiri**. Ia **bukan reproduksi** eksperimen paper: tidak ada data lapangan (Central Crete, Lodève), tidak ada data Pohang, tidak ada sembilan kombinasi rezim tegasan × R, dan tekanan pori tidak dimodelkan. Beberapa visualisasi meniru fungsi ilmiah Figure 2, 3, 4, 6, dan 9 paper sebagai **adaptasi konseptual**, bukan replika.


## **2. Current Project State**

### **2.1 Berkas yang diperiksa (diidentifikasi berdasarkan isi)**

| Berkas (relative path) | Isi | Catatan |
|---|---|---|
| `./PAPER_1_1.ipynb` | Paper acuan, **Skills**, **Implementation Plan**, dan judul kosong "Report". 4 sel markdown, **tanpa sel kode**. | Byte-identik dengan `./PAPER_1.ipynb` (MD5 `914bdedcdad403b603e05c91c1a4a13b`). |
| `./REPORT_PAPER_1_LINEAR_STRESS_INVERSION_stereonet_berwarna_1.ipynb` | **Report**: implementasi, hasil, visualisasi, evaluasi. 77 sel (25 sel kode, 15 output PNG). | Byte-identik dengan berkas tanpa akhiran `_1` (MD5 `87b6889913be63245c062b7d989e86d2`). |
| `./paper-note-paper-1.md` | **Paper note** (catatan literatur Chang 2024, 14 bagian). Bagian 12 mengaitkan paper dengan implementasi. | Merujuk notebook **versi revisi** yang tidak sama dengan dua notebook di atas (§8.4). |

### **2.2 Status per kategori**

**Completed and verified [V]**
- Persiapan lingkungan dan parameter utama (cell 3).
- Uji konversi satu titik strike-dip-rake ↔ vektor (cell 6): `vectors_to_sdr(sdr_to_vectors(125,55,-35))` mengembalikan (125, 55, −35).
- Pemeriksaan dataset dasar (cell 9) dan inversi linear (cell 12), fungsi instabilitas (cell 6 dan 15), IR (cell 21), visualisasi H.1–H.6 (cell 25–40), H.7 (cell 43), H.8 tabel/bar (cell 48), H.10–H.11 (cell 56, 59 *hanya pada urutan eksekusi tersimpan*), serta tabel evaluasi I.1–I.2 (cell 62, 65). Output tersimpan identik dengan hasil uji Run All pada salinan untuk cell 6, 12, 18, 21, 28, 48, 62, 65, 74 (cell lain berupa gambar, tidak dibandingkan piksel demi piksel).

**Completed but with verified defect [V-cacat]** (berjalan, tetapi tidak sesuai plan atau terbukti bermasalah; rinci di §8.2)
- Pembangkitan data (bidang 1 selalu bidang sesar sebenarnya), inisialisasi iterasi, perhitungan akurasi, eksperimen Monte Carlo (H.9), dan eksperimen noise (I.3).

**Not reproducible [TR]**
- cell 50 (peta stereonet berwarna): `NameError` pada Run All karena `stereonet_score_field` tidak pernah didefinisikan.
- cell 53, 59, 68 (Monte Carlo, H.11, noise): output Run All **berbeda** dari output tersimpan karena cell 45 mendefinisikan ulang `sdr_to_vectors`.

**Not yet implemented [BI]** (ada di plan atau paper note, tidak ada di notebook): lihat §8.3.

**Not verified [TV]**
- Isi visual 15 gambar PNG (hanya keberadaan output yang dicek).
- Isi artikel Chang (2024) dan klaim paper note tentang paper (PDF artikel tidak ada pada berkas).
- Seluruh klaim hasil di paper note §12 (tidak ditemukan pada notebook yang diperiksa).
- Run All pada lingkungan pengguna (metadata notebook: kernel `nura`, Python 3.14.10).

**Blocked**
- Tidak ada blocker teknis yang menghentikan pekerjaan. Ada satu **ketidakpastian berkas**: versi notebook yang benar-benar menjadi acuan paper note (§8.4).


## **3. Completed and Verified Work**

Bukti memakai output yang **tersimpan di berkas** (`./REPORT_..._1.ipynb`). Tahapan mengikuti urutan 1–10 pada permintaan.

| # | Tahap | Bukti (cell, fungsi, output) | Status |
|---|---|---|---|
| 1 | Persiapan lingkungan dan parameter | cell 3 (exec=2). `SEED=42`, `N_EVENTS=45`, `MU=0.60`, `NOISE_DEG=5.0`, `MAX_ITER=30`, `ACTIVATION_I_MIN=0.72`. Output: "Jumlah data: 45 \| μ: 0.6 \| noise: 5.0 derajat", "R ground truth: 0.5714", eigenvalue [100, 60, 30]. Plan menyebut toleransi konvergensi ε dan `N_max`; ε tidak ada di kode. | [V] |
| 2 | Pembentukan data sintesis | cell 6 (exec=3), `generate_dataset`. Tabel `mechanisms` (strike/dip/rake dua bidang) dan `ground_truth` (kolom `true_*`) dibangkitkan terpisah. **Cacat:** `*_1` selalu bidang sesar sebenarnya, tidak ada kolom `true_fault` maupun `noise_level` (plan §2.2 menyebutnya). | [V-cacat] |
| 3 | Pemeriksaan dataset dan orientasi | cell 9 (exec=4). Tidak ada nilai kosong; rentang strike/dip/rake benar; ID unik (semua `True`); bentuk normal (45, 2, 3); rata-rata \|n·s\| = 4.24e-17. Plan §3 juga meminta cek tingkat noise dan konsistensi pasangan; tidak dilakukan. | [V] (parsial vs plan) |
| 4 | Konversi strike/dip/rake → vektor normal dan slip | `sdr_to_vectors`, `vectors_to_sdr` (cell 6); output "Uji SDR: (125.0…, 55.0…, −35.0)", dot product normal-slip 0.0. **Catatan:** cell 45 mendefinisikan ulang `sdr_to_vectors` dengan konvensi rake berbeda (§8.2-D2, D6). | [V] untuk cell 6; [TR] lintas-sel |
| 5 | Linear Stress Inversion | cell 12 (exec=5), `linear_stress_inversion`, `BASES` (5 tensor basis), `np.linalg.lstsq`. Output: eigenvalue [1.1997, 0.0275, −1.2272], R = 0.483, RMSE = 0.144088, rank = 5. Inversi awal memakai `plane_normals[:,0]`, yaitu bidang sesar sebenarnya. | [V-cacat] |
| 6 | Perhitungan fault instability | `instability`, `reduced_stress` (cell 6), `evaluate_planes` (cell 15, exec=6). Rata-rata I plane 1 = 0.8629, plane 2 = 0.7899. Rentang instabilitas sebenarnya data: 0.727–0.995 (cell 43). Nilai di-*clip* ke [0,1]; seri → plane 1 (`>=`). | [V] |
| 7 | Iterative Fault Plane Selection | cell 18 (exec=7), `iterative_selection`. Status **BELUM KONVERGEN**, 30 iterasi; iterasi 1 mengubah 19 bidang, iterasi 2–30 masing-masing mengubah 1 bidang dengan RMSE bergantian 0.26663/0.26212 dan R bergantian 0.26828/0.31566 (osilasi dua keadaan). Inisialisasi `selected = np.zeros` (bidang 1 = bidang benar). | [V-cacat] |
| 8 | Instability Ratio | cell 21 (exec=8). IR: median 1.1962, rata-rata 1.5340, min 1.0031, maks 11.4237; IR < 1.4 pada 34 dari 45 kejadian; 1 label berbeda dari set bidang inversi terakhir. | [V] |
| 9 | Visualisasi hasil | cell 25–60 (lihat §5). 15 output PNG tersimpan. | [V] sebagian; [TR] cell 50; cell 45, 53, 56, 59 bermasalah |
| 10 | Evaluasi dan pembahasan | cell 61–75. Ringkasan akhir (cell 74): akurasi 57.78%, median galat orientasi 8.74°, R sebenarnya 0.5714 vs inversi 0.3157, status konvergensi False. Interpretasi pada cell 63–71 dan 75 bersifat umum dan tidak menyebut angka hasil. | [V] output; [TV] kecukupan interpretasi |


## **4. Current Implementation Details**

Semua poin berikut diambil dari kode pada `./REPORT_..._1.ipynb`.

- **Dataset sintetik.** `generate_dataset` (cell 6): strike ~ U(0, 360), dip ~ U(20, 85), *rejection sampling* dengan syarat `I_true >= ACTIVATION_I_MIN` (0.72, variabel global yang dibaca dalam fungsi); batas percobaan `n_events*1000`. Noise Gaussian `rng.normal(0, noise)` pada strike, dip, rake bidang sesar (dip di-*clip* ke [1, 89]); noise ditambahkan **sebelum** bidang bantu dibentuk. `rng = np.random.default_rng(42)`; satu *generator* dipakai untuk data utama.
- **Ground truth.** `STRESS_TRUE = diag(30, 60, 100)` pada komponen (N, E, D); eigenvalue [100, 60, 30]; σ1 vertikal (Down); `R_TRUE = (σ1−σ2)/(σ1−σ3) = 0.5714`. `ground_truth` berisi `true_strike/dip/rake`, `true_instability`, `true_normal_{N,E,D}`. Tidak ada kolom indeks bidang benar.
- **Konvensi.** Koordinat NED; tegasan kompresif positif; normal bidang menunjuk ke atas (`n_D = −cos δ`). Pada cell 6, slip pembangkit data adalah `s = unit(shear)` (searah +τ) dan `sdr_to_vectors` memakai `s = cos λ·strike + sin λ·dip_v` (dip_v = arah down-dip). Cell 45 mendefinisikan ulang `sdr_to_vectors` dengan `s = cos λ·strike − sin λ·dip_v` (komentar: "rake positif up-dip").
- **Pasangan nodal plane.** `auxiliary_plane` = `vectors_to_sdr(s, n)` (normal dan slip bertukar). Kolom `*_1` = bidang sesar sebenarnya (ber-noise), `*_2` = bidang bantu.
- **Inversi.** Lima tensor basis deviatorik (`BASES`); untuk tiap kejadian blok `(I − nnᵀ) B n` ditumpuk; observasi = vektor slip satuan (`b = unit(s)`); `np.linalg.lstsq`. Eigen-dekomposisi `eigh`, diurutkan menurun; `R = (σ1−σ2)/(σ1−σ3)`.
- **Instabilitas.** Tensor direduksi (σ1 = +1, σ3 = −1), `I = (τ − μ(σn − 1)) / (μ + √(1+μ²))`, `I` di-*clip* ke [0, 1] (komentar kode: Chang 2024 Pers. 5, modifikasi Vavryčuk 2014).
- **Seleksi iteratif.** Mulai dari bidang 1 untuk semua kejadian; per iterasi: inversi → `argmax(I)` (seri jatuh ke indeks 0) → hitung perubahan; konvergen bila `changed == 0` (setara `F(k) = F(k−1)`). Setelah loop, inversi dilakukan ulang dari label akhir dan `I` dihitung ulang; cell 21 menghitung ulang `argmax` dari `I` tersebut. **Tidak ada deteksi siklus.**
- **IR.** `IR = I_fault / max(I_aux, 1e-10)`; acuan 1.4 hanya pembanding empiris.
- **Tiga kriteria** (cell 48, `select_by_method`): `misfit_angle` (sudut tak bertanda, `abs(unit(sh)@unit(slip))`, pilih terkecil), `instability` (pilih terbesar), `slip_tendency` (tegasan efektif `diag(a, (1−R)a+R, 1)` pada sumbu hasil inversi, `a = (√(μ²+1)+μ)²`, rasio τ/σn, pilih terbesar). Ketiganya dimulai dari bidang 1 (`chosen = np.zeros`).
- **Monte Carlo** (cell 53): `N_MC = 100`, seed `SEED+1000+rep`; tiap replikasi membangkitkan dataset baru lalu **satu lintasan** (tanpa iterasi) dengan tensor diestimasi dari **bidang 1** (`nn[:,0]`).
- **Uji noise** (cell 68): `[0, 2, 5, 8, 10, 15]` derajat; **satu dataset per tingkat** (seed `SEED + level + 100`); `iterative_selection` penuh; akurasi dihitung `sel == 0`.
- **Evaluasi tegasan** (cell 62): `principal_parameters`, `axis_angle`; eigenvalue dibandingkan pada skala tereduksi; galat orientasi per sumbu (bukan sudut Kagan).


## **5. Experiments and Visualizations**

Seluruh eksperimen memakai data sintetik. "Adaptasi" berarti meniru fungsi ilmiah gambar paper, **bukan** mereproduksi eksperimennya.

| Eksperimen / visual | Cell (exec) | Hasil tersimpan | Status dan catatan |
|---|---|---|---|
| H.1 Stereonet kutub dua nodal plane | 25 (9) | PNG | [V]. Mendefinisikan `equal_area_lower`. |
| H.2 Bidang sesar sebenarnya vs terpilih | 28 (10) | akurasi **57.78%**, median galat **8.74°** | [V-cacat]: akurasi = `selected == 0` memanfaatkan bidang 1 = bidang benar. |
| H.3 Orientasi tegasan utama | 31 (11) | PNG | [V]. |
| H.4 Instabilitas dua nodal plane | 34 (12) | PNG | [V]. |
| H.5 Perubahan selama iterasi | 37 (13) | PNG | [V]. Menampilkan osilasi dua keadaan. |
| H.6 Distribusi IR | 40 (14) | PNG | [V]. |
| H.7 Diagram Mohr (adaptasi Gbr. 2) | 43 (15) | rentang I sebenarnya 0.727–0.995 | [V]. Tekanan pori tidak dimodelkan. |
| H.7.1 Beachball + stereonet kutub | 45 (**32**) | 2 PNG | [TR]. **Dieksekusi terakhir (exec=32)**; mendefinisikan ulang `sdr_to_vectors`. |
| H.8 Tiga kriteria | 48 (17) | misfit-angle **97.778%** (2 iterasi, konvergen, R 0.480); instability **60.000%** (30 iterasi, tidak konvergen, R 0.316); slip-tendency **55.556%** (30 iterasi, tidak konvergen, R 0.263) | [V-cacat]. Akurasi instability di sini (60.000%) berbeda dari H.2 (57.78%) pada dataset yang sama (§8.2-D5). |
| H.7.2 Stereonet berwarna instability/slip-tendency (adaptasi Gbr. 3) | 50 (20) | 1 PNG | **[TR]**: `NameError: stereonet_score_field` pada Run All. |
| H.9 Monte Carlo 100 dataset (adaptasi Gbr. 4) | 53 (21) | instability rerata 58.56 (SD 7.00; 42.22–75.56); misfit-angle 90.76 (SD 3.79; 80.00–97.78); slip-tendency 53.91 (SD 7.17; 35.56–71.11) | [TR] dan [V-cacat]: berubah pada Run All (instability rerata 16.18) dan tensornya dari bidang 1. |
| H.10 Pembanding tiga kriteria (adaptasi terbatas Gbr. 6) | 56 (22) | PNG | [V-cacat]: label "benar" = `chosen == 0`. Data Crete/Lodève tidak tersedia; bukan replika Gbr. 6. |
| H.11 Instability vs slip-tendency (adaptasi Gbr. 9) | 59 (23) | instability lebih akurat pada 88.0% replikasi; sama pada 12.0% | [TR]: berubah pada Run All (55.0% dan 43.0%). |
| I.1 Tegasan utama dan R | 62 (25) | σ tereduksi sebenarnya (1, −0.14286, −1) vs inversi (0.88071, 0.24679, −1.12750); R 0.57143 vs 0.31566 (selisih 0.25577); galat orientasi σ1/σ2/σ3 = 4.807°, 4.754°, 0.71° | [V]. |
| I.2 Ringkasan | 65 (26) | lihat cell 74 | [V]. |
| I.3 Pengaruh noise | 68 (27), 70 (28) | akurasi 53.33 / 66.67 / 55.56 / 62.22 / 60.00 / 73.33 % untuk noise 0 / 2 / 5 / 8 / 10 / 15°; iterasi 30/3/3/30/3/2; konvergen F/T/T/F/T/T; R galat mutlak 0.3655 / 0.1104 / 0.1093 / 0.1028 / 0.1067 / 0.0185 | [TR] dan [V-cacat]: berubah pada Run All; satu dataset per tingkat; inisialisasi dari bidang benar. |


## **6. Important Methodological Decisions**

### **6.1 Keputusan yang harus dipertahankan**

1. Data implementasi adalah **data sintesis**, bukan mekanisme fokus gempa observasi.
2. Parameter **ground truth tetap terpisah** dari masukan inversi dan pemilihan bidang (`mechanisms` vs `ground_truth`); ground truth hanya untuk pembangkitan data dan evaluasi pasca-hoc.
3. Koordinat **NED**.
4. Tegasan **kompresif bernilai positif**.
5. Tensor tegasan **seragam** untuk seluruh kejadian dalam satu eksperimen (satu `STRESS_TRUE`).
6. Pemilihan bidang nodal berdasarkan **kriteria yang sedang diuji** (misfit-angle, instability, slip-tendency).
7. Status **konvergen** hanya bila kriteria konvergensi terpenuhi (`changed == 0`); mencapai `MAX_ITER` tidak boleh dilaporkan konvergen (kode cell 18 sudah mematuhi ini).
8. **IR ≈ 1,4 bukan ambang universal** (hanya pembanding empiris dari Chang 2024).
9. Eksperimen sintetis **tidak boleh diklaim sebagai validasi dengan data lapangan**; hasil notebook tidak boleh dicampur dengan angka paper.
10. Tidak ada klaim reproduksi Gbr. 6 (Central Crete, Lodève), Gbr. 12–13, dan Pohang: datanya tidak tersedia.

### **6.2 Keputusan implisit di kode yang perlu ditinjau (jangan dipertahankan begitu saja)**

- `ACTIVATION_I_MIN = 0.72` sebagai ambang aktivasi bidang sesar sintetik. Pengaruhnya besar (lihat §8.5-D4); belum ada catatan alasan pemilihannya.
- `I` di-*clip* ke [0, 1] dan seri jatuh ke bidang 1 (`>=` pada cell 15; `argmax` pada cell 18).
- Tanda slip: `s = +unit(shear)` pada pembangkit data (§8.2-D6).
- Monte Carlo sebagai diagnostik satu lintasan dari tensor yang diestimasi dari bidang 1.
- Penyebut IR `1e-10`.


## **7. Relevant Files and Code Components**

| Berkas | Fungsi | Bagian/cell penting | Fungsi atau variabel utama | Keterangan penggunaan |
|---|---|---|---|---|
| `./PAPER_1_1.ipynb` | Paper acuan, Skills, Implementation Plan | cell 0 (acuan + Skills, ada lampiran `image.png`), cell 1 (Plan, §1–10), cell 3 (judul "Report" kosong) | — | Skills berupa **daftar kompetensi** (6 kelompok), bukan paket `SKILL.md`. Plan **tidak** memuat scope/non-goals, milestone, acceptance criteria, risk, decision log. Gunakan sebagai spesifikasi; bandingkan dengan §8.3. |
| `./REPORT_PAPER_1_LINEAR_STRESS_INVERSION_stereonet_berwarna_1.ipynb` | Implementasi dan hasil | cell 3 (setup), 6 (data), 9 (cek), 12 (inversi), 15 (instabilitas), 18 (iterasi), 21 (IR), 25–60 (visualisasi), 62–75 (evaluasi) | `SEED`, `N_EVENTS`, `MU`, `NOISE_DEG`, `MAX_ITER`, `ACTIVATION_I_MIN`, `STRESS_TRUE`, `R_TRUE`, `generate_dataset`, `sdr_to_vectors`, `vectors_to_sdr`, `linear_stress_inversion`, `evaluate_planes`, `iterative_selection`, `select_by_method`, `principal_parameters`, `mechanisms`, `ground_truth`, `plane_normals`, `plane_slips`, `result`, `method_results`, `mc_df`, `noise_df` | Sumber seluruh hasil. **Jangan dijalankan ulang tanpa memperbaiki §8.2 terlebih dulu**, atau hasil cell 53/59/68 berubah. |
| `./paper-note-paper-1.md` | Catatan literatur Chang (2024) | §4 (teori), §5–8 (metode), §9–10 (desain dan hasil paper), §12 (hubungan dengan implementasi) | — | Isi §1–11 dan §13–14 berasal dari artikel (belum diverifikasi terhadap PDF; §1.1 menyatakan PDF tidak tersedia). **§12 dan butir implementasi di §11.3 tidak cocok dengan notebook di atas** (§8.4). |
| `./codex.pdf` | Acuan format skill/plan/report | — | — | Di luar cakupan handover ini. |


## **8. Blockers and Unverified Items**

### **8.1 Blocker**
Tidak ada blocker teknis. Tidak ada cell yang menyimpan output `error` (semua 25 sel kode memiliki `exec` tersimpan tanpa error). Error baru muncul saat **Run All** (D1).

### **8.2 Cacat terbukti**

| ID | Temuan | Bukti dan cara verifikasi |
|---|---|---|
| **D1** | `stereonet_score_field` dipakai di cell 50 tetapi **tidak didefinisikan di notebook mana pun**. Cell 50 hanya berjalan karena sisa variabel kernel; "Restart & Run All" menghasilkan `NameError`. | Pencarian teks: tidak ada `def stereonet_score_field`. Run All pada salinan: tepat satu cell berstatus error (cell 50). Nomor eksekusi yang melompat (16, 18, 19, 24, 30, 31 hilang) sejalan dengan sel yang dihapus/ditimpa (inferensi). |
| **D2** | Cell 45 (H.7.1) **mendefinisikan ulang `sdr_to_vectors`** dengan konvensi rake berbeda. Pada urutan atas-ke-bawah, cell 45 berjalan sebelum cell 53 dan 68. | Run All pada salinan: output cell 53, 59, 68 **berbeda** dari tersimpan (mis. instability rerata Monte Carlo 16.18 vs 58.56; akurasi noise 84.44/42.22/24.44 … vs 53.33/66.67/55.56 …). **Konfirmasi sebab:** pada salinan lain, blok definisi ulang dibuang dari cell 45; output cell 53, 59, 68 menjadi **identik** dengan yang tersimpan. Artinya output tersimpan konsisten, tetapi hanya dapat direproduksi bila cell 45 tidak dijalankan sebelumnya (cell 45 tersimpan dengan exec=32, terakhir). |
| **D3** | **Bidang 1 selalu bidang sesar sebenarnya**, dan dipakai sebagai inisialisasi/evaluasi. Plan §5.1 menyatakan pemilihan awal **acak dengan seed**. | Kode: `generate_dataset` menaruh bidang sesar ber-noise di `*_1` dan bidang bantu di `*_2`; cell 12 `initial = linear_stress_inversion(plane_normals[:,0], …)`; cell 18 dan 48 `selected/chosen = np.zeros`; akurasi `== 0` pada cell 28, 48, 53, 56, 68; Monte Carlo cell 53 mengestimasi tensor dari `nn[:,0]`. Dampak: iterasi dimulai dari himpunan bidang yang benar; akurasi "benar" setara dengan "tetap di bidang 1". |
| **D4** | Iterasi utama **tidak konvergen** dan berosilasi antara dua keadaan; kode hanya berhenti di `MAX_ITER`. | Output cell 18: iterasi 2–30 masing-masing `changed_planes = 1`, RMSE bergantian 0.26663/0.26212. Tidak ada deteksi siklus. Pelaporan "BELUM KONVERGEN" sudah jujur. |
| **D5** | Dua implementasi iterasi instability memberi akurasi berbeda pada dataset yang sama: **57.78%** (cell 28/65, `iterative_selection` + `argmax` ulang) vs **60.000%** (cell 48, `select_by_method`). | Output cell 28/65 vs cell 48. Penyebab (inferensi dari kode): pelabelan akhir berbeda (re-inversi dan `argmax` ulang pada cell 18/21 vs label `chosen` pada cell 48). Perlu satu fungsi iterasi saja. |
| **D6** | **Dua konvensi slip/rake dalam satu notebook** (cell 6 vs cell 45). Pada konvensi cell 6, slip pembangkit data = +τ. | Uji independen (di luar notebook, memakai fungsi kedua cell): konversi `vectors_to_sdr` (cell 6) lalu `sdr_to_vectors` cell 45 pada 500 bidang acak menghasilkan galat arah slip **median 145.6°** (maks 179.9°); dengan fungsi cell 6 galat 0.00°. Uji fisik pada contoh sesar normal (strike 125°, dip 55°, σ1 vertikal): dengan konvensi cell 6 sumbu-P double-couple hampir horizontal (komponen vertikal 0.131); dengan konvensi Aki–Richards (slip hanging wall = −τ) sumbu-P hampir vertikal (0.942), sesuai σ1 vertikal. Paper note §4.3 dan §12 menyatakan konvensi akhir −τ. |
| **D7** | Interpretasi cell 63–71 dan pembahasan akhir cell 75 bersifat umum; angka hasil (57.78%, tidak konvergen, ΔR = 0.25577, misfit-angle 97.778%) tidak dibahas. | Teks cell 69 ("Pola aktual perlu dibaca dari hasil numerik") dan cell 75. |

### **8.3 Perbedaan Implementation Plan vs implementasi aktual**

| Plan (`./PAPER_1_1.ipynb`) | Implementasi aktual | Status |
|---|---|---|
| §5.1 pilihan nodal plane awal **acak** dengan seed | Selalu bidang 1 (= bidang benar) | [V-cacat] |
| §2.2 kolom `true_fault`, `noise_level` | Tidak ada pada `mechanisms` maupun `ground_truth` | [BI] |
| §2.3 toleransi konvergensi ε | Tidak ada; kriteria `changed == 0` | Sesuai rumus §7 (`F(k)=F(k−1)`), ε tidak dipakai |
| §6.1 pasangan I yang sama/berdekatan **dicatat** | Tidak dicatat; seri → bidang 1 | [BI] |
| §9.1 uji dasar **tanpa noise** dengan jumlah iterasi hingga konvergen | Noise 0° hanya sebagai satu baris pada uji noise (30 iterasi, tidak konvergen, akurasi 53.33%) | Parsial |
| §9.2 dampak noise pada orientasi tegasan utama, R, distribusi I/IR, iterasi | Tabel noise memuat akurasi, galat bidang, R, iterasi, konvergensi; **tidak** ada galat orientasi σ per noise dan distribusi IR per noise | Parsial |
| §3 pemeriksaan tingkat noise dan konsistensi pasangan nodal | Hanya rentang, NaN, ID unik, ortogonalitas | Parsial |
| §10 keluaran "Parameter ground truth" sebagai tabel | Tensor ditampilkan (cell 3); tabel `ground_truth` tidak ditampilkan | Parsial |
| §10 "Akurasi pemilihan bidang" sebagai grafik | Histogram galat (cell 28) dan bar tiga metode (cell 48) | Sesuai |
| Skills: daftar kompetensi | Tidak ada paket `SKILL.md` | [BI] bila tugas mensyaratkan skill format buku |
| Plan: scope/non-goals, milestone, acceptance criteria, risk, decision log, struktur berkas | Tidak ada (pencarian kata kunci pada kedua sel Plan) | [BI] |
| Plan menyebut data disimpan CSV (Pandas) | Tidak ada `to_csv`; tidak ada tabel/figure/run record tersimpan ke disk | [BI] |
| Plan tidak membahas Monte Carlo, misfit-angle/slip-tendency sebagai eksperimen | Ada di report (H.8–H.11) sebagai tambahan | Tambahan, sah selama diberi label |

### **8.4 Ketidaksesuaian paper note terhadap notebook yang diperiksa**

`./paper-note-paper-1.md` §1.1 menyatakan membaca dan **mengeksekusi** notebook "versi revisi 6–7 Des 2026". Dua notebook yang diunggah **bukan** versi itu (byte-identik dengan unggahan sebelumnya). Klaim berikut **tidak ditemukan** pada notebook aktual:

| Klaim paper note (§12 dan §11.3) | Notebook aktual |
|---|---|
| Satu konvensi fungsi, inisialisasi acak, `true_fault` di berkas terpisah | Dua konvensi, inisialisasi bidang 1, tanpa `true_fault` |
| `I_min` utama **0,85**, disapu 0,72–0,90 | Hanya 0.72 |
| Sistem `(I − nnᵀ)σn = −s`; tanpa *clip*; seri mempertahankan pilihan sebelumnya | `b = +s`; *clip* [0,1]; seri → bidang 1 |
| Misfit-angle bertanda; penyebut IR minimal 0,01 | Sudut tak bertanda (`abs`); penyebut 1e-10 |
| Status `KONVERGEN` / `SIKLUS (periode p)` / `BELUM KONVERGEN`; *multi-start* 20 inisialisasi | Hanya KONVERGEN/BELUM KONVERGEN; tanpa *multi-start* |
| Monte Carlo 100 dataset dengan iterasi penuh | Satu lintasan dari tensor bidang 1 |
| Sapuan noise 20 replikasi, sapuan N 15–180, sapuan `I_min`, batas atas *oracle* | Satu dataset per noise; tanpa sapuan N, `I_min`, atau *oracle* |
| Akurasi 88,9% (dataset utama), 85,0% (rerata 100 dataset), IR ≥ 1,4 benar 99,4% dan IR < 1,4 benar 75,2% | 57.78%, 58.56% (Monte Carlo tersimpan); akurasi per kelompok IR tidak dihitung |
| §11.3: misfit-angle dapat konvergen ke solusi dengan σ1 dan σ2 tertukar | Tidak ada pemeriksaan ini; hanya R 0.480 untuk misfit-angle (cell 48) |

Satu klaim paper note **konsisten** dengan diagnostik independen di §8.5: pada `I_min = 0.72` akurasi instability sekitar 60% dan setara batas atas *oracle*.

### **8.6 Keterbatasan data dan eksperimen**
Data sintetik tunggal rezim (sesar normal, `diag(30,60,100)`, R = 0.571); tidak ada variasi rezim atau R; tekanan pori tidak dimodelkan; noise Gaussian (paper memakai noise seragam, sehingga η tidak setara); tensor seragam; tidak ada data lapangan atau Pohang; galat tegasan dinilai per sumbu, bukan sudut Kagan 3D.


## **9. Exact Next Actions**

Urutan mengutamakan pekerjaan yang belum selesai. Tahap yang sudah **[V]** (setup, inversi, rumus instabilitas, IR, H.1–H.6) tidak perlu dibangun ulang; cukup dijalankan ulang setelah perbaikan untuk memastikan hasilnya sama.

| # | Berkas / bagian | Tindakan | Output yang diharapkan | Cara memeriksa keberhasilan |
|---|---|---|---|---|
| 0 | Semua berkas; `./paper-note-paper-1.md` §1.1, §12 | Tentukan versi notebook yang kanonik. Jika versi revisi yang dirujuk paper note ada di tempat lain, ambil dan jalankan uji Run All; jika tidak ada, lanjutkan langkah 1–9 pada notebook ini dan koreksi paper note di langkah 10. | Satu pasang notebook kanonik dengan hash tercatat | Cari `true_fault`, `ACTIVATION_I_MIN`, dan status `SIKLUS` pada notebook; cocokkan dengan §8.4 |
| 1 | Report cell 45 dan 50 | Hapus definisi ulang `sdr_to_vectors` pada cell 45; definisikan `stereonet_score_field(stress, method)` (grid equal-area belahan bawah; instability memakai tensor tereduksi, slip-tendency memakai tensor efektif) sebelum cell 50. | Notebook berjalan tanpa error | *Restart & Run All*: nol cell error; output cell 53, 59, 68 tidak lagi bergantung pada urutan eksekusi |
| 2 | Report cell 6, 9, 12, 18, 21, 45, 48, 53, 68 | Tetapkan **satu** konvensi (rekomendasi: Aki–Richards; slip hanging wall `s = −τ̂`; arah geser untuk inversi `d = −s`) dan terapkan pada pembangkit data, inversi, misfit-angle, dan beachball. Tambahkan uji: *round-trip* (toleransi ≥ 1e-4°), kesesuaian arah geser prediksi dengan `−s`, ortogonalitas n·s. | Satu `sdr_to_vectors`/`vectors_to_sdr`; uji lulus | Uji round-trip lulus; beachball sesar normal dengan σ1 vertikal tampak dilatasi di pusat; keputusan dicatat di decision log |
| 3 | Report cell 6, 9 | Acak urutan nodal plane per kejadian; simpan `true_fault` (1/2), `true_fault_index`, dan `noise_level` sesuai plan §2.2; `true_fault` hanya di tabel `ground_truth`. | `mechanisms` tanpa kolom `true_*`; `ground_truth` memuat indeks bidang benar | Proporsi `true_fault = 1` mendekati 0.5; uji "tabel masukan bersih" lulus |
| 4 | Report cell 12, 18, 48 | Inisialisasi **acak berseed** (generator terpisah dari generator data) sesuai plan §5.1; ganti akurasi `== 0` dengan `== fault_idx`. | Hasil tidak lagi tergantung posisi kolom | Proporsi kecocokan inisialisasi vs bidang benar ≈ 0.5 |
| 5 | Report cell 18 dan 48 | Satukan menjadi **satu** fungsi iterasi untuk ketiga kriteria; tambahkan deteksi siklus dan status KONVERGEN / SIKLUS (periode p) / BELUM KONVERGEN; catat seri antar-bidang (plan §6.1). | Akurasi instability identik di H.2 dan H.8 | Selisih 57.78% vs 60.000% (D5) hilang; status sesuai riwayat `changed_planes` |
| 6 | Report cell 53 | Ganti Monte Carlo satu lintasan dengan algoritma iteratif penuh dari inisialisasi acak (tiap replikasi dataset baru). | `mc_df` dengan akurasi dan status per replikasi | Tabel status silang (konvergen/siklus) tersedia; hasil dibandingkan dengan batas atas D-a |
| 7 | Report cell 68, 70 | Uji noise dengan beberapa replikasi per tingkat (rerata ± SD); tambahkan galat orientasi σ dan distribusi IR per noise sesuai plan §9.2; tambahkan uji dasar tanpa noise sesuai §9.1. | Tabel noise stabil, tidak lagi non-monoton akibat satu dataset | Hasil ulang dengan seed yang sama identik |
| 8 | Report (sel baru di Bagian I) | Hitung batas atas *oracle* dan sapuan `ACTIVATION_I_MIN`; **tetapkan nilai skenario utama dan alasannya sebelum membaca hasil sapuan**, lalu catat di decision log. | Tabel batas atas dan sapuan | Skenario utama diberi label; hasil sapuan tidak dipakai untuk memilih ambang yang "terbaik" |
| 9 | Report cell 63–75 | Tulis ulang interpretasi dan pembahasan akhir dengan **angka dari output** (status iterasi, akurasi vs 50% dan vs batas atas, ΔR, bias inversi linear), tanpa klaim melebihi bukti. | Pembahasan memuat temuan, keterbatasan, dan batas klaim | Setiap angka pada teks dapat ditelusuri ke output cell |
| 10 | Plan (`./PAPER_1_1.ipynb`), `./paper-note-paper-1.md` | Lengkapi Plan: scope/non-goals, struktur berkas, milestone/dependensi, acceptance criteria, risk, decision log, status; tambahkan paket `SKILL.md` bila tugas mensyaratkan skill versi buku. Selaraskan paper note §1.1, §11.3, §12 dengan notebook akhir. | Plan dan paper note konsisten dengan implementasi | Tabel §8.3 dan §8.4 tidak lagi memuat perbedaan |
| 11 | Report (sel baru di akhir) | Simpan tabel CSV, figure, dan run record (versi pustaka, seed, parameter, hash artefak). | Folder artefak dan `run_record` | File ada; hash tercatat; *Restart & Run All* menghasilkan artefak yang sama |


## **10. Acceptance Criteria**

Pekerjaan lanjutan dianggap berhasil bila **semua** butir berikut terpenuhi:

1. *Restart & Run All* pada notebook Report selesai **tanpa error** dan tanpa sel yang bergantung pada variabel dari sel yang dihapus (D1).
2. Output setiap sel **tidak bergantung pada urutan eksekusi**: `execution_count` berurutan dan output cell 53, 59, 68 sama pada dua kali Run All dengan seed yang sama (D2).
3. Hanya **satu** definisi `sdr_to_vectors`/`vectors_to_sdr`, dengan uji konvensi lulus (round-trip, arah geser = −slip, n·s = 0).
4. Tabel masukan tidak memuat kolom `true_*`; urutan bidang acak; inisialisasi acak berseed; kecocokan inisialisasi dengan bidang benar ≈ 0.5 (D3).
5. Hasil inversi dapat **dievaluasi terhadap ground truth**: akurasi bidang (dibandingkan dengan 50% dan dengan batas atas *oracle*), galat orientasi tiap sumbu, dan selisih R.
6. **Status konvergensi dicatat dengan benar**: KONVERGEN hanya bila `changed == 0`; siklus dan batas iterasi dilaporkan terpisah; riwayat konsisten dengan status.
7. Satu implementasi iterasi menghasilkan **angka yang sama** pada semua bagian (H.2, H.8, I.2) (D5).
8. Monte Carlo dan uji noise memakai algoritma yang sama dengan eksperimen utama, dengan replikasi dan simpangan baku dilaporkan.
9. Seluruh visualisasi dibuat dari variabel hasil komputasi; stereonet berwarna dapat dibuat dari awal tanpa variabel sisa.
10. Interpretasi tidak melebihi bukti: setiap angka pada teks dapat ditelusuri ke output; tidak ada klaim validasi lapangan; hasil tidak dicampur dengan angka paper; IR 1,4 tidak diperlakukan sebagai ambang universal.
11. Plan dan paper note konsisten dengan implementasi (§8.3 dan §8.4 kosong dari perbedaan yang belum dijelaskan).
12. Artefak (tabel, figure, run record dengan hash) tersimpan dan dapat dibuat ulang.


## **11. Preserve**

Jangan ubah tanpa alasan tertulis dan pemeriksaan ulang:

- **Konvensi:** koordinat NED; tegasan kompresif positif; σ1 ≥ σ2 ≥ σ3; reduksi tensor σ1 = +1, σ3 = −1. *Satu-satunya perubahan konvensi yang direncanakan* adalah penyatuan konvensi slip/rake (langkah 2); catat sebagai keputusan eksplisit.
- **Parameter eksperimen utama:** `SEED = 42`, `N_EVENTS = 45`, `MU = 0.60`, `NOISE_DEG = 5.0`, `MAX_ITER = 30`, `STRESS_TRUE = diag(30, 60, 100)`, `R_TRUE = 0.5714`. `ACTIVATION_I_MIN = 0.72` hanya boleh diubah dengan catatan alasan (§6.2, §8.5-D-c).
- **Rumus:** instabilitas Chang (2024) Pers. 5; tegasan efektif slip-tendency `diag(a, (1−R)a+R, 1)` dengan `a = (√(μ²+1)+μ)²`; IR = I_fault / I_aux.
- **Fungsi inversi:** `linear_stress_inversion` (lima basis tensor, `lstsq`, eigen-dekomposisi urut menurun) dan `principal_parameters`/`axis_angle`.
- **Kriteria konvergensi:** `changed == 0` (`F(k) = F(k−1)`); jangan menyatakan konvergen dari batas iterasi.
- **Variabel ground truth:** `STRESS_TRUE`, `ground_truth` (`true_*`), tetap terpisah dari masukan inversi dan hanya dipakai untuk pembangkitan dan evaluasi.
- **Hasil yang sudah terverifikasi** sebagai pembanding setelah perbaikan (bukan sebagai hasil akhir): hasil inversi awal (R 0.483, RMSE 0.144088, rank 5), statistik IR cell 21, hasil I.1 (cell 62), dan angka cell 74. Setelah D3/D5 diperbaiki, angka bergantung inisialisasi dapat berubah; catat selisihnya.
- **Batas klaim:** label "adaptasi" pada H.7, H.7.2, H.9–H.11; tidak ada klaim reproduksi Gbr. 6, Gbr. 12–13, atau Pohang.


## **12. Handover Status**

- **Tanggal pemeriksaan:** 7 Desember 2026.
- **Status proyek:** implementasi dasar tersedia dan menghasilkan output tersimpan tanpa error eksplisit; **belum lulus verifikasi reproduktibilitas** (1 cell error dan 3 cell berubah pada Run All) dan memiliki cacat desain (bidang 1 = bidang benar, dua konvensi, dua implementasi iterasi). Hasil numerik yang tersimpan belum boleh dipakai sebagai kesimpulan.
- **Tahapan 1–10:** semua tahapan ada dan dieksekusi; tahapan 2, 5, 7, 9, 10 bercacat atau tidak dapat direproduksi sebagian (§3).
- **Pekerjaan utama yang perlu dilanjutkan:** (1) perbaiki D1–D2 dan satukan konvensi (D6); (2) hilangkan kebocoran bidang 1 (D3) dan satukan iterasi (D4–D5); (3) ulangi Monte Carlo dan uji noise dengan replikasi; (4) tambahkan batas atas *oracle* dan sapuan `ACTIVATION_I_MIN` dengan keputusan yang dicatat; (5) tulis ulang interpretasi berdasarkan angka output; (6) lengkapi Plan dan selaraskan paper note; (7) simpan artefak dan run record.
- **Informasi yang belum dapat dipastikan:** versi notebook kanonik (§8.4); isi visual gambar; kecocokan paper note dengan artikel; hasil Run All pada lingkungan pengguna.

---

# PAPER 2 — Magnetic Radial Inversion

Tanggal pemeriksaan: 2026-12-07. Seluruh isi di bawah berasal dari pemeriksaan langsung file proyek (isi sel, kode, dan output tersimpan), bukan dari judul tahapan.

## **1. Project Objective**

Mengimplementasikan versi **sederhana** metode *Magnetic Radial Inversion* dari Vital, L. B., Oliveira Jr., V. C., & Barbosa, V. C. F. (2021), *Geophysical Journal International*, 226(3), 1824–1846 (https://doi.org/10.1093/gji/ggab195), memakai Python di Jupyter Notebook. Implementasi ini hanya mengambil prinsip parameterisasi radial, inversi geometri sumber, dan regularisasi. Ini **bukan** reproduksi penuh metode penulis.

Deliverable proyek: notebook `.ipynb` berisi bagian Skills, Implementation Plan, dan Report (pelaksanaan implementasi beserta hasilnya).

## **2. Current Project State**

| Item | Status |
|---|---|
| Skills dan Implementation Plan | `completed` (dibuat pengguna; tidak diubah) |
| Report (Tahap 1–7, Pembahasan, Kesimpulan) | `completed` secara penulisan dan eksekusi di lingkungan penyusun; lihat catatan di bawah |
| Eksekusi ulang di kernel Jupyter pengguna | `not verified` |
| Validasi format `.ipynb` dengan `nbformat`/Jupyter | `not verified` |
| Pembandingan dengan PDF paper asli | `not verified` (PDF paper tidak tersedia di workspace) |

Catatan penting tentang bukti eksekusi: output di `REPORT_PAPER_2_MAGNETIC_RADIAL_INVERSION.ipynb` dihasilkan dengan menjalankan seluruh sel kode secara berurutan melalui skrip Python (Matplotlib backend Agg) di sandbox, lalu output (teks, tabel, gambar PNG) disisipkan ke dalam file. Itu **bukan** eksekusi lewat kernel Jupyter. Seluruh 19 sel kode memiliki output tanpa error tersimpan, tetapi belum ada konfirmasi dari "Restart & Run All" di Jupyter.

## **3. Completed and Verified Work**

Bukti: `REPORT_PAPER_2_MAGNETIC_RADIAL_INVERSION.ipynb` (52 sel). Nomor sel berbasis indeks 0.

| Tahap | Sel | Bukti yang tersimpan | Status |
|---|---|---|---|
| Skills dan Implementation Plan | 0–1 | Identik dengan `PAPER_2.ipynb` (dibandingkan programatik) | completed |
| Persiapan lingkungan | 2–3 | Import pustaka; tercetak versi NumPy | completed |
| Tahap 1: data sintetis | 4–12 | Tabel parameter sebenarnya, ringkasan data, peta anomali (dengan dan tanpa noise) | completed |
| Tahap 2: model awal dan parameterisasi radial | 13–17 | Pemeriksaan validitas poligon (`valid = True` untuk model sebenarnya dan awal), tabel koordinat titik sudut, plot penampang | completed |
| Tahap 3: forward modeling | 18–22 | Uji medan jauh terhadap dipol titik, uji konvergensi diskretisasi, respons model awal | completed |
| Tahap 4: fungsi objektif dan regularisasi | 23–25 | Nilai Γ, φ, φ₁–φ₃ untuk model awal dan sebenarnya; `assert` bahwa jumlah kuadrat vektor residual = Γ lolos | completed |
| Tahap 5: optimasi | 26–30 | `success = True`, `status = 3` (`xtol`), nfev 22, njev 13, 0 parameter menyentuh batas; grafik konvergensi | completed |
| Tahap 6: evaluasi | 31–39 | RMSE, residual, peta, profil, histogram; tabel perbandingan parameter dan metrik geometri (MAE jari-jari, jarak pusat, IoU, volume) | completed |
| Tahap 7: visualisasi 3D | 40–44 | Tiga model terpisah dan tumpang-tindih sebenarnya vs inversi, tiga sudut pandang | completed |
| Pembahasan dan Kesimpulan | 45–51 | Tabel ringkasan indikator (sel 46), sweep bobot regularisasi (sel 48–49), teks pembahasan 8 butir | completed |

Angka kunci dari output tersimpan (rujukan otoritatif tetap output sel 32, 36, dan 46):
- Data: 1.681 titik (grid 41×41); anomali maks ≈ +609 nT, min ≈ −407 nT; noise σ = 2 nT.
- RMSE model awal ≈ 85,1 nT → hasil inversi ≈ 2,006 nT. φ akhir ≈ 6.761 nT² vs harapan N·σ² = 6.724. Γ akhir ≈ 8.394.
- Geometri: MAE jari-jari ≈ 0,005 km; jarak pusat ≈ 0,007 km; galat dz ≈ +0,007 km; IoU 0,29 → 0,9965; selisih volume ≈ 0,25%.
- Galat diskretisasi (kerja vs halus): RMS ≈ 0,38 nT, maks ≈ 4,9 nT.
- Sweep regularisasi (skala bobot 0; 0,1; 1; 10; 100): hasil hampir sama untuk skala ≤ 1; skala 100 menaikkan RMSE ke ≈ 3,09 nT dan menurunkan IoU ke ≈ 0,973.

## **4. Current Implementation**

Seluruh uraian berikut sudah dicocokkan dengan kode di notebook.

- **Data sintetis:** grid 41×41, x,y ∈ [−5, 5] km, z = 0. Dibangkitkan dari `forward_model` pada `p_true` dengan diskretisasi **halus** (`N_SUB_DATA, N_LAYER_DATA = 10, 24`) ditambah noise Gaussian (`default_rng(seed=42)`, σ = 2 nT). Data inversi disimpan sebagai `d_obs`, terpisah dari `p_true`.
- **Sumber:** satu prisma tegak, `V = 12` titik sudut, `THETA_j = (j−1)·2π/V`.
- **Parameterisasi radial:** `radial_to_vertices` (x = x0 + r cosθ, y = y0 + r sinθ). Vektor parameter `p = [r_1..r_12, x0, y0, dz]` dalam km (15 parameter).
- **Forward modeling:** poligon dipecah menjadi 12 segitiga sektor, tiap segitiga dibagi `N_SUB² = 36` elemen, dengan `N_LAYER = 8` lapisan vertikal (jumlah elemen tetap sehingga respons mulus terhadap parameter). Medan dipol SI (μ₀/4π = 1e-7), softening `EPS_M = 1 m`, dihitung per blok titik pengamatan (`chunk=300`). Hasil diproyeksikan ke arah medan utama (anomali medan total, nT).
- **Fungsi objektif:** Γ = φ + α₁φ₁ + α₂φ₂ + α₃φ₃ dengan φ₁ = Σ(r_{j+1}−r_j)² (siklik), φ₂ = Σr_j², φ₃ = perubahan (x0, y0, dz) terhadap acuan `p_ref = p0`. `ALPHA = dict(a1=1.0e3, a2=1.0e1, a3=1.0e2)`. Vektor residual gabungan dipakai langsung oleh optimizer.
- **Optimasi:** `scipy.optimize.least_squares(method="trf")`, Jacobian beda hingga eksplisit (langkah 1e-3 km) yang sekaligus mencatat riwayat konvergensi per iterasi, `ftol=xtol=gtol=1e-10`, `max_nfev=60`.
- **Evaluasi:** residual, RMSE, perbandingan parameter, MAE/RMSE jari-jari, jarak pusat, luas, volume, IoU (rasterisasi `matplotlib.path.Path`).
- **Visualisasi 3D:** `prism_faces` membangun sisi prisma dari `p_true`, `p0`, `p_inv` (bukan koordinat terpisah).

## **5. Important Decisions and Constraints**

Jangan diubah tanpa alasan dan pemeriksaan ulang:

1. Implementasi adalah **penyederhanaan**; tidak boleh diklaim sebagai reproduksi penuh Vital et al. (2021).
2. **Satu prisma saja** (L = 1).
3. Forward modeling = **superposisi dipol titik** (aproksimasi), bukan formulasi analitik prisma. Fungsi forward yang sama dipakai untuk data dan inversi; hanya resolusi diskretisasinya berbeda (data: 10×24, inversi: 6×8) untuk menghindari *inverse crime*.
4. Regularisasi = **tiga kendala sederhana**; tidak identik dengan tujuh kendala pada paper.
5. Optimasi = **TRF** SciPy; tidak boleh diklaim sebagai Levenberg–Marquardt berbatas milik paper.
6. Parameter yang **ditetapkan** selama inversi (dari `FIXED`): `z_top = 0,30 km`; `M0 = 2,0 A/m`; arah medan utama inklinasi −30°, deklinasi 0°; arah magnetisasi inklinasi −40°, deklinasi 10°.
7. Parameter yang **dioptimasi**: 12 jari-jari, x0, y0, dz. Batas: r ∈ [0,3; 3,0] km, x0,y0 ∈ [−2; 2] km, dz ∈ [0,3; 3,0] km.
8. Model sebenarnya hanya untuk pembanding evaluasi; tebakan awal inversi adalah `INIT` (r = 1,2 km seragam, x0 = −0,40; y0 = 0,50; dz = 1,00 km).
9. Pilihan definisi φ₂ dan φ₃ (φ₃ terhadap model awal) adalah keputusan penyusun Report karena Plan hanya menyebut "besar nilai jari-jari" dan "perubahan parameter geometri".
10. Sweep regularisasi adalah eksperimen tambahan untuk Pembahasan; tidak menambah tahap baru pada Plan.
11. Penyimpangan urutan kecil yang disengaja: fungsi parameterisasi, diskretisasi, dan forward model didefinisikan di sel Tahap 1 karena dibutuhkan untuk membangkitkan data; Tahap 2 dan 3 menjelaskan dan mengujinya.

## **6. Relevant Files and Locations**

Semua path relatif terhadap folder berisi file proyek. Folder root proyek yang pasti tidak ditentukan di workspace; `PAPER_2.ipynb` berada di folder unggahan, sedangkan Report dan `handover-note.md` berada di folder keluaran.

| File | Fungsi | Bagian yang perlu diperiksa |
|---|---|---|
| `REPORT_PAPER_2_MAGNETIC_RADIAL_INVERSION.ipynb` | Notebook utama: Skills + Plan (sel 0–1) + Report (sel 2–51) | Sel 5 (fungsi inti, konstanta), 24 (bobot dan fungsi objektif), 27 (optimasi), 32 (RMSE), 36 (parameter dan geometri), 46 (ringkasan), 48 (sweep regularisasi), 50 (Pembahasan) |
| `PAPER_2.ipynb` | Sumber asli Skills dan Implementation Plan (2 sel markdown) | Sel 0 (Skills), sel 1 (Implementation Plan). Rujukan, jangan diubah |
| `1796553636343_image.png`, `1796553653646_image.png`, `1796553670881_image.png`, `1796553683444_image.png` | Halaman gambar paper (Fig. 1–7) sebagai konteks visual | Hanya referensi; tidak dipakai di kode |
| `codex.pdf` | Buku "AI Cookbook untuk Earth Sciences" (424 halaman), **bukan** paper Vital et al. | Hanya panduan format handover (bagian 3.4); tidak berisi data proyek |
| Paper PDF Vital et al. (2021) | — | **Tidak tersedia di workspace** |

## **7. Blockers and Unverified Items**

Tidak ada error yang teridentifikasi pada output tersimpan (0 output bertipe error di 19 sel kode). Hal yang belum dapat dipastikan:

1. Notebook belum dijalankan dengan "Restart & Run All" di kernel Jupyter; output tersimpan berasal dari skrip penyusun. Perbedaan angka pada digit terakhir antar mesin mungkin terjadi.
2. Validasi struktur dengan `nbformat`/`nbconvert` belum dilakukan (pustaka tidak terpasang di sandbox dan tidak dapat dipasang). Yang sudah dipastikan: file dapat dimuat sebagai JSON dengan `nbformat = 4`, `nbformat_minor = 5`, dan seluruh sel memiliki `id`.
3. Teks Markdown interpretasi dan Pembahasan memuat angka yang ditulis tetap (bukan dihitung otomatis). Jika kode atau parameter diubah, angka itu bisa tidak sinkron. Sel 46 adalah satu-satunya ringkasan yang dihitung otomatis.
4. Waktu eksekusi total sekitar 4–5 menit (sebagian besar dari sweep regularisasi) berasal dari sandbox penyusun, bukan terukur di mesin pengguna.
5. Tidak ada pembandingan kuantitatif dengan hasil paper (PDF tidak tersedia). Hasil hanya diuji terhadap model sintetis buatan sendiri.
6. Hasil inversi sangat dekat dengan model sebenarnya karena kondisi ideal: z₀, M₀, dan arah magnetisasi diketahui tepat; satu eksekusi dengan satu seed noise; model sebenarnya berasal dari keluarga poligon radial yang sama dengan model inversi; tanpa anomali regional. Ketahanan terhadap kondisi lain belum diuji.
7. Informasi yang tidak ditemukan: versi dependency yang disyaratkan pengguna dan lokasi root proyek yang pasti.

Lingkungan sandbox saat penyusunan: NumPy 2.5.4, SciPy 1.18.1, pandas 3.0.6, Matplotlib 3.11.2.

## **8. Exact Next Actions**

1. **Verifikasi eksekusi nyata.** Buka `REPORT_PAPER_2_MAGNETIC_RADIAL_INVERSION.ipynb` di Jupyter/Colab, jalankan "Restart & Run All". Hasil yang diharapkan: tidak ada error pada sel 3 sampai 49 dan notebook selesai dalam beberapa menit. Jika waktu menjadi kendala, set `RUN_REG_SWEEP = False` di sel 48 hanya untuk pengujian cepat, lalu kembalikan ke `True`.
2. **Cocokkan angka kunci.** Bandingkan output sel 32, 36, 46 dengan bagian 3 dokumen ini. Hasil yang diharapkan: `status = 3`, `success = True`, 0 parameter menyentuh batas, RMSE ≈ 2,0 nT, IoU ≈ 0,9965 (toleransi digit terakhir).
3. **Sinkronkan narasi.** Jika ada angka berbeda dari teks di sel 12, 17, 22, 25, 30, 39, 44, 50, 51, perbarui teks Markdown saja; jangan mengubah kode atau parameter untuk menyesuaikan teks.
4. **Validasi format.** Jalankan `nbformat` validation atau buka notebook tanpa peringatan di Jupyter. Hasil yang diharapkan: tidak ada pesan format tidak valid. Catat hasilnya di bagian 11.
5. **Jika PDF paper tersedia,** tambahkan satu pemeriksaan teks: pastikan klaim tentang perbedaan dengan paper (jumlah prisma, tujuh kendala, LM berbatas, estimasi z₀ dan m₀ lewat grid) sesuai isi paper. Koreksi hanya bagian deskripsi, bukan metodologi.
6. **Hanya bila diminta,** tambahkan uji ketahanan (seed noise lain, noise lebih besar, z₀ tidak diketahui). Lakukan sebagai bagian terpisah di akhir Report, tanpa mengubah Tahap 1–7.

## **9. Acceptance Criteria**

Pekerjaan lanjutan dianggap berhasil bila:

1. Sel 0–1 pada Report tetap identik dengan `PAPER_2.ipynb` (periksa dengan membandingkan `source` kedua sel).
2. "Restart & Run All" selesai tanpa error dan tanpa sel yang dilewati, kecuali penggunaan sementara `RUN_REG_SWEEP = False` yang dikembalikan ke `True`.
3. `sol.success` bernilai `True`, `sol.status` ≥ 1, dan jumlah parameter pada batas adalah 0 (output sel 29).
4. RMSE hasil inversi mendekati σ noise (2 nT) dan jauh di bawah RMSE model awal (≈ 85 nT).
5. Metrik geometri (sel 36) tetap sebanding: IoU > 0,99, MAE jari-jari < 0,01 km.
6. Pernyataan di Markdown tidak bertentangan dengan output sel yang dirujuk.
7. Tidak ada klaim "reproduksi penuh", "Levenberg–Marquardt asli", atau "tujuh kendala" untuk implementasi ini.

## **10. Preserve**

- Bagian Skills dan Implementation Plan (sel 0–1) tanpa perubahan.
- Struktur Report berdasarkan tahapan (bukan BAB) dengan urutan Tahap 1–7, lalu Pembahasan dan Kesimpulan.
- Parameter pada bagian 5 (`FIXED`, `ALPHA`, `INIT`, batas `lb`/`ub`, `V = 12`, `N_SUB = 6`, `N_LAYER = 8`, `N_SUB_DATA/N_LAYER_DATA = 10/24`, `SIGMA_NOISE = 2.0`, `seed = 42`).
- Penjelasan jujur tentang perbedaan dengan paper di sel 50 (tabel perbandingan) dan peringatan kondisi ideal di sel 39.
- Hasil sweep regularisasi (sel 48) dan kesimpulannya: bobot kecil hampir tidak berpengaruh, bobot besar menimbulkan bias.

Tidak perlu diulang: pembuatan data sintetis, implementasi forward model dan fungsi objektif, optimasi utama, evaluasi, serta visualisasi 3D, karena sudah memiliki output tersimpan, kecuali verifikasi ulang pada langkah 1–2 bagian 8.

## **11. Handover Status**

- Tanggal pemeriksaan: 2026-12-07.
- Status: Report **lengkap secara isi**, dengan output tersimpan tanpa error dari eksekusi sandbox. Proyek **belum dinyatakan sepenuhnya terverifikasi**: eksekusi di kernel Jupyter, validasi `nbformat`, dan pembandingan dengan PDF paper belum dilakukan.
- Tidak ada blocker teknis yang teridentifikasi pada saat pemeriksaan.
- Langkah pertama saat melanjutkan: Next Action 1 (Restart & Run All di Jupyter).
 
 ---
 # **PAPER 3 — *Monitoring critically saturated conditions for shallow landslide occurrence using electrical resistivity tomography**

 
> **Paper acuan:** Wicki, A., & Hauck, C. (2022), *Monitoring critically saturated conditions for shallow landslide occurrence using electrical resistivity tomography*, Vadose Zone Journal, 21, e20204. DOI: https://doi.org/10.1002/vzj2.20204  
> **Berkas sumber yang diperiksa:** `PAPER METODE ERT.pdf`, `PAPER NOTE.MD`, `HANDOVER.MD`, dan `REPORT.ipynb`.

## 1. Project Objective

Mengkaji dan menyiapkan alur implementasi penelitian berbasis **Electrical Resistivity Tomography (ERT)** untuk memantau perubahan kelembapan dan kejenuhan tanah pada lereng rawan longsor. Fokus metodologinya adalah mengubah resistivitas hasil inversi menjadi VWC/derajat kejenuhan menggunakan Archie’s law yang dikalibrasi, kemudian menganalisis statistik infiltrasi dan variasi spasial-temporal.

Dokumen ini merupakan handover untuk proyek kajian/implementasi yang merujuk paper Wicki dan Hauck (2022). **Belum ada notebook ERT yang dieksekusi atau hasil olahan ERT milik pengguna yang disertakan dalam berkas saat ini.** Karena itu, angka dalam handover ini adalah angka paper, bukan hasil eksperimen baru.

## 2. Source and Reference Files

| Berkas | Isi yang diperiksa | Fungsi |
|---|---|---|
| `PAPER METODE ERT.pdf` | Artikel Wicki & Hauck (2022), 23 halaman | Sumber ilmiah utama |
| `PAPER NOTE.MD` | Contoh paper note proyek lain | Acuan struktur catatan literatur |
| `HANDOVER.MD` | Contoh handover proyek lain | Acuan status, preserve, next actions, acceptance criteria |
| `REPORT.ipynb` | Notebook report proyek Magnetic Radial Inversion | Acuan pola report bertahap; bukan notebook ERT |

## 3. Current Project State

| Komponen | Status | Keterangan |
|---|---|---|
| Identifikasi paper dan metadata | completed | DOI, jurnal, penulis, tahun, volume terverifikasi dari PDF |
| Pembacaan artikel | completed | Seluruh 23 halaman diperiksa |
| Ekstraksi metodologi ERT | completed | Akuisisi, filtering, koreksi temperatur, inversi, Archie, statistik infiltrasi |
| Ekstraksi hasil utama | completed | Korelasi, peristiwa infiltrasi, variasi spasial, keterbatasan |
| Paper note | completed | Disusun sebagai catatan literatur, bukan hasil implementasi |
| Report | completed sebagai laporan berbasis paper | Belum merupakan report komputasi dari data mentah |
| Implementasi Python/MATLAB ERT | not started / not provided | Tidak ada notebook ERT yang disertakan |
| Pengolahan data ERT pengguna | not verified | Belum ada data resistivitas mentah, topografi lintasan, atau hasil inversi pengguna |
| Validasi pada lokasi lain | not started | Parameter Napf tidak dapat langsung dipindahkan |

## 4. Methodology Extracted from the Paper

### 4.1 Field monitoring

- Dua profil ERT: horizontal (tegak lurus arah lereng) dan vertikal (sejajar arah lereng).
- 48 elektroda per profil, jarak 0,25 m.
- Konfigurasi Wenner–Schlumberger.
- 529 datum per rangkaian pengukuran, sekitar 40 menit.
- Pengukuran harian pukul 09.00 CET dan ditingkatkan hingga setiap dua jam saat hujan/leleran salju.
- Sistem: Syscal Junior, Iris Instruments.
- Periode: 11 Maret–7 Juli 2020 untuk profil horizontal; 7 Juli–31 Desember 2020 untuk profil vertikal.
- Total: 595 pengukuran dan 38 infiltration events.

### 4.2 Data processing

1. Filtering pengukuran berulang dengan deviasi >5%.
2. Menghapus resistivitas semu ≤0 atau >1.000 Ω m.
3. Menghapus datum dengan deviasi relatif terhadap mean kedalaman >0,8.
4. Koreksi temperatur tanah.
5. Inversi independen menggunakan RES2DINV, smoothness-constrained least squares.
6. Ukuran sel horizontal 0,125 m dan topografi dari differential GPS.
7. Maksimum lima iterasi atau penghentian ketika perubahan persentase RMSE <5%.

### 4.3 Soil moisture conversion

Archie’s law:

\[
\rho=\rho_w\Phi^{-m}S^{-n}
\]

Kalibrasi \(m,n\) dilakukan dengan 10.000 kombinasi acak, menggunakan VWC sensor sebagai pembanding. Porositas penelitian 0,31–0,32. Resistivitas air pori ditentukan dari data sensor melalui pendekatan Hilhorst. Blok dengan resistivitas rata-rata <150 Ω m dikeluarkan dari perhitungan kelembapan.

### 4.4 Infiltration analysis

Parameter utama:
- antecedent saturation;
- saturation increase;
- profile mean saturation;
- spatial standard deviation;
- mean–SD trajectories untuk peristiwa infiltrasi.

## 5. Key Results to Preserve

Angka berikut merupakan hasil artikel asli dan harus selalu diberi atribusi Wicki & Hauck (2022).

| Indikator | Hasil paper |
|---|---:|
| Durasi monitoring | sekitar 9 bulan |
| Total pengukuran ERT | 595 |
| Jumlah infiltration events | 38 |
| Jumlah elektroda per lintasan | 48 |
| Jarak elektroda | 0,25 m |
| Antecedent saturation, ERT vs sensor | R² = 0,76 |
| Saturation increase, ERT vs sensor | R² = 0,91 |
| Saturation time series, data kualitas baik | R² = 0,85 |
| Saturation time series, seluruh data | R² = 0,79 |
| Filtered datum horizontal | 2,8% |
| Filtered datum vertikal | 1,8% |
| Ambang jumlah datum tersaring pada analisis kualitas baik | <20 |
| Kedalaman wetting front INF1 | hampir 1,0 m |
| Kedalaman wetting front INF2 | hingga sekitar 0,8 m pada bagian atas profil |
| Curah hujan peristiwa longsor | 12,9 mm selama 11 jam |

**Peringatan interpretasi:** korelasi VWC pada kedalaman 0,87 m sangat rendah (R² 0,03 pada horizontal dan 0,00 pada vertikal). Nilai ini tidak boleh disembunyikan ketika menjelaskan keberhasilan metode.

## 6. Important Methodological Decisions

### 6.1 Decisions to preserve

1. Archie’s law harus dikalibrasi terhadap data sensor lokal.
2. Parameter \(m,n,\rho_w,\Phi\) harus terdokumentasi per kedalaman atau zona yang digunakan.
3. Resistivitas, VWC, dan derajat kejenuhan merupakan variabel berbeda; jangan dipertukarkan.
4. Koreksi temperatur harus dipertimbangkan sebelum interpretasi perubahan resistivitas.
5. Data filtering harus menyimpan jumlah datum awal, jumlah yang dibuang, dan alasan penghapusan.
6. Topografi lintasan perlu dimasukkan dalam inversi.
7. Infiltration event harus ditentukan dengan aturan yang konsisten dan didukung data hujan/lelehan salju.
8. Hasil sensor titik dan ERT harus dibandingkan dengan memperhatikan jarak spasial dan kedalaman.
9. Kondisi sangat jenuh perlu diperlakukan sebagai kondisi dengan ketidakpastian lebih tinggi.
10. Hasil satu lereng di Swiss tidak dapat langsung digeneralisasi untuk semua kondisi geologi dan iklim.

### 6.2 Decisions that require local adaptation

- Konfigurasi elektroda dan jarak elektroda.
- Panjang lintasan dan orientasi terhadap lereng.
- Interval pengukuran selama hujan.
- Parameter filtering dan batas kualitas data.
- Model koreksi temperatur.
- Parameter inversi RES2DINV.
- Jumlah dan kedalaman sensor pembanding.
- Rentang pencarian \(m,n\) saat kalibrasi Archie.
- Ambang resistivitas untuk mengeluarkan blok yang dipengaruhi lempung.
- Definisi event dan statistik kejenuhan.

Nilai dari paper Napf hanya dapat dijadikan titik awal pengujian, bukan parameter baku untuk lokasi baru.

## 7. Data and Dependencies Needed to Start Implementation

Sebelum membuat implementasi yang dapat diuji, siapkan:

1. Data ERT mentah berisi waktu pengukuran, konfigurasi elektroda, arus, beda potensial, resistivitas semu, dan informasi kualitas/stack.
2. Koordinat elektroda dan elevasi/topografi lintasan.
3. Data hujan dan, bila relevan, data temperatur serta lelehan salju.
4. Data sensor kelembapan tanah: VWC, EC, dielectric permittivity, dan kedalaman sensor.
5. Data tensiometer/SWP jika tersedia.
6. Informasi litologi, tekstur tanah, porositas, bulk density, dan kandungan liat.
7. Data kejadian longsor untuk evaluasi keterkaitan kondisi hidrologi.
8. Software inversi yang tersedia (misalnya RES2DINV) atau data hasil inversi yang sudah diproses.

Paper menyatakan data mentah Napf tersedia di EnviDat, DOI https://doi.org/10.16904/envidat.307. Ketersediaan dan format unduhan perlu diperiksa saat implementasi dimulai.

## 8. Exact Next Actions

| Urutan | Pekerjaan | Output yang diharapkan | Kriteria selesai |
|---:|---|---|---|
| 1 | Tetapkan lokasi studi dan tujuan implementasi | Definisi area, profil, dan pertanyaan penelitian | Lokasi serta skala kedalaman jelas |
| 2 | Peroleh data ERT dan metadata akuisisi | Data mentah dan koordinat elektroda | Data dapat dibaca dan satuannya jelas |
| 3 | Audit kualitas data | Tabel datum valid/terbuang per waktu | Aturan filtering terdokumentasi |
| 4 | Siapkan topografi dan parameter inversi | Model geometri lintasan dan konfigurasi inversi | Topografi serta parameter tercatat |
| 5 | Jalankan inversi ERT | Resistivity section per waktu | Model dan RMSE tersimpan |
| 6 | Koreksi temperatur | Resistivitas terkoreksi | Metode dan sumber temperatur tercatat |
| 7 | Kalibrasi Archie | Parameter \(m,n,\rho_w,\Phi\) | Kesesuaian terhadap sensor dievaluasi |
| 8 | Hitung VWC dan saturation | Penampang dan time series hidrologi | Rumus, parameter, dan satuan tervalidasi |
| 9 | Identifikasi infiltration events | Tabel event, antecedent saturation, saturation increase | Definisi event konsisten |
| 10 | Analisis variasi spasial-temporal | Mean–SD, area fokus, perbandingan sensor | Hasil dan ketidakpastian dilaporkan |
| 11 | Evaluasi kaitan dengan longsor | Perbandingan event hujan/longsor dengan kondisi tanah | Tidak mengklaim prediksi jika data tidak cukup |
| 12 | Susun report akhir | Metode, hasil, diskusi, keterbatasan | Semua angka dapat ditelusuri ke output |

## 9. Acceptance Criteria

Implementasi dianggap layak dilaporkan apabila:

1. Data mentah, metadata, satuan, waktu, dan koordinat dapat ditelusuri.
2. Proses filtering bersifat transparan dan dapat diulang.
3. Hasil inversi disimpan bersama parameter dan RMSE.
4. Koreksi temperatur memiliki dasar data dan metode yang jelas.
5. Parameter Archie dikalibrasi dengan data pembanding lokal atau keterbatasan tanpa sensor dinyatakan eksplisit.
6. Nilai VWC dan saturation berada dalam rentang fisik yang masuk akal; nilai di luar rentang diperiksa, bukan langsung dihapus tanpa alasan.
7. Validasi dilakukan per kedalaman dan/atau area, bukan hanya satu nilai agregat.
8. Hasil kondisi sangat jenuh dievaluasi secara terpisah.
9. Setiap tabel dan gambar dapat dibuat ulang dari data dan kode.
10. Hasil paper asli tidak dicampur dengan hasil implementasi lokasi baru.

## 10. Preserve

- Judul, DOI, dan atribusi paper Wicki & Hauck (2022).
- Dua lintasan dan periode akuisisi yang berbeda sebagaimana dijelaskan paper.
- Konfigurasi Wenner–Schlumberger, 48 elektroda, spasi 0,25 m.
- Rumus Archie’s law dan makna tiap parameternya.
- Pembedaan antara resistivitas, VWC, dan saturation.
- Temuan bahwa kualitas estimasi menurun pada kondisi sangat jenuh.
- Keterbatasan korelasi pada kedalaman 0,87 m.
- Pernyataan bahwa paper menunjukkan potensi mendukung LEWS, bukan sistem prediksi waktu longsor yang sudah tervalidasi secara luas.

## 11. Handover Status

- **Tanggal:** 8 Desember 2026.
- **Status dokumentasi:** Paper Note, Handover, dan Report berbasis artikel telah disusun.
- **Status implementasi:** Belum dimulai karena berkas yang diberikan tidak berisi data ERT pengguna atau notebook implementasi ERT.
- **Blocker utama:** belum ada data mentah/hasil inversi ERT, metadata lintasan, data sensor pembanding, dan lokasi implementasi yang ditetapkan.
- **Langkah pertama saat melanjutkan:** tentukan lokasi dan kumpulkan data ERT beserta metadata serta data sensor. Jangan memulai kalibrasi Archie hanya dari angka paper.

---
# **PAPER 4 — *Multiple Magma Sources Beneath the Okmok Caldera as Inferred From Local Earthquake Tomography**

<div align="center">

# HANDOVER

</div>

## 1. Project Identity

- **Paper:** Kasatkina et al. (2022), *Multiple Magma Sources Beneath the Okmok Caldera as Inferred From Local Earthquake Tomography*.
- **Journal:** Journal of Geophysical Research: Solid Earth, 127, e2022JB024656.
- **DOI paper:** https://doi.org/10.1029/2022JB024656
- **Dataset and source code:** https://doi.org/10.5281/zenodo.6475984
- **Study area:** Okmok Caldera, Umnak Island, Aleutian Islands, Alaska.
- **Primary method:** local earthquake passive-source tomography using LOTOS.

## 2. What the Paper Actually Did

Penulis menggunakan katalog waktu tiba gelombang P dan S dari gempa lokal tahun 2003–2017 yang direkam oleh 13 stasiun AVO. Data awal berisi 4.174 event, 19.249 pick P, dan 14.278 pick S. Setelah seleksi, digunakan 2.869 event, 17.040 pick P, dan 12.145 pick S.

Seleksi data: minimal 8 pick/event; jarak horizontal ke stasiun terdekat <20 km; residual P <0,5 s dan residual S <0,85 s. Data kemudian diproses dengan LOTOS, relokasi sumber dan inversi kecepatan dilakukan iteratif, empat orientasi grid dirata-ratakan, dan proses dilakukan dalam lima siklus iterasi.

## 3. Main Results to Preserve

| Parameter/temuan | Hasil paper |
|---|---|
| P residual L1 | 0,1455 s menjadi 0,1084 s (turun 25,51%) |
| S residual L1 | 0,1968 s menjadi 0,1381 s (turun 29,79%) |
| Model awal Vp | 4,53; 4,73; 4,88; 5,11; 7,8 km/s pada kedalaman 1, 4, 7, 10, 30 km |
| Rasio awal Vp/Vs | 1,75 |
| Grid horizontal | 1 km |
| Orientasi grid | 0°, 22°, 45°, 66° |
| Siklus inversi | 5 |
| Interpretasi utama | Konduit dalam, reservoir pusat, zona ductile, reservoir lokal di bawah pusat erupsi |

Hasil interpretasi utama:
- Konduit magma dalam di bawah bagian timur laut kaldera, dengan anomali Vp/Vs tinggi pada kedalaman lebih dari 10 km.
- Reservoir utama di sekitar kedalaman 6–10 km.
- Zona ductile yang diperkirakan berada sekitar 2–5 km menjadi penghalang bagi migrasi magma vertikal.
- Reservoir dangkal di bawah Cone A, batas atas beberapa ratus meter dan dasar sekitar 5–6 km.
- Rangkaian anomali vertikal di bawah Cone D dan Ahmanilix yang dikaitkan dengan erupsi 2008.

## 4. Files and Deliverables

Paket implementasi ini terdiri atas:
- `PAPER_NOTE_OKMOK.md` — ringkasan terstruktur isi paper.
- `SKILLS_OKMOK.md` — kompetensi yang dibutuhkan untuk memahami dan menjalankan metode.
- `IMPLEMENTATION_PLAN_OKMOK.md` — tahapan implementasi dan kriteria penerimaan.
- `HANDOVER_OKMOK.md` — status, keputusan metodologis, dan pekerjaan lanjutan.
- `REPORT_OKMOK.ipynb` — notebook untuk audit data, statistik, pemeriksaan model, perhitungan Vp/Vs, dan visualisasi hasil.

## 5. Dataset and Software

Dataset resmi tersedia di Zenodo DOI https://doi.org/10.5281/zenodo.6475984. Halaman Zenodo menjelaskan bahwa arsip `LOTOS_OKMOK.ZIP` berisi:
1. kode LOTOS untuk passive-source seismic tomography;
2. dataset waktu tiba P dan S dari seismisitas lokal Okmok;
3. README yang menjelaskan alur reproduksi model tomografi.

LOTOS adalah program Fortran. Notebook Python dalam paket ini adalah alat pendamping untuk pemeriksaan data dan analisis hasil ekspor; bukan pengganti program inversi LOTOS.

## 6. Data/Inputs Required

- Arsip `LOTOS_OKMOK.ZIP` dari Zenodo.
- README resmi dari arsip.
- Data event dan pick P/S.
- Data lokasi stasiun.
- Hasil relokasi dan keluaran model Vp, Vs dari LOTOS.
- File ray coverage dan synthetic test jika tersedia.
- Metadata satuan, koordinat, sistem referensi, serta definisi apakah model berisi kecepatan absolut atau anomali persen.

## 7. Methodological Decisions

1. Pertahankan kriteria seleksi artikel: minimal 8 pick/event, jarak <20 km, residual P <0,5 s, S <0,85 s.
2. Jangan mengubah ambang tanpa mencatat alasan dan dampaknya terhadap jumlah event/pick.
3. Gunakan LOTOS resmi untuk reproduksi inversi.
4. Hitung Vp/Vs dari kecepatan absolut Vp dan Vs yang berpasangan pada grid dan kedalaman yang sama.
5. Jangan menghitung Vp/Vs langsung dari anomali persen tanpa konversi yang benar ke kecepatan absolut.
6. Gunakan empat orientasi grid dan lima siklus sesuai artikel jika mereproduksi prosedur.
7. Periksa resolusi menggunakan hasil synthetic test, bukan hanya melihat penampang anomali.
8. Hindari interpretasi kuat di luar jaringan stasiun atau di kedalaman yang tidak dipulihkan oleh uji resolusi.

## 8. Current Handover Status

- **Dokumentasi:** disusun berdasarkan PDF artikel yang diberikan.
- **Notebook:** disiapkan sebagai workflow analisis pendamping.
- **Reproduksi inversi LOTOS:** belum dijalankan dalam paket ini.
- **Data mentah:** artikel menyediakan dataset publik pada Zenodo; file arsip belum disertakan dalam unggahan pengguna.
- **Hasil numerik notebook:** belum dapat dihasilkan tanpa mengunduh/menempatkan arsip dataset dan menjalankan LOTOS atau menyediakan hasil ekspor model.

## 9. Next Actions

| Urutan | Tindakan | Output |
|---:|---|---|
| 1 | Unduh `LOTOS_OKMOK.ZIP` dari Zenodo | Data dan kode sumber |
| 2 | Ekstrak arsip dan baca README resmi | Struktur direktori dan petunjuk run |
| 3 | Identifikasi format katalog, pick, stasiun | Data dictionary |
| 4 | Jalankan LOTOS sesuai README | Relokasi, Vp, Vs, ray coverage |
| 5 | Ekspor model dengan koordinat dan kedalaman | Tabel model terstruktur |
| 6 | Jalankan notebook pendamping | QC, Vp/Vs, statistik, visualisasi |
| 7 | Periksa synthetic tests dan residual | Evaluasi kualitas/resolusi |
| 8 | Susun interpretasi dan report akhir | Hasil yang dapat ditelusuri |

## 10. Important Caveats

- Angka ringkasan paper tidak boleh ditulis sebagai hasil pengolahan ulang.
- Notebook dapat menampilkan angka yang dilaporkan artikel sebagai *paper benchmarks*, terpisah dari hasil data yang dihitung.
- Jika file keluaran LOTOS berbeda format dari template notebook, sesuaikan bagian pembacaan data dan dokumentasikan pemetaan kolom.
- Tidak ada klaim bahwa anomali Vp/Vs tinggi merupakan magma yang teramati langsung; istilah reservoir/konduit adalah interpretasi penulis.
- Model di area luar jaringan dan pada kedalaman dengan resolusi rendah harus ditafsirkan secara kualitatif dan hati-hati.


---
# **PAPER 5 — *Novel techniques for in situ estimation of shear-wave velocity and damping ratio through MASW testing part II: A Monte Carlo algorithm for the joint inversion of phase velocity and phase attenuation***

## Status proyek
Demonstrasi inversi gabungan Monte Carlo MASW berbasis data sintetis telah disiapkan dalam notebook Python.

## Sumber utama
Aimar, M., Foti, S., & Cox, B. R. (2024), *Geophysical Journal International*, 237(1), 525–539. DOI: 10.1093/gji/ggae050.

## Status data
Tidak tersedia rekaman mentah MASW, kurva dispersi kecepatan fase, maupun kurva atenuasi fase dari pengukuran. Notebook membangkitkan kedua kurva secara sintetis dari model referensi tiga lapisan.

## Implementasi
- Parameter yang dicari: ketebalan lapisan atas dan tengah, \(V_S\) tiga lapisan, serta \(D_S\) tiga lapisan.
- Parameter lapisan ketiga mewakili half-space.
- Forward model adalah pendekatan pembobotan kedalaman untuk demonstrasi, bukan solver eigen Rayleigh.
- Misfit gabungan mengikuti bentuk log-domain pada Persamaan (9) paper.
- Pencarian dilakukan dengan sampel Monte Carlo acak dan pemilihan misfit terkecil.

## Cara melanjutkan
1. Buka `MASW_Monte_Carlo_Inversion.ipynb` di Jupyter Notebook atau Google Colab.
2. Jalankan semua sel dari atas ke bawah.
3. Periksa grafik kurva target dan prediksi serta profil parameter.
4. Jika waktu komputasi terbatas, kurangi `N_MODELS`; jika ingin eksplorasi lebih luas, tingkatkan secara bertahap.
5. Untuk pengembangan ilmiah lebih lanjut, ganti forward model pendekatan dengan solver dispersi dan atenuasi Rayleigh viskoelastik.
6. Jika data MASW lapangan tersedia, lakukan ekstraksi \(V_R\) dan \(\alpha_R\) terlebih dahulu sesuai alur pengukuran; jangan memasukkan data mentah seolah-olah sudah berupa kurva.

## Risiko dan batasan
- Model dapat tidak unik: beberapa kombinasi parameter dapat menghasilkan kurva yang mirip.
- Estimasi redaman sensitif terhadap noise dan rentang frekuensi.
- Kecocokan sintetis tidak membuktikan validitas pada kondisi lapangan.
- Belum dilakukan validasi terhadap solver forward independen atau data lapangan.

## Bukti yang perlu dilampirkan saat finalisasi
- Screenshot hasil eksekusi notebook.
- Grafik kurva target dan prediksi.
- Grafik profil \(V_S\) dan \(D_S\).
- Tabel parameter referensi dan estimasi.
- Catatan jumlah sampel dan seed yang digunakan.
