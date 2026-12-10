<div align="center">

# 🎓 SIAKAD Mini

**Pertemuan 11–12: Card, Modal & Layout Dashboard**<br>
Pemrograman Web 1 (TIF1303)

![HTML5](https://img.shields.io/badge/HTML5-0f5c55?logo=html5&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5.3-0f5c55?logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-0f5c55?logo=javascript&logoColor=white)

[Jawaban Konsep](#-1-jawaban-konsep) | [Hasil Praktik](#-2-hasil-praktik)

</div>

---

## ✨ Fitur

| Fitur | Keterangan |
|---|---|
| Card Mahasiswa Terbaru | Tiga nama dengan badge angkatan |
| Tombol Detail | Satu modal untuk semua baris |
| Pencarian real-time | Berdasarkan NIM dan Nama |
| Filter status | Aktif, Cuti, Non-aktif |
| Tambah dan Hapus | Dengan modal, alert, dan toast |

## 📘 1. Jawaban Konsep

**1. Mengapa deretan card perlu `h-100`, dan apa fungsi `mt-auto`?**
`h-100` membuat setiap card mengisi tinggi kolomnya, sehingga semua card dalam satu baris sama tinggi. `mt-auto` mendorong tombol ke dasar card agar sejajar walaupun panjang teks berbeda. Syaratnya, `card-body` memakai `d-flex flex-column`.

**2. Empat cara menutup modal dan opsi pencegahnya**
Tombol ×, tombol ber-`data-bs-dismiss="modal"`, klik backdrop, dan tombol Esc. Klik backdrop dicegah dengan `data-bs-backdrop="static"`, Esc dicegah dengan `data-bs-keyboard="false"`.

**3. Manfaat `event.relatedTarget` pada `show.bs.modal`**
Berisi tombol yang memicu modal, sehingga atribut `data-*` tombol itu bisa dibaca. Satu modal dapat melayani banyak baris data.

**4. Perbedaan `offcanvas` dan `offcanvas-lg`**
Di 375 px keduanya tersembunyi dan muncul sebagai panel geser. Di 1280 px, `offcanvas` tetap tersembunyi, sedangkan `offcanvas-lg` tampil statis seperti sidebar biasa.

**5. Mengapa sidebar sebaiknya hanya berisi navigasi?**
Agar perannya jelas (sidebar untuk berpindah halaman, content area untuk isi dan aksi), menu konsisten di semua halaman, konten mendapat ruang lebih besar, dan tombol aksi tidak tersembunyi di offcanvas pada ponsel.

**6. Perbedaan event `input` dan `change`**
`input` terjadi pada setiap ketikan, hapusan, atau tempelan. Pada kotak pencarian, `change` umumnya baru terjadi setelah nilai diubah lalu kotak kehilangan fokus atau Enter ditekan.

**7. Kapan memakai toast, alert, dan modal?**
- Toast: konfirmasi singkat, contoh "Data Rina Aulia tersimpan."
- Alert: informasi penting atau kesalahan yang perlu tetap terlihat, contoh "NIM 2310010001 sudah terdaftar."
- Modal: keputusan yang harus diambil saat itu, contoh "Hapus data Rina Aulia?"

## 💻 2. Hasil Praktik

Kode: [mahasiswa.html](mahasiswa.html)

| Desktop (1280 px) | Ponsel (375 px) |
|:---:|:---:|
| <img src="foto/desktop.png" alt="Tampilan desktop" width="560"> | <img src="foto/ponsel.png" alt="Tampilan ponsel" width="200"> |

### Modal Detail
![Modal Detail](foto/detail.png)

### Pencarian NIM dan Nama
![Pencarian](foto/pencarian.png)

### Filter status
![Filter status](foto/filter.png)