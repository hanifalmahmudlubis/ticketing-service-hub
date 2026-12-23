# Desain Database

PostgreSQL 16 atau lebih baru. Ini adalah rancangan; migration baru ditulis setelah disetujui.

## 1. Aturan umum

- Primary key `bigint` identity. URL tiket memakai `number`, dan izin tetap dicek di setiap permintaan.
- Waktu memakai `timestamptz` dalam UTC, lalu ditampilkan dalam zona waktu perusahaan.
- Nilai enum disimpan sebagai `text` dengan `CHECK`, agar mudah ditambah lewat migration.
- Foreign key memakai `ON DELETE RESTRICT`. Data induk dinonaktifkan lewat `is_active`, bukan dihapus.
- Tidak ada kolom `tenant_id`, karena satu database hanya untuk satu perusahaan.

## 2. Relasi Rilis 1

```mermaid
erDiagram
    departments ||--o{ users : "tempat kerja"
    users ||--o{ team_user : ""
    teams ||--o{ team_user : ""
    teams ||--o{ ticket_categories : "tim tujuan"
    sla_policies ||--o{ ticket_categories : ""
    sla_policies ||--|{ sla_targets : ""
    business_calendars ||--o{ sla_targets : ""
    business_calendars ||--o{ business_hours : ""
    business_calendars ||--o{ holidays : ""
    ticket_categories ||--o{ tickets : ""
    teams ||--o{ tickets : "ditangani"
    users ||--o{ tickets : "melapor"
    users |o--o{ tickets : "menangani"
    tickets ||--o{ ticket_comments : ""
    tickets ||--o{ ticket_attachments : ""
    ticket_comments |o--o{ ticket_attachments : ""
    tickets ||--|{ ticket_events : ""
    tickets ||--|{ ticket_sla_clocks : ""
```

## 3. Identity

**departments** — `id`, `name`, `code` unik, `parent_id` null, `is_active`, timestamps

**users** — `id`, `name`, `email` unik tanpa membedakan huruf besar, `password`, `employee_no` unik null, `phone` null, `job_title` null, `department_id` null, `locale` null, `is_active`, `must_change_password`, `two_factor_secret` terenkripsi null, `two_factor_recovery_codes` terenkripsi null, `two_factor_confirmed_at` null, `last_login_at` null, `anonymized_at` null, `remember_token`, timestamps

**teams** — `id`, `name` unik, `is_active`, timestamps

**team_user** — `team_id`, `user_id`, `is_lead`; PK (`team_id`, `user_id`)

Tabel peran dan izin mengikuti migration `spatie/laravel-permission`. Tabel `sessions` dan `password_reset_tokens` mengikuti Laravel.

## 4. Platform

**settings** — mengikuti migration `spatie/laravel-settings`.

**audit_logs** — `id`, `occurred_at`, `actor_type` (`user`, `system`), `actor_id` null, `event`, `subject_type` null, `subject_id` null, `changes` jsonb null, `ip` inet null, `user_agent` null, `request_id` null
Index: `occurred_at`, (`actor_id`, `occurred_at`), (`subject_type`, `subject_id`), `event`

**number_sequences** — `scope`, `period`, `last_value`; PK (`scope`, `period`)

## 5. Sla

**business_calendars** — `id`, `name` unik, `timezone`, `is_24x7`, timestamps

**business_hours** — `id`, `calendar_id`, `weekday` 1–7, `opens_at` time, `closes_at` time; `CHECK (closes_at > opens_at)`. Istirahat dibuat sebagai dua baris. Rentang yang tumpang tindih ditolak saat disimpan.

**holidays** — `id`, `calendar_id`, `date`, `name`; unik (`calendar_id`, `date`)

**sla_policies** — `id`, `name` unik, `is_default`, `is_active`, timestamps. Index unik parsial menjamin hanya satu kebijakan default.

**sla_targets** — `id`, `policy_id`, `priority`, `calendar_id`, `response_minutes`, `resolution_minutes`; unik (`policy_id`, `priority`); kedua menit harus lebih dari 0

## 6. Ticketing

**ticket_categories** — `id`, `parent_id` null, `name`, `team_id`, `sla_policy_id` null (memakai default), `sort_order`, `is_active`, timestamps. Kedalaman paling banyak dua tingkat.

**tickets**

| Kolom | Tipe | Catatan |
|---|---|---|
| `id` | bigint | PK |
| `number` | text | Unik, misalnya `INC-2026-000123` |
| `type` | text | Rilis 1: `incident` |
| `title` | text | Maksimal 150 karakter |
| `description` | text | Teks biasa |
| `requester_id` | FK users | Yang mengalami masalah |
| `created_by_id` | FK users | Berbeda bila dibuatkan teknisi |
| `department_id` | FK null | Disalin dari pelapor saat dibuat |
| `category_id` | FK | |
| `team_id` | FK | Wajib, sehingga selalu ada penanggung jawab |
| `assignee_id` | FK users null | |
| `impact` | text | `single`, `team`, `organization` |
| `urgency` | text | `low`, `medium`, `high` |
| `priority` | text | `P1`–`P4`, hasil matriks |
| `status` | text | Enam status |
| `pending_reason` | text null | `requester`, `vendor` |
| `resolution_note` | text null | |
| `source` | text | `portal`, `agent` |
| `reopen_count` | int | Default 0 |
| `resolved_at`, `closed_at`, `cancelled_at` | timestamptz null | |
| `search` | tsvector | Generated dari `number`, `title`, `description` |
| timestamps | | |

Constraint:

```sql
CHECK ((status = 'pending') = (pending_reason IS NOT NULL))
CHECK (status <> 'new' OR assignee_id IS NULL)
CHECK (status NOT IN ('in_progress','pending') OR assignee_id IS NOT NULL)
CHECK (status NOT IN ('resolved','closed') OR resolution_note IS NOT NULL)
```

Index: (`team_id`, `status`, `priority`), (`assignee_id`, `status`), (`requester_id`, `created_at`), `category_id`, `created_at`, GIN `search`

**ticket_comments** — `id`, `ticket_id`, `author_id`, `visibility` (`public`, `internal`), `body`, `created_at`. Komentar tidak dapat diedit; koreksi ditulis sebagai komentar baru.

**ticket_attachments** — `id`, `ticket_id`, `comment_id` null, `uploader_id`, `disk`, `path` unik, `original_name`, `mime_type`, `size_bytes`, `sha256`, `created_at`. Lampiran pada catatan internal ikut internal.

**ticket_events** — `id`, `ticket_id`, `type`, `actor_type`, `actor_id` null, `data` jsonb, `is_public`, `occurred_at`. Menjadi riwayat di layar tiket dan sumber laporan. Isi komentar tidak disalin ke sini.

**ticket_sla_clocks** — `id`, `ticket_id`, `kind` (`response`, `resolution`), `calendar_id`, `target_minutes`, `remaining_minutes`, `running_since` null, `due_at` null, `warn_at` null, `warned_at` null, `met_at` null, `breached_at` null, `stopped_at` null, timestamps
Unik (`ticket_id`, `kind`). Index parsial `due_at` dan `warn_at` untuk clock yang berjalan.

`remaining_minutes` adalah sisa pada saat `running_since`. Saat berjalan, `due_at` = `running_since` ditambah sisa menit kerja.

## 7. Notification

**notifications** — mengikuti tabel bawaan Laravel.

**notification_templates** — `id`, `event`, `locale`, `subject`, `body`, timestamps; unik (`event`, `locale`). Hanya variabel dari daftar yang diizinkan yang diganti; template tidak dijalankan sebagai Blade.

## 8. Riwayat yang tidak dapat diubah

`audit_logs` dan `ticket_events` memakai trigger PostgreSQL yang menolak `UPDATE` dan `DELETE`.

- `ticket_events` mencatat perubahan tiket.
- `audit_logs` mencatat login, akses, pengguna, peran, pengaturan, dan ekspor.

**Batasnya:** pemegang akses administrator database tetap dapat mematikan trigger. Perlindungan lebih kuat, seperti pengiriman log ke sistem lain, masuk Rilis 3.

Riwayat hanya menyimpan ID pelaku, bukan nama atau email. Dengan begitu, akun dapat dianonimkan tanpa mengubah riwayat.

## 9. Nomor tiket

```sql
INSERT INTO number_sequences (scope, period, last_value) VALUES ('incident', '2026', 1)
ON CONFLICT (scope, period) DO UPDATE SET last_value = number_sequences.last_value + 1
RETURNING last_value;
```

Perintah ini aman saat banyak tiket dibuat bersamaan. Perubahan format hanya berlaku untuk tiket baru.

## 10. Rilis berikutnya

Garis besar saja. Kolom dirancang saat modulnya dikerjakan.

| Rilis | Tabel |
|---|---|
| 2 | `approval_flows`, `approval_requests`, `approval_steps`, `catalog_items`, `catalog_item_fields`, `ticket_field_values`, `articles`, `article_versions`, `ticket_ratings`, `canned_responses` |
| 3 | `assets`, `asset_types`, `asset_assignments`, `ticket_assets`, `problems`, `problem_tickets`, `changes`, `inbound_emails`, token API |
