# Pertemuan 11–12: Card, Modal & Layout Dashboard

Pemrograman Web 1 (TIF1303)

## 1. Jawaban Konsep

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

## 2. Hasil Praktik

Kode: [mahasiswa.html](mahasiswa.html)

### Tampilan desktop (1280 px)
![Desktop](foto/desktop.png)

### Tampilan ponsel (375 px)
![Ponsel](foto/ponsel.png)

### Modal Detail
![Detail](foto/detail.png)

### Pencarian NIM dan Nama
![Pencarian](foto/pencarian.png)

### Filter status
![Filter](foto/filter.png)