---
title: TW-Link (Obrolan Offline, Grup & Upload Laptop)
description: Komunikasi tim lapangan tanpa kuota internet, kelola grup armada, antrean pesan offline otomatis, kirim/terima misi KMZ, serta tukar file Laptop & Upload DEM tanpa sandi.
---

Di tengah kebun sawit, hutan, atau area tambang yang tidak terjangkau sinyal seluler, pilot tetap bisa berkoordinasi antar-remote **DJI RC 2 / Tablet / HP** serta memindahkan file misi atau DEM `.tif` dari **Laptop** tanpa perlu membuat Posko dan tanpa mengetik sandi.

Seluruh obrolan, grup, dan kontak **Rekan** yang sudah disimpan tetap tampil dan tersimpan rapi lintas project.

---

## Persiapan Awal (Cukup Sekali)

1. Saat pertama membuka **Fitur → TW-Link**, isi **Nama Perangkat** Anda (misal: `RC2 Rwanda` atau `HP Tim 2`) agar rekan tim langsung mengenali unit Anda.
2. Pastikan 3 tombol indikator di bar atas menyala hijau (`Wi-Fi`, `BT`, `Lokasi`):
   - **Wi-Fi (ON)**: tidak perlu tersambung internet.
   - **BT / Bluetooth (ON)**: perangkat sekitar otomatis muncul tanpa perlu menekan tombol Scan.
   - **Lokasi (ON)**: syarat sistem Android untuk deteksi perangkat sekitar.
   - Jika salah satu masih merah, ketuk tombol tersebut untuk membuka pop-up aktivasi 1-ketuk.

---

## 3 Tab Utama TW-Link

### 1. 💬 Obrolan (Khusus Pro / Enterprise)
Tampilan daftar di kiri terbagi menjadi 4 kelompok yang rapi:
- **`GRUP SAYA`**: grup yang sudah Anda buat atau ikuti.
- **`GRUP SEKITAR`**: grup aktif di sekitar yang bisa Anda minta gabung.
- **`REKAN`**: kontak yang sudah Anda simpan (`✓ Rekan`) — tetap muncul meski sedang **Offline**.
- **`ORANG`**: perangkat TW-Mapper baru yang terdeteksi otomatis di sekitar Anda.

**Fitur penting di dalam Obrolan:**
- **Pesan terbaru selalu di atas**: setiap chat, misi masuk, atau permintaan gabung otomatis menaikkan obrolan tersebut ke baris paling atas dengan sorotan terang agar tidak pernah terlewat.
- **Antrean Offline (`🕒`)**: saat rekan sedang Offline, pesan teks, pin peta, maupun kirim misi masuk ke antrean (`🕒 Menunggu`, bisa dibatalkan) lalu **otomatis terkirim (`✓✓`)** begitu terhubung kembali. Jika ada antrean sisa dari kemarin, ketuk **`Hapus Lama`** agar tidak nyasar terkirim.
- **Balas Cepat (`+`) & Status Jujur**: ketuk tombol **`+`** di samping kolom ketik untuk mengirim misi, pin peta, atau balasan status cepat (**`● Siap`**, **`🚁 Terbang`**, **`🛬 Landing`**, **`🔋 Ganti Baterai`**) tanpa memenuhi layar chat. Setelah Inject ke DJI Fly, status otomatis menjadi **`Misi Terpasang`** (tidak otomatis berubah ke *Terbang* sebelum Anda benar-benar lepas landas).
- **Manajemen Grup**: pembuat grup otomatis menjadi **`👑 Ketua`**, bisa menunjuk **`🛡️ Moderator`**, menyetujui/menolak permintaan gabung (`✓ Terima` / `✕ Tolak`), mengatur akses (**Publik**, **Konfirmasi**, **Undangan**), serta siapa yang boleh menambah/mengeluarkan anggota. Anggota dapat memilih **`🚪 Keluar`**, sedangkan Ketua bisa **`🗑 Hapus Grup`**.
- **Blokir & Buka Blokir**: orang asing yang mengganggu dapat diblokir (`🚫 Blokir`) dan dibuka kembali kapan saja lewat filter **`🚫 Diblokir`**.
- **Notif Mengambang & Fokus Terbang (`🔔 Notif` / `🔕 Fokus`)**: saat membuka DJI Fly, pesan & misi baru muncul di kartu pojok + angka badge pada tombol **`TW`**. Aktifkan **`🔕 Fokus`** dari header atau kartu DJI Fly untuk membisukan chat biasa selama terbang — **Misi Masuk** dan **`🚨 SOS`** tetap menembus agar tidak ada info penting yang tertinggal.
- **Sinyal Darurat (`SOS` Tahan-Isi)**: tekan dan **tahan tombol `SOS`** hingga bar merah terisi penuh (*loading bar* ~1,5 detik) agar tidak terpicu secara tidak sengaja. Saat aktif, layar masuk ke **Mode SOS Layar Penuh** yang terus menyiarkan alarm darurat ke **semua** perangkat di sekitar tanpa terkecuali, lengkap dengan tombol besar **`HENTIKAN SOS`** bila keadaan sudah aman.

### 2. 📤 Kirim Misi (Khusus Pro / Enterprise)
1. Centang 1 atau beberapa file `.kmz` (ketuk **`+ Misi Aktif`** untuk menambahkan misi peta saat ini, atau ikon **`🗑`** untuk menghapus file yang tidak diperlukan).
2. Pilih target **Grup** atau **Rekan/Orang** (baik **Online** maupun **Offline**).
3. Ketuk **`📤 Kirim Misi`** — langsung terkirim jika Online, atau masuk antrean otomatis jika sedang Offline.

### 3. 📥 Terima Misi (Tersedia di Paket Hobby & Pro)
Seluruh misi `.kmz`, `.kml`, atau `.twm` yang diterima dari rekan maupun Laptop langsung tersimpan rapi. Ketuk **`Muat ke Peta`** untuk menampilkan rute di peta atau ikon **`🗑`** untuk menghapusnya.

---

## 💻 Sambung ke Laptop & 🏔️ Upload DEM

Baik tombol **`💻 Laptop`** di header TW-Link maupun **`Upload QR`** di menu **Follow Terrain** mendukung dua mode koneksi tanpa mengetik sandi (dilindungi token acak `?k=...` pada QR):

| Kondisi Lapangan | Mode yang Dipilih | Cara Penggunaan |
|---|---|---|
| **Di basecamp / pakai Hotspot HP** | **`Wi-Fi / Hotspot Sama`** | Sambungkan Laptop dan Remote ke Wi-Fi / Hotspot HP yang sama, lalu buka alamat `?k=...` di browser Laptop atau scan QR. |
| **Di tengah kebun tanpa router / kuota** | **`Wi-Fi Langsung Remote`** | Remote membuat Wi-Fi lokalnya sendiri tanpa router/internet. Hubungkan Laptop ke Wi-Fi lokal remote (atau scan QR), lalu buka `192.168.49.1` di browser Laptop. |

> [!NOTE]
> *Catatan Dokumentasi: Gambar panduan antarmuka terbaru TW-Link & Upload DEM tanpa sandi sedang disiapkan untuk pembaruan berikutnya. Panduan lengkap juga dapat dibaca langsung di dalam aplikasi lewat tombol **`📖 SOP`**.*
