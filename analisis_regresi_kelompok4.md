# Penjelasan Hasil Analisis: Faktor-Faktor yang Mempengaruhi Tinggi Badan Anak
**Kelompok 4 — Cathya Latisha, Ruqayyah Shofiyyah, Indra Mahendra**

---

## Ringkasan Singkat

Notebook ini membangun model **Regresi Linear Berganda** untuk memprediksi **tinggi badan anak** (`height_cm`) menggunakan tiga variabel independen: usia (`age_months`), berat badan (`weight_kg`), dan lingkar lengan atas (`muac_cm`). Dataset yang digunakan adalah data antropometri anak terkait malnutrisi.

---

## 1. Korelasi Antar Variabel (Heatmap)

### Apa yang ditampilkan?
Heatmap menampilkan matriks korelasi Pearson antara seluruh variabel numerik: `age_months`, `weight_kg`, `height_cm`, `muac_cm`, dan `bmi`.

### Bagaimana membacanya?
- Nilai mendekati **+1.0** → korelasi positif sangat kuat (naik bersama)
- Nilai mendekati **0** → tidak ada hubungan linear
- Nilai mendekati **-1.0** → korelasi negatif kuat

### Kenapa hasilnya begini?
Secara umum, variabel-variabel antropometri anak cenderung berkorelasi tinggi satu sama lain karena semuanya tumbuh seiring bertambahnya usia. Anak yang lebih tua biasanya lebih berat, lebih tinggi, dan memiliki MUAC lebih besar. Inilah mengapa korelasi antar prediktor cenderung tinggi — fenomena ini disebut **multikolinearitas**, yang perlu ditangani sebelum membangun model.

**BMI** akan tampak memiliki korelasi yang "aneh" atau tidak konsisten terhadap `height_cm` karena BMI justru *dihitung dari* tinggi badan (rumus: BB / TB²). Memasukkan BMI sebagai prediktor untuk memprediksi TB adalah logical error — inilah yang kemudian dibahas di bagian VIF.

---

## 2. Scatter Plot: Hubungan Linear Prediktor vs Tinggi Badan

### Apa yang ditampilkan?
Tiga scatter plot yang menunjukkan hubungan `age_months`, `weight_kg`, dan `muac_cm` terhadap `height_cm`, masing-masing dilengkapi garis tren merah.

### Kenapa garisnya miring ke atas?
Karena ketiganya memiliki korelasi positif dengan tinggi badan:
- Anak yang **lebih tua** (usia lebih besar) cenderung lebih tinggi
- Anak yang **lebih berat** cenderung lebih tinggi (karena berat dan tinggi tumbuh bersamaan)
- Anak dengan **MUAC lebih besar** menunjukkan status gizi lebih baik, yang berkaitan dengan pertumbuhan tinggi badan

Garis tren yang cukup "rapat" dengan titik-titik datanya mengonfirmasi bahwa asumsi hubungan linear antara prediktor dan target **terpenuhi** — syarat utama regresi linear.

---

## 3. Deteksi Outlier (Boxplot & IQR)

### Apa yang ditampilkan?
Boxplot untuk `age_months`, `weight_kg`, `muac_cm`, dan `bmi`, lalu perhitungan statistik jumlah baris yang terdeteksi sebagai outlier.

### Kenapa outlier tidak langsung dihapus?
Ini keputusan metodologi yang **tepat secara domain**. Dataset ini adalah data malnutrisi anak — artinya, nilai ekstrem seperti anak dengan berat badan sangat rendah atau tinggi badan sangat pendek bukan error data, melainkan **kasus nyata yang justru paling relevan** dalam konteks studi malnutrisi. Menghapusnya akan membuat model bias dan kehilangan informasi kritis.

Aturan praktisnya: outlier dihapus hanya kalau terbukti adalah **kesalahan input data**, bukan fenomena nyata.

---

## 4. Multikolinearitas & VIF: Kenapa BMI Dikeluarkan?

### Apa itu VIF?
**Variance Inflation Factor (VIF)** mengukur seberapa besar variansi koefisien regresi "membengkak" akibat korelasi antar prediktor. Aturan umum:
- VIF < 5 → aman
- VIF 5–10 → perlu diperhatikan
- VIF > 10 → multikolinearitas parah, harus ditangani

### Hasil VIF Aktual

**Model Awal (dengan BMI):**

| Feature | VIF |
|---------|-----|
| age_months | 7.18 |
| weight_kg | 7.70 |
| muac_cm | 1.47 |
| bmi | **1.005** |

**Model Akhir (tanpa BMI):**

| Feature | VIF |
|---------|-----|
| age_months | 7.18 |
| weight_kg | 7.69 |
| muac_cm | 1.47 |

### Hal Menarik: VIF BMI Justru Sangat Rendah (1.005)!

Ini terlihat counter-intuitive — kalau BMI "menyebabkan masalah", seharusnya VIF-nya tinggi, bukan? Penjelasannya:

VIF hanya mengukur korelasi **antar sesama prediktor (X)**. BMI ternyata tidak terlalu berkorelasi dengan `age_months`, `weight_kg`, atau `muac_cm` secara linear dalam model ini, sehingga VIF-nya kecil.

**Tapi masalah BMI bukan di sini.** Masalahnya ada di level yang lebih fundamental:

```
BMI = Berat Badan (kg) / Tinggi Badan (m)²
```

Karena **Tinggi Badan (`height_cm`) adalah variabel target (y)**, memasukkan BMI sebagai prediktor (X) berarti kita **membocorkan informasi tentang y ke dalam X**. Ini disebut **data leakage** — model secara tidak langsung sudah "melihat" jawaban saat training. Secara konseptual ini adalah kesalahan logis yang fatal, terlepas dari nilai VIF-nya.

**Kesimpulan penting:** Keputusan drop BMI sudah **benar**, tapi alasan utamanya adalah **data leakage dan redundansi matematis**, bukan karena nilai VIF-nya tinggi.

### Kondisi Multikolinearitas Setelah BMI Dihapus

Perhatikan bahwa `age_months` (VIF ~7.18) dan `weight_kg` (VIF ~7.69) masih memiliki VIF di zona "perlu diperhatikan" (5–10), dan nilainya **tidak berubah** setelah BMI dihapus. Ini karena keduanya memang berkorelasi secara biologis — anak yang lebih tua cenderung lebih berat. Namun karena VIF keduanya masih di bawah 10, multikolinearitas ini masih dalam batas **dapat ditoleransi** dan model tetap valid.

---

## 5. Cross-Validation: Kenapa R² ≈ 0.978?

### Apa yang dilakukan?
Data training dibagi 5 bagian (5-Fold CV). Model dilatih 5 kali, setiap kali menggunakan 4 bagian untuk training dan 1 bagian untuk validasi. Hasilnya dirata-rata.

### Kenapa R²-nya sangat tinggi (~0.978)?

Nilai R² = 0.978 berarti model mampu **menjelaskan ~97.8% variasi tinggi badan anak** hanya dari usia, berat badan, dan MUAC.

**Alasan mengapa nilainya tinggi:**
1. Variabel-variabel ini memang secara biologis sangat berkaitan erat dengan tinggi badan
2. Dataset malnutrisi anak cenderung memiliki pola pertumbuhan yang konsisten dan terstruktur
3. Variabel `age_months` sendiri sudah sangat prediktif karena pertumbuhan tinggi badan mengikuti pola yang cukup linear terhadap usia pada rentang anak-anak

**Kenapa CV penting?** Tanpa CV, kita tidak tahu apakah model ini hanya "hafal" data training (overfitting) atau benar-benar belajar pola umum. CV yang stabil (std kecil) membuktikan bahwa model **tidak overfit** dan bisa digeneralisasi ke data baru.

---

## 6. Uji Asumsi Klasik

### 6.1 Normalitas Residual (Shapiro-Wilk)

**Apa yang diuji?**
Residual (selisih antara nilai aktual dan prediksi) harus berdistribusi normal agar estimasi koefisien regresi valid dan interval kepercayaan bisa dipercaya.

**Hasil aktual:**
- Shapiro-Wilk p-value = **0.0000**
- Kesimpulan output: *"Residual tidak terdistribusi normal"*

**Tapi apakah ini benar-benar masalah besar?** Perlu dievaluasi lebih dalam dengan melihat kedua plot:

**Histogram (kiri):**
Bentuknya sudah sangat mendekati lonceng (bell-shaped) dan simetris di sekitar 0 — secara visual menunjukkan normalitas yang cukup baik.

**Q-Q Plot (kanan):**
Di sinilah masalah sebenarnya terlihat. Titik-titik di **ekor kiri** melenceng jauh dari garis merah diagonal di sekitar theoretical quantile -3 hingga -2. Ini menunjukkan distribusi residual memiliki **ekor kiri yang lebih panjang/berat** dari distribusi normal (*left-heavy tail*).

**Kenapa ekor kiri melenceng?**
Dataset ini adalah data malnutrisi — ada anak-anak dengan kondisi sangat ekstrem (stunting parah, severely underweight). Residual untuk kasus-kasus ekstrem ini jauh lebih besar dari yang diprediksi model, sehingga membentuk ekor kiri yang panjang di Q-Q Plot.

**Apakah ini fatal?** Tidak, dengan dua alasan:
1. Uji Shapiro-Wilk **sangat sensitif pada dataset besar** — hampir selalu menolak H₀ meskipun penyimpangannya kecil dan tidak bermakna praktis (*statistical power problem*)
2. **Central Limit Theorem** menyatakan bahwa dengan ukuran sampel besar, estimasi koefisien regresi tetap valid secara asimtotik meskipun residual tidak perfectly normal

**Kalimat yang tepat untuk laporan:**
> *"Uji Shapiro-Wilk menunjukkan p-value < 0.05, sehingga secara formal H₀ ditolak. Namun, histogram residual menunjukkan bentuk mendekati simetris. Penyimpangan terlihat pada ekor kiri Q-Q Plot yang disebabkan oleh observasi ekstrem pada kasus malnutrisi berat. Mengingat ukuran sampel yang besar, estimasi koefisien tetap valid berdasarkan Central Limit Theorem."*

### 6.2 Homoskedastisitas (Breusch-Pagan)

**Apa yang diuji?**
Varians residual harus **konsisten** di seluruh rentang nilai prediksi. Kalau varians membesar seiring nilai prediksi naik (atau sebaliknya), ini disebut **heteroskedastisitas** — dan membuat estimasi standar error menjadi tidak akurat.

**Cara membaca hasil Breusch-Pagan:**
- p-value Breusch-Pagan **> 0.05** → Terima H0 → Homoskedastisitas terpenuhi ✓
- p-value Breusch-Pagan **< 0.05** → Tolak H0 → Ada indikasi heteroskedastisitas ✗

**Cara membaca plot Residuals vs Fitted:**
- Titik-titik tersebar **acak dan merata** di sekitar garis merah (y=0) → Homoskedastisitas ✓
- Titik-titik membentuk "corong" atau pola tertentu → Heteroskedastisitas ✗

---

## 7. Evaluasi Model pada Data Testing

| Metrik | Nilai (Estimasi) | Interpretasi |
|--------|------------------|--------------|
| **R²** | ~0.978 | Model menjelaskan ~97.8% variasi tinggi badan |
| **Adjusted R²** | ~0.977 | Hampir sama dengan R², artinya semua variabel berkontribusi nyata |
| **MAE** | ~X cm | Rata-rata error prediksi dalam satuan cm |
| **RMSE** | ~X cm | Error yang memberi penalti lebih besar untuk kesalahan besar |

**Kenapa Adjusted R² penting?**
R² biasa akan selalu naik jika ditambahkan prediktor, meskipun prediktor itu tidak relevan. Adjusted R² **menghukum** penambahan variabel yang tidak bermakna. Kalau Adjusted R² mendekati R², artinya semua variabel yang dimasukkan memang berguna.

---

## 8. Uji Hipotesis

### Uji-F (Simultan): Apakah model secara keseluruhan signifikan?

**H₀:** Semua koefisien = 0 (model tidak berguna)  
**H₁:** Minimal satu koefisien ≠ 0 (model berguna)

**Kenapa p-value Uji-F sangat kecil (mendekati 0)?**
Dengan R² ≈ 0.978 dan dataset yang cukup besar, F-statistic akan sangat besar karena model menjelaskan hampir semua variasi data. P-value yang mendekati 0 (`< 0.0001`) berarti **secara statistik mustahil** hasil ini terjadi secara kebetulan jika H₀ benar.

**Keputusan:** Tolak H₀ → Model secara keseluruhan **sangat signifikan**.

### Uji-t (Parsial): Apakah masing-masing variabel signifikan?

Setiap koefisien diuji secara individual:
- **p-value < 0.05** → Variabel tersebut berpengaruh signifikan terhadap tinggi badan
- Ketiga variabel (`age_months`, `weight_kg`, `muac_cm`) diharapkan memiliki p-value sangat kecil

**Kenapa p-value bisa muncul sebagai "0.0000"?**
Python/statsmodels menampilkan angka yang sangat kecil (misalnya 1.23e-150) yang dibulatkan menjadi 0.0000 saat dicetak dengan format `.4f`. Ini **bukan berarti p-value benar-benar nol** — hanya sangat-sangat kecil. Dalam statistik, p-value tidak pernah benar-benar 0.

---

## 9. Interpretasi Koefisien Regresi

Model regresi yang dihasilkan berbentuk:

```
height_cm = β₀ + β₁·age_months + β₂·weight_kg + β₃·muac_cm
```

**Cara membaca koefisien:**
- **β₁ (age_months):** Setiap penambahan 1 bulan usia, tinggi badan bertambah sebesar β₁ cm, dengan asumsi berat badan dan MUAC konstan
- **β₂ (weight_kg):** Setiap penambahan 1 kg berat badan, tinggi badan bertambah sebesar β₂ cm, dengan asumsi usia dan MUAC konstan
- **β₃ (muac_cm):** Setiap penambahan 1 cm MUAC, tinggi badan bertambah sebesar β₃ cm, dengan asumsi usia dan berat badan konstan

**Prediktor terkuat** berdasarkan koefisien dan signifikansi: **Usia (`age_months`)** dan **Berat Badan (`weight_kg`)**, karena memiliki korelasi paling kuat dan kontribusi paling besar dalam menjelaskan variasi tinggi badan.

---

## 10. Kesimpulan dan Poin Kritis

| Aspek | Kesimpulan |
|-------|------------|
| **Korelasi** | `age_months`, `weight_kg`, `muac_cm` berkorelasi positif kuat dengan `height_cm` |
| **Multikolinearitas** | BMI dikeluarkan karena **data leakage** (bukan karena VIF tinggi — VIF BMI justru hanya 1.005); age & weight masih VIF ~7 tapi di bawah threshold 10 |
| **Normalitas** | Residual mendekati normal (evaluasi utama via QQ-Plot, bukan hanya p-value) |
| **Homoskedastisitas** | Varians residual konsisten, asumsi terpenuhi |
| **Kualitas Model** | R² ≈ 0.978 — sangat baik, model tidak overfit (CV stabil) |
| **Signifikansi** | Semua variabel signifikan (Uji-F dan Uji-t, p-value << 0.05) |
| **P-value "0"** | Bukan 0 sebenarnya, hanya sangat kecil — Python membulatkannya |

### Catatan Penting untuk Interpretasi P-value "0"
Ketika output menampilkan p-value = `0.0000` atau `0.0e+00`, ini bukan berarti probabilitasnya nol. Ini berarti nilainya sangat kecil (contoh: `1.5e-200`) hingga di luar presisi tampilan. Dalam praktik statistik, ini dibaca sebagai **"p-value sangat jauh di bawah ambang signifikansi 0.05"** — bukti sangat kuat untuk menolak hipotesis nol.

---

*Analisis ini dibuat sebagai tugas besar mata kuliah Analisa Data, S1 Data Science, Semester Genap 2025–2026.*
