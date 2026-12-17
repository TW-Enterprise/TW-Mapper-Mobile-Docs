---
title: TW-Link Armada (Bagi Misi & Koordinasi Offline)
description: Kirim misi drone, tukar file ke Laptop, pantau status terbang, lempar pin peta, Radar Pilot, dan notifikasi tim langsung di lapangan tanpa internet.
---

Di tengah kebun sawit, hutan, atau area tambang yang tidak ada sinyal seluler, membagi blok misi ke beberapa remote **DJI RC 2 / HP** atau memindahkan file dari **Laptop** tidak lagi membutuhkan internet ataupun router.

Dengan **TW-Link Armada**, seluruh fungsi terhubung dalam **1 bar navigasi cepat** (`Posko / Gabung`, `Kirim Misi`, `Tim & Lapangan`, `Berkas Masuk`, dan `Tukar File Laptop`) agar pilot bisa berpindah fungsi dengan 1 ketuk tanpa bolak-balik.

---

## Persiapan Pertama Kali & Sebelum Mulai

Saat pertama kali membuka **Fitur → TW-Link Armada**, Anda akan diminta mengisi **Nama Perangkat** (misalnya `RC2 Rwanda` atau `HP Tim 2`) agar rekan tim dan laptop langsung mengenali perangkat Anda. Setelah tersimpan, nama bisa diubah kapan saja lewat tombol nama di bagian atas.

Perhatikan juga **Pop-up Pemeriksaan Syarat** yang otomatis muncul jika ada syarat perangkat yang belum aktif (atau ketuk tombol **`● Siap` / `! Cek Syarat`** di kanan atas):

1. **Wi-Fi: WAJIB AKTIF (ON)** — nyalakan tombol Wi-Fi saja (**tidak perlu** tersambung ke internet).
2. **Bluetooth: WAJIB AKTIF (ON)** — agar penemuan perangkat rekan sekitar berjalan cepat.
3. **Lokasi / GPS: WAJIB AKTIF (ON)** — syarat sistem Android agar perangkat sekitar dapat ditemukan dan agar posisi tampil di **Radar Pilot** & **Sinyal Darurat**.
4. **Hotspot Pribadi: MATIKAN (OFF)** — matikan Hotspot HP agar tidak bentrok dengan sambungan Posko.
5. **Mode Pesawat mati** & setujui izin **Perangkat Terdekat** saat diminta.

---

## Mengenal Istilah di TW-Link Armada

| Istilah | Artinya untuk Pilot di Lapangan | Keterangan |
|---|---|---|
| **Nama Perangkat & ID Unit** | Nama pilihan Anda + nomor pengenal tetap (contoh: `TW-4821`) agar tidak tertukar saat mengirim misi. | Tersedia |
| **Kirim Misi ke Rekan (Buka Posko)** | Jadikan HP/Remote Anda pusat sambungan untuk mengirim/menghapus misi & memantau tim. | Khusus Pro |
| **Gabung ke Rekan (Masuk Posko)** | Cari Posko koordinator sekitar atau sambung 1-ketuk dari daftar **Armada Saya**. | Khusus Pro |
| **Armada Saya** | Daftar remote rekan yang sudah dipasangkan **1 kali**. Hari berikutnya tinggal 1 ketuk untuk menyambung ulang. | Khusus Pro |
| **Kunci Posko (QR)** | Kode QR + Nama Wi-Fi & **Sandi 8 angka sederhana** untuk menyambung cepat dari DJI RC 2 atau Laptop. | Tersedia |
| **Tukar File Laptop** | Tukar file misi (`.kmz`, `.kml`, `.twm`) dengan browser Laptop langsung lewat Posko Laptop atau Wi-Fi lokal. | Tersedia |
| **Tim & Lapangan** | Menu khusus untuk mengganti **Status Terbang**, mengirim **Tanda Lapangan** (pesan + pin peta), dan menahan **Sinyal Darurat (2 detik)**. | Khusus Pro |
| **Notifikasi Mengambang** | Kartu notifikasi ringkas di sudut layar ketika ada pesan, misi masuk, atau sinyal darurat — tetap muncul walau pilot sedang di dalam **DJI Fly**. | Tersedia |
| **Mode Terbang Bersih** | Pengingat otomatis saat menekan **Injeksi DJI Fly** agar Posko dimatikan sebelum drone *takeoff*. | Tersedia |

---

## Alur Kerja & Navigasi 1-Ketuk

```mermaid
flowchart LR
    A["Buka TW-Link (Isi Nama Perangkat 1x)"] --> B["Bar Navigasi 1-Ketuk"]
    B --> C["Posko / Gabung"]
    B --> D["Kirim Misi (Pilih / Hapus / Kirim)"]
    B --> E["Tim & Lapangan (Status / Pesan / Darurat)"]
    B --> F["Berkas Masuk (Buka ke Peta / Hapus)"]
    B --> G["Tukar File Laptop (Browser 192.168.49.1:8080)"]
```

### A. Kirim Misi & Koordinasi Tim

1. Saat membuka **TW-Link Armada**, pilih **Buka Posko** (Koordinator) atau **Gabung Posko** (Pilot Rekan). Jika sudah pernah dipasangkan, cukup ketuk **Sambungkan** di **Armada Saya**.
2. Menu di bar navigasi atas menampilkan status ketersediaannya secara langsung (**Perlu Posko** sebelum tersambung, atau keterangan **Konflik** jika peran tidak dapat dijalankan bersamaan seperti menyalakan Posko Laptop saat sedang menjadi anggota di Posko Koordinator lain) sehingga Anda tinggal ketuk untuk berpindah dengan aman:
   - **`Kirim Misi`:** centang file misi lalu ketuk **Kirim ke Remote Pilihan**, atau ketuk ikon tempat sampah di samping misi untuk menghapus file yang tidak diperlukan.
   - **`Tim & Lapangan`:** ubah **Status Terbang**, kirim **Tanda Lapangan** (pesan + pin peta), lihat **Radar Pilot**, atau tahan tombol merah **2 detik** saat darurat.
   - **`Berkas Masuk`:** langsung buka misi yang baru diterima ke kanvas peta atau hapus berkas lama.
3. **Notifikasi Ringkas di Peta & DJI Fly:** Saat Anda berada di kanvas peta maupun membuka **DJI Fly**, pesan tim, misi baru, dan sinyal darurat muncul sebagai kartu notifikasi ringkas di sudut layar tanpa menutupi area peta atau kamera.
4. **Sebelum Terbang:** saat Anda menekan tombol **Injeksi DJI Fly**, aplikasi mengingatkan untuk memutus Posko (**Mode Terbang Bersih**) agar sinyal remote drone maksimal.

### B. Tukar File Laptop

1. Ketuk tab **`Tukar File Laptop`** (dari menu awal maupun langsung dari bar navigasi).
2. Tekan tombol hijau **Nyalakan Posko Laptop**.
3. Di Laptop, sambungkan Wi-Fi ke **Nama Wi-Fi & Sandi 8 angka** yang tampil di kanan.
4. Buka browser di Laptop dan ketik alamat **`http://192.168.49.1:8080`** untuk *upload* atau *download* file `.kmz`, `.kml`, dan `.twm`.
5. Setelah mengirim dari laptop, langsung ketuk tab **`Berkas Masuk`** di atas untuk memuat misi ke peta.

---

## Solusi Cepat Kendala Lapangan

| Kendala | Solusi Praktis |
|---|---|
| **Gagal Buka Posko / Posko Laptop** | Perhatikan banner merah yang muncul (biasanya **Hotspot HP masih nyala**, **Wi-Fi mati**, atau **GPS/Lokasi mati**). Ketuk tombol perbaikan di sebelahnya. |
| **Posko tidak muncul saat Gabung ke Rekan** | Pastikan **GPS/Lokasi ON** di kedua perangkat, atau ketuk **Pakai Kunci Posko** untuk memasukkan Nama Wi-Fi & Sandi 8 angka. |
| **Laptop tidak bisa membuka `192.168.49.1:8080`** | Pastikan Wi-Fi Laptop sudah tersambung ke **Nama Wi-Fi Posko** yang tampil di layar HP/Remote dan matikan VPN sementara di Laptop. |
| **Sinyal putus saat berjalan menjauh** | Jarak optimal adalah **1–30 meter**. Begitu mendekat kembali, fitur **Taut Otomatis** akan menyambung ulang. |

> [!NOTE]
> *Catatan Dokumentasi: Tangkapan layar asli remote DJI RC 2 untuk antarmuka terbaru TW-Link Armada akan diperbarui pada sesi uji lapangan berikutnya.*
