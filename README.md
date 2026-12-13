# Jago Hotel — Odoo 18 Community (HotelPro)

PMS hotel untuk hotel kecil–menengah di Indonesia, dibangun sebagai modul custom Odoo 18 Community.
Tugas Academy JagoFlutter Batch 5 · Odoo HotelPro.

## Struktur repo

| Path | Isi |
|---|---|
| `docker-compose.yml` | Service Odoo 18 (`web`) dan PostgreSQL 15 (`db`) |
| `config/odoo.conf` | Konfigurasi Odoo (tanpa password) |
| `custom_addons/` | Modul custom: `jago_hotel`, `jago_hotel_api`, `jago_hotel_demo`, `jago_hotel_id`, `jago_hotel_pos` |
| `.env.example` | Template kredensial, disalin menjadi `.env` |
| `CLAUDE.md` | Aturan project untuk Claude Code |

> Folder `addons/` (modul OCA: `stock-logistics-workflow`, `account-financial-tools`, `server-ux`, dll.)
> tidak ikut di repo, tetapi tetap dibutuhkan karena terdaftar di `addons_path`. Siapkan folder itu
> sendiri sebelum menjalankan Odoo.

## Cara menjalankan Odoo

```bash
# 1. Clone repo
git clone <url-repo> odoo-docker
cd odoo-docker

# 2. Buat file kredensial dari template, lalu isi passwordnya
cp .env.example .env
nano .env

# 3. Jalankan Odoo + PostgreSQL
docker compose up -d

# 4. Buka di browser
#    http://localhost:8069
```

Perintah yang sering dipakai:

```bash
docker compose ps                         # cek status container
docker compose logs -f web                # lihat log Odoo
docker compose restart web                # restart Odoo (setelah ubah kode Python)
docker compose up -d                      # WAJIB setelah ubah docker-compose.yml atau .env

# Update modul custom di database tertentu
docker compose exec web odoo -d <nama_db> -u jago_hotel --stop-after-init

# Jalankan test modul
docker compose exec web odoo -d <nama_db> -u jago_hotel --test-enable --stop-after-init
```

## Lingkungan yang dipakai

| Komponen | Versi / Spesifikasi |
|---|---|
| Sistem operasi laptop | _isi sendiri, mis. Windows 11 / macOS 14 / Ubuntu 22.04_ |
| RAM laptop | _isi sendiri, mis. 8 GB_ |
| Odoo | 18.0 Community (image Docker `odoo:18`), Python 3.12 |
| Database | PostgreSQL 15 |
| Tools | Docker & Docker Compose, Git, Claude Code |

## Kendala saat instalasi dan cara mengatasinya

### 1. Tampilan Odoo hilang (tanpa CSS/desain)
- **Gejala:** halaman Odoo hanya tampil sebagai HTML polos.
- **Penyebab:** `addons_path` di `odoo.conf` memuat `/mnt/extra-custom-addons`, tetapi folder itu
  tidak ada di dalam container. Volume `./custom_addons` sudah ditambahkan di `docker-compose.yml`,
  tetapi container lama belum dibuat ulang. Odoo gagal membuat bundle CSS/JS dengan error
  `FileNotFoundError: '/mnt/extra-custom-addons'`.
- **Solusi:** jalankan `docker compose up -d` agar container dibuat ulang dengan volume baru
  (`docker restart` saja tidak cukup), lalu refresh browser dengan Ctrl+Shift+R.

### 2. Tidak bisa upload/paste folder lewat SFTP
- **Gejala:** upload atau paste ke folder proyek ditolak.
- **Penyebab:** folder proyek dimiliki `root` karena dulu dibuat dengan `sudo`, sehingga user biasa
  tidak punya izin tulis.
- **Solusi:** ubah pemilik folder ke user sendiri dengan `sudo chown -R $USER:$USER <folder-proyek>`.
  Ke depannya, hindari `sudo` saat membuat file di folder proyek.

### 3. Password tersimpan langsung di file konfigurasi
- **Masalah:** password database dan master password tertulis di `docker-compose.yml` dan
  `odoo.conf`, sehingga berisiko ikut ter-push ke GitHub.
- **Solusi:** semua kredensial dipindah ke `.env` (diabaikan git), dan `.env.example` dibuat sebagai
  template. Odoo 18 tidak menerima `--admin_passwd` dari command line, jadi `docker-compose.yml`
  memakai `entrypoint` kecil yang menyalin `odoo.conf` ke `/tmp` lalu menambahkan `admin_passwd`
  dari `.env` sebelum Odoo dijalankan.

### 4. Disk hampir penuh
- **Gejala:** ruang disk hampir habis. Kalau penuh, Odoo tidak bisa menyimpan asset dan filestore.
- **Solusi:** bersihkan container, image, dan volume Docker yang tidak dipakai dengan
  `docker system prune` (periksa dulu apa yang akan dihapus).
