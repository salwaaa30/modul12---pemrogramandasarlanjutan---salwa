# Modul 12 - Multiple Inheritance pada Python

Kumpulan contoh dan latihan praktikum Python tentang pewarisan kelas (*inheritance*), khususnya pewarisan bertingkat, pewarisan dari beberapa kelas, dan urutan pencarian metode.

## Tujuan Pembelajaran

Setelah mempelajari contoh-contoh di folder ini, diharapkan dapat:

- memahami kelas induk (*parent class*) dan kelas turunan (*child class*);
- menggunakan metode dari kelas induk melalui pewarisan;
- membedakan pewarisan bertingkat dan *multiple inheritance*;
- memahami *Method Resolution Order* (MRO), yaitu urutan Python mencari metode atau atribut;
- membaca dan menjalankan contoh program Python sederhana.

## Isi Folder

| File | Materi |
|---|---|
| `KonsepMultipleInheritance.py` | Contoh dasar satu kelas mewarisi dua kelas, `A` dan `B`. |
| `Latihan.py` | Contoh `Animal`, `Bird`, `Fish`, dan `Penguin`, termasuk pewarisan dengan induk bersama. |
| `MethodResolutionOrder.py` | Menunjukkan metode yang dipilih ketika beberapa kelas memiliki nama metode yang sama, serta cara melihat MRO dengan `.mro()`. |
| `MultiLevelInheritancePadaPython.py` | Contoh pewarisan bertingkat `A -> B -> C`. |
| `StudiKasus.py` | Kelas aplikasi menggunakan kemampuan pencatatan log (`Logger`) dan autentikasi (`Authenticator`). |
| `Tugas.py` | Contoh hierarki perangkat: `Device`, `Phone`, `Computer`, dan `Smartphone`; juga menampilkan MRO. |

## Konsep Utama

- **Kelas (`class`)** adalah cetak biru yang mendefinisikan perilaku objek.
- **Objek** adalah hasil pembuatan dari kelas, misalnya `obj = C()`.
- **Metode** adalah fungsi yang berada di dalam kelas.
- **Pewarisan bertingkat** terjadi ketika kelas turunan mewarisi kelas yang juga merupakan turunan kelas lain.
- **Multiple inheritance** terjadi ketika satu kelas mewarisi lebih dari satu kelas induk, misalnya `class C(A, B)`.
- **MRO** menentukan urutan Python mencari metode. Untuk melihatnya, gunakan `NamaKelas.mro()`.
- **`pass`** menandakan badan kelas tidak menambahkan kode sendiri; kelas tersebut tetap dapat mewarisi metode dari kelas induknya.

## Persyaratan

- Python 3
- Tidak memerlukan paket eksternal.

## Menjalankan Program

Buka terminal di folder ini, lalu jalankan file yang ingin dipelajari:

```powershell
python .\KonsepMultipleInheritance.py
```

Ganti nama file pada perintah tersebut untuk mencoba contoh lainnya, misalnya:

```powershell
python .\MethodResolutionOrder.py
python .\Tugas.py
```

Program-program ini berdiri sendiri; jalankan satu per satu. Hasilnya berupa teks yang ditampilkan di terminal.

## Catatan Pembelajaran

Pada `MethodResolutionOrder.py`, kelas `D` mewarisi `B` dan `C`. MRO-nya adalah `D -> B -> C -> A -> object`, sehingga `greet()` dari `B` dipanggil lebih dahulu.

Pada `StudiKasus.py`, username dan password ditulis langsung di dalam kode untuk keperluan demonstrasi. Cara tersebut hanya untuk latihan dan tidak aman untuk aplikasi nyata.
