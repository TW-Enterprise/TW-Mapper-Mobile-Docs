---
title: TW-Link (Obrolan & SOS Offline Bluetooth Mesh)
description: Komunikasi tim lapangan tanpa kuota internet dan tanpa perlu Posko Wi-Fi melalui Bluetooth Mesh otomatis, lengkap dengan sinkronisasi status, undangan grup 1-ketuk, serta Posko Wi-Fi opsional untuk kirim misi besar.
---

Di tengah kebun sawit, hutan, atau area tambang yang tidak terjangkau sinyal seluler — **bahkan saat Wi-Fi dimatikan total** — pilot tetap bisa berkoordinasi antar-remote **DJI RC 2 / Tablet / HP** lewat **Bluetooth Mesh otomatis**. Untuk transfer file `.kmz` / DEM dari Laptop, gunakan menu terpisah **Fitur → Transfer Laptop**.

Seluruh obrolan, grup, dan kontak **Rekan** yang sudah disimpan tetap tampil dan tersinkron otomatis lintas perangkat saat kembali terhubung.

---

## Persiapan Awal (Cukup Sekali)

1. Saat pertama membuka **Fitur → TW-Link**, isi **Nama Perangkat** Anda (misal: `RC2 Rwanda` atau `HP Tim 2`) agar rekan tim langsung mengenali unit Anda.
2. Pastikan **`BT` (Bluetooth)** dan **`Lokasi`** menyala hijau agar deteksi dan pengiriman pesan berjalan 100% otomatis tanpa tombol Scan manual.
3. **`Wi-Fi`** boleh **mati** untuk chat, status terbang, pin peta, dan SOS. Nyalakan hanya bila ingin memakai opsi **`Boost Wi-Fi` (Posko)** untuk memindahkan file KMZ berukuran besar.
4. Izinkan notifikasi (**Mode Siaga TW-Link**) agar pesan dan SOS tetap masuk saat layar mati, di dalam **DJI Fly**, maupun di luar kedua aplikasi.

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
- **Status Centang Merah vs Hijau & Antrean Offline**:
  - **Centang Merah (`✓ Antre` / `✓ Gagal`)**: pesan **belum keluar / gagal terkirim** (misal rekan sedang Offline). Pesan tersimpan aman di antrean (bisa dibatalkan atau diketuk untuk kirim ulang) dan **otomatis dikirim** begitu rekan terhubung lewat Wi-Fi maupun Bluetooth. Jika ada antrean sisa dari kemarin, ketuk **`Hapus Lama`** agar tidak nyasar terkirim.
  - **Centang 1 Hijau (`✓`)**: pesan sudah keluar dari HP/Remote Anda lewat jalur Wi-Fi atau Bluetooth, menunggu konfirmasi balik dari perangkat rekan.
  - **Centang 2 Hijau (`✓✓`)**: pesan sudah benar-benar masuk ke perangkat rekan.
  - **Centang 2 Biru (`✓✓`)**: pesan sudah dibuka dan dibaca oleh rekan.
- **Balas Cepat (`+`) & Status Jujur**: ketuk tombol **`+`** di samping kolom ketik untuk mengirim misi, pin peta, atau balasan status cepat (**`● Siap`**, **`🚁 Terbang`**, **`🛬 Landing`**, **`🔋 Ganti Baterai`**) tanpa memenuhi layar chat. Setelah Inject ke DJI Fly, status otomatis menjadi **`Misi Terpasang`** (tidak otomatis berubah ke *Terbang* sebelum Anda benar-benar lepas landas).
- **Manajemen Grup & Undangan 1-Ketuk / QR**: pembuat grup otomatis menjadi **`👑 Ketua`**, bisa menunjuk **`🛡️ Moderator`**, menyetujui/menolak permintaan gabung (`✓ Terima` / `✕ Tolak`), mengatur akses (**Publik**, **Konfirmasi**, **Undangan**), serta mengirim undangan 1-ketuk langsung via Bluetooth (untuk **DJI RC 2** maupun HP) atau membagikan **QR & Kode Undangan** lewat ikon **`Undang`**. Rekan dapat menempel kode di tombol scan samping **`+ Grup`** untuk langsung bergabung.
- **Indikator Kedekatan Sinyal Bluetooth**: menampilkan status kedekatan perangkat rekan (`Sangat Dekat`, `Dekat`, `Hangat`, `Jauh`) beserta bar sinyal langsung di daftar & header obrolan.
- **Mode Hemat Baterai Otomatis**: ketika baterai turun di bawah **20%** (atau layar mati), pemindaian Bluetooth otomatis beralih ke mode hemat daya, kecuali saat darurat **SOS** aktif.
- **Blokir & Buka Blokir**: orang asing yang mengganggu dapat diblokir (`🚫 Blokir`) dan dibuka kembali kapan saja lewat filter **`🚫 Diblokir`**.
- **Bersihkan Isi Chat (`🗑` di kanan atas obrolan)**: mengetuk ikon sapu merah di kanan atas header chat menampilkan dua pilihan langsung — **`Perangkat Ini`** (bersih lokal saja) atau **`Untuk Semua`** (ikut membersihkan layar rekan/grup), **tanpa menghapus** kontak rekan maupun keanggotaan/enkripsi grup.
- **Notifikasi Lengkap (Peta Utama, DJI Fly, & Luar Aplikasi)**:
  - Saat di layar utama peta **TW-Mapper**, pesan/misi/SOS masuk muncul di kartu toast pojok + angka badge merah pada tombol **Fitur**.
  - Saat membuka **DJI Fly**, pesan & misi muncul di kartu overlay + angka badge pada tombol **`TW`** (aktifkan **`🔕 Fokus`** untuk membisukan chat biasa saat terbang; **Misi Masuk** & **`🚨 SOS`** tetap tembus).
  - Saat berada di luar kedua aplikasi atau layar terkunci, **Mode Siaga TW-Link** tetap aktif di latar belakang (bisa dimatikan langsung dari notifikasi `Matikan`) dan sinyal **SOS** menembus mode Jangan Ganggu (*Bypass DND*).
- **Sinyal Darurat (`SOS` Tahan-Isi)**: tekan dan **tahan tombol `SOS`** hingga bar merah terisi penuh (*loading bar* ~1,5 detik) agar tidak terpicu secara tidak sengaja. Saat aktif, layar masuk ke **Mode SOS Layar Penuh** yang terus menyiarkan alarm darurat ke **semua** perangkat di sekitar tanpa terkecuali, lengkap dengan tombol besar **`HENTIKAN SOS`** bila keadaan sudah aman.
- **Estafet Jarak Jauh & Simpan-Teruskan (Mesh Bluetooth)**: jika rekan tim berada di luar jangkauan langsung Anda (misalnya terhalang blok sawit), perangkat pilot lain di tengah otomatis meneruskan **SOS**, **Pin Peta**, dan **Chat Grup** secara berantai (*multi-hop*). Perangkat yang baru datang ke lokasi juga otomatis menerima SOS dan pesan grup penting terbaru yang sempat tertinggal.
- **Obrolan Grup Terenkripsi (`🔒`)**: setiap grup armada baru otomatis terlindungi enkripsi kunci grup sehingga koordinat blok dan obrolan tim tidak bisa dibaca perangkat luar yang belum disetujui masuk.

---

## 📡 Boost Wi-Fi / Posko (Opsional — untuk File KMZ Besar)

Untuk chat harian, pin peta, status terbang, dan SOS, Anda **tidak perlu** membuka menu Posko karena semuanya berjalan otomatis lewat Bluetooth. Gunakan tombol **`Boost Wi-Fi`** di kanan atas hanya ketika ingin mempercepat pengiriman file `.kmz` besar atau menghubungkan banyak remote di basecamp:
- **Pemilih Band (`Auto` / `5 GHz` / `2.4 GHz`)**:
  - Pilih **`5 GHz`** saat masih di darat / *briefing* untuk memindahkan file KMZ besar dengan cepat.
  - Saat **Mode Terbang (`🔕 Fokus`)** aktif, aplikasi otomatis menjaga koneksi agar tetap aman di **`2.4 GHz`** atau jalur **Bluetooth** supaya tidak mengganggu sinyal video drone.
- **Jalur Prioritas SOS & Chat**: saat mengirim file misi KMZ berukuran besar lewat Posko Wi-Fi, pesan **SOS**, lokasi pilot, dan chat tetap didahulukan agar tidak pernah macet.
- **Jembatani Posko (`Jembatani`)**: jika ada dua Posko berbeda di lapangan, anggota yang menjangkau keduanya dapat menekan **`Jembatani`** (setelah disetujui Ketua Posko) agar informasi penting dan SOS tersambung antar kedua tim.

### 2. 📤 Kirim Misi (Khusus Pro / Enterprise)
1. Centang 1 atau beberapa file `.kmz` (ketuk **`+ Misi Aktif`** untuk menambahkan misi peta saat ini, atau ikon **`🗑`** untuk menghapus file yang tidak diperlukan).
2. Pilih target **Grup** atau **Rekan/Orang** (baik **Online** maupun **Offline**).
3. Ketuk **`📤 Kirim Misi`** — langsung terkirim jika Online, atau masuk antrean otomatis jika sedang Offline.

### 3. 📥 Terima Misi (Tersedia di Paket Hobby & Pro)
Seluruh misi `.kmz`, `.kml`, atau `.twm` yang diterima dari rekan maupun Laptop langsung tersimpan rapi. Ketuk **`Muat ke Peta`** untuk menampilkan rute di peta atau ikon **`🗑`** untuk menghapusnya.

---

## 💻 Transfer Laptop (Web) & 🏔️ Upload DEM

Menu **Fitur → Transfer Laptop** kini terpisah agar TW-Link lebih ringkas. Baik **`💻 Transfer Laptop`** maupun **`Upload QR`** di menu **Follow Terrain** mendukung dua mode koneksi tanpa mengetik sandi (dilindungi token acak `?k=...` pada QR):

| Kondisi Lapangan | Mode yang Dipilih | Cara Penggunaan |
|---|---|---|
| **Di basecamp / pakai Hotspot HP** | **`Wi-Fi / Hotspot Sama`** | Sambungkan Laptop dan Remote ke Wi-Fi / Hotspot HP yang sama, lalu buka alamat `?k=...` di browser Laptop atau scan QR. |
| **Di tengah kebun tanpa router / kuota** | **`Wi-Fi Langsung Remote`** | Remote membuat Wi-Fi lokalnya sendiri tanpa router/internet. Hubungkan Laptop ke Wi-Fi lokal remote (atau scan QR), lalu buka `192.168.49.1` di browser Laptop. |

> [!NOTE]
> *Catatan Dokumentasi: Gambar panduan antarmuka terbaru TW-Link & Upload DEM tanpa sandi sedang disiapkan untuk pembaruan berikutnya. Panduan lengkap juga dapat dibaca langsung di dalam aplikasi lewat tombol **`📖 SOP`**.*
