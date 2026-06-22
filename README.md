
# Praktikum 8 Ajax
## NAMA: Albhani Fadillah Haryady
## NIM: 312410130


## Tujuan


Memahami konsep AJAX dan cara kerjanya.
Mengimplementasikan AJAX pada aplikasi web dengan CodeIgniter 4.


## Teori Singkat

AJAX (Asynchronous JavaScript and XML) memungkinkan aplikasi web memperbarui dan menampilkan data dari server tanpa harus reload halaman secara keseluruhan, sehingga membuat aplikasi lebih responsif dan dinamis.

## Cara kerja AJAX:


User melakukan aksi (event trigger)
JavaScript membuat HTTP request ke server
Server memproses dan mengembalikan response (biasanya JSON)
JavaScript memperbarui bagian tertentu halaman tanpa full reload


Langkah-langkah

1. Menambahkan Library jQuery

Download jQuery dari jquery.com dan salin ke public/assets/js/jquery-3.6.0.min.js.

2. Membuat AJAX Controller

Membuat file app/Controllers/AjaxController.php dengan method getData() dan delete() yang mengembalikan response JSON.

```php
public function getData()
{
    $model = new ArtikelModel();
    $data = $model->findAll();
    return $this->response->setJSON($data);
}
```
3. Membuat View AJAX

Membuat view ajax/index.php yang memanfaatkan jQuery $.ajax() untuk mengambil data dari server dan merender tabel secara dinamis.

```javascript
$.ajax({
    url: "<?= base_url('ajax/getData') ?>",
    method: "GET",
    dataType: "json",
    success: function(data) {
        // render tabel dari data JSON
    }
});
```
Hasil
![1](gambar/1.png)
![1](gambar/2.png)
![1](gambar/3.png)
![1](gambar/4.png)
![1](gambar/5.png)