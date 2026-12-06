# Pengerasan schema (sebelum cutover)

Disisipkan antara [Fase 2](migration-phase-2.md) dan Fase 3. Repo target:
`~/Code/personal-finance-v2` (`main`, Fase 2 selesai di `7f8b5f9a`).

Tujuan: aturan yang sekarang hanya dijaga use case juga dijaga **database**,
supaya data tidak bisa rusak lewat jalur mana pun (importer, SQL manual, bug).
Dasarnya temuan di data Supabase: pembayar yang bukan peserta (8 bill), status
bill basi (10 bill), akun tanpa pemilik, saldo yang diedit tanpa jejak.

Database production belum ada, jadi migration boleh mengubah schema Fase 1
dengan bebas (tidak perlu migrasi data antar versi schema app baru). Importer
Fase 2 dan backup JSON 1.8 ikut disesuaikan.

## Cakupan

| # | Usulan | Dikerjakan |
| --- | --- | --- |
| H1 | Composite FK + unique index parsial | Ya |
| H2 | Status bill dihitung, tidak disimpan | Ya |
| H3 | Saldo = saldo awal + Σ transaksi; koreksi lewat transaksi `adjustment` | Ya |
| H4 | Invariant lintas baris dengan constraint trigger | Ya |
| H5 | Kunci mata uang profil setelah ada data | Ya |
| H6 | Sesuaikan importer, verifikasi, backup JSON; ulang dry run | Ya |
| H7 | Peserta lewat `friend_id` | Tidak (menunggu keputusan pemilik) |
| H8 | Tabel `split_settlements` (+ bayar sebagian) | Tidak (menunggu keputusan pemilik) |

## H1 — Relasi dalam bill dan pemilik yang sama · M

Masalah: FK sekarang hanya ke `id`, sehingga pembayar/assignee bisa peserta
bill lain, dan `payer_account_id`/`linked_transaction_id`/`transactions.account_id`
bisa milik user lain.

- `split_bill_participants`: `UNIQUE (bill_id, id)`.
- Pembayar: kolom `is_payer boolean not null default false` di peserta,
  menggantikan `split_bills.paid_by_participant_id` (menghapus FK melingkar
  bill ↔ peserta). Unique index parsial `(bill_id) WHERE is_payer`.
- Pemilik bill: unique index parsial `(bill_id) WHERE is_current_user`.
- `split_bill_items`: `UNIQUE (bill_id, id)`. `split_bill_item_assignees` dapat
  kolom `bill_id`; FK `(bill_id, item_id)` → items `(bill_id, id)` dan
  `(bill_id, participant_id)` → participants `(bill_id, id)`.
- `accounts`: `UNIQUE (user_id, id)`. FK `(user_id, payer_account_id)` di
  `split_bills` dan `(user_id, account_id)` di `transactions` → accounts
  `(user_id, id)`.
- `transactions`: `UNIQUE (user_id, id)`. FK `(user_id, linked_transaction_id)`
  di `split_bills` → transactions `(user_id, id)`, perilaku hapus tetap
  "hapus transaksi → tautan kosong" (pakai `ON DELETE SET NULL (linked_transaction_id)`,
  Postgres ≥ 15).
- `friends.friend_user_id` dan `split_bill_participants.user_id` tetap FK
  biasa ke `users` (memang lintas user).

Test: integration spec yang mencoba setiap pelanggaran lewat SQL langsung dan
memastikan ditolak.

## H2 — Status bill dihitung · S

- Hapus kolom `split_bills.status`.
- Status dihitung di query repository (agregat peserta selain pembayar:
  semua `paid` → `settled`, sebagian → `partial`, tidak ada → `pending`), sama
  dengan `splitBillStatus` finance-core. Satu fungsi SQL/ekspresi yang dipakai
  semua query (list, detail, filter status, summary, overview), bukan disalin.
- Test: hasil SQL = `splitBillStatus` untuk setiap kombinasi.

## H3 — Saldo diturunkan · M

- `accounts.balance` diganti `opening_balance numeric(15,2) not null default 0`.
- Saldo = `opening_balance` + Σ income − Σ expense + Σ adjustment, dihitung di
  query (satu ekspresi/view bersama, misalnya view `account_balances`). Tidak ada
  lagi kode yang menulis saldo.
- Transaksi tipe baru `adjustment`: `amount` boleh negatif (check:
  `type = 'adjustment' OR amount > 0`, dan `amount <> 0`), kategori khusus
  `Balance Adjustment`. Dikecualikan dari pemasukan/pengeluaran, anggaran,
  analitik, dan ekspor kategori.
- Edit akun: field saldo tetap ada di form ("saldo sekarang"); kalau diubah,
  backend membuat transaksi `adjustment` sebesar selisihnya. Membuat akun:
  saldo awal → `opening_balance`.
- Use case transaksi/split bill tidak lagi memanggil `balanceChanges` untuk
  menulis saldo; fungsi finance-core yang tak terpakai dibuang.
- Test: saldo setelah create/edit/pindah akun/hapus transaksi, settle dengan
  penggantian, koreksi saldo → transaksi adjustment.

## H4 — Invariant lintas baris · M

Constraint trigger `DEFERRABLE INITIALLY DEFERRED` (diperiksa di akhir
transaksi) per bill yang tersentuh perubahan di `split_bills`,
`split_bill_participants`, `split_bill_items`, `split_bill_item_assignees`:

- minimal 2 peserta;
- tepat 1 `is_current_user` dan tepat 1 `is_payer` (H1 menjaga "paling banyak",
  trigger menjaga "tepat satu");
- Σ `share_amount` = `total_amount`;
- `itemized`: Σ item + `coalesce(tax,0)` + `coalesce(tip,0)` = `total_amount`,
  ada ≥ 1 item, setiap item ≥ 1 assignee; non-itemized: tidak ada item,
  `tax`/`tip` null.

Ditulis sebagai migration SQL kustom Drizzle (ikuti cara template untuk SQL
yang tidak bisa diekspresikan schema; cek `scripts/ensure-database-functions.ts`
dan migration kustom yang sudah ada). Pesan error trigger memakai kode
`SQLSTATE` khusus supaya repository bisa memetakannya ke error domain kalau
lolos validasi aplikasi.

Data lama yang melanggar (Σ share ≠ total) tidak ada di backup sekarang; kalau
nanti muncul saat cutover, importer melaporkannya dan bill itu dilewati (lebih
baik ketahuan daripada diam-diam disesuaikan).

Test: integration spec untuk setiap invariant (pelanggaran ditolak saat
commit; urutan insert bebas di dalam satu transaksi).

## H5 — Kunci mata uang · S

`PUT /finance/profile` menolak perubahan `currency_code` (409, pesan jelas)
kalau user sudah punya akun, transaksi, anggaran, atau split bill. Form
pengaturan menonaktifkan pilihan mata uang dengan penjelasan. Test jalur
diizinkan dan ditolak.

## H6 — Importer, verifikasi, backup JSON · S

- Importer: pembayar → `is_payer`; `accounts.balance` sumber →
  `opening_balance` = saldo sumber − efek transaksi sumber akun itu (supaya
  saldo hasil hitung = saldo sumber); event `status_recomputed` diganti
  laporan "status sumber ≠ status hitung" (informasi saja).
- Verifikasi: tambah cek saldo hasil hitung = saldo sumber per akun; cek lain
  disesuaikan dengan schema baru.
- Backup JSON (1.8): export menulis saldo hasil hitung dan status hasil hitung
  (format v2 tetap); import mengisi `opening_balance` dengan cara yang sama
  seperti importer; file lama tetap terbaca.
- Ulang dry run 2.3 dengan backup asli; perbarui
  `docs/rework/dry-run-*.md` dan runbook bila langkah/durasi berubah.

## Urutan eksekusi

```text
Putaran A (split bill): H1 → H2 → H4
Putaran B (keuangan):   H3 → H5 → H6
```

Satu commit per task. Setiap commit: `pnpm lint && pnpm check && pnpm build &&
pnpm test` lolos, dan seluruh integration suite hijau terhadap Postgres
sementara.
