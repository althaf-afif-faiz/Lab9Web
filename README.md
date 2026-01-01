# Lab9Web

# Nama : Althaf Afif Faiz
# NIM : 312410404
# Kelas : TI.24.A.3

## Praktikum 9 – PHP Modular & Routing

Project ini merupakan implementasi modularisasi pada PHP dan penerapan routing sederhana menggunakan parameter URL. Program ini adalah pengembangan dari Praktikum 8 (Database CRUD) agar struktur lebih rapi, terorganisir, dan mudah dikembangkan.

📌 Tujuan

Menerapkan konsep modularisasi pada PHP.

Membuat template tampilan menggunakan header dan footer.

Menggunakan routing untuk memanggil halaman secara dinamis.

Mengorganisasi project dengan struktur folder yang lebih baik.

## Struktur Direktori
<img width="240" height="596" alt="image" src="https://github.com/user-attachments/assets/fb943f3d-b6da-4db4-82f8-455d8eeea89a" />


## 1. Halaman Login

Program : <img width="966" height="525" alt="image" src="https://github.com/user-attachments/assets/01026145-a88e-4ed5-8ffb-301c495bbd6b" /> 

Output dari program Login : <img width="1916" height="975" alt="image" src="https://github.com/user-attachments/assets/13d1ae33-d7e7-4f5a-a544-ad2302a4c107" />

## 2. Halaman Buat Akun

Program : <img width="821" height="376" alt="image" src="https://github.com/user-attachments/assets/401d8740-dbfa-4774-be51-b470eaa01378" />

Output dari program buat akun : <img width="1918" height="900" alt="image" src="https://github.com/user-attachments/assets/d71c6c74-a3b1-4661-84ce-66c088402039" />

## 3. Halaman dashboard 
```
Program : <?php
$barang = mysqli_query($conn, "SELECT * FROM barang");
$total = mysqli_num_rows($barang);
?>

<h2>Dashboard</h2>

<div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:20px;">
    <p>Total Barang: <strong><?= $total ?></strong></p>
    <a href="index.php?page=barang/add" class="btn-primary">+ Tambah Barang</a>
</div>

<table>
<thead>
<tr>
    <th>No</th>
    <th>Nama Barang</th>
    <th>Kategori</th>
    <th>Harga</th>
    <th>Stok</th>
    <th>Aksi</th>
</tr>
</thead>

<tbody>
<?php $no=1; foreach($barang as $b): ?>
<tr>
    <td><?= $no++ ?></td>
    <td><?= $b['nama_barang'] ?></td>
    <td><?= $b['kategori'] ?></td>
    <td><?= number_format($b['harga']) ?></td>
    <td><?= $b['stok'] ?></td>
    <td>
        <a href="index.php?page=barang/edit&id=<?= $b['id'] ?>" class="btn-edit">Edit</a>
        <a href="index.php?page=barang/delete&id=<?= $b['id'] ?>" 
           class="btn-delete"
           onclick="return confirm('Yakin ingin menghapus data ini?')">
           Hapus
        </a>
    </td>
</tr>
<?php endforeach ?>
</tbody>
</table>
```

Output menampilkan daftar barang dan juga menambah barang, edit, dan hapus : <img width="1903" height="904" alt="image" src="https://github.com/user-attachments/assets/9fff7231-da27-4164-b009-1f8268bfa3a4" />

## 4. Halaman Tambah Barang 

Program :
```
<?php
// Simpan data
if (isset($_POST['simpan'])) {
    $nama     = $_POST['nama'];
    $kategori = $_POST['kategori'];
    $harga    = $_POST['harga'];
    $stok     = $_POST['stok'];

    mysqli_query($conn, "INSERT INTO barang 
        (nama_barang, kategori, harga, stok) 
        VALUES ('$nama','$kategori','$harga','$stok')
    ");

    header("Location: index.php?page=barang/list");
    exit;
}
?>

<h2>Tambah Barang</h2>

<form method="post">
    <label>Nama Barang</label>
    <input type="text" name="nama" required>

    <label>Kategori</label>
    <input type="text" name="kategori" required>

    <label>Harga</label>
    <input type="number" name="harga" required>

    <label>Stok</label>
    <input type="number" name="stok" required>

    <button type="submit" name="simpan">Simpan</button>
    <a href="index.php?page=barang/list" class="btn-cancel">Batal</a>
</form>
```
Output : <img width="1863" height="881" alt="image" src="https://github.com/user-attachments/assets/2962f574-d79e-43c1-bc5d-aad78b0184a3" />

## 5. Halaman Edit 

Program :
```
<?php
$id = $_GET['id'] ?? null;
if (!$id) {
    header("Location: index.php?page=barang/list");
    exit;
}

$data = mysqli_fetch_assoc(
    mysqli_query($conn, "SELECT * FROM barang WHERE id=$id")
);

if (isset($_POST['update'])) {
    $nama     = $_POST['nama'];
    $kategori = $_POST['kategori'];
    $harga    = $_POST['harga'];
    $stok     = $_POST['stok'];

    mysqli_query($conn, "UPDATE barang SET
        nama_barang='$nama',
        kategori='$kategori',
        harga='$harga',
        stok='$stok'
        WHERE id=$id
    ");

    header("Location: index.php?page=barang/list");
    exit;
}
?>

<h2>Edit Barang</h2>

<form method="post">
    <label>Nama Barang</label>
    <input type="text" name="nama" value="<?= $data['nama_barang'] ?>" required>

    <label>Kategori</label>
    <input type="text" name="kategori" value="<?= $data['kategori'] ?>" required>

    <label>Harga</label>
    <input type="number" name="harga" value="<?= $data['harga'] ?>" required>

    <label>Stok</label>
    <input type="number" name="stok" value="<?= $data['stok'] ?>" required>

    <button type="submit" name="update">Update</button>
    <a href="index.php?page=barang/list" class="btn-cancel">Batal</a>
</form>
```

Output : <img width="1912" height="896" alt="image" src="https://github.com/user-attachments/assets/f749b619-4572-45e3-b891-774f08b19d28" />

## 6. Halaman Hapus 

Output : <img width="1892" height="890" alt="image" src="https://github.com/user-attachments/assets/53d5a30e-66da-4e30-91cd-705eeaa2ded0" />

## 7. Halaman User 

Output : <img width="1915" height="890" alt="image" src="https://github.com/user-attachments/assets/10e7af11-abe6-447c-8ddc-fdf35a736d75" />

