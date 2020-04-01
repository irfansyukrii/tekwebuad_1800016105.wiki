Baiklah Pada pertemuan kali ini kita akan membahas Navigasi Pada Angular
pertama tentu kita udah harus menginstall angular

pada pertemua kedua dan ketiga kita telah sampai pada peluncuran app dari angular dan sekarang kita akan memberi navigasi pada angular tersebut

pertama tampilan sekarang adalah seperti berikut dan kita akan memberi navigasi pada 3 praktikum saja sebagai contoh

1

kemudian kita akan membuka gibash pada folder repository kita seperti berikut

2

kemudia ketikan 
**ng generate componen pages/pratikum1**
**ng generate componen pages/pratikum2**
**ng generate componen pages/pratikum3**
karna kita akan melakukan navigasi pada 3 path
seperti berikut

3

kemudian kita buka file app.component.ts pada penyimpanan **C:\Users\ASUS\tekweb1800016105\src\app** tergantung penyimpanan kita masing-masing
dan kita copy 
import { Pratikum1Component } from './pages/pratikum1/pratikum1.component';
import { Pratikum2Component } from './pages/pratikum2/pratikum2.component';
import { Pratikum3Component } from './pages/pratikum3/pratikum3.component';
dan kita pindahkan ke app.routing.module.ts seperti berikut

4

kemudian kita buat path baru praktikum1 , praktikum2 , praktikum3 seperti berikut

5

kemudian pada file html kita tadi kita tambahkan link

 agar bisa dipanggil, dan jangan lupa pada bagian bawah kita ketik (router-outlet)(/router-outlet)
agar semua navigasi bisa tersinkron
seperti gambar berikut

6

maka hasilnya pada localhost4200 akan seperti berikut

7

apabila kita klik praktikum 1 tampilannya

8

apabila kita klik praktikum 2 tampilannya

9

apabila kita klik praktikum 3 tampilannya

10


sekian dulu pada pertemuan kali ini dadaah