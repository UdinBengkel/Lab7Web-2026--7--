# Laporan Praktikum 7: Upload File Gambar (CodeIgniter 4)

Repository ini dibuat untuk memenuhi tugas mata kuliah Pemrograman Web 2 . Praktikum kali ini berfokus pada implementasi fitur unggah file (file upload) gambar pada modul artikel menggunakan Framework CodeIgniter 4 .

## Tujuan Praktikum
1. Memahami konsep dasar proses File Upload pada aplikasi web .
2. Mampu mengimplementasikan fitur File Upload menggunakan Framework CodeIgniter 4 .

---

## Langkah-Langkah Praktikum & Penjelasan

### 1. Menyesuaikan Controller Artikel (`add` method)
Langkah pertama adalah membuka *Controller* `Artikel` dan mengubah logika pada fungsi `add()` . Kita menambahkan proses validasi, penangkapan file yang diunggah, pemindahan file ke direktori publik, dan penyimpanan nama file ke dalam *database* .

Berikut adalah modifikasi kode pada fungsi `add()`:

```php
public function add()
{
    // 1. Validasi input data data (judul wajib diisi)
    $validation = \Config\Services::validation();
    $validation->setRules(['judul' => 'required']);
    $isDataValid = $validation->withRequest($this->request)->run();

    // 2. Jika data valid, jalankan proses penyimpanan
    if ($isDataValid)
    {
        // Mengambil file gambar dari request input form
        $file = $this->request->getFile('gambar');
        
        // Memindahkan file gambar ke folder public/gambar
        $file->move(ROOTPATH . 'public/gambar');

        // Menyisipkan data baru ke dalam database melalui ArtikelModel
        $artikel = new ArtikelModel();
        $artikel->insert([
            'judul'  => $this->request->getPost('judul'),
            'isi'    => $this->request->getPost('isi'),
            'slug'   => url_title($this->request->getPost('judul')),
            'gambar' => $file->getName(), // Menyimpan nama file gambar
        ]);

        // Alihkan halaman kembali ke daftar artikel admin
        return redirect()->to('admin/artikel');
    }

    $title = "Tambah Artikel";
    return view('artikel/form_add', compact('title'));
}
```
### 2. Modifikasi View Form Tambah Artikel (form_add.php)
Agar user bisa memilih file gambar dari komputer mereka, kita perlu memodifikasi file view views/artikel/form_add.php .

## A. Menambahkan Atribut enctype pada Tag Form
Tag <form> bawaan harus ditambahkan atribut enctype="multipart/form-data" . Tanpa atribut ini, server tidak akan bisa menerima kiriman data berupa file fisik (hanya teks saja yang terkirim).

```HTML
<form action="" method="post" enctype="multipart/form-data">
```

## B. Menambahkan Field Input File

Di dalam form tersebut, tambahkan sebuah komponen input baru dengan tipe file dan diberi nama gambar agar sesuai dengan yang ditangkap oleh Controller .
```HTML
<p>
    <input type="file" name="gambar">
</p>
```
Hasil Uji Coba (Screenshots)


### Tampilan Daftar Artikel

![Screenshot Daftar Artikel](gambar/daftar.png)

---


### Form Tambah Artikel

![Screenshot Form Tambah](gambar/tambah.png)

---
