# Auto Order Ranzxy V2

Bot Telegram auto order untuk produk digital. Versi 2.1.0 hasil upgrade besar dengan UI premium dan struktur yang lebih bersih.

## Highlight Upgrade v2.1.0

- Pesan menu sekarang **diedit** saat user pencet tombol baru, bukan dikirim ulang. Chat tidak menumpuk lagi.
- Seluruh teks dan caption pakai `parse_mode: HTML` plus dibungkus `<blockquote>` agar tampilan rapi.
- Notifikasi order sukses ke channel hanya muncul **1x** per transaksi. Duplikat di handler `cek_status_pembayaran` sudah dihapus.
- Layout button ikut style baru `randomMenuColors()` yang dirotasi acak (3 button atas + 2 baris owner/channel) menempel di menu utama dan back home.
- Helper `escapeHTML()` dipasang di tempat yang menampilkan `first_name`, `username`, dan input user lain. Aman buat italic, facemoji, simbol, dan emoji unicode.
- Header file yang sebelumnya bukan komentar valid sudah dirapikan, perbaikan typo `}!`, dan template literal yang sempat terbuka.
- Penamaan brand dan referensi lama (Axioo / Mad Official / Rasya Xinsa / Zexc / Vdx / Kanzx) diganti seragam jadi **Ranzxy Pedia**, `@Ranzxyy`, `@AllTestiRanzxyy`, `@AboutRanzxyPedia`.

## Cara Pakai

```bash
npm install
node Ranzxy.js
```

Pastikan token bot, kredensial Pakasir/Atlantic, dan API panel sudah benar di `config.js` sebelum jalanin.

## File Penting

- `Ranzxy.js` — entry point bot.
- `config.js` — konfigurasi bot, owner, payment, dan panel.
- `lib/payment.js` — adapter payment Pakasir / Atlantic.
- `database/` — JSON storage untuk saldo, voucher, transaksi, stok.
- `referral/` — data referral dan script referral.

## Build Zip

`SC_Auto_Order_Ranzxy_v2_FIXED.zip` berisi seluruh file siap jalan termasuk database awal.
