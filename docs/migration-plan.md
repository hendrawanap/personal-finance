# Rencana migrasi: Supabase → dashboard-template

Membangun ulang personal-finance di atas `dashboard-template` (monorepo Turbo:
Next.js 16 + NestJS + Drizzle + PostgreSQL, auth JWT sendiri), lalu memindahkan
data dan akun dari Supabase. Pola kerjanya mengikuti rework MSB Inventory
(`~/Code/msb-inventory/docs/rework/`).

Disusun 5 Desember 2026 dari kode branch `hendrawanap/narwhal` (commit `24585fc`)
dan backup `~/backups/personal-finance-supabase/20261205-213435/`.

## 1. Kondisi sekarang

| Bagian | Sekarang |
| --- | --- |
| App | Next.js tunggal. API di `app/api/v1/{auth,finance}/*` memanggil Supabase lewat `lib/supabase/server.ts` (service role key, schema `personal_finance`). |
| Auth | Supabase Auth, email + password. 2 user, hash bcrypt `$2a$10$`. Tidak ada OAuth, MFA, atau magic link. |
| Data | `profiles` 2, `accounts` 1, `transactions` 0, `budgets` 0, `friends` 2, `split_bills` 108, `split_bill_participants` 219, `split_bill_items` 69. |
| Lain-lain | Storage, edge functions, vault, realtime: tidak dipakai. Ada mode offline (localStorage, `lib/storage/financeStorage.ts`). |
| Akses data | RLS + function `is_bill_owner`, `is_bill_participant`, `can_access_bill`. Trigger `on_auth_user_created` membuat profile. |

Yang hilang saat lepas dari Supabase: `auth.uid()`/RLS, trigger di `auth.users`,
dan `supabase-js`. Aturan akses pindah ke use case backend.

## 2. Keputusan

| # | Keputusan | Status |
| --- | --- | --- |
| D1 | Repo baru `personal-finance-v2` dari isi `dashboard-template`, remote `template` disimpan untuk merge pembaruan. App lama tetap jalan sampai cutover. | Usulan |
| D2 | Modul bisnis di `apps/backend/src/modules/*` (bukan `packages/*`), sama seperti MSB D4. | Usulan |
| D3 | Semua modul opsional template (booking, cms, discussion, forms, helpdesk, access, payments) dicopot. | Usulan |
| D4 | User pindah ke tabel `users` template dengan **hash bcrypt lama disalin apa adanya**. Template memakai `bcrypt.compare`, yang menerima `$2a$`, jadi user login dengan password lama tanpa reset. | Usulan |
| D5 | Id ikut konvensi template: `varchar(24)` ObjectId. Id lama (`uuid`, `sb-<epoch>-<rand>`) dipetakan lewat `legacy.id_map`. | Usulan |
| D6 | Uang tetap `numeric(15,2)`, bukan `bigint` rupiah: 14 `share_amount` punya pecahan (hasil bagi rata). | Usulan |
| D7 | Mode offline/localStorage tidak dibawa. Data lokal yang belum ter-sync diekspor lewat fitur backup JSON yang sudah ada sebelum cutover. | Perlu konfirmasi |
| D8 | Self-hosted: `compose.yml` template (Postgres, backend, frontend; RustFS tidak dipakai). Lokasi server ditentukan di Q1. | Usulan |
| D9 | Locale default `id-ID`, pesan `en` tetap ditulis (aturan template). | Usulan |

## 3. Model data target

Drizzle schema di modul pemiliknya, migration di-generate (`pnpm run db:generate`).

| Lama | Baru | Catatan |
| --- | --- | --- |
| `auth.users` + `profiles` | `users` (template) + `finance_profiles` | Nama/email ke `users`. `currency_*`, `monthly_savings_target` ke `finance_profiles(user_id)`. Trigger profile diganti event user-registered di backend. |
| `accounts` | `accounts` | `user_id` → FK `users.id`. |
| `transactions` | `transactions` | `type`, `status` jadi `pgEnum`. |
| `budgets` | `budgets` | `period` jadi `pgEnum`. |
| `friends` | `friends` | `friend_user_id` FK nullable ke `users`. |
| `split_bills` | `split_bills` | `paid_by` (teks nama) diganti `paid_by_participant_id` FK, lihat §4. `split_method`, `status` jadi `pgEnum`. |
| `split_bill_participants` | `split_bill_participants` | `user_id` FK nullable. |
| `split_bill_items.assigned_to text[]` | `split_bill_items` + `split_bill_item_assignees(item_id, participant_id)` | Array id dinormalisasi supaya ada FK. Tidak ada id yang menggantung di data sekarang. |

Aturan akses (pengganti RLS), masing-masing jadi unit test di use case:

- Pemilik bill: baca/ubah/hapus bill, peserta, dan item.
- Peserta (cocok `user_id`, atau email cocok dengan email user login): baca bill
  dan item, ubah status settle miliknya sendiri saja.
- Data `accounts`, `transactions`, `budgets`, `friends`, `finance_profiles`:
  hanya pemilik.

## 4. Temuan data yang harus ditangani importer

- `split_bills.paid_by` berisi **nama**, bukan id. 100 dari 108 cocok tepat satu
  nama peserta di bill yang sama; **8 tidak cocok** nama mana pun. Importer
  memetakan yang cocok, dan 8 sisanya dilaporkan untuk diputuskan manual (Q3).
- Setiap bill punya tepat satu peserta `is_current_user`; total share = total
  bill di semua bill. Importer memverifikasi ulang keduanya.
- 13 bill punya `payer_account_id`, 0 punya `linked_transaction_id`.
- Satu-satunya nilai `friends.status` adalah `accepted`.

## 5. Task

Ukuran: **S** ≤ 2 hari, **M** 3–5 hari, **L** > 1 minggu.

### Fase 0 — Fondasi

| # | Task | Ukuran |
| --- | --- | --- |
| 0.1 | Buat repo dari template, ganti nama project, CI. Selesai kalau `pnpm build && pnpm test` dan `docker compose up --build` lolos. | S |
| 0.2 | Copot modul opsional backend + frontend + `packages/*` terkait (D3), ikuti langkah MSB 0.2. | M |
| 0.3 | Katalog permission dan role (`finance:*`, `split_bills:*`; role `member` default untuk user baru). | S |
| 0.4 | Aktifkan registrasi publik (`POST /auth/register` sudah ada, dengan captcha) dan buat `finance_profiles` saat user terdaftar. | S |

### Fase 1 — Modul bisnis (backend + frontend per modul)

| # | Task | Ukuran |
| --- | --- | --- |
| 1.1 | `profiles`: pengaturan mata uang dan target tabungan. | S |
| 1.2 | `accounts` | S |
| 1.3 | `transactions` (+ saldo akun) | M |
| 1.4 | `budgets` | S |
| 1.5 | `friends` + pencarian user | S |
| 1.6 | `split-bills`: metode equal/exact/itemized, pajak, tip, settle per peserta, akses peserta (§3). | L |
| 1.7 | Dashboard & analytics | M |
| 1.8 | Export/import backup JSON (pengganti `finance/sync`, `reset`, `clear`). | S |

Setiap task ikut definition of done MSB (`04-tasks.md`): domain/application/
infrastructure/presentation, `@Permissions`, unit test aturan, audit log,
data source `http` + `mock`, pesan `id-ID` + `en`.

### Fase 2 — Migrasi data

| # | Task | Ukuran |
| --- | --- | --- |
| 2.1 | Importer `apps/backend/scripts/import-supabase/`: baca `full.dump` yang di-restore ke Postgres sementara, tulis lewat schema Drizzle, `legacy.id_map`, flag `--wipe`, laporan `import-report.json`. | M |
| 2.2 | Verifikasi: jumlah baris, Σ uang per user, share = total per bill, assignee item, login dengan password lama untuk kedua akun. | S |
| 2.3 | Dry run penuh di server target dari backup terbaru. | S |

### Fase 3 — Cutover

1. Umumkan jam freeze. Matikan tulis di app lama (maintenance mode atau cabut
   service role key).
2. Jalankan `~/backups/personal-finance-supabase/backup.sh` → backup final.
3. Importer `--wipe` ke production baru, lalu verifikasi 2.2.
4. Arahkan domain ke app baru. Kedua user login dengan password lama.
5. **Rollback:** domain kembali ke app lama, cabut freeze. Supabase tidak
   disentuh sampai masa rollback lewat (usul: 2 minggu).
6. Setelah masa rollback: backup terakhir, drop `legacy` schema, pause/hapus
   project Supabase.

## 6. Sebelum mulai

- **Tutup RLS di `split_bills` dan `split_bill_participants`** sekarang. Selama
  Supabase masih hidup, kedua tabel bisa dibaca siapa pun yang punya anon key.
- **Reset password database Supabase**: password lama sempat tertulis di chat.
- Backup bersifat rahasia (data pribadi, hash password, session token); simpan
  salinan terenkripsi di luar WSL.

## 7. Pertanyaan terbuka

| # | Pertanyaan |
| --- | --- |
| Q1 | Server self-hosted di mana (VPS, home server)? Menentukan TLS, backup Postgres terjadwal, dan email. |
| Q2 | Reset password lewat email perlu ada? Template mengirim mail lewat Microsoft Graph atau SMTP; perlu akun SMTP. |
| Q3 | 8 bill yang `paid_by`-nya tidak cocok nama peserta: pilih peserta pembayar manual, atau tambah peserta baru? |
| Q4 | D7: aman membuang mode offline? |
| Q5 | Repo baru (D1) atau rework di repo ini? |
