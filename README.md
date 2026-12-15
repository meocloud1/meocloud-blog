# Blog MeoCloud

Blog statis berbahasa Indonesia untuk artikel seputar cloud dan VPS. Repositori ini berdiri sendiri, terpisah dari [dokumentasi MeoCloud](https://docs.ohmigoo.eu.org/).

## Menulis artikel

1. Salin [contoh artikel](_drafts/contoh-artikel.md) ke folder `_posts` dengan nama `YYYY-MM-DD-judul-artikel.md`. Gunakan tanggal terbit yang diinginkan.
2. Perbarui `title`, `description`, dan isi Markdown. Simpan perubahan di cabang `master`.
3. Setelah GitHub Pages aktif, artikel muncul saat situs dibangun pada atau setelah tanggal terbit. Artikel terbaru tampil paling atas.

Selama belum ada artikel, beranda menampilkan pilihan bacaan dari dokumentasi MeoCloud. Berkas di `_drafts` tidak masuk ke situs publik. Isi repositori ini tetap dapat dibaca siapa pun, termasuk berkas draf.

## Mengaktifkan blog

Belum ada domain khusus di repositori ini. Saat siap, buka **Settings → Pages**, pilih **Deploy from a branch**, kemudian pilih **master** dan **/(root)**. Atur **Custom domain** khusus untuk blog di repositori ini. Gunakan [panduan domain GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) untuk menyesuaikan DNS.

Templat memakai `relative_url` untuk tautan internal dan aset. Nama domain tidak perlu ditulis di dalam templat. Nama serta deskripsi situs dapat disesuaikan di [konfigurasi Jekyll](_config.yml).

Font DM Sans tersedia dengan [SIL Open Font License](assets/OFL.txt).
