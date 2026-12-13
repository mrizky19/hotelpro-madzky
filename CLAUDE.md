# Jago Hotel — Odoo 18 Community (Academy JagoFlutter Batch 5 · Odoo HotelPro)

PMS hotel untuk hotel kecil–menengah di Indonesia, dibangun sebagai modul Odoo 18 Community.
Project ini dikerjakan bersama Claude: kamu menulis spesifikasi, Claude menulis kode, test membuktikan hasilnya.

Baca aturan di bawah ini sebelum mengubah kode:

# HotelPro — aturan project

- Odoo 18 Community, Python 3.12. Modul custom di folder custom_addons/.
- Bahasa label dan pesan error: Bahasa Indonesia.
- Aturan bisnis (validasi, hitungan) ditulis di model (constraint / method),
  bukan di view atau JavaScript.
- Uang dalam Rupiah memakai field Monetary, bukan Float.
- Setiap aturan bisnis baru wajib punya test di custom_addons/<modul>/tests/.
- Jangan mengubah modul bawaan Odoo; perluas dengan _inherit.
- Sebelum menulis kode, jelaskan rencanamu dan tunggu persetujuan.

