# Fase 3 — Anatomi Laporan Keuangan

**Estimasi waktu:** 2–3 minggu
**Bobot:** Sedang
**Bab buku terkait:** 7, 8, 9, 10, 11, 12, 13

---

## Tujuan Fase Ini

Fase 2 mengajarkan **mesin** akuntansi (cara record transaksi). Fase 3 sekarang mengajarkan **anatomi** output — detail struktur tiap laporan keuangan.

Untuk software engineer, fase ini adalah **domain modeling**. Anda akan paham:
- Apa saja jenis Asset, Liability, Equity, dan kenapa diklasifikasi begitu
- Bagaimana Income Statement disusun, dari Revenue sampai Net Income
- Bagaimana Cash Flow Statement disusun (operating, investing, financing)
- Cost flow assumptions: depresiasi (untuk aset tetap) dan inventory methods (FIFO, LIFO, weighted average)

Anatomi ini langsung translate ke schema database, API response shape, dan business logic untuk software finance.

### Output Milestone

Setelah fase ini, Anda harus bisa:
- Membaca Balance Sheet perusahaan publik dan tahu di mana cari tiap jenis akun
- Menjelaskan beda current vs non-current
- Menjelaskan beda gross profit, operating income, dan net income
- Menjelaskan beda direct method vs indirect method untuk Cash Flow
- Menjelaskan kenapa pilihan metode depresiasi dan inventory mempengaruhi profit yang dilaporkan

---

## Struktur Fase

Fase 3 dipecah jadi 4 sub-fase yang sebaiknya dibaca berurutan:

- **3A: Balance Sheet** (Bab 7, 8, 9)
- **3B: Income Statement** (Bab 10)
- **3C: Cash Flow Statement** (Bab 11)
- **3D: Cost Flow Assumptions** — depresiasi & inventory (Bab 12, 13)

---

# 3A — Balance Sheet (Neraca)

## 3A.1 Struktur Balance Sheet

Balance Sheet selalu menampilkan **3 kategori utama** sesuai accounting equation:

```
              ASSETS
                =
   LIABILITIES + EQUITY
```

Konvensi penyajian:
- **Assets** di sisi kiri (atau atas, untuk format vertical)
- **Liabilities + Equity** di sisi kanan (atau bawah)
- Dalam tiap kategori, di-sort dari **paling likuid** ke paling tidak likuid (US convention) atau sebaliknya (IFRS often reverses)

---

## 3A.2 Assets — Sumber Daya Perusahaan

### Definisi

**Asset** = sumber daya yang **dimiliki atau dikuasai** perusahaan, yang **diharapkan memberi manfaat ekonomis di masa depan**, yang **berasal dari transaksi atau kejadian masa lalu**.

Tiga elemen kunci: ownership/control, future benefit, past transaction.

### Klasifikasi: Current vs Non-Current

**Current Assets:** akan di-konversi ke kas atau di-konsumsi dalam **12 bulan** (atau dalam satu operating cycle, mana yang lebih panjang).

**Non-Current Assets** (juga disebut **Long-term Assets**): manfaat melebihi 12 bulan.

### Current Assets — Detail

Disusun dari paling likuid ke kurang likuid:

| Akun (English) | Indonesia | Penjelasan |
|----------------|-----------|------------|
| **Cash & Cash Equivalents** | Kas & Setara Kas | Uang tunai, rekening bank, time deposit < 3 bulan, money market |
| **Short-term Investments** / **Marketable Securities** | Investasi Jangka Pendek | Saham/obligasi yang akan dijual dalam 12 bulan |
| **Accounts Receivable (A/R)** | Piutang Usaha | Tagihan ke customer atas penjualan kredit |
| **Notes Receivable** | Piutang Wesel | Piutang dengan promissory note formal |
| **Inventory** | Persediaan | Bahan baku, work-in-process, finished goods |
| **Prepaid Expenses** | Biaya Dibayar di Muka | Sewa/asuransi/lisensi yang sudah dibayar tapi belum di-consume |

#### Detail: Accounts Receivable & Allowance

A/R selalu disandingkan dengan **Allowance for Doubtful Accounts** (Cadangan Kerugian Piutang) — estimasi piutang yang **tidak akan tertagih**.

Format penyajian (di Balance Sheet):
```
Accounts Receivable .................. 100,000,000
Less: Allowance for Doubtful Accts ...   (5,000,000)
Net Accounts Receivable .............   95,000,000
```

Allowance adalah **contra-asset account** — akun yang sengaja punya saldo berlawanan (credit balance untuk asset). Tujuannya: report A/R secara realistis (net realizable value).

**Software engineer's mental model:** Contra account = "discount" atau "adjustment" pattern. Stored separately from main amount untuk traceability dan auditability. Don't merge them — keep them auditable separately.

### Non-Current Assets — Detail

| Akun | Indonesia | Penjelasan |
|------|-----------|------------|
| **Long-term Investments** | Investasi Jangka Panjang | Saham/obligasi yang dipegang > 12 bulan |
| **Property, Plant & Equipment (PP&E)** | Aset Tetap | Tanah, bangunan, mesin, kendaraan, computer/server |
| **Intangible Assets** | Aset Tak Berwujud | Patent, trademark, copyright, software, brand, customer lists |
| **Goodwill** | Goodwill | Excess paid above fair value saat acquire perusahaan lain |
| **Deferred Tax Assets** | Pajak Tangguhan | Pajak yang akan reduce future tax liability |
| **Other Long-term Assets** | Aset Lain-lain | Catch-all |

#### Detail: PP&E & Accumulated Depreciation

PP&E juga selalu disandingkan dengan **Accumulated Depreciation** (Akumulasi Penyusutan) — total depresiasi yang sudah di-recognize sejak aset di-acquire.

Format penyajian:
```
Equipment ............................ 500,000,000
Less: Accumulated Depreciation ...... (200,000,000)
Net Equipment (Book Value) ..........  300,000,000
```

**Book value** (atau **carrying value** atau **net book value/NBV**) = Cost − Accumulated Depreciation. Ini yang muncul di Balance Sheet.

Detail soal depresiasi ada di section 3D.

#### Detail: Intangible Assets & Goodwill

**Intangible assets** dengan masa manfaat terbatas (misal patent 20 tahun) di-**amortize** (mirip depresiasi tapi untuk intangible).

**Goodwill** tidak di-amortize (per US GAAP & IFRS sekarang), tapi di-**test for impairment** secara berkala. Kalau ternyata fair value < carrying value, di-write-down.

Tanah (**Land**) juga tidak di-depreciate — diasumsikan punya useful life tak terbatas.

### Software Engineer's Mental Model

> Klasifikasi Asset (current vs non-current, tangible vs intangible, dll) sebagian besar **untuk presentation/reporting**. Di underlying data model, Anda tetap punya satu tabel "accounts" dengan field `account_type`, `is_current`, `is_tangible`, dll. Klasifikasi reportlevel di-derive dari attribute-attribute ini.
>
> Contra accounts (allowance, accumulated depreciation) **harus disimpan terpisah** — jangan langsung kurangi dari main account. Ini untuk audit trail dan untuk report formats yang memerlukan disclosure terpisah.

---

## 3A.3 Liabilities — Kewajiban Perusahaan

### Definisi

**Liability** = kewajiban perusahaan untuk **mentransfer asset atau memberikan service** ke pihak lain di masa depan, yang **berasal dari transaksi atau kejadian masa lalu**.

### Klasifikasi: Current vs Long-term

**Current Liabilities:** harus dilunasi dalam 12 bulan.

**Long-term Liabilities (Non-current):** dilunasi melebihi 12 bulan.

### Current Liabilities — Detail

| Akun | Indonesia | Penjelasan |
|------|-----------|------------|
| **Accounts Payable (A/P)** | Utang Usaha | Tagihan dari supplier yang belum dibayar |
| **Notes Payable** | Utang Wesel | Pinjaman dengan promissory note jangka pendek |
| **Accrued Liabilities / Accrued Expenses** | Beban Akrual | Expense sudah incurred, belum dibayar (gaji, bunga, utility) |
| **Unearned Revenue / Deferred Revenue** | Pendapatan Diterima di Muka | Cash sudah diterima, service belum di-deliver |
| **Current Portion of Long-term Debt** | Bagian Lancar Utang Jangka Panjang | Cicilan utang jangka panjang yang due dalam 12 bulan |
| **Income Tax Payable** | Utang Pajak Penghasilan | Pajak terutang yang belum dibayar |
| **Dividends Payable** | Utang Dividen | Dividen yang sudah declared tapi belum dibayar |

#### Highlight: Deferred Revenue

Untuk SaaS / subscription business, Deferred Revenue sering **sangat besar**. Cash sudah masuk (asset Cash naik), tapi belum boleh recognize sebagai revenue karena belum earned. Stored sebagai liability (perusahaan "berutang service" ke customer).

Setiap bulan saat service di-deliver, sebagian Deferred Revenue di-"convert" jadi Revenue.

### Long-term Liabilities — Detail

| Akun | Indonesia | Penjelasan |
|------|-----------|------------|
| **Long-term Debt** | Utang Jangka Panjang | Term loan, mortgage, dll dengan tenor > 1 tahun |
| **Bonds Payable** | Obligasi Diterbitkan | Surat utang yang diterbitkan ke publik |
| **Pension Obligations** | Kewajiban Pensiun | Dana pensiun yang harus dibayar ke karyawan ex |
| **Deferred Tax Liabilities** | Pajak Tangguhan | Pajak yang akan due di periode masa depan |
| **Lease Liabilities** | Liabilitas Sewa | Kewajiban dari leasing aset (post ASC 842 / IFRS 16) |

#### Highlight: Bonds & Premium/Discount

Saat perusahaan terbit obligasi, kalau interest rate-nya beda dari market rate, obligasi dijual at premium (lebih dari face value) atau at discount (kurang dari face value). Premium/discount ini di-amortize over lifetime of bond. Ini detail teknis yang penting untuk software treasury / debt management.

### Software Engineer's Mental Model

> Liabilities adalah **future obligations** yang harus di-track dengan timing & amount. Banyak liabilities punya complex amortization schedules (loans, bonds, leases) yang require dedicated business logic. Software finance untuk debt management pasti punya scheduler yang handle ini.
>
> Contingent liabilities (kewajiban yang mungkin terjadi, misalnya tuntutan hukum) tidak masuk Balance Sheet utama tapi di-disclose di footnote — ini juga harus didukung di software (data model untuk contingencies).

---

## 3A.4 Equity — Klaim Pemilik

### Definisi

**Equity** = klaim residual pemilik atas asset perusahaan setelah semua liabilities dilunasi. = Assets − Liabilities.

Disebut juga **Stockholders' Equity** (untuk corporation), **Owner's Equity** (untuk sole proprietorship), atau **Members' Equity** (untuk LLC).

### Komponen Utama

| Komponen | Indonesia | Penjelasan |
|----------|-----------|------------|
| **Common Stock** | Saham Biasa | Modal saham yang diterbitkan, at par value |
| **Additional Paid-in Capital (APIC)** | Agio Saham | Excess paid above par value saat issuance |
| **Preferred Stock** | Saham Preferen | Saham dengan hak istimewa (dividen prioritas) |
| **Retained Earnings** | Laba Ditahan | Akumulasi net income yang tidak dibagikan sebagai dividen |
| **Treasury Stock** | Saham Treasuri | Saham perusahaan sendiri yang di-buyback |
| **Accumulated Other Comprehensive Income (AOCI)** | Akumulasi Pendapatan Komprehensif Lain | Items seperti foreign currency translation, unrealized gains |

### Highlight: Retained Earnings — Hubungan ke Income Statement

Retained Earnings adalah **bridge** antara Income Statement dan Balance Sheet:

```
Retained Earnings (end) = Retained Earnings (begin) + Net Income − Dividends
```

Setiap akhir periode, net income dari Income Statement "ditutup" ke Retained Earnings di Balance Sheet. Ini disebut **closing entries**.

### Highlight: Treasury Stock

Treasury Stock adalah **contra-equity account** (kebalikan dari komponen equity lain — punya debit balance, bukan credit). Saham yang sudah issued tapi di-buyback perusahaan. Tujuannya: support harga saham, employee stock plan, atau anti-takeover.

### Software Engineer's Mental Model

> Equity adalah hasil dari **historical stream of events**: issuances of stock, buybacks, dividends declared, accumulated profits/losses. Setiap event di-track sebagai journal entries.
>
> Untuk perusahaan publik, equity reporting kompleks karena banyak stakeholder, multiple share classes, employee stock options (yang nanti exercised jadi additional shares), dilution effects, dll. Ini domain spesifik yang banyak software finance dedicated untuk-nya (cap table management — Carta, Pulley, dll).

---

# 3B — Income Statement (Laporan Laba Rugi)

## 3B.1 Struktur Income Statement

Income Statement disajikan **multi-step** (yang umum untuk perusahaan dagang/manufaktur) atau **single-step** (lebih simpel, untuk perusahaan jasa).

### Format Multi-Step (yang Umum)

```
Sales Revenue (gross)                    XXX
Less: Sales Returns & Allowances        (XX)
Less: Sales Discounts                   (XX)
Net Sales / Revenue                      XXX

Cost of Goods Sold (COGS)              (XXX)
                                        ────
Gross Profit                             XXX

Operating Expenses:
  Selling Expenses                      (XX)
  General & Administrative Expenses     (XX)
  Research & Development                (XX)
  Depreciation & Amortization           (XX)
                                        ────
Operating Income (EBIT)                  XX

Other Income / (Expense):
  Interest Income                        XX
  Interest Expense                      (XX)
  Gain / (Loss) on Asset Sale           ±XX
                                        ────
Income Before Taxes (Pre-tax Income)     XX

Income Tax Expense                      (XX)
                                        ────
Net Income                               XX
```

Setiap "subtotal" punya nama dan arti spesifik. Mari kita bahas.

---

## 3B.2 Revenue (Sales) — Top of the Statement

### Komponen

- **Gross Sales / Gross Revenue** — total penjualan sebelum discount/return
- **Sales Returns & Allowances** — produk yang di-return atau allowance yang diberikan
- **Sales Discounts** — discount untuk early payment ("2/10 net 30" — 2% discount kalau bayar dalam 10 hari)
- **Net Sales / Net Revenue** — figure utama yang dilaporkan

### Operating vs Non-Operating Revenue

- **Operating Revenue** — dari core business activity (jualan produk/service utama)
- **Non-Operating Revenue** — bukan dari core business (misal: interest dari investasi, gain dari jual aset)

Bedakan keduanya. Investor lebih perhatikan operating revenue karena lebih sustainable.

### Revenue Recognition (ASC 606 / IFRS 15)

Sudah dibahas di Fase 2.10. Recap singkat:
1. Identify contract dengan customer
2. Identify performance obligations
3. Determine transaction price
4. Allocate price ke obligations
5. Recognize revenue saat (atau seiring) obligation terpenuhi

### Software Engineer's Mental Model

> Revenue recognition adalah salah satu area paling kompleks di software finance. Untuk SaaS, marketplace, contract-based business, revenue recognition perlu dedicated business logic — bukan hanya "saat invoice jatuh, recognize."
>
> Banyak tools dedicated untuk ini: Stripe Revenue Recognition, Chargebee, RecVue, dll. Bahkan ada module dedicated di ERP besar (NetSuite, SAP).

---

## 3B.3 Cost of Goods Sold (COGS)

### Definisi

**COGS** = direct cost dari produk yang **terjual** dalam periode (bukan yang di-produce).

Untuk perusahaan manufaktur: bahan baku + direct labor + manufacturing overhead.
Untuk perusahaan dagang (retail): cost of inventory yang dibeli, lalu dijual.

### Hubungan Inventory ↔ COGS

```
COGS = Beginning Inventory + Purchases − Ending Inventory
```

Atau diaransemen:
```
Beginning Inventory + Purchases = Goods Available for Sale
Goods Available − Ending Inventory = COGS
```

Implikasi: pilihan **inventory method** (FIFO/LIFO/weighted avg) langsung mempengaruhi COGS, dan karenanya Gross Profit & Net Income. Detail di section 3D.

### Gross Profit

```
Gross Profit = Net Revenue − COGS
```

Indikator efisiensi production / pricing power. **Gross Margin** = Gross Profit / Net Revenue (sebagai persentase).

### Software Engineer's Mental Model

> COGS bukan ditentukan saat membeli inventory — di-record saat inventory **dijual**. Ini mengikuti matching principle. Software inventory management harus track cost per unit sold dengan metode tertentu (FIFO/LIFO/weighted avg), bukan hanya quantity.

---

## 3B.4 Operating Expenses

Biaya untuk menjalankan bisnis, **selain** direct production cost (COGS).

### Kategori Umum

- **Selling Expenses** — sales commission, marketing, advertising, distribution
- **General & Administrative (G&A)** — gaji eksekutif, sewa office, legal, accounting fees
- **Research & Development (R&D)** — biaya riset (di US GAAP, umumnya di-expense langsung; di IFRS, bisa di-capitalize jika syarat dipenuhi)
- **Depreciation & Amortization (D&A)** — kadang di-list sebagai line item terpisah, kadang dimasukkan ke G&A atau COGS

### Operating Income (EBIT)

```
Operating Income = Gross Profit − Operating Expenses
```

Juga sering disebut **EBIT** (Earnings Before Interest & Taxes). Indikator core operational profitability — dilihat investor karena ini yang sustainable.

---

## 3B.5 Non-Operating Items & Net Income

Setelah Operating Income, masuk item-item non-operasi:

- **Interest Income** — bunga dari investasi
- **Interest Expense** — bunga atas pinjaman / obligasi
- **Gain / Loss on Asset Sale** — selisih dari jual aset tetap
- **Foreign Exchange Gain / Loss**
- **Other Non-operating items**

```
Pre-tax Income = Operating Income + Non-Operating Items
Net Income = Pre-tax Income − Income Tax Expense
```

**Net Income** (juga: **Net Earnings**, **Bottom Line**) adalah laba bersih final.

### EPS (Earnings Per Share)

Untuk perusahaan publik, di-report:
```
Basic EPS = Net Income / Average Shares Outstanding
Diluted EPS = Net Income / (Average Shares + Dilutive Securities)
```

Diluted EPS memperhitungkan stock options, convertible bonds, dll yang bisa "encer-kan" saham existing. Investor lihat diluted untuk pessimistic view.

---

# 3C — Cash Flow Statement (Laporan Arus Kas)

## 3C.1 Mengapa Statement Ini Ada

Sudah dijelaskan di Fase 2.11 — perusahaan bisa profit di Income Statement tapi bangkrut karena kehabisan kas. Statement ini menjawab: "Kemana kas perusahaan?"

### Definisi

**Cash Flow Statement** = laporan pergerakan kas perusahaan selama periode tertentu, dipecah berdasarkan jenis aktivitas.

### Tiga Kategori Aktivitas

1. **Operating Activities** — kas dari operasi bisnis utama
2. **Investing Activities** — kas dari beli/jual long-term asset
3. **Financing Activities** — kas dari/ke investor & kreditur

```
Net Change in Cash = Operating + Investing + Financing

Beginning Cash + Net Change = Ending Cash
```

Ending cash **harus match** dengan Cash account di Balance Sheet. Ini consistency check.

---

## 3C.2 Operating Activities

Cash flow dari **core business operations** — paling penting karena indicator sustainability.

### Yang Termasuk

- Cash receipts dari customers (penjualan)
- Cash payments ke suppliers
- Cash payments ke employees (gaji)
- Cash payments untuk operating expenses
- Cash payments / receipts untuk interest & income tax (US GAAP — IFRS bisa beda)

### Direct Method vs Indirect Method

Ada **dua cara** untuk menyajikan Operating Activities:

#### Direct Method

List actual cash inflows dan outflows by category:
```
Cash received from customers              500,000,000
Cash paid to suppliers                   (200,000,000)
Cash paid to employees                   (100,000,000)
Cash paid for operating expenses         (50,000,000)
Cash paid for interest                   (20,000,000)
Cash paid for taxes                      (30,000,000)
Net Cash from Operating Activities       100,000,000
```

Lebih intuitive, tapi jarang dipakai karena butuh tracking detail yang lebih banyak.

#### Indirect Method (yang Umum)

Mulai dari Net Income, lalu adjust kembalikan ke cash basis:
```
Net Income                                80,000,000
+ Depreciation & Amortization             20,000,000  (non-cash expense)
+ Loss on Asset Sale                       5,000,000  (non-cash item)
− Increase in A/R                        (15,000,000) (revenue recognized but cash not yet received)
+ Decrease in Inventory                   10,000,000  (sold inventory bought in prior period)
+ Increase in A/P                         8,000,000   (expense recognized but cash not yet paid)
− Decrease in Accrued Liabilities         (8,000,000)
                                          ──────────
Net Cash from Operating Activities       100,000,000
```

Logika indirect method:
- Net Income disusun pakai accrual basis
- Tambahkan kembali expense yang non-cash (depreciation, amortization)
- Adjust dengan perubahan working capital (A/R, A/P, inventory, dll)
- Hasilnya = cash actually generated dari operasi

**Mayoritas perusahaan pakai indirect method** karena lebih mudah disusun dari data yang sudah ada.

### Software Engineer's Mental Model

> Indirect method adalah **reconciliation algorithm**: mulai dari accrual-based number (Net Income), apply transformations berdasarkan delta di working capital accounts, output cash-based number.
>
> Software accounting umumnya support keduanya (kalau pakai indirect, gampang generate dari trial balance changes; kalau direct, butuh detailed cash transaction tagging).

---

## 3C.3 Investing Activities

Cash flow dari **investasi jangka panjang** — beli/jual aset yang long-lived.

### Yang Termasuk

- Cash paid untuk beli PP&E (capital expenditure / **CapEx**)
- Cash received dari jual PP&E
- Cash paid untuk acquire perusahaan lain
- Cash received dari divestasi
- Cash paid / received untuk investasi sekuritas jangka panjang

### Contoh

```
Purchase of Equipment                   (50,000,000)
Sale of old vehicle                       3,000,000
Acquisition of subsidiary               (200,000,000)
Net Cash from Investing Activities      (247,000,000)
```

Negatif (kas keluar) = perusahaan investing for growth (umumnya bagus).
Positif (kas masuk) = perusahaan divesting (bisa bagus atau buruk tergantung konteks).

---

## 3C.4 Financing Activities

Cash flow dari/ke **pemilik (shareholders)** dan **kreditur (lenders)**.

### Yang Termasuk

- Issuance of stock (terbit saham → kas masuk)
- Repurchase of stock / treasury stock
- Issuance of bonds / loans (pinjam → kas masuk)
- Repayment of debt
- Payment of dividends
- (Note: pembayaran *interest* di US GAAP masuk Operating, bukan Financing.)

### Contoh

```
Proceeds from issuance of common stock     100,000,000
Proceeds from long-term debt                50,000,000
Repayment of long-term debt                (30,000,000)
Payment of dividends                       (20,000,000)
Treasury stock purchase                    (10,000,000)
Net Cash from Financing Activities          90,000,000
```

---

## 3C.5 Reconciliation

```
Net Cash from Operating         100,000,000
Net Cash from Investing        (247,000,000)
Net Cash from Financing          90,000,000
                               ────────────
Net Change in Cash              (57,000,000)

Beginning Cash                  300,000,000
                               ────────────
Ending Cash                     243,000,000
```

Ending Cash di sini **harus match** dengan Cash di Balance Sheet per akhir periode. Kalau tidak match, ada error.

### Software Engineer's Mental Model

> Cash Flow Statement adalah **derived report** — di-generate dari ledger data dengan algoritma spesifik. Modern accounting software auto-generate ini setiap closing period.
>
> Critical untuk **reconciliation** dengan Cash account di Balance Sheet — ini adalah implicit consistency check bahwa data internally consistent.

---

# 3D — Cost Flow Assumptions

Sub-fase paling teknis di Fase 3, tapi sangat penting karena pilihan metode di sini langsung mempengaruhi profit yang dilaporkan.

## 3D.1 Depreciation — Penyusutan Aset Tetap

### Konsep

Aset tetap (PP&E) seperti mesin atau kendaraan punya **useful life** terbatas. Cost-nya tidak boleh di-expense sekaligus saat beli — harus di-spread over useful life.

Proses ini disebut **depreciation** (untuk tangible assets) atau **amortization** (untuk intangibles).

### Komponen yang Dibutuhkan

1. **Cost** — harga perolehan aset (termasuk biaya install, freight, dll)
2. **Useful life** — estimasi berapa lama aset akan dipakai (dalam tahun atau jam operasi)
3. **Salvage value** (residual value) — estimasi nilai aset di akhir useful life
4. **Method** — metode kalkulasi depresiasi

### Metode Depresiasi

#### A. Straight-Line (Garis Lurus)

Paling sederhana dan paling umum.

```
Annual Depreciation = (Cost − Salvage Value) / Useful Life
```

Contoh: Equipment cost 100jt, salvage 10jt, useful life 5 tahun.
```
Annual Depreciation = (100 − 10) / 5 = 18jt per tahun
```

Setiap tahun: depreciation expense = 18jt, accumulated depreciation bertambah 18jt.

#### B. Declining Balance (Saldo Menurun)

Depresiasi lebih banyak di awal, lebih sedikit di akhir. Sering pakai **double declining balance (DDB)**:

```
Year 1 Depreciation = Book Value × (2 / Useful Life)
```

Salvage value tidak dipakai dalam kalkulasi awal, tapi book value tidak boleh turun di bawah salvage.

Contoh: Equipment 100jt, useful life 5 tahun (jadi rate = 2/5 = 40%).
```
Year 1: 100 × 40% = 40jt depreciation. Book value end = 60jt.
Year 2: 60 × 40% = 24jt. Book value end = 36jt.
Year 3: 36 × 40% = 14.4jt. Book value end = 21.6jt.
...
```

Lebih realistis untuk aset yang lose value cepat di awal (kendaraan, electronics).

#### C. Units of Production (Unit Produksi)

Depresiasi based on actual usage, bukan waktu:

```
Per-unit Depreciation = (Cost − Salvage) / Total Estimated Units
Annual Depreciation = Per-unit × Units Produced This Year
```

Cocok untuk mesin produksi yang useful life-nya based on output.

### Pilihan Metode = Kebijakan Akuntansi

Perusahaan memilih metode yang paling sesuai dengan pattern usage aset. **Sekali dipilih, harus konsisten** (consistency principle). Ganti metode = harus disclose dan justify.

### Software Engineer's Mental Model

> Depreciation = **scheduled allocation algorithm** yang generate periodic journal entries (typically monthly or annually). Software fixed-asset management harus support multiple methods, accommodate changes in estimate, dan handle disposal/sale (which triggers gain/loss recognition).

---

## 3D.2 Inventory Cost Flow Assumptions

### Konsep

Saat perusahaan beli inventory di harga berbeda-beda dan menjualnya, **cost mana** yang di-assign sebagai COGS?

Misalnya: di Januari beli 100 unit @ 10rb. Di Maret beli 100 unit @ 12rb. Di April jual 100 unit. Cost yang di-recognize sebagai COGS untuk yang dijual: 10rb atau 12rb? (Total inventory cost: 10rb × 100 + 12rb × 100 = 2.2jt. COGS = 1jt atau 1.2jt? Ending inventory = 1.2jt atau 1jt?)

Ada **3 metode** mainstream (plus 1 yang lebih simpel — specific identification — untuk inventory unik seperti mobil).

### Specific Identification

Tracking unit by unit. Cocok untuk inventory bernilai tinggi & unik (mobil, jewelry, real estate). Tidak praktis untuk volume tinggi.

### A. FIFO (First-In, First-Out)

**Asumsi:** unit yang dibeli **paling awal** adalah yang dijual **paling dulu**.

Dalam contoh di atas: 100 unit yang dijual di April = unit yang dibeli Januari (10rb each).
- COGS = 100 × 10rb = 1jt
- Ending Inventory = 100 × 12rb = 1.2jt

**Dampak (saat harga naik):**
- COGS lebih rendah → Gross Profit lebih tinggi → Net Income lebih tinggi → **pajak lebih tinggi**
- Ending Inventory lebih tinggi → asset di Balance Sheet lebih tinggi

### B. LIFO (Last-In, First-Out)

**Asumsi:** unit yang dibeli **paling akhir** adalah yang dijual **paling dulu**.

Dalam contoh: 100 unit yang dijual = unit yang dibeli Maret (12rb each).
- COGS = 100 × 12rb = 1.2jt
- Ending Inventory = 100 × 10rb = 1jt

**Dampak (saat harga naik):**
- COGS lebih tinggi → Gross Profit lebih rendah → Net Income lebih rendah → **pajak lebih rendah** (advantage utama LIFO)
- Ending Inventory lebih rendah → asset Balance Sheet lebih rendah

**⚠️ Penting:** **LIFO tidak diizinkan oleh IFRS** (termasuk PSAK Indonesia). Hanya legal di US GAAP. Banyak perusahaan US pakai LIFO untuk minimize tax.

### C. Weighted Average

**Asumsi:** semua unit di-blend, di-rata-rata berdasarkan total cost / total units.

Dalam contoh:
- Average cost = (10rb × 100 + 12rb × 100) / 200 = 11rb per unit
- COGS = 100 × 11rb = 1.1jt
- Ending Inventory = 100 × 11rb = 1.1jt

Hasil ada di antara FIFO dan LIFO.

### Tabel Perbandingan (Saat Harga Naik / Inflasi)

| Metode | COGS | Gross Profit | Ending Inventory | Tax |
|--------|------|--------------|------------------|-----|
| FIFO | Terendah | Tertinggi | Tertinggi | Tertinggi |
| LIFO | Tertinggi | Terendah | Terendah | Terendah |
| Weighted Avg | Tengah | Tengah | Tengah | Tengah |

### Lower of Cost or Market (LCM) / Lower of Cost or NRV

Setelah dihitung dengan FIFO/LIFO/avg, kalau market value < cost, inventory **harus di-write-down** ke market value. Ini conservatism principle.

Di IFRS: **Lower of Cost or Net Realizable Value (NRV)**, mirip konsep.

### Software Engineer's Mental Model

> Inventory cost flow = **business logic decision** yang harus di-support per perusahaan. Software inventory management harus:
> - Allow configuration metode per perusahaan / per kategori inventory
> - Track cost layer (untuk FIFO/LIFO) atau running average (untuk weighted avg)
> - Re-calculate COGS setiap kali ada sale, dengan metode yang dipilih
> - Support periodic vs perpetual inventory systems (perpetual = update setiap transaksi; periodic = update saat physical count)
> - Handle write-downs (LCM/NRV)
>
> Ini adalah salah satu area paling kompleks di software ERP / inventory management.

---

## Studi Kasus

**Skenario:** Anda bangun MVP accounting SaaS untuk UMKM di Indonesia. PM minta Anda design data model untuk inventory & sales.

**Pertanyaan:**

1. Buat list field minimum yang harus ada di tabel `inventory_item` dan `inventory_movement` (purchase, sale, adjustment).

2. Untuk metode inventory: apakah Anda akan support FIFO, LIFO, weighted average, atau semua? Apa konsiderasi-nya untuk pasar Indonesia?

3. Saat user melakukan "sale" di software, apa journal entries yang harus auto-generated? (Asumsi accrual basis, perpetual inventory.)

4. Bagaimana Anda akan handle "inventory write-down" kalau market value turun di bawah cost?

**Jawaban contoh:**

1. `inventory_item`: id, sku, name, description, unit_of_measure, category, default_cost_method, current_quantity, average_cost (atau pointer ke cost layers), reorder_level.
   `inventory_movement`: id, item_id, movement_type (purchase/sale/adjustment/write-down/return), quantity (signed: + masuk, − keluar), unit_cost, total_cost, reference_doc (PO, invoice, JE), date, performed_by.

2. **FIFO dan Weighted Average — wajib.** **LIFO — skip** (tidak diizinkan PSAK / IFRS yang dianut Indonesia). FIFO lebih realistis untuk produk yang mudah expire (FMCG); Weighted Average lebih simpel dan cocok untuk produk homogen.

3. Misal sale 1 unit harga 150rb cash, COGS 100rb (per metode):
   ```
   Cash ........................... 150,000
       Sales Revenue .............. 150,000
   ```
   ```
   Cost of Goods Sold ............. 100,000
       Inventory .................. 100,000
   ```
   Plus: kurangi `current_quantity` di item, dan record di `inventory_movement`.

4. Tambahkan `inventory_movement` dengan type "write-down". Journal entry:
   ```
   Loss on Inventory Write-down ... XXX
       Inventory .................. XXX
   ```
   Kalau material, juga butuh disclosure di footnote. UI: alert ke user kalau cost > NRV, prompt untuk record write-down.

---

## Latihan Refleksi *(Tulis Jawaban Anda)*

1. **Map tipe akun ke domain.** Pilih satu domain bisnis (e-commerce, ride-hailing, gaming, banking). List minimal 5 akun yang akan ada di Chart of Accounts perusahaan tersebut, dan klasifikasi-nya (Current Asset / Long-term Asset / Current Liability / Long-term Liability / Equity / Revenue / Expense).

2. **Critical thinking soal pilihan metode.** Kalau Anda CFO startup hardware (manufacturing) di Indonesia di periode high inflation, metode inventory mana yang akan Anda preferred — FIFO atau Weighted Average? Kenapa? Apakah trade-off-nya hanya pajak?

3. **Reading exercise.** Buka 10-K Apple atau annual report Telkom. Bandingkan struktur Balance Sheet dan Income Statement-nya dengan template di modul ini. Catat 3 perbedaan / hal yang tidak ada di template kita.

4. **Cash Flow critical thinking.** Kalau perusahaan pakai indirect method, apakah engineer perlu track "cash transactions" secara terpisah, atau cukup track journal entries dan derive cash flow dari trial balance changes? Jelaskan trade-off-nya.

5. **Spec untuk depreciation module.** Bayangkan Anda design depreciation feature untuk software accounting. Apa edge cases yang harus di-handle? (Hint: aset dijual tengah tahun, perubahan estimasi useful life, impairment.)

---

## Self-Check Quiz

Target: minimal 7/10 benar.

1. Apa beda current asset dan non-current asset?

2. Sebutkan minimal 3 contoh contra account dan apa pasangannya.

3. Apa itu deferred revenue, dan kenapa SaaS company sering punya saldo besar untuk akun ini?

4. Persamaan: `Retained Earnings (akhir) = Retained Earnings (awal) + ___ − ___`. Lengkapi.

5. Apa beda Gross Profit, Operating Income, dan Net Income?

6. Jelaskan singkat: kenapa "Operating Activities" di Cash Flow Statement dianggap paling penting oleh investor?

7. Mengapa LIFO tidak diizinkan oleh IFRS / PSAK?

8. Saat harga inflation, metode FIFO menghasilkan Net Income yang lebih ___ dibanding LIFO. (Tinggi / Rendah)

9. Apa beda direct method dan indirect method untuk Cash Flow Statement, dan mengapa indirect lebih umum dipakai?

10. Kalau perusahaan ganti metode depresiasi dari straight-line ke declining balance, apa yang harus dilakukan dari sisi reporting?

### Kunci Jawaban

1. Current asset: akan di-konversi ke kas atau di-konsumsi dalam 12 bulan (atau satu operating cycle). Non-current: manfaat melebihi 12 bulan.

2. Contoh: Allowance for Doubtful Accounts ↔ Accounts Receivable; Accumulated Depreciation ↔ PP&E (Equipment, Buildings); Treasury Stock ↔ Common Stock; Sales Returns & Allowances ↔ Sales Revenue; Sales Discount ↔ Sales Revenue.

3. Deferred Revenue = liability yang merepresentasikan kas yang sudah diterima tapi service belum di-deliver (revenue belum boleh di-recognize). SaaS umum karena business model berbasis prepayment (annual subscription, multi-month plan), padahal service di-deliver gradually over time.

4. `Retained Earnings (akhir) = Retained Earnings (awal) + Net Income − Dividends`.

5. Gross Profit = Revenue − COGS (efisiensi production/pricing). Operating Income = Gross Profit − Operating Expenses (efisiensi core business). Net Income = Operating Income + Non-operating Items − Income Tax (bottom line untuk shareholders).

6. Karena ini cash dari core sustainable operations. Cash dari investing/financing bisa one-time (sell asset, raise debt). Operating cash flow yang konsisten positif menunjukkan bisnis self-sustaining.

7. Karena LIFO bisa misrepresent ending inventory (low value, tidak reflect current market) dan dianggap manipulasi tax. IFRS preference adalah representation yang lebih akurat.

8. **Tinggi.** FIFO assigns biaya lama (yang lebih rendah saat inflasi) ke COGS, jadi COGS rendah → Gross Profit & Net Income tinggi.

9. Direct method: list actual cash inflows/outflows by category. Indirect method: mulai dari Net Income, adjust kembali ke cash. Indirect lebih umum karena lebih mudah disusun dari data accounting yang sudah ada (Net Income & changes in working capital), tidak butuh tracking detail cash transactions.

10. Disclose perubahan metode di footnote, jelaskan reason. Ada implikasi prospective (apply ke future periods) atau retrospective (re-state prior periods) tergantung jenis perubahan. Kalau perubahan estimate (bukan principle), umumnya prospective. Bisa di Fase 5 untuk detail.

---

## Bridge ke Fase 4

Anda sekarang paham:
- Engine akuntansi (Fase 2)
- Anatomi 3 laporan keuangan dan cost flow methods (Fase 3)

Tapi laporan keuangan baru bermanfaat kalau dianalisis. Bagaimana investor / bank / management baca laporan dan menarik insight? Jawabannya: **financial ratios, trend analysis, dan comparative analysis.**

Inilah Fase 4. Lebih ringan, lebih praktis. Pengetahuan ini sangat berguna kalau Anda akan bangun **dashboard, analytics tool, credit scoring, atau financial monitoring software.**

➡️ Lanjut ke `04_Fase_4_Analisis_Laporan.md`
