# Fase 2 — Migrasi data (detail)

Bagian dari [migration-plan.md](migration-plan.md), setelah
[Fase 1](migration-phase-1.md). Repo target: `~/Code/personal-finance-v2`
(`main`, Fase 1 selesai di `92781c31`). Hasil akhir: satu perintah mengimpor
seluruh data Supabase ke database app baru, hasilnya diverifikasi otomatis,
dan prosedur cutover sudah dicoba penuh di lokal.

## Titik awal

- Script `apps/backend/scripts/import-supabase/` (task 0.5) sudah mengimpor
  `auth.users` → `users` + role sign-up, dengan `legacy.id_map` dan
  `import-report.json`. Fase ini memperluasnya, bukan membuat script baru.
- Sumber = Postgres lokal hasil restore `full.dump`
  (`~/backups/personal-finance-supabase/README.md`). Backup terbaru saat ini:
  `20261205-213435`. Saat cutover, backup baru dibuat dengan `backup.sh`.
- Data sumber **rahasia**: tidak boleh masuk repo, fixture, log CI, atau laporan
  selain berupa jumlah. Fixture test selalu sintetis.

## Pemetaan tabel

Urutan import mengikuti FK. Id baru dari `legacy.id_map` (ObjectId dengan
timestamp `created_at` baris sumber; tabel tanpa `created_at` memakai
`created_at` induknya).

| Sumber | Target | Aturan |
| --- | --- | --- |
| `auth.users` | `users` | Sudah ada (0.5). |
| `personal_finance.profiles` | `finance_profiles` | Upsert per user. `currency_code`, `monthly_savings_target`. `name` mengisi `users.name` kalau `users.name` masih kosong/default. `currency_symbol` dibuang (diturunkan dari kode). Kode di luar `SUPPORTED_CURRENCIES` → dilewati + dilaporkan. |
| `accounts` | `accounts` | `currency` dibuang (P1-6); kalau ≠ mata uang profil, laporkan. `balance` disalin apa adanya. Tipe/aksen di luar daftar → dilewati + dilaporkan. |
| `transactions` | `transactions` | `account_id` dipetakan. Saldo akun **tidak** dihitung ulang dari transaksi (saldo sumber sudah final). Kategori di luar enum → dilewati + dilaporkan. |
| `budgets` | `budgets` | `color` dibuang. Duplikat (user, kategori, periode) tetap diimpor. |
| `friends` | `friends` | `friend_user_id` dipetakan; `status`, `avatar_url` dibuang. Duplikat email per user → yang terbaru menang, sisanya dilaporkan. |
| `split_bills` | `split_bills` | Lihat aturan bill di bawah. `tax`/`tip` hanya untuk `itemized` (lainnya null). `payer_account_id` dipetakan. `linked_transaction_id` dipetakan kalau transaksinya ikut terimpor, kalau tidak null + dilaporkan. |
| `split_bill_participants` | `split_bill_participants` | `user_id` dipetakan. `position` = urutan `id` sumber (`p-<epoch>-…`, urutan pembuatan). `share_amount`, `status`, `settled_at` disalin apa adanya. |
| `split_bill_items` | `split_bill_items` + `split_bill_item_assignees` | `position` = urutan `id` sumber. `assigned_to[]` → baris assignee lewat id peserta yang sudah dipetakan; id yang tidak ditemukan dilaporkan. |

### Aturan bill

- **Pembayar** (`paid_by_participant_id`), berurutan:
  1. `paid_by_current_user = true` → peserta `is_current_user`.
  2. Tepat satu peserta di bill yang `name` = `paid_by` (persis, lalu
     tanpa beda huruf besar/spasi) → peserta itu.
  3. Tidak cocok (8 bill di backup sekarang, semuanya
     `paid_by_current_user = false`): **tambah peserta baru** bernama
     `paid_by`, share 0, status `paid`, posisi terakhir (Q3, default yang sudah
     disampaikan ke pemilik). Dicatat di laporan sebagai `payer_added`.
- **Share tidak dihitung ulang**: nilai historis dipertahankan. Kalau Σ share ≠
  total, bill tetap diimpor dan dilaporkan (`share_sum_mismatch`). Di backup
  sekarang tidak ada.
- **Status bill dihitung ulang** dengan `splitBillStatus` dari finance-core.
  Kalau berbeda dari status sumber, pakai hasil hitung dan laporkan
  (`status_recomputed`) — ada ±10 di backup sekarang.
- Kategori di luar enum → bill dilewati + dilaporkan.

## Task

Definition of done: aturan repo (`AGENTS.md`), satu commit per task,
`pnpm lint && pnpm check && pnpm build && pnpm test` lolos, integration spec
yang ada tetap hijau.

### 2.1 Importer lengkap · M

- Satu importer per tabel di `scripts/import-supabase/`, dijalankan berurutan
  dalam **satu transaksi DB** (gagal di tengah → tidak ada yang tertulis).
- Flag `--wipe`: kosongkan tabel keuangan (bukan `users`/role) sebelum import,
  wajib kalau tabel keuangan sudah berisi; tanpa flag dan tabel berisi →
  berhenti dengan pesan jelas.
- Idempoten: dua run dengan sumber sama (dengan `--wipe`) → id dan isi
  identik.
- `import-report.json`: per tabel `read/written/skipped` + daftar kejadian
  (`payer_added`, `status_recomputed`, `share_sum_mismatch`, dilewati + alasan),
  hanya id sumber, tanpa nama/email.
- Test: fixture sumber **sintetis** (SQL kecil yang meniru schema Supabase yang
  relevan, dibuat dari `schema.sql` backup — schema boleh, data tidak) berisi
  setiap kasus tepi di atas; integration spec mengimpor fixture ke Postgres
  sementara dan memeriksa hasil per aturan.

### 2.2 Verifikasi otomatis · S

Script `pnpm --filter backend db:verify-supabase-import` membaca sumber dan
target, keluar non-zero kalau ada yang gagal:

- Jumlah baris per tabel sumber = target + dilewati (+ peserta tambahan).
- Per user: Σ saldo akun, Σ amount transaksi per tipe, Σ total bill, Σ share
  per status — sama antara sumber dan target.
- Setiap bill: tepat satu `is_current_user`, pembayar ada, Σ share = total
  (kecuali yang dilaporkan), status = `splitBillStatus`.
- Setiap item itemized punya ≥ 1 assignee.
- Setiap user sumber: hash password sama persis.
- Ringkasan per orang (`computeParticipantSummaries`) dari data target sama
  dengan hasil fungsi yang sama atas data sumber (dengan aturan pembayar di
  atas) — membuktikan angka "utang ke saya / saya berutang" tidak berubah.

### 2.3 Dry run lokal · S

Server target belum ada (Q1), jadi dry run memakai `compose.yml` sebagai
pengganti production:

1. Restore backup ke Postgres sementara.
2. `docker compose up --build -d` (database baru, migrate, backend).
3. Import `--wipe` → verifikasi 2.2 → import kedua (idempotensi) → verifikasi.
4. Smoke test API dengan user sintetis yang dibuat khusus (bukan akun asli):
   daftar split bill, ringkasan per orang, overview — status 200 dan jumlah
   sesuai.
5. Catat durasi tiap langkah (patokan downtime cutover).
6. Bersihkan semua container dan volume.

Laporan dry run (jumlah, durasi, kejadian) ditulis di
`docs/rework/dry-run-<tanggal>.md` di repo target — hanya angka.

### 2.4 Runbook cutover · S

`docs/rework/cutover-runbook.md` di repo target, langkah demi langkah sesuai
§5 Fase 3 di [migration-plan.md](migration-plan.md): freeze app lama, backup
final (`backup.sh`), restore, import, verifikasi, ganti domain, kriteria
rollback, masa rollback 2 minggu, pembersihan Supabase. Durasi dari 2.3.
Bagian server (TLS, backup terjadwal, SMTP) ditandai menunggu Q1/Q2.

## Di luar fase ini

Menjalankan cutover sungguhan dan menyentuh project Supabase (Fase 3).
Fase ini hanya **membaca** backup lokal.
