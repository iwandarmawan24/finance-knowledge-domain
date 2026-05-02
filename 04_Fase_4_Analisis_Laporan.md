# Fase 4 — Analisis Laporan Keuangan

**Estimasi waktu:** 1–2 minggu
**Bobot:** Sedang
**Bab buku terkait:** 14, 15, 16

---

## Tujuan Fase Ini

Anda sudah paham cara *generating* laporan keuangan. Sekarang fase ini fokus ke cara **membaca dan menganalisis** laporan tersebut.

Untuk software engineer, fase ini sangat praktis kalau Anda akan bangun:
- **Financial dashboards** (untuk management, investor, customer)
- **Credit scoring engines** (fintech lending)
- **Financial health monitoring** (B2B SaaS, accounting software)
- **Investment analytics** (robo-advisors, brokerage apps)
- **Audit / compliance tools**

Setiap kategori di atas pakai konsep yang akan Anda pelajari di fase ini.

### Output Milestone

Setelah fase ini, Anda harus bisa:
- Hitung dan interpretasi 5+ rasio keuangan utama
- Jelaskan beda horizontal vs vertical analysis
- Baca 10-K / annual report dan tahu di mana cari informasi spesifik
- Jelaskan kenapa "footnotes" dan "MD&A" sering lebih penting dari angka utama

---

## 4.1 Tiga Dimensi Analisis Keuangan

Investor & analis biasanya melihat perusahaan dari **tiga dimensi** utama:

1. **Liquidity** (Likuiditas) — Kemampuan bayar utang jangka pendek
2. **Profitability** (Profitabilitas) — Kemampuan menghasilkan laba
3. **Solvency** (Solvabilitas) / **Activity** (Aktivitas) / **Efficiency** — Kemampuan jangka panjang & efisiensi penggunaan asset

Setiap dimensi punya **set rasio** dan **threshold** yang umum dipakai. Mari bahas satu per satu.

---

## 4.2 Liquidity Ratios — Apakah Bisa Bayar Utang Jangka Pendek?

### Konsep

**Liquidity** = kemampuan perusahaan untuk **convert asset jadi kas** dengan cepat untuk menutup kewajiban jangka pendek (current liabilities).

Penting karena perusahaan yang gak bisa bayar utang jangka pendek = **going concern problem** (keberlangsungan usaha terancam) — bahkan kalau profitable di kertas.

### Current Ratio

```
Current Ratio = Current Assets / Current Liabilities
```

**Interpretasi:**
- Current Ratio > 1: perusahaan punya cukup current asset untuk cover current liabilities
- Current Ratio < 1: red flag — current asset tidak cukup
- Industry standard umumnya 1.5–2.0 dianggap "sehat"
- Terlalu tinggi (misal > 5) bisa berarti perusahaan tidak efisien (terlalu banyak idle cash atau slow-moving inventory)

**Contoh:** Current Assets 120, Current Liabilities 60 → Current Ratio = 2.0.

### Quick Ratio (Acid-Test Ratio)

Lebih konservatif dari Current Ratio — exclude inventory karena susah di-convert ke kas dengan cepat (apalagi dengan harga full):

```
Quick Ratio = (Current Assets − Inventory) / Current Liabilities

atau:

Quick Ratio = (Cash + Marketable Securities + A/R) / Current Liabilities
```

**Interpretasi:**
- Quick Ratio > 1: bisa cover current liabilities tanpa harus jual inventory
- Industry standard: ~1.0 dianggap acceptable, > 1 lebih aman

### Working Capital

```
Working Capital = Current Assets − Current Liabilities
```

Bukan rasio (dalam satuan rupiah/dolar), tapi indikator langsung. Positif = kondisi liquid. Negatif = potensi cash crunch.

### Cash Ratio

Paling konservatif — hanya hitung kas sebenarnya:

```
Cash Ratio = (Cash + Cash Equivalents) / Current Liabilities
```

Jarang dipakai sebagai standard, tapi berguna untuk distressed analysis.

### Software Engineer's Mental Model

> Liquidity ratios adalah **point-in-time metrics** dari Balance Sheet. Sederhana dihitung — semua data sudah ada di balance sheet. Yang lebih kompleks: tracking perubahan dari waktu ke waktu (time series), benchmarking ke industry average, dan setting alert thresholds.
>
> Untuk lending/credit scoring software, liquidity ratios adalah **input feature** ke scoring model.

---

## 4.3 Profitability Ratios — Seberapa Untung?

### Konsep

**Profitability** = kemampuan perusahaan menghasilkan laba relatif terhadap revenue, asset, atau equity.

Berbeda dari sekadar "berapa untung-nya" (absolute number) — rasio profitability di-normalize jadi bisa dibandingkan antar perusahaan dengan ukuran berbeda.

### Margin Ratios — Persentase dari Revenue

#### Gross Profit Margin

```
Gross Margin = Gross Profit / Revenue × 100%
            = (Revenue − COGS) / Revenue × 100%
```

Indikator efisiensi production / pricing power.

**Benchmarks (rough):**
- Software/SaaS: 70–90% (sangat tinggi karena marginal cost rendah)
- Retail: 20–40%
- Grocery: 5–15% (margin sangat tipis, volume tinggi)

#### Operating Margin

```
Operating Margin = Operating Income / Revenue × 100%
                = (Gross Profit − Operating Expenses) / Revenue × 100%
```

Indikator efisiensi keseluruhan operasi (after sales, marketing, G&A).

#### Net Profit Margin

```
Net Margin = Net Income / Revenue × 100%
```

Ultimate bottom-line efficiency. Setelah semua biaya, bunga, dan pajak.

### Return Ratios — Profit Relatif ke Capital

#### Return on Assets (ROA)

```
ROA = Net Income / Total Assets × 100%
```

Seberapa efektif perusahaan generate profit dari asset-nya. Berguna untuk compare bisnis capital-intensive vs asset-light.

#### Return on Equity (ROE)

```
ROE = Net Income / Shareholders' Equity × 100%
```

Return untuk shareholders. Salah satu metric paling sering dilihat investor.

**Catatan:** ROE bisa menyesatkan kalau perusahaan high-leverage (banyak utang). Banyak debt → equity rendah → ROE tinggi secara artificial.

#### Return on Invested Capital (ROIC)

```
ROIC = NOPAT / Invested Capital
       (NOPAT = Net Operating Profit After Tax)
       (Invested Capital = Total Debt + Equity)
```

Lebih sophisticated dari ROE — measure return atas semua capital (debt + equity), bukan hanya equity.

### EPS (Earnings Per Share) — Sudah dibahas Fase 3B

```
Basic EPS = Net Income / Average Shares Outstanding
```

### Software Engineer's Mental Model

> Profitability metrics = **derived KPIs** yang sering jadi headline di dashboard. Mostly straightforward division. Yang menantang: **time series**, **benchmarking against industry**, dan **disaggregation** (ROE by segment, gross margin by product line).

---

## 4.4 Activity / Efficiency Ratios — Seberapa Efisien?

### Konsep

**Activity ratios** mengukur seberapa efisien perusahaan menggunakan asset-nya untuk generate revenue.

### Inventory Turnover

```
Inventory Turnover = COGS / Average Inventory
```

Berapa kali per tahun inventory di-replace. Tinggi = bisnis cepat (good). Rendah = inventory menumpuk (bad).

```
Days Inventory on Hand = 365 / Inventory Turnover
```

Berapa hari rata-rata inventory disimpan sebelum dijual.

**Benchmarks:**
- Grocery: 15–30 hari
- Apparel/Fashion: 60–90 hari
- Heavy machinery: 180+ hari

### Accounts Receivable Turnover

```
A/R Turnover = Net Credit Sales / Average A/R
```

Berapa kali per tahun A/R di-collect.

```
Days Sales Outstanding (DSO) = 365 / A/R Turnover
```

Berapa hari rata-rata customer bayar setelah invoice.

**Insight:** DSO tinggi = collection lambat = cash flow problem potensial.

### Accounts Payable Turnover

```
A/P Turnover = Total Purchases (or COGS) / Average A/P
```

```
Days Payables Outstanding (DPO) = 365 / A/P Turnover
```

Berapa hari rata-rata perusahaan bayar supplier. Tinggi = pakai supplier credit lebih lama (good for cash flow, asal supplier OK).

### Cash Conversion Cycle (CCC)

```
CCC = DSO + Days Inventory on Hand − DPO
```

Berapa hari kas tertahan di operating cycle. Pendek = efisien. Bahkan bisa **negatif** untuk bisnis seperti Amazon — collect dari customer cepat, simpan inventory minimal, bayar supplier lambat → suppliers effectively financing the business.

### Asset Turnover

```
Asset Turnover = Revenue / Average Total Assets
```

Berapa rupiah revenue per rupiah asset. Tinggi = asset efisien.

### Software Engineer's Mental Model

> Activity ratios sering pakai **average** (avg of begin and end balance), bukan point-in-time. Implication untuk software: dashboard harus support time-period selection dan compute average correctly.
>
> Untuk SaaS analytics tools (Stripe Sigma, ChartMogul, dll), CCC dan DSO adalah core metrics yang ditampilkan untuk founders.

---

## 4.5 Solvency / Leverage Ratios — Apakah Bisa Survive Jangka Panjang?

### Konsep

**Solvency** = kemampuan perusahaan memenuhi kewajiban **jangka panjang**. Berbeda dari liquidity (jangka pendek).

Banyak utang = leverage tinggi = potensial profit besar tapi juga risk besar.

### Debt-to-Equity Ratio

```
D/E Ratio = Total Liabilities / Shareholders' Equity
```

(atau pakai Total Debt instead of Total Liabilities — definisi bervariasi)

**Interpretasi:**
- D/E < 1: equity > debt (conservative)
- D/E = 1: 50/50 capital structure
- D/E > 2: highly leveraged (risky kecuali industri-nya emang gitu, misal banking)

### Debt-to-Assets Ratio

```
Debt-to-Assets = Total Liabilities / Total Assets
```

Seberapa besar persentase asset yang dibiayai utang.

### Interest Coverage Ratio (Times Interest Earned)

```
Interest Coverage = Operating Income (EBIT) / Interest Expense
```

Berapa kali operating income bisa cover bunga. Tinggi = aman. < 1.5 = warning. < 1 = pasti gak bisa bayar bunga.

### Software Engineer's Mental Model

> Solvency ratios penting untuk **credit scoring**, **bond rating algorithms**, dan **bankruptcy prediction models** (mis. Altman Z-score). Untuk fintech yang melakukan lending, ini adalah core inputs.

---

## 4.6 Vertical & Horizontal Analysis

Selain ratios, ada dua metode **comparative analysis** yang umum:

### Vertical Analysis (Common-Size Analysis)

Ekspresikan setiap line item sebagai **persentase** dari satu base figure.

**Untuk Income Statement:** semua di-express sebagai % of Revenue.
```
Revenue                    100%
COGS                       -60%
Gross Profit                40%
Operating Expenses         -25%
Operating Income            15%
Tax                         -3%
Net Income                  12%
```

**Untuk Balance Sheet:** semua di-express sebagai % of Total Assets.

**Manfaat:** Bisa compare perusahaan dengan ukuran berbeda. Apple vs startup tahun pertama, kalau dilihat "%-nya" bisa apple-to-apple comparison.

### Horizontal Analysis (Trend Analysis)

Bandingkan figure across **multiple periods** untuk lihat trend.

```
                Year 1     Year 2     Year 3     Year 4
Revenue         100        110        125        130
% Change        ─          +10%       +13.6%     +4%
```

**Manfaat:** Lihat growth trajectory, identify turning points, spot anomalies.

### Software Engineer's Mental Model

> Vertical & horizontal analysis = **transformation/aggregation queries** atas time-series financial data. Most BI tools support natively (pivot tables, common-size views). Building custom: just SQL/dataframe operations.
>
> Yang sering missed: anomaly detection across periods. Kalau gross margin tiba-tiba turun 10pp dalam satu kuartal, itu signal — software analytics yang bagus harus auto-flag.

---

## 4.7 Annual Report (10-K) — Anatomi

Untuk perusahaan publik US, laporan tahunan yang difile ke SEC disebut **Form 10-K**. Untuk perusahaan publik Indonesia, bentuk-nya **Laporan Tahunan** ke OJK & BEI. Struktur-nya mirip secara konsep.

### Section Utama 10-K

1. **Part I — Business Overview**
   - Item 1: Business — apa yang perusahaan kerjakan
   - Item 1A: Risk Factors — risiko material yang dihadapi
   - Item 2: Properties — properti yang dimiliki
   - Item 3: Legal Proceedings — perkara hukum yang sedang berjalan

2. **Part II — Financial Information**
   - Item 5: Market for Registrant's Common Equity
   - Item 7: **Management's Discussion & Analysis (MD&A)** ⭐ paling penting setelah financial statements
   - Item 8: **Financial Statements & Supplementary Data** ⭐ inti dokumen
   - Item 9A: Controls & Procedures (termasuk SOX compliance)

3. **Part III — Governance**
   - Directors, executive compensation, related-party transactions

4. **Part IV — Exhibits & Schedules**

### Komponen yang Sering Underrated

#### Risk Factors (Item 1A)

Daftar risiko material yang bisa berdampak ke perusahaan. Sering panjang (puluhan halaman). **Treasure trove** bagi analyst — perusahaan harus disclose hal-hal yang kadang tidak mereka sukai.

#### Management's Discussion & Analysis (MD&A)

Narasi manajemen menjelaskan financial results: kenapa revenue naik/turun, perubahan strategi, outlook. Ini adalah **konteks** yang membuat angka jadi cerita. **Banyak insight ada di sini**, bukan di angka mentah.

#### Footnotes / Notes to Financial Statements

Penjelasan detail yang mendukung angka di financial statements:
- Significant accounting policies (metode depresiasi, inventory, dll)
- Detail breakdown of major accounts (PP&E by category, debt by maturity)
- Off-balance-sheet items
- Subsequent events
- Segment reporting
- Tax detail

**Insight:** "The devil is in the footnotes." Banyak fraud kasus historis yang bisa ke-detect kalau pembaca jeli baca footnotes. Enron, WorldCom, dll — tanda-tanda awal sudah ada di disclosures.

### Software Engineer's Mental Model

> 10-K adalah **structured document** dengan format yang sangat terstandar. SEC EDGAR (database) dan tools seperti **XBRL** (eXtensible Business Reporting Language) memungkinkan parsing programmatic.
>
> Untuk financial analytics tools, scraping dan parsing 10-K secara otomatis adalah common task. Tools seperti FactSet, S&P Capital IQ, Bloomberg punya pipeline dedicated untuk ini.

---

## 4.8 Praktik Analisis: Dari Angka ke Insight

### Framework Analisis 5-Langkah

1. **Establish context** — Industri apa? Phase apa (growth/mature/declining)? Geographic market?
2. **Read MD&A first** — pahami narrative manajemen sebelum dive ke angka
3. **Compute key ratios** — liquidity, profitability, solvency, activity
4. **Compare** — vs prior periods (horizontal), vs industry average, vs key competitors
5. **Spot anomalies** — apa yang berubah significantly? Apakah ada penjelasan di footnotes?

### Common Red Flags

- Net income tinggi tapi cash flow operating rendah/negatif
- A/R tumbuh jauh lebih cepat dari revenue (collection problem atau channel stuffing?)
- Inventory tumbuh jauh lebih cepat dari sales (slow-moving stock)
- Repeated "one-time" items (kalau muncul tiap tahun, bukan one-time)
- Frequent change of auditor or CFO
- Footnotes yang vague atau membingungkan
- Aggressive revenue recognition (booking revenue untuk service yang belum di-deliver)

### Software Engineer's Mental Model

> Untuk dashboard / analytics product, framework di atas bisa di-encode jadi **automated checks**:
> - Auto-compute ratios
> - Compare to thresholds (configurable per industry)
> - Flag anomalies (statistical outliers vs historical or peers)
> - Alert kalau red flag patterns muncul
>
> Pasar untuk software ini besar: investor analytics (S&P, Moody's), audit (Big 4 dengan AI tools), credit scoring, dan internal CFO dashboards.

---

## Studi Kasus

**Skenario:** Anda bangun MVP "Financial Health Score" untuk lending fintech B2B di Indonesia. Borrower adalah UMKM yang submit financial statements. PM minta Anda design scoring algorithm.

**Pertanyaan:**

1. Pilih 5 rasio yang Anda akan jadikan input ke scoring model. Jelaskan kenapa dipilih.

2. Untuk setiap rasio, sebutkan threshold "healthy" yang Anda akan pakai (gunakan judgment based on common benchmarks).

3. Apa weight (bobot) yang Anda akan kasih untuk tiap rasio? Mengapa? (Hint: untuk lending, prioritas-nya berbeda dari investment scoring.)

4. Selain rasio numerik, apa data kualitatif lain yang Anda perlu untuk scoring yang accurate? Bagaimana Anda akan capture-nya?

5. Bagaimana Anda akan handle perusahaan yang belum punya banyak history (misal baru 1 tahun beroperasi)?

**Jawaban contoh:**

1. Pilihan rasio (untuk lending):
   - **Current Ratio** — kemampuan bayar utang jangka pendek (lender utama concern)
   - **Debt-to-Equity** — leverage existing
   - **Interest Coverage** — kemampuan service utang
   - **Days Sales Outstanding** — kualitas A/R / cash conversion
   - **Net Profit Margin** atau **EBITDA Margin** — sustainability profitability

2. Thresholds (rough):
   - Current Ratio: > 1.5 healthy, 1.0–1.5 caution, < 1.0 risk
   - D/E: < 1 conservative, 1–2 moderate, > 2 high-risk
   - Interest Coverage: > 3 healthy, 1.5–3 caution, < 1.5 risk
   - DSO: < 45 hari healthy (depends on industri), 45–90 caution, > 90 risk
   - Net Margin: > 10% healthy, 5–10% moderate, < 5% thin

3. Bobot untuk lending (kemungkinan):
   - Interest Coverage 30% (paling langsung relevant — bisa bayar bunga gak?)
   - Current Ratio 25% (liquidity short-term)
   - D/E 20% (current leverage)
   - DSO 15% (cash conversion)
   - Net Margin 10% (sustainability)

   Untuk equity investor, bobot akan beda — Net Margin & ROE lebih dominan.

4. Data kualitatif lain:
   - Industri (benchmark berbeda per industri)
   - Lama beroperasi
   - Customer concentration (1 customer dominasi 80% revenue = risk)
   - Quality of management (ada CFO bersertifikasi? auditor reputable?)
   - Bank statement analysis (untuk verifikasi dengan financial statements)
   - Tax filing history (compliance indicator)

5. Untuk perusahaan young:
   - Pakai bank statement analysis lebih heavy (lebih real-time)
   - Personal credit score founder (relevant di SME lending)
   - Industri benchmark sebagai default
   - Lower lending limit + faster review cycle

---

## Latihan Refleksi *(Tulis Jawaban Anda)*

1. **Real reading exercise.** Pilih satu perusahaan publik Indonesia (BCA, Telkom, Unilever Indonesia, GoTo, BBRI). Download annual report-nya. Hitung 5 rasio utama (Current Ratio, Quick Ratio, Net Margin, ROE, D/E). Bandingkan dengan kompetitor di industri sama. Apa yang Anda temukan?

2. **MD&A reading.** Dari laporan tahunan yang sama di poin (1), baca MD&A. Apa narrative-nya? Apakah angka match dengan story manajemen? Catat 1 hal yang menarik atau aneh.

3. **Design dashboard.** Bayangkan Anda design dashboard untuk founder startup yang ingin track financial health. Komponen apa yang Anda akan show di "above the fold" (paling atas, paling visible)? Mengapa? Apakah berbeda dari dashboard untuk investor?

4. **Anomaly detection thinking.** Kalau Anda implement automated alert untuk financial dashboard, apa 5 anomali yang Anda akan auto-flag? Berikan threshold (rough) untuk masing-masing.

5. **Industry-specific.** Pilih satu industri (banking, tech/SaaS, manufacturing, retail). Rasio mana yang **paling penting** untuk industri itu, dan rasio mana yang relatif **kurang penting**? Mengapa?

---

## Self-Check Quiz

Target: minimal 7/10 benar.

1. Apa beda Current Ratio dan Quick Ratio? Kenapa Quick Ratio dianggap lebih konservatif?

2. Sebutkan 3 margin ratios di Income Statement, dari "atas" ke "bawah" statement.

3. Mengapa ROE bisa misleading untuk perusahaan yang highly leveraged?

4. Apa itu Cash Conversion Cycle (CCC), dan kenapa bisa negatif untuk perusahaan seperti Amazon?

5. Beda vertical analysis dan horizontal analysis dengan satu kalimat masing-masing.

6. Apa itu MD&A dan kenapa investor sebaiknya baca section ini?

7. Sebutkan 3 red flags yang bisa kelihatan saat baca laporan keuangan.

8. Untuk industry SaaS, gross margin yang sehat berkisar di range berapa? Untuk grocery?

9. Kenapa "footnotes" di laporan keuangan sering lebih informatif dari angka utama?

10. Apa itu XBRL?

### Kunci Jawaban

1. Current Ratio = Current Assets / Current Liabilities. Quick Ratio = (Current Assets − Inventory) / Current Liabilities. Quick lebih konservatif karena exclude inventory yang susah di-convert ke kas dengan cepat (mungkin harus discount besar untuk dijual cepat).

2. Gross Margin (Revenue − COGS) → Operating Margin (after operating expenses) → Net Margin (after all expenses, interest, tax).

3. ROE = Net Income / Equity. High leverage → equity rendah secara absolute → ROE tinggi secara matematis, tapi ini karena financial engineering bukan operational excellence. Bisa hide risk (high debt = high vulnerability to downturn).

4. CCC = DSO + Days Inventory − DPO. Berapa hari kas tertahan di operating cycle. Bisa negatif kalau perusahaan: collect dari customer dengan cepat (low DSO), simpan inventory minimal (low DI), tapi bayar supplier lama (high DPO). Suppliers efektif financing the business.

5. Vertical: setiap line di-express sebagai % dari base (Revenue untuk IS, Total Assets untuk BS). Horizontal: bandingkan figure across multiple periods untuk lihat trend.

6. Management's Discussion & Analysis — narrative manajemen menjelaskan results, kontekstualisasi angka, share strategy & outlook. Investor sebaiknya baca karena angka tanpa konteks bisa misleading; MD&A kasih story dan management's perspective.

7. Contoh: net income tinggi tapi cash flow operating rendah; A/R tumbuh jauh lebih cepat dari revenue; inventory menumpuk; "one-time" items yang muncul setiap tahun; frequent CFO/auditor change; footnotes vague.

8. SaaS: 70–90% (sangat tinggi — marginal cost serve customer kecil). Grocery: 5–15% (sangat tipis — high volume low margin business model).

9. Footnotes berisi: significant accounting policies (metode mana yang dipakai), breakdown detail, off-balance-sheet items, subsequent events, segment data. Banyak fraud kasus historis (Enron dll) tanda-tandanya muncul di footnotes sebelum di headline numbers.

10. eXtensible Business Reporting Language. Standard XML-based untuk financial reporting yang memungkinkan automated parsing & analysis. SEC require XBRL filing untuk perusahaan publik US.

---

## Bridge ke Fase 5

Anda sekarang sudah punya **toolkit lengkap** untuk membaca dan menganalisis laporan keuangan. Untuk mayoritas use case di software finance, Anda sudah cukup.

Fase 5 adalah **opsional** dan **sesuai kebutuhan**. Berisi topik lanjutan:
- Business combinations (M&A) — kalau bangun software M&A / consolidation
- Income taxes (deferred tax) — kalau bangun tax software
- Lease accounting — kalau bangun real estate / leasing software
- Reporting changes & error correction — kalau bangun audit / version control
- **Accounting shenanigans (fraud)** — penting untuk semua engineer fintech, terutama compliance/fraud detection
- Industri-specific accounting — sesuai bidang spesifik

Pilih sesuai bidang Anda. Tidak perlu baca semua secara berurutan.

➡️ Lanjut ke `05_Fase_5_Topik_Lanjutan.md`
