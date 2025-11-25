# Praktikum 9 - PHP Modular
**Nama:** Mahfuz Fauzi  
**Kelas:** TI.24.A.3  
**NIM:** 312410412  
**Mata Kuliah:** Pemrograman Web  
**Dosen Pengampu:** Agung Nugroho, S.Kom., M.Kom  
**Universitas Pelita Bangsa**

---

## 🧩 Langkah-langkah Praktikum

### Menjalankan MySQL Server

Untuk menjalankan MySQL Server dari menu XAMPP Control panel.

<img src="https://github.com/Mahfuz311/Lab8Web/blob/cc1f6d0de626cf37fc95bafc566f4ea340f1e9a4/screenshot/1%20xampp.png" width="40%">

---

### Buat folder baru dengan nama ```lab9_php_modular``` pada docroot webserver ```(htdocs)```

Akses direktory tersebut pada web server dengan mengakses URL: http://localhost/lab9_php_modular/

Outputnya:

<img src="https://github.com/Mahfuz311/Lab9Web/blob/e74f86d45ebec24700f927a964255df9b803d971/lab9_php_modular/Screenshot/1.%20output.png" width="800">

---

### Membuat file baru dengan nama ```header.php```

Code:

<img src="https://github.com/Mahfuz311/Lab9Web/blob/e74f86d45ebec24700f927a964255df9b803d971/lab9_php_modular/Screenshot/2.%20vscode.png" width="40%">

---

### Membuat file baru dengan nama ```footer.php```

Code:

<img src="https://github.com/Mahfuz311/Lab9Web/blob/e74f86d45ebec24700f927a964255df9b803d971/lab9_php_modular/Screenshot/3.%20vscode.png" width="40%">

---

### Membuat file baru dengan nama ```home.php```

Code:

<img src="https://github.com/Mahfuz311/Lab9Web/blob/e74f86d45ebec24700f927a964255df9b803d971/lab9_php_modular/Screenshot/4.%20vscode.png" width="40%">

Outputnya:

<img src="https://github.com/Mahfuz311/Lab9Web/blob/e74f86d45ebec24700f927a964255df9b803d971/lab9_php_modular/Screenshot/5.%20output.png" width="800">

---

### Membuat file baru dengan nama ```about.php```

Code:

<img src="https://github.com/Mahfuz311/Lab9Web/blob/e74f86d45ebec24700f927a964255df9b803d971/lab9_php_modular/Screenshot/6.%20vscode.png" width="40%">

Outputnya: 

<img src="https://github.com/Mahfuz311/Lab9Web/blob/e74f86d45ebec24700f927a964255df9b803d971/lab9_php_modular/Screenshot/7.%20output.png" width="800">

---

## Jawaban Tugas

### 📌 Deskripsi Project
Project ini adalah aplikasi sederhana untuk **mengelola data barang** menggunakan:
- PHP (native, tanpa framework)
- MySQL (phpMyAdmin)
- HTML/CSS dasar
- Struktur project modular

Aplikasi ini menampilkan data barang dalam bentuk tabel serta menyediakan fitur untuk:
- Menambah barang
- Mengedit barang
- Menghapus barang

---

## 📂 Struktur Folder Project

Berikut adalah struktur folder proyek `PROJECT_MODULAR_LAB8`:

```
PROJECT_MODULAR_LAB8/
├── assets/
│   └── css/
│       └── style.css
├── config/
│   └── database.php
├── modules/
│   ├── auth/
│   │   └── login.php
│   └── user/
│       ├── add.php
│       ├── delete.php
│       ├── edit.php
│       └── list.php
├── uploads/
│   ├── hp_iphone.png
│   ├── hp_samsung.png
│   └── hp_xiaomi.png
├── views/
│   ├── footer.php
│   └── header.php
└── index.php
```

**Catatan:**  
Folder `uploads/` adalah lokasi penyimpanan semua file gambar barang.

---

## 🗄️ Struktur Tabel MySQL

Nama tabel: **data_barang**

| No | Nama Kolom  | Tipe Data       | Keterangan |
|----|-------------|-----------------|------------|
| 1  | id_barang   | int(10)         | PRIMARY KEY, AUTO_INCREMENT |
| 2  | kategori    | varchar(30)     | Nama kategori barang |
| 3  | nama        | varchar(30)     | Nama barang |
| 4  | gambar      | varchar(100)    | Path gambar barang |
| 5  | harga_beli  | decimal(10,0)   | Harga modal |
| 6  | harga_jual  | decimal(10,0)   | Harga jual |
| 7  | stok        | int(4)          | Jumlah stok tersedia |

---

## ✨ Fitur Aplikasi

### 1️⃣ Menampilkan Data Barang
- Data ditampilkan dalam tabel HTML
- Gambar muncul melalui tag `<img>`
- Data diambil dari database secara dinamis

### 2️⃣ Menambah Barang
- Form input: kategori, nama, harga beli, harga jual, stok, dan upload gambar
- File gambar disimpan di folder `uploads/`
- Path gambar disimpan ke database

### 3️⃣ Edit Barang
- Data barang dapat diperbarui melalui form
- Jika gambar tidak diganti, gambar lama tetap digunakan

### 4️⃣ Hapus Barang
- Menghapus 1 baris barang
- Opsional: hapus file gambar di folder `uploads/`

### 5️⃣ Modular System
- File dipisah berdasarkan fungsi (Clean Architecture)
- `index.php` bertugas mengarahkan halaman (`page=`)

---

## ▶️ Cara Menjalankan Project

**Jalankan melalui browser:**

http://localhost/project_modular_lab8/index.php?page=user/list

**Outputnya:**

<img src="https://github.com/Mahfuz311/Lab9Web/blob/50ae4424076788bfa9c79c14c115aaf14246c06e/lab9_php_modular/Screenshot/8.%20output.png" width="800">

---
