# Blog MeoCloud

Blog statis tentang cloud dan VPS dengan dua beranda, [Bahasa Indonesia](https://ohmigoo.eu.org/) dan [English](https://ohmigoo.eu.org/en/). Tautan dokumentasi mengikuti bahasa halaman yang sedang dibaca.

## Menulis artikel

1. Salin [contoh Indonesia](_drafts/contoh-artikel.md) atau [contoh Inggris](_drafts/sample-post.md) ke folder `_posts` dengan nama `YYYY-MM-DD-judul-artikel.md`. Gunakan nama berkas yang berbeda untuk setiap versi.
2. Sesuaikan `title`, `description`, dan isi Markdown. Isi `lang` dengan `id` atau `en`. Artikel tanpa `lang` menggunakan bahasa Indonesia.
3. Gunakan `translation_key` yang sama untuk dua versi artikel, misalnya `memilih-vps`. Gunakan kunci berbeda untuk topik lain. Jika hanya satu versi yang terbit, pilihan bahasa lain membuka beranda dalam bahasa tersebut.
4. Simpan perubahan di cabang `master`. Artikel muncul ketika GitHub Pages membangun situs pada atau setelah tanggal terbit.

Setiap beranda menampilkan artikel terbaru dalam bahasanya. Jika belum ada artikel, pembaca akan melihat panduan pilihan dari [dokumentasi MeoCloud](https://docs.ohmigoo.eu.org/). Berkas di `_drafts` tidak terbit sebagai halaman blog. Repositori ini bersifat publik, sehingga berkas draf tetap dapat dibaca di GitHub.

## Mengubah teks antarmuka

Teks navigasi, deskripsi, dan ringkasan panduan tersedia di [kamus bahasa](_data/ui.yml). Kedua bahasa memakai templat dan CSS yang sama. Perpindahan bahasa menggunakan tautan biasa tanpa JavaScript.
