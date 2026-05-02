# Fase 5 — Topik Lanjutan (Opsional)

**Estimasi waktu:** Sesuai kebutuhan (1–4 minggu, pilih topik)
**Bobot:** Variatif
**Bab buku terkait:** 17, 18, 19, 20, 21, 22

---

## Tujuan Fase Ini

Fase ini berbeda dari fase sebelumnya: **tidak perlu dibaca semua, dan tidak harus berurutan.** Pilih topik berdasarkan domain target Anda.

| Topik | Relevan untuk |
|-------|---------------|
| 5.1 Business Combinations / M&A | Software M&A, consolidation, holding company tools |
| 5.2 Income Taxes (Deferred Tax) | Tax software, ERP yang handle multi-jurisdiction |
| 5.3 Lease Accounting | Real estate, fleet management, leasing platforms |
| 5.4 Reporting Changes & Error Correction | Audit software, accounting platforms |
| 5.5 **Accounting Shenanigans / Fraud** | **WAJIB untuk semua fintech engineer** |
| 5.6 Industry-Specific Accounting | Sesuai industri Anda |

### Output Milestone

Setelah fase ini (untuk topik yang Anda pilih), Anda harus bisa:
- Recognize konsep & terminology saat ngobrol dengan akuntan/regulator
- Tahu kapan butuh dedicated module di software vs handle generically
- Identify common pitfalls di domain spesifik

---

# 5.1 Business Combinations / M&A Accounting

## Konsep

Saat satu perusahaan mengakuisisi perusahaan lain, **bagaimana mencatat transaksi ini di pembukuan acquirer?**

### Terminologi

- **Acquirer** / **Parent** — perusahaan yang membeli
- **Acquiree** / **Target** / **Subsidiary** — perusahaan yang dibeli
- **Consolidation** — penggabungan financial statements parent + subsidiaries jadi satu set
- **Goodwill** — excess yang dibayar acquirer di atas fair value asset bersih target

### Acquisition Method (Standard Sekarang)

Sejak 2009 (US GAAP) dan IFRS 3, hampir semua acquisition pakai **acquisition method**:

1. **Identify acquirer** — pihak yang gain control (umumnya pakai > 50% voting rights)
2. **Determine acquisition date** — saat control formal berpindah
3. **Recognize identifiable assets & liabilities** dari target at **fair value**
4. **Recognize goodwill** atau bargain purchase gain

### Goodwill — Apa & Mengapa

Misal Acquirer bayar 100 milyar untuk acquire Target. Fair value identifiable net assets Target = 70 milyar.

Selisih 30 milyar = **Goodwill** (asset di-record di Balance Sheet Acquirer).

Apa yang di-represent goodwill?
- Brand value
- Customer relationships
- Workforce
- Synergies expected dari combination
- Yang bisa diukur tapi gak bisa di-allocate ke specific asset

### Goodwill Impairment Testing

Goodwill **tidak di-amortize** (sejak ~2001). Tapi setiap tahun harus di-test untuk impairment:
- Hitung fair value reporting unit
- Kalau fair value < carrying value (termasuk goodwill), recognize **impairment loss**
- Dampak: expense besar di Income Statement, asset turun di Balance Sheet

Contoh klasik: AOL-Time Warner merger 2001 → goodwill impairment $99 billion di 2002 (terbesar dalam sejarah).

### Consolidated Financial Statements

Setelah acquisition, parent menerbitkan **consolidated financial statements**:
- Parent + subsidiary di-combine menjadi satu Balance Sheet, Income Statement, Cash Flow Statement
- Internal transactions (parent jual ke subsidiary, dan sebaliknya) di-eliminate
- **Non-controlling interest (NCI)** — kalau parent gak own 100%, sisa portion di-show separately

### Software Engineer's Mental Model

> Consolidation = **multi-entity aggregation** dengan **elimination logic**. Software finance untuk multi-entity (NetSuite, SAP, Oracle, Workday) punya dedicated consolidation modules. Yang complex:
> - Foreign currency translation (kalau subsidiary di luar negeri)
> - Eliminating intercompany transactions
> - Calculating NCI
> - Handling acquisition date setup
>
> Untuk holding company / private equity, ini bread-and-butter feature.

---

# 5.2 Income Taxes — Deferred Tax

## Konsep

Pajak penghasilan (income tax) seharusnya straightforward — perusahaan untung X, pajak Y%.

Tapi: **income di "buku pajak"** sering berbeda dari **income di "buku akuntansi"**. Karena aturan pajak (UU pajak) dan aturan akuntansi (GAAP/IFRS) bisa beda dalam:
- Timing pengakuan revenue/expense
- Apa yang boleh di-deduct
- Metode depresiasi yang diizinkan

Perbedaan ini menciptakan **deferred tax**.

### Permanent vs Temporary Differences

**Permanent differences:** beda yang tidak akan reverse di masa depan. Contoh: dividen tertentu yang tax-exempt.

**Temporary differences:** beda timing — akan reverse di periode mendatang. Contoh: depresiasi pakai straight-line di buku akuntansi, declining balance untuk pajak.

### Deferred Tax Asset (DTA)

Saat **paying more tax now, less tax later**. Dicatat sebagai asset karena akan reduce future tax.

Contoh: pajak melarang deduct expense tertentu sekarang (jadi tax now lebih tinggi), tapi nanti boleh deduct.

### Deferred Tax Liability (DTL)

Saat **paying less tax now, more tax later**. Dicatat sebagai liability.

Contoh klasik: depresiasi pakai metode accelerated untuk pajak (lower tax now), tapi straight-line untuk akuntansi (higher tax later as catch-up).

### Effective Tax Rate vs Statutory Rate

- **Statutory tax rate** — tarif resmi UU (Indonesia: 22% untuk umum, 0.5% PPh Final UMKM, dll)
- **Effective tax rate** = Income Tax Expense / Pre-tax Income — tarif aktual perusahaan

Beda biasanya karena permanent differences, tax credits, foreign income.

### Software Engineer's Mental Model

> Tax accounting adalah salah satu domain paling kompleks di software finance. Dedicated industry: TaxJar, Avalara, OnlinePajak (Indonesia), Klikpajak. Punya nuansa per jurisdiksi:
> - Multiple jurisdictions (US: federal + state + local; Indonesia: PPh, PPN, PPnBM)
> - Complex rules per jurisdiction
> - Frequent changes in regulations
> - Audit trail requirements untuk tax authority
>
> Kalau Anda design accounting software, jangan buat tax module sendiri kecuali tax adalah core product. Better: integrasi dengan dedicated tax software via API.

---

# 5.3 Lease Accounting

## Konsep

Lease = perjanjian sewa aset. Misalnya perusahaan sewa gedung kantor 5 tahun.

**Pertanyaan akuntansi:** Apakah ini di-treat sebagai asset perusahaan, atau hanya rental expense bulanan?

### Pre vs Post 2018-2019 Reform

Sebelum reform (ASC 842 di US, IFRS 16 internasional, efektif ~2019):
- **Operating lease** — di-expense bulanan, tidak di-capitalize. Off-balance-sheet.
- **Capital lease / Finance lease** — di-capitalize sebagai asset + liability

Pre-reform problem: banyak perusahaan structure lease sebagai operating lease untuk hide leverage. Airlines, retailers (toko-toko), dll punya massive off-balance-sheet obligations.

### Setelah Reform

Sejak ASC 842 / IFRS 16:
- **Hampir semua lease > 12 bulan harus di-capitalize.** Recognize:
  - **Right-of-Use (ROU) asset** di Balance Sheet (asset)
  - **Lease liability** di Balance Sheet (liability)
- Operating lease klasifikasi masih ada di US GAAP (untuk Income Statement presentation), tapi sudah on-balance-sheet
- IFRS 16 lebih radikal — single model (semua lease = finance lease style)

Dampak: banyak perusahaan retail US "tiba-tiba" punya billions of ROU assets dan lease liabilities di balance sheet 2019. Bukan karena kondisi berubah — karena spec berubah.

### Software Engineer's Mental Model

> Lease accounting butuh **scheduler** (bayar bulanan, ada eskalasi, ada renewal options) plus **PV calculation** (lease liability = present value of future lease payments). Software dedicated: LeaseQuery, Visual Lease, dll.
>
> Pelajaran umum: **regulatory change can be massive engineering effort.** Saat ASC 842 efektif, ribuan perusahaan harus catalog & capitalize ratusan lease yang sebelumnya hanya di rental expense. Engineer di sektor finance harus prepare untuk regulatory change cycles.

---

# 5.4 Reporting Changes & Error Correction

## Konsep

Apa yang dilakukan kalau:
- Perusahaan ganti metode akuntansi (mis. dari FIFO ke weighted average)?
- Estimasi berubah (mis. useful life equipment dari 5 tahun jadi 7 tahun)?
- Ada error di laporan periode lalu?

### Tiga Tipe Perubahan

#### 1. Change in Accounting Principle

Ganti metode (mis. inventory FIFO → weighted average; depresiasi straight-line → declining balance).

**Treatment:** **Retrospective** umumnya — re-state semua periode prior yang dilaporkan, seolah metode baru selalu dipakai.

#### 2. Change in Accounting Estimate

Estimasi berubah (mis. useful life, salvage value, allowance for doubtful accounts).

**Treatment:** **Prospective** — apply ke periode current dan future. Tidak ada re-statement prior periods.

#### 3. Error Correction

Material error di laporan periode lalu.

**Treatment:** **Restatement** of prior periods, plus disclosure (kadang hire forensic accountant).

### Mengapa Ini Penting untuk Engineer

**Audit trail!** Kalau software membolehkan edit/delete historical financial data, ini melanggar prinsip akuntansi dan kemungkinan illegal untuk perusahaan publik (Sarbanes-Oxley di US, similar laws di banyak negara).

Software finance harus:
- Immutable journal entries (sekali posted, tidak bisa diedit/dihapus)
- Reversal/adjusting entries pakai entry baru
- Audit log lengkap (siapa, kapan, apa, kenapa)
- Period locking (tidak boleh modify periode yang sudah closed)

### Software Engineer's Mental Model

> Audit trail di software accounting bukan optional feature — ini **core requirement** untuk compliance. Pattern wajib:
> - Append-only data model
> - Version control / history per record
> - Logical deletion (soft delete) saja, tidak hard delete
> - Period closing dengan locking
> - User attribution & timestamping setiap action
>
> Spirit yang sama dengan event sourcing, Git, atau blockchain. Akuntansi sudah praktik prinsip ini sejak abad ke-15.

---

# 5.5 Accounting Shenanigans (Fraud) — WAJIB untuk Fintech Engineer

## Konsep

**Shenanigan** adalah istilah informal untuk manipulasi laporan keuangan — bisa legal-tapi-misleading sampai outright fraud.

Untuk engineer fintech, terutama yang kerja di **fraud detection, audit tech, atau credit scoring**, memahami pola-pola ini krusial.

### Mengapa Perusahaan Melakukan Shenanigan

Tekanan untuk:
- Hit earnings target untuk bonus eksekutif
- Maintain stock price (untuk perusahaan publik)
- Memenuhi covenant pinjaman bank
- Avoid kelihatan distress
- Pump valuation untuk fundraising / acquisition

### Pola-pola Umum

#### 1. Premature Revenue Recognition

Recognize revenue sebelum benar-benar earned. Contoh: shipping product di akhir kuartal padahal belum ada order final, lalu accept return di kuartal berikutnya.

**Detection signal:** A/R tumbuh jauh lebih cepat dari revenue.

#### 2. Channel Stuffing

Ship product berlebihan ke distributor di akhir period (bukan ke end customer) untuk inflate revenue. Distributor return barang next period.

**Detection signal:** Inventory di distributor menumpuk; sales return tinggi periode berikutnya.

#### 3. Capitalizing Operating Expenses

Treat expense sebagai asset (capitalize) untuk delay recognition. Contoh klasik: WorldCom capitalize line cost sebagai asset → boost income & balance sheet.

**Detection signal:** Capital expenditure tumbuh lebih cepat dari yang make sense untuk industri; comparison to peers menunjukkan PP&E unusual.

#### 4. Off-Balance-Sheet Liabilities

Hide kewajiban di entitas terpisah (Special Purpose Entity — SPE). Contoh klasik: Enron pakai SPEs untuk hide debt.

**Detection signal:** Footnotes mention SPE atau "variable interest entities" yang mencurigakan; relationship dengan parties yang related.

#### 5. Cookie Jar Reserves

Buat reserves berlebihan di periode bagus (kurangi income), lalu release reserves di periode buruk (boost income). Secara efek: smoothing earnings.

**Detection signal:** Reserves yang fluctuate suspicious; konsisten "small beat" earnings forecast.

#### 6. Round-Trip Transactions

Dua perusahaan saling beli untuk inflate revenue keduanya, tanpa actual economic substance.

**Detection signal:** Major customer juga major supplier; transaksi bilateral suspicious.

#### 7. Aggressive Estimate Manipulation

Manipulasi estimasi (allowance for doubtful accounts, warranty reserves, useful life) untuk mempengaruhi current period income.

**Detection signal:** Allowance % yang anomalis vs industry; perubahan estimasi yang convenient timing.

#### 8. Misclassification

Mis-classify items antara operating dan non-operating untuk inflate operating income (yang lebih dilihat investor).

**Detection signal:** Frequent "one-time items" classified as non-operating; kalau muncul setiap tahun, bukan one-time.

### Detection Toolkit

#### Beneish M-Score

Model statistik (1999) untuk detect earnings manipulation, pakai 8 variabel keuangan:
- Days Sales in Receivables Index
- Gross Margin Index
- Asset Quality Index
- Sales Growth Index
- Depreciation Index
- SG&A Index
- Leverage Index
- Total Accruals to Total Assets

M-Score > -1.78 → indikasi manipulasi. Tidak perfect, tapi useful screening tool.

#### Altman Z-Score

Untuk **bankruptcy prediction**, bukan fraud per se, tapi related:
- Z-Score < 1.81 → distress likely
- Z-Score > 2.99 → safe zone

### Software Engineer's Mental Model

> Fraud detection software sangat banyak peluang. Patterns:
> - Anomaly detection across time series & peers (statistical)
> - Network analysis (related-party transactions, round-trip)
> - NLP analysis of footnotes & MD&A (changes in tone, vagueness)
> - Predictive models (Beneish, custom ML)
>
> Big 4 audit firms invest heavily di sini. Startup space: Trullion, Mindbridge, AppZen, dll. Untuk fintech lending Indonesia, ini relevan untuk credit underwriting (deteksi financial statements yang manipulated).

### Studi Kasus Sejarah (Wajib Tahu)

- **Enron (2001)** — SPE-based off-balance-sheet liabilities, mark-to-market manipulation. Result: bankruptcy, Arthur Andersen (auditor) ditutup, Sarbanes-Oxley Act ditetapkan.
- **WorldCom (2002)** — capitalized operating expenses ($11 billion). Largest accounting fraud at time.
- **Lehman Brothers (2008)** — Repo 105 transactions untuk window-dress balance sheet sebelum quarter end.
- **Wirecard (2020)** — €1.9 billion "missing" cash di Asian bank accounts. Murni invented.
- **Indonesia: Garuda Indonesia (2018-2019)** — Revenue prematurely recognized untuk PT Mahata Aero Teknologi (USD 240 juta, padahal belum diterima).
- **Indonesia: Jiwasraya (2018-2020)** — Mismarking investments, Ponzi-scheme-like structure.

---

# 5.6 Industry-Specific Accounting

Industri berbeda punya nuansa berbeda. Pilih yang relevan dengan Anda.

## 5.6.1 Banking

- **Loan loss provisions** — estimasi kerugian dari loan yang akan default. Material judgment area. (CECL di US sejak 2020 — Current Expected Credit Loss model.)
- **Net Interest Margin (NIM)** — beda interest income (dari loan) dan interest expense (ke depositor). Core metric.
- **Capital adequacy ratios** — Basel framework (Tier 1, Tier 2 capital). Regulatory requirement.
- **Mark-to-market** — investments di-revalue based on market price (different categories: trading, available-for-sale, held-to-maturity).

## 5.6.2 Insurance

- **Premium recognition** — premi insurance di-earn over policy period (deferred revenue pattern).
- **Loss reserves** — estimasi kerugian dari claim yang sudah terjadi tapi belum dibayar (IBNR — Incurred But Not Reported).
- **Reinsurance** — insurance company beli insurance dari reinsurer.
- **Combined ratio** = (Losses + Expenses) / Premiums. < 100% = profitable underwriting; > 100% = loss.

## 5.6.3 Software / SaaS

- **Revenue recognition** — paling kompleks. Subscription, multi-element, usage-based, professional services. ASC 606 step 4 & 5 kritis.
- **Deferred revenue** — bisa sangat besar (multi-year prepayments).
- **R&D capitalization** — di IFRS, sebagian R&D bisa di-capitalize (development phase). US GAAP umumnya expense.
- **Customer acquisition cost amortization** — kalau pakai ASC 606, sebagian customer acquisition cost bisa di-capitalize sebagai asset.
- **Key SaaS metrics:** ARR (Annual Recurring Revenue), MRR, NRR (Net Revenue Retention), CAC, LTV, churn rate. Bukan GAAP metrics, tapi standard di industri.

## 5.6.4 E-commerce / Marketplace

- **Gross vs Net revenue** — kapan platform recognize gross merchandise volume sebagai revenue (acting as principal) vs hanya commission (acting as agent)? Big judgment under ASC 606.
- **GMV (Gross Merchandise Volume)** — non-GAAP metric, sering jadi headline.
- **Payment gateway fees, shipping**, returns — complex matching.

## 5.6.5 Oil, Gas & Mining

- **Successful efforts vs full cost** — dua metode untuk capitalize exploration cost. Hasilnya bisa sangat berbeda.
- **Depletion** — analog depresiasi untuk natural resources.
- **Reserves estimation** — proven, probable, possible reserves. Material judgment dengan disclosure heavy.

## 5.6.6 Real Estate

- **Investment property** — bisa di-revalue ke fair value (IFRS) atau pakai cost model.
- **Lease accounting** — major impact dari ASC 842 / IFRS 16.
- **REIT (Real Estate Investment Trust)** — special tax structure dengan distribution requirements.

## 5.6.7 Manufacturing

- **Standard costing** vs **actual costing** — pre-determine cost untuk planning, lalu compute variance vs actual.
- **Overhead allocation** — bagaimana allocate factory overhead ke product cost.
- **WIP (Work-in-Process)** valuation — hybrid antara raw material dan finished goods.

## 5.6.8 Construction

- **Long-term contracts** — revenue recognized over period contract (percentage of completion method) vs at completion.
- **Bonding** — surety bonds untuk guarantee performance.
- **Change orders** — modifikasi kontrak yang ubah scope/price.

## 5.6.9 Airlines

- **Frequent flyer miles** — accounting untuk loyalty programs adalah deferred revenue area kompleks.
- **Aircraft depreciation** — long useful life, residual value material.
- **Lease accounting** — sebelum ASC 842, banyak operating lease off-balance-sheet.

## 5.6.10 Healthcare

- **Reimbursement complexity** — billing ke insurance, government (Medicare/Medicaid US, BPJS Indonesia), patient. Sering different timing & rates.
- **Bad debt** — historically material di US healthcare.

### Software Engineer's Mental Model

> Setiap industri di atas punya **dedicated software vertical**. Banyak founder berhasil bangun unicorn di niche industri (Toast untuk restaurant, Procore untuk construction, Veeva untuk pharma).
>
> Kalau Anda mau enter satu industri, **minimal 6 bulan deep dive** di domain spesifik diperlukan setelah modul foundational ini. Kerja sama dengan domain expert (akuntan/manajer industri tersebut) sangat membantu.

---

## Studi Kasus

**Skenario:** Anda interview untuk role senior engineer di startup audit-tech yang bangun "AI-powered fraud detection" untuk auditor & internal audit teams.

**Pertanyaan:**

1. Berdasarkan section 5.5 di modul ini, apa **3 fitur** core yang Anda akan suggest untuk MVP product mereka? Mengapa?

2. Apa **data sources** utama yang software seperti ini perlu? (Hint: bukan hanya angka.)

3. Bagaimana Anda akan handle **false positive rate**? Kalau model auto-flag terlalu banyak, akan annoy user; terlalu sedikit, miss fraud. Apa pendekatan yang masuk akal?

4. Apa risk kalau model AI Anda salah miss fraud yang material — baik untuk perusahaan, untuk auditor client, dan untuk society broader?

5. Apa edge cases yang harus Anda pertimbangkan untuk fraud detection di pasar Indonesia spesifik?

**Jawaban contoh:**

1. Tiga MVP features:
   - **Anomaly detection cross-period & cross-peer** — auto-flag rasio yang outlier dari historical atau peer benchmark
   - **Related-party transaction detection** — graph analysis untuk identify circular transactions, suspicious counterparties
   - **NLP analysis of MD&A & footnotes** — detect changes in tone, increased vagueness, hedging language

2. Data sources:
   - Financial statements (parsed dari PDF/XBRL)
   - General ledger transactions (kalau auditor punya akses)
   - External data: industry benchmarks, peer companies, news/sentiment
   - Bank statement / transaction data (kalau available)
   - Email/communication metadata (untuk forensic deeper)
   - Master data: vendor list, customer list, employee list (untuk related-party detection)

3. False positive handling:
   - Tier severity: low/medium/high alerts dengan threshold berbeda
   - Allow user override / mark "investigated, not fraud"
   - Active learning — model belajar dari user feedback
   - Composite scoring (multiple weak signals → strong signal); bukan single-rule
   - Provide **explanation** untuk setiap alert (auditor butuh tahu kenapa)

4. Risk dari miss:
   - Perusahaan: penipu lolos, harm investor & stakeholders
   - Auditor client: legal liability, reputational damage (kasus Arthur Andersen)
   - Society: kepercayaan ke laporan keuangan publik tergerus
   Mitigation: positioning sebagai **augmentation** untuk auditor (assist their judgment), bukan replacement; clear disclaimer; require human review untuk high-stakes decisions.

5. Edge cases Indonesia:
   - Banyak perusahaan masih pakai laporan keuangan tidak teraudit/manual
   - Standard PSAK berbeda dari US GAAP/IFRS dalam beberapa aspek
   - Related-party transactions umum di group-company structure (konglomerasi)
   - Cash economy masih besar untuk UMKM
   - Bahasa: dokumen mostly Indonesia, sebagian campur English
   - Sektor regulated (banking, insurance, multifinance) under OJK supervision — special rules

---

## Latihan Refleksi *(Tulis Jawaban Anda)*

1. **Pilih 1-2 topik prioritas.** Berdasarkan target karir Anda, topik mana di Fase 5 yang paling relevan? Kenapa?

2. **Read up.** Untuk topik yang Anda pilih, cari satu artikel / paper / case study real (bisa dari news, akademik, atau internal company report). Catat 3 hal baru yang Anda pelajari.

3. **M&A scenario.** Kalau company A acquire company B dengan harga 100M, dan fair value identifiable net assets B = 70M, berapa goodwill yang muncul? Apa kondisi yang akan trigger goodwill impairment di masa depan?

4. **Fraud detection mini-design.** Pilih 1 pola fraud dari section 5.5 (mis. premature revenue recognition). Sketsa satu paragraph: bagaimana Anda akan deteksi pola ini secara programmatic? Data apa yang dibutuhkan?

5. **Industry deep dive.** Pilih satu industri di section 5.6. List 3 nuansa akuntansi industri tersebut yang akan jadi requirement spesifik kalau Anda bangun software accounting untuk industri itu.

---

## Self-Check Quiz

Topik beragam — pilih yang relevan untuk fokus Anda. Target: 6/10 untuk topik yang Anda baca.

1. Apa itu goodwill, dan kapan di-recognize?

2. Apa beda deferred tax asset dan deferred tax liability?

3. Mengapa ASC 842 / IFRS 16 disebut sebagai "balance sheet revolution" untuk lease accounting?

4. Tipe perubahan akuntansi apa yang requires retrospective treatment? Apa yang requires prospective treatment?

5. Apa beda **change in accounting principle**, **change in estimate**, dan **error correction**?

6. Sebutkan 3 pola fraud accounting yang umum, plus signal detection-nya.

7. Apa **Beneish M-Score** dan untuk apa?

8. Untuk industri SaaS, jelaskan kenapa "deferred revenue" bisa sangat besar di balance sheet.

9. Apa beda treatment untuk loyalty program (frequent flyer miles) dan biasa subscription?

10. Mengapa audit trail + period locking + immutable journal entries adalah core requirement (bukan nice-to-have) untuk software accounting?

### Kunci Jawaban

1. Goodwill = excess yang dibayar acquirer di atas fair value identifiable net assets dari target dalam business combination. Recognized saat acquisition transaction.

2. **DTA**: paying more tax now, less tax later (asset karena akan reduce future tax). **DTL**: paying less tax now, more tax later (liability karena akan increase future tax).

3. Karena revolusi-nya bukan sekadar accounting policy update — secara material moved sebagian besar lease yang sebelumnya off-balance-sheet (operating lease) menjadi on-balance-sheet (ROU asset + lease liability). Banyak perusahaan retail/airline tiba-tiba punya billions of new assets & liabilities.

4. Retrospective: change in accounting principle (mis. inventory method), error correction. Prospective: change in accounting estimate (mis. useful life, allowance percentage).

5. **Change in principle**: ganti metode akuntansi (FIFO → weighted avg). Retrospective. **Change in estimate**: estimasi berubah (useful life). Prospective. **Error correction**: kesalahan periode lalu yang material. Restatement.

6. Contoh: 
   - **Premature revenue recognition** → A/R tumbuh > revenue
   - **Channel stuffing** → inventory di distributor menumpuk, sales return tinggi
   - **Capitalizing operating expenses** → CapEx unusual vs peers, PP&E balloon
   - **Off-balance-sheet liabilities** → footnote mention SPE/VIE
   - **Cookie jar reserves** → reserves fluctuate suspicious, "small beat" earnings konsisten

7. Beneish M-Score = statistical model (1999) pakai 8 variabel keuangan untuk detect earnings manipulation. Score > -1.78 → indikasi manipulation. Screening tool, bukan definitif.

8. Karena business model SaaS sering pakai prepayment (annual subscription, multi-year deals). Cash sudah masuk, tapi service belum di-deliver — belum boleh recognize sebagai revenue. Stored sebagai liability "Deferred Revenue" sampai service di-deliver bertahap. Investor SaaS sering perhatikan ini sebagai indikator future revenue.

9. **Loyalty program** (frequent flyer miles): harus recognize portion of ticket sale sebagai liability untuk future redemption (estimated obligation). Lebih kompleks karena involve estimates of redemption rate. **Subscription**: simpler — straightforward time-based amortization dari deferred revenue.

10. Karena: (a) compliance requirement — Sarbanes-Oxley & similar laws require auditable records; (b) fraud prevention — kalau bisa edit historical data, kemungkinan manipulation; (c) trust integrity — laporan keuangan harus reliable; (d) recovery & investigation — kalau ada kesalahan/fraud, perlu trace what happened. Akuntansi telah practice ini sejak abad ke-15 — software harus comply, bukan re-invent.

---

## Penutup

Selamat — Anda telah menyelesaikan modul!

### Apa yang Sudah Anda Capai

Anda sekarang punya **fondasi domain knowledge** yang umumnya butuh berbulan-bulan untuk diperoleh secara informal. Anda bisa:
- Ngobrol dengan akuntan & finance team tanpa lost in translation
- Memahami requirement dari domain expert dan translate ke spec teknis
- Mendesain data model untuk software finance yang **secara konsep benar** (bukan sekadar "look right")
- Membaca laporan keuangan perusahaan dan menarik insight
- Identify edge cases & compliance concerns dari awal, bukan setelah audit failed

### Langkah Berikutnya

1. **Praktikkan dengan project nyata.** Build sesuatu — bisa toy ledger system, atau contribute ke open-source accounting project (Frappe Books, Manager.io, Akaunting, dll).

2. **Pelajari teknologi spesifik bidang Anda:**
   - **Banking/payments** → core banking systems, SWIFT, ISO 20022
   - **Trading** → FIX protocol, market data, OMS/EMS
   - **Accounting SaaS** → multi-currency, multi-entity, audit log patterns
   - **Lending** → underwriting, KYC/AML, debt collection
   - **Insurance** → policy management, claims processing, actuarial systems

3. **Pelajari PSAK Indonesia secara spesifik** kalau Anda akan kerja di pasar Indonesia. Materi resmi: situs IAI, OJK.

4. **Baca laporan tahunan** secara reguler. 2-3 perusahaan per kuartal cukup untuk maintain & deepen pemahaman. Mulai dengan industri yang Anda minat.

5. **Networking dengan akuntan / CPA**. Mereka adalah domain expert yang sangat valuable. Hubungan baik dengan akuntan = engineer yang lebih efektif di software finance.

### Akhir Kata

Modul ini hanya pintu masuk. Software finance adalah **deep & rewarding domain** — sangat technical, sangat regulated, sangat impactful (uang adalah salah satu hal terpenting dalam hidup orang).

Kalau Anda bisa menggabungkan **skill engineering yang bagus + domain knowledge finance yang solid**, Anda sudah masuk top 5% engineer di field ini. Indonesia punya kebutuhan besar untuk profil seperti ini — fintech masih in growth phase, banking modernization on going, accounting SaaS untuk UMKM masih underserved.

**Selamat berkarya. Semoga modul ini berguna untuk perjalanan Anda.**

---

*— End of Modul —*
