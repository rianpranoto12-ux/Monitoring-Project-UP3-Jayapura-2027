# Dashboard Usulan Pekerjaan Distribusi 2027

UP3 Jayapura • Anggaran operasi (AO) dan investasi (AI)

## Pemasangan di GitHub Pages

1. Ekstrak ZIP di komputer. Gunakan repositori khusus yang diizinkan untuk aplikasi ini.
2. Unggah isi folder melalui **Add file → Upload files**. Pastikan **index.html** berada langsung di tingkat teratas repositori. Simpan perubahan dengan **Commit changes**.
3. Buka **Settings → Pages → Build and deployment**. Pilih **Deploy from a branch**, cabang **main** (atau cabang tempat file diunggah), lalu **/ (root)**. Klik **Save**.
4. Setelah penerbitan selesai, buka **Visit site** di halaman Pages. Contoh alamat proyek adalah https://nama-akun.github.io/nama-repositori/.
5. Uji dengan data fiktif dan muat ulang halaman untuk memeriksa penyimpanan di browser.

Jika repositori sudah memiliki situs, simpan aplikasi ini di subfolder seperti usulan-2027 di dalam sumber Pages yang sudah aktif. Pertahankan index.html situs lama. Buka alamat situs diikuti /usulan-2027/.

[Panduan resmi GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Isi paket

- **index.html** memuat antarmuka, CSS, JavaScript dan template bawaan. Bisa dibuka langsung tanpa instalasi, server aplikasi atau proses build.
- **Template-Usulan-2027.xlsx** berisi tab Usulan dan Panduan untuk 6 kategori AO dan 8 pilihan AI, serta tab Katalog AO berisi 53 pilihan pekerjaan.
- **Template-Usulan-2027.csv** berisi judul kolom dengan pemisah titik koma dan pengodean UTF-8.
- **.nojekyll** menandai situs statis. **.gitignore** membantu mengecualikan hasil ekspor saat menggunakan Git. Periksa sendiri setiap file yang diunggah melalui web.

## Pengisian dan impor

Pilih **Tambah usulan** atau **Impor data**. Isi tab Usulan mulai baris 2. Gunakan tahun 2027, jenis AO atau AI, kategori sesuai tab Panduan, prioritas P1 sampai P3, volume positif dan harga satuan dalam rupiah bulat. PRK boleh kosong. Isi nol untuk biaya yang tidak berlaku.

Logo Jarkons tertanam langsung di index.html. Di Excel pilih Jenis di B, Kategori di C, dan Kode AO di D. Pilih ulang kategori setelah mengganti jenis. Daftar pilihan bergantung pada jenis di Excel. Aplikasi juga memeriksa pasangan ini saat impor.

Isi tab Harga Satuan lebih dahulu dengan ID unik seperti H001, uraian, satuan, harga MDU, ACC dan jasa. Masukkan ID itu di kolom M pada tab Usulan. Beberapa usulan dapat menggunakan ID yang sama. Satuan harus cocok. Urutan baris bebas. Untuk Google Sheets gunakan tautan biasa ke tab Usulan dengan tab Harga Satuan di dokumen yang sama. Gunakan berkas XLSX lengkap jika akses online dibatasi. Format CSV menggunakan satu tabel dengan tiga kolom harga langsung.

Untuk AO, salin kode dari tab Katalog AO ke kolom Kode AO. Kode menentukan subkategori dan item. Untuk AI, kosongkan kolom Kode AO. Usulan lama tanpa kode tetap dapat dilihat. Gunakan Edit untuk melengkapi rincian sebelum mengimpor ulang hasil ekspor.

Untuk Google Sheets, tempel tautan tab yang dapat dibaca tanpa login. Gunakan impor file untuk data internal. Jangan membuka akses publik ke dokumen internal demi fitur ini. Periksa pratinjau, perbaiki baris bermasalah, lalu pilih **Tambahkan usulan**. Baris identik dilewati. Jika pekerjaan yang sama berubah, gunakan Edit. Impor tidak memperbarui sumber atau menyinkronkan data otomatis.

## Penyimpanan dan akses

Halaman awal kosong. Aplikasi ini tidak menyediakan akun, database bersama atau kontrol akses pengguna. Perlakukan situs sebagai halaman publik kecuali administrator telah memastikan pembatasan akses. Jangan unggah data internal, salinan HTML berisi usulan, kredensial atau hasil ekspor ke repositori.

Data tersimpan per browser, perangkat dan alamat aplikasi. Data lokal lama tidak otomatis pindah ke GitHub Pages. Untuk memindahkan data, reset filter di aplikasi lama, ekspor CSV lalu impor di situs baru. Periksa kembali jumlah dan nilai. Simpan salinan HTML berisi data di lokasi internal yang diizinkan sebelum membersihkan browser atau mengganti alamat situs.
