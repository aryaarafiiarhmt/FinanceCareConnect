# Finance Care Connect — Update

Repo ini tempat distribusi update aplikasi pendamping **Finance Care Connect**
(Android) untuk bot Telegram @financeafibot.

## Isi

- `versi.json` — manifest versi terbaru. Aplikasi mengecek file ini untuk
  tahu ada update atau tidak.
- `FinanceCareConnect-vX.Y.Z.apk` — file APK tiap rilis.

## Cara rilis versi baru

1. Upload APK baru ke repo ini (drag-and-drop di halaman GitHub).
2. Perbarui `versi.json`: `versionCode`, `versionName`, `apkUrl`, `apkMd5`,
   `apkSize`, `changelog`.
3. Selesai — aplikasi akan menawarkan update saat dibuka.

## Catatan

- APK HARUS ditandatangani dengan kunci yang sama seperti v1.0.0, kalau
  tidak Android menolak install sebagai update.
- Install pertama dan tiap update sideload bisa diblokir Play Protect
  ("App blocked...") — matikan "Scan apps with Play Protect" dulu,
  install, boleh dinyalakan lagi.
