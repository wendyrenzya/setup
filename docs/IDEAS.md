# IDEAS

Semua ide baru wajib masuk ke file ini terlebih dahulu.

Template:

## Judul Ide
- Tanggal:
- Masalah:
- Solusi:
- Dampak Arsitektur:
- Prioritas:
- Status:

## notif — Authenticator (TOTP) + Notification Relay Service
- Tanggal: 2026-08-14
- Masalah: OTP/2FA di semua produk (Qilo, QiloBite, bengkel-app, wkwkwk) masih bergantung SMS/WA API yang mahal & dimonetize berlebihan oleh Meta. Tiap produk juga harus reimplement notifikasi transaksional (giliran, promo, pengumuman) sendiri-sendiri.
- Solusi: satu service backend terpusat ("notif") + satu app end-user yang berfungsi ganda:
  1. **OTP/2FA (TOTP)** — notif generate & simpan secret per (tenant, user_ref) di server. App notif generate kode 6-digit secara lokal/offline dari secret itu (standar TOTP, RFC 6238) — tidak butuh jaringan sama sekali saat login. Business backend verifikasi via `POST /v1/otp/verify`. Enrollment via deep link (app sama-sama di 1 HP) + fallback QR (beda device).
  2. **Notifikasi (giliran/promo/pengumuman)** — notif jadi relay stateless: produk manggil `POST /v1/notify` dengan FCM token & kredensial FCM **milik produk itu sendiri** (bukan FCM notif), dikirim ke app end-customer produk itu (bukan ke app notif). Ini murni backend-to-backend, tidak melibatkan app notif sama sekali.
- Dampak Arsitektur:
  - Produk existing (Qilo, dll) TETAP pegang app end-customer + Firebase project sendiri-sendiri. Cuma nambah pemanggilan REST API ke notif buat OTP & notify.
  - notif butuh: D1 (tenants/API key per produk, TOTP secrets per tenant+user), app Android baru (daftar akun terenkripsi + kode TOTP berputar per bisnis).
  - **Riset teknis penting**: "bring your own FCM" (1 app terima push dari banyak Firebase project berbeda) SUDAH TIDAK DIDUKUNG Google — fitur multi-sender FCM dihapus sejak firebase-messaging 22.0.0 (~2021, dokumentasi baru dicabut Okt 2022). Ini alasan kenapa desain akhirnya jadi: tiap produk pakai FCM sendiri, notif cuma relay.
  - Recovery device hilang: `notif_id` persistent per install + verifikasi nomor HP (SMS, sekali pakai, bukan tiap OTP) → server re-issue ulang secret yang sama ke device baru (karena server memang sudah pegang copy secret buat verify) → device lama di-revoke otomatis. Tidak perlu backup blob terenkripsi terpisah kayak Authy.
- Prioritas: belum ditentukan
- Status: Diskusi — belum eksekusi. Open questions: detail enrollment flow (QR digenerate di sisi mana), rate limit `/v1/otp/verify`, branding multi-bisnis di UI app notif, provisioning/rotasi API key per produk.
