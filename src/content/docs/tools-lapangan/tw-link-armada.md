---
title: TW-Link (Obrolan & SOS Offline Bluetooth Mesh)
description: Komunikasi tim lapangan tanpa kuota internet melalui Bluetooth Mesh otomatis, lengkap dengan SOS berlokasi GPS, Pin Peta klik-ke-peta, suara notifikasi, dan Wi-Fi Direct opsional untuk misi besar.
---

Di tengah kebun sawit, hutan, atau area tambang yang tidak terjangkau sinyal seluler — **bahkan saat Wi-Fi dimatikan total** — pilot tetap bisa berkoordinasi antar-perangkat melalui **Bluetooth Mesh otomatis**. Untuk transfer file `.kmz` / DEM langsung lewat web browser dari perangkat lain, gunakan menu terpisah **Fitur → Web Transfer**.

Seluruh obrolan, grup, dan kontak **Rekan** yang sudah disimpan tetap tampil dan tersinkron otomatis lintas perangkat saat kembali terhubung.

---

## Persiapan Awal (Cukup Sekali)

1. Saat pertama membuka **Fitur → TW-Link**, isi **Nama Perangkat** Anda (misal: `Tim 1` atau `Unit Lapangan`) agar rekan tim langsung mengenali perangkat Anda.
2. Pastikan **`BT` (Bluetooth)** dan **`Lokasi`** menyala hijau agar deteksi, pengiriman pesan, radar jarak, **Pin Peta**, serta koordinat **SOS** berjalan otomatis.
3. **`Wi-Fi`** boleh **mati** untuk chat, status terbang, pin peta, dan SOS. Nyalakan Wi-Fi hanya bila ingin memakai tombol opsional **`Wi-Fi Direct`** di tab **Kirim Misi** untuk memindahkan file `.kmz` berukuran besar (`> 320 KB`) tanpa router/hotspot.
4. Izinkan notifikasi (**Mode Siaga TW-Link**) agar pesan, misi masuk, dan sirine SOS tetap masuk dan bersuara saat layar mati, di dalam **DJI Fly**, maupun di luar kedua aplikasi.
5. **Tips Slot Bluetooth**: Jika muncul peringatan bahwa slot Bluetooth penuh dipakai aplikasi BLE lain di latar belakang (misalnya aplikasi mesh sejenis yang masih berjalan), tutup aplikasi tersebut agar TW-Mapper mendapat jalur koneksi Bluetooth penuh.

---

## 3 Tab Utama TW-Link

### 1. 💬 Obrolan (Terbuka Semua Lisensi — Chat, Grup, Pin Peta, SOS, & Voice Note)
Tampilan daftar di kiri terbagi menjadi 4 kelompok yang rapi:
- **`GRUP SAYA`**: grup yang sudah Anda buat atau ikuti.
- **`GRUP SEKITAR`**: grup aktif di sekitar yang bisa Anda minta gabung.
- **`REKAN`**: kontak yang sudah Anda simpan (`✓ Rekan`) — tetap muncul meski sedang **Offline**.
- **`ORANG`**: perangkat TW-Mapper baru yang terdeteksi otomatis di sekitar Anda.

**Fitur penting di dalam Obrolan:**
- **Pesan terbaru selalu di atas**: setiap chat, misi masuk, atau permintaan gabung otomatis menaikkan obrolan tersebut ke baris paling atas dengan sorotan terang agar tidak pernah terlewat.
- **Voice Note (Ketuk Tahan → Pratinjau → Kirim)**:
  - Saat kolom ketik kosong, **tekan dan tahan tombol `Mic`** untuk merekam (batas otomatis **`15 detik`** saat hanya tersedia **Bluetooth**, atau **`30 detik`** saat **Wi-Fi** tersedia).
  - Geser jari ke kiri saat menahan untuk langsung batal. Setelah melepas jari (atau mencapai batas waktu), rekaman masuk ke mode **Pratinjau** (`Putar` / `Hapus` / `Kirim`) sehingga tidak ada rekaman salah pencet yang langsung terkirim.
  - **Khusus Remote Layar (DJI RC 2 / RC Pro / RC Pro 2)**: wajib memasang **mic eksternal** (USB-C / Bluetooth / headset) untuk merekam suara. Tanpa mic eksternal, Anda tetap bisa menerima dan memutar voice note masuk.
  - **Penyimpanan Hemat Otomatis 7 Hari**: seluruh pesan teks, pin peta, dan riwayat misi tetap aman; hanya **file audio voice note** berumur lebih dari **7 hari** yang dihapus otomatis dari perangkat (gelembung chat tetap tampil dengan tanda **`Pesan suara dihapus otomatis (7 hari)`** beserta durasi aslinya).
- **Status Pesan Teks Jelas & Prioritas Antrean Otomatis**:
  - **`Mengirim...`** (kuning): pesan sedang dikirim lewat Bluetooth atau Wi-Fi.
  - **`Menunggu`** (oranye): rekan sedang di luar jangkauan / offline. Pesan tersimpan aman dan otomatis dikirim begitu koneksi pulih dengan urutan prioritas (**SOS → Pin Peta → Chat lama → File Misi**). Jika ada antrean sisa dari kemarin, ketuk **`Hapus Lama`** agar tidak nyasar terkirim.
  - **`Gagal`** (merah): pengiriman gagal/terputus. Ketuk **`↻ Ulang`** untuk mencoba kirim lagi.
  - **`Terkirim`** (hijau): pesan sudah keluar dari perangkat Anda, menunggu konfirmasi balik dari perangkat rekan.
  - **`Sampai`** (hijau): pesan (atau file misi) sudah benar-benar masuk ke perangkat rekan.
  - **`Dibaca`** (biru): pesan sudah dibuka dan dibaca oleh rekan.
- **Balas Cepat (`+`) & Status Jujur**: ketuk tombol **`+`** di samping kolom ketik untuk mengirim misi, pin peta, atau balasan status cepat (**`● Siap`**, **`🚁 Terbang`**, **`🛬 Landing`**, **`🔋 Ganti Baterai`**) tanpa memenuhi layar chat. Setelah Inject ke DJI Fly, status otomatis menjadi **`Misi Terpasang`** (tidak otomatis berubah ke *Terbang* sebelum Anda benar-benar lepas landas).
- **Manajemen Grup & Undang / Tambah Anggota 1-Ketuk Bluetooth**: pembuat grup otomatis menjadi **`👑 Ketua`**, bisa menunjuk **`👑 Ketua`** pendamping maupun **`🛡️ Moderator`** (langsung tersinkron ke perangkat anggota beserta akses & kunci grupnya), menyetujui/menolak permintaan gabung (`✓ Terima` / `✕ Tolak`), mengatur akses (**Publik**, **Konfirmasi**, **Undangan**), serta mengundang atau menambahkan rekan langsung via **Bluetooth Mesh** lewat ikon **`Undang / Tambah Anggota`** atau tombol **`+ Undang & Tambah Anggota`** tanpa perlu memindai QR atau kode manual.
- **Klik Notifikasi Langsung Buka Chat**: menekan tombol **`Buka`** pada kartu notif pesan/pin di peta langsung membuka tab obrolan pada percakapan terkait (bukan sekadar chat paling atas).
- **Indikator Kedekatan Sinyal Bluetooth**: menampilkan status kedekatan perangkat rekan (`Sangat Dekat`, `Dekat`, `Hangat`, `Jauh`) beserta bar sinyal langsung di daftar & header obrolan.
- **Mode Hemat Baterai Otomatis**: ketika baterai turun di bawah **20%** (atau layar mati), pemindaian Bluetooth otomatis beralih ke mode hemat daya, kecuali saat darurat **SOS** aktif.
- **Blokir & Buka Blokir**: orang asing yang mengganggu dapat diblokir (`🚫 Blokir`) dan dibuka kembali kapan saja lewat filter **`🚫 Diblokir`**.
- **Bersihkan Isi Chat (`🗑` di kanan atas obrolan)**: mengetuk ikon sapu merah di kanan atas header chat menampilkan dua pilihan langsung — **`Perangkat Ini`** (bersih lokal saja) atau **`Untuk Semua`** (ikut membersihkan layar rekan/grup), **tanpa menghapus** kontak rekan maupun keanggotaan/enkripsi grup.
- **Pin Peta Kategori Cepat, Mode Bidik, Masa Tampil 24 Jam, & Hapus Pin (`+` → `Pin Peta`)**:
  - Pilih cepat kategori titik (**Lokasi Saya**, **Titik Takeoff / LZ**, **Bahaya / Halangan**, **Patok / GCP**, atau **Posisi Drone / RTH**). Kategori **Lokasi Saya** otomatis menuliskan nama perangkat Anda (`Posisi <Nama Perangkat> Saat Ini`) agar rekan langsung tahu unit pengirimnya.
  - Pilih sumber koordinat **GPS Saya** atau **`Bidik di Peta`** (membuka titik bidik silang di tengah peta — geser peta ke lokasi target lalu tekan tombol hijau **`Pasang Pin`**).
  - **Otomatis Hilang 24 Jam (Kecuali SOS)**: pin peta reguler otomatis menghilang dari kanvas peta setelah **24 jam** agar peta tetap bersih. Titik darurat **SOS** tidak pernah kedaluwarsa otomatis dan tetap bertahan sampai dihentikan atau dihapus manual.
  - **Klik Langsung ke Peta & Hapus Marker**: mengetuk gelembung **Pin Peta** di obrolan (atau tombol **`Peta`** di toast HUD) langsung mengarahkan kamera peta ke lokasi tersebut dan menampilkan marker berwarna sesuai kategorinya. Ketuk marker di peta untuk menyalin koordinat, menekan **`Hapus Pin`** secara permanen, atau **`Hapus Semua`** bila marker lebih dari satu.
- **Notifikasi Lengkap & Suara Berbeda (Peta Utama, DJI Fly, & Luar Aplikasi)**:
  - **Suara Pembeda**: pesan chat/pin berbunyi *ding* singkat, **Misi `.kmz` masuk** berbunyi nada ganda khas (*chime*), dan **SOS Darurat** membunyikan **sirine alarm keras** disertai getar pola darurat (sirine SOS tetap tembus walau **Mode Fokus `🔕`** aktif).
  - Saat di layar utama peta **TW-Mapper**, pesan/misi/SOS masuk muncul di kartu toast pojok + angka badge merah pada tombol **Fitur**.
  - Saat membuka **DJI Fly**, pesan, **pesan suara (`🎤`)**, pin peta, undangan grup, misi masuk, dan SOS langsung muncul sebagai kartu tepat di atas **bilah navigasi bawah (`FLY NAV`)** disertai penanda merah **`TW • N`** (tetap terlihat baik pada gaya **Tombol** maupun **Usap**). Geser kartu ke kiri/kanan untuk menutup, geser ke bawah agar masuk ke bilah, atau ketuk tombol **`✕`** (kartu otomatis menyusut setelah 8 detik; kartu **SOS** tidak bisa digeser). Khusus **pesan suara**, tersedia tombol **`▶ PUTAR`** langsung di kartu maupun di panel bilah tanpa keluar dari DJI Fly. Ketuk bilah **`TW • N`** untuk melihat daftar **Pesan Terbaru** sekaligus menyalakan/mematikan **`🔕 FOKUS ON` / `🔔 NOTIF ON`** langsung dari DJI Fly (saat Mode Fokus aktif, bilah menandai **`🔕 FOKUS`** dan chat/suara biasa dibisukan sementara **Misi Masuk** & **`🚨 SOS`** tetap tembus). Jika izin overlay dimatikan (Mode HP/TAB), notifikasi otomatis dialihkan ke panel notifikasi Android senyap (tanpa bunyi ganda).
  - Saat berada di luar kedua aplikasi atau layar terkunci, **Mode Siaga TW-Link** tetap aktif di latar belakang (bisa dimatikan langsung dari notifikasi `Matikan`) dan sinyal **SOS** menembus mode Jangan Ganggu (*Bypass DND*). Khusus **Mode RC**, penjaga pintu Bluetooth ringan (~10–20 MB RAM) ikut hidup otomatis bersama bilah **`FLY NAV`** saat remote pertama menyala maupun setelah tombol **`TUTUP`** ditekan untuk fokus ke DJI Fly — pesan, pin, misi masuk, dan SOS tetap berbunyi & tampil di **`FLY NAV`**, lalu seluruh riwayatnya masuk otomatis begitu TW-Mapper dibuka kembali.
- **Sinyal Darurat Berlokasi (`SOS` Tahan-Isi) & Tombol `Menuju Titik SOS`**: tekan dan **tahan tombol `SOS`** hingga bar merah terisi penuh (*loading bar* ~1,5 detik) agar tidak terpicu secara tidak sengaja. SOS **otomatis melampirkan koordinat GPS terbaru Anda** (serta memperbaruinya berkala tiap 15 detik bila Anda bergerak) dan menyiarkannya ke **semua** perangkat di sekitar tanpa terkecuali. Gelembung chat, kartu darurat merah (**`Menuju SOS`**), maupun tombol cepat persisten **`Menuju Titik SOS`** di pojok peta utama bisa langsung ditekan untuk melompat ke titik korban di peta, sementara layar pengirim dilengkapi tombol **`Lihat di Peta`** dan **`HENTIKAN SOS`**. Begitu **`HENTIKAN SOS`** ditekan (baik saat terhubung maupun saat jauh dari jaringan), antrean kirim ulang SOS langsung dibatalkan sehingga perangkat sekitar yang baru masuk jangkauan tidak berbunyi, dan sirine, notifikasi tray, kartu darurat, serta tombol **`Menuju Titik SOS`** langsung bersih otomatis di seluruh perangkat penerima.
- **Estafet Jarak Jauh & Simpan-Teruskan (Mesh Bluetooth)**: jika rekan tim berada di luar jangkauan langsung Anda (misalnya terhalang blok sawit), perangkat pilot lain di tengah otomatis meneruskan **SOS**, **Pin Peta**, dan **Chat Grup** secara berantai (*multi-hop*). Perangkat yang baru datang ke lokasi juga otomatis menerima SOS dan pesan grup penting terbaru yang sempat tertinggal.
- **Obrolan Grup Terenkripsi (`🔒`) & Sinkron Kunci Otomatis**: setiap grup armada baru otomatis terlindungi enkripsi kunci grup sehingga koordinat blok dan obrolan tim tidak bisa dibaca perangkat luar yang belum disetujui masuk. Jika pesan masuk sebelum kunci grup tersinkron, aplikasi menampilkan status **`Menunggu sinkron kunci grup...`** dan otomatis membukanya begitu kunci grup diterima dari Ketua atau sesama anggota. *(Jika perangkat baru saja di-install ulang sehingga ID perangkat berubah, minta Ketua/Moderator grup menekan **`+ Undang & Tambah Anggota`** → **`Undang`** sekali untuk mendaftarkan ulang perangkat Anda).*

---

## ⏻ Switch Utama ON / OFF TW-Link (Hemat Baterai)

Jika Anda sedang **terbang sendiri tanpa tim** atau ingin memaksimalkan daya baterai remote/HP, Anda dapat mematikan TW-Link sepenuhnya melalui **switch geser `ON / OFF`** tepat di samping judul **`TW-Link`** (atau dari panel **`PESAN TERBARU`** pada bilah bawah DJI Fly saat TW-Link sedang aktif):

- **Saat `OFF`**: Bluetooth siaga, Wi-Fi Direct/LAN, WakeLock (HP/TAB), dan **Mode Siaga `:helper`** berhenti total — status ini tetap bertahan walau aplikasi di-`TUTUP` atau remote di-restart.
- **Tampilan Jelas**: jendela TW-Link meredup dengan kartu **`TW-Link Dimatikan`** dan tombol **`Nyalakan TW-Link`**, sementara bilah navigasi bawah DJI Fly **kembali bersih seperti semula** (`TOOLS` + `FLY NAV` hijau, dan panel 1 baris rapat tanpa bagian `PESAN TERBARU`).
- **Data Tetap Aman**: riwayat chat, grup, kunci grup, serta fitur pemetaan dan suntik KMZ manual tetap utuh dan normal.

---

## 📡 Wi-Fi Direct (Opsional di Tab Kirim Misi — untuk File KMZ Besar)

Untuk chat harian, grup, pin peta, status terbang, dan SOS, Anda **tidak perlu** membuka pengaturan Wi-Fi apa pun — semuanya berjalan **otomatis lewat Bluetooth**. Gunakan tombol **`Wi-Fi Direct`** di dalam tab **`📤 Kirim Misi`** hanya ketika ingin memindahkan file `.kmz` berukuran besar (`> 320 KB`) dengan cepat tanpa router/hotspot (saat file besar masuk antrean offline, tombol pintas **`Wi-Fi Direct`** juga muncul otomatis di notifikasi layar):
- **Buka / Gabung Jaringan**: satu perangkat menekan **`Buka Jaringan`**, perangkat rekan menekan **`Pindai`** lalu **`Gabung`** (atau **`Kunci/SSID`** untuk gabung manual).
- **Pemilih Band (`Auto` / `5 GHz` / `2.4 GHz`)**:
  - Pilih **`5 GHz`** saat masih di darat / *briefing* untuk memindahkan file KMZ besar dengan cepat.
  - Saat **Mode Terbang (`🔕 Fokus`)** aktif, aplikasi otomatis menjaga koneksi agar tetap aman di **`2.4 GHz`** atau jalur **Bluetooth** supaya tidak mengganggu sinyal video drone.
- **Jalur Prioritas SOS & Chat**: saat mengirim file misi KMZ berukuran besar lewat Wi-Fi Direct, pesan **SOS**, lokasi pilot, dan chat pribadi tetap didahulukan dan terjaga privasinya.

### 2. 📤 Kirim Misi (Khusus Pro / Enterprise)
1. Centang 1 atau beberapa file `.kmz` (ketuk **`+ Misi Aktif`** untuk menambahkan misi peta saat ini, atau ikon **`🗑`** untuk menghapus file yang tidak diperlukan).
2. Pilih target **Grup** atau **Rekan/Orang** (baik **Online** maupun **Offline**).
3. Ketuk **`📤 Kirim Misi`** — langsung terkirim jika Online, atau masuk antrean otomatis jika sedang Offline.

### 3. 📥 Terima Misi (Tersedia di Paket Hobby & Pro)
Seluruh misi `.kmz`, `.kml`, atau `.twm` yang diterima dari rekan maupun Web Transfer langsung tersimpan rapi. Ketuk **`Muat ke Peta`** untuk menampilkan rute di peta atau ikon **`🗑`** untuk menghapusnya.

---

## 🌐 Web Transfer & 🏔️ Upload DEM (Full Screen + Live Files)

Menu **Fitur → Web Transfer** dan **Upload DEM** di menu **Follow Terrain** tampil secara **Full Screen** dengan gaya tampilan yang seragam agar kode QR serta daftar file terbaca lega tanpa celah terpotong. Saat ada file misi (`.kmz` / `.kml`) maupun file DEM (`.tif`) yang masuk dari browser perangkat pengirim, aplikasi langsung membunyikan nada notif dan memunculkan banner hijau (**`✓ Misi Baru Diterima`** / **`✓ File DEM Baru Diterima`**) beserta daftar file langsung di kanan layar untuk segera **`Muat ke Peta`** atau **`Gunakan`**. Kedua fitur tetap mendukung dua mode koneksi tanpa mengetik sandi:

| Kondisi Lapangan | Mode yang Dipilih | Cara Penggunaan |
|---|---|---|
| **Di basecamp / memakai Wi-Fi atau Hotspot sama** | **`Wi-Fi Sama`** | Hubungkan perangkat pengirim dan penerima ke jaringan Wi-Fi / Hotspot yang sama, lalu buka alamat web di browser atau scan QR. |
| **Di tengah kebun tanpa router / kuota** | **`Wi-Fi Langsung`** | Perangkat penerima membuat Wi-Fi lokalnya sendiri tanpa router/internet. Hubungkan perangkat pengirim ke Wi-Fi lokal tersebut (atau scan QR), lalu buka alamat web di browser. |

> [!NOTE]
> *Catatan Dokumentasi: Gambar panduan antarmuka terbaru TW-Link & Upload DEM tanpa sandi sedang disiapkan untuk pembaruan berikutnya. Panduan lengkap juga dapat dibaca langsung di dalam aplikasi lewat tombol **`📖 SOP`**.*
