Baiklah Pada pertemuan kali ini kita akan membahas Navigasi Pada Angular
pertama tentu kita udah harus menginstall angular

pada pertemua kedua dan ketiga kita telah sampai pada peluncuran app dari angular dan sekarang kita akan memberi navigasi pada angular tersebut

pertama tampilan sekarang adalah seperti berikut dan kita akan memberi navigasi pada 3 praktikum saja sebagai contoh

![](https://user-images.githubusercontent.com/62322848/78118835-c1b05600-7431-11ea-90cd-03f94baad64a.png)

kemudian kita akan membuka gitbash pada folder repository kita seperti berikut

![](https://user-images.githubusercontent.com/62322848/78118855-c8d76400-7431-11ea-8aad-bb8e556b6b73.png)

kemudian ketikan 
**ng generate componen pages/pratikum1**
**ng generate componen pages/pratikum2**
**ng generate componen pages/pratikum3**
karna kita akan melakukan navigasi pada 3 path
seperti berikut

![](https://user-images.githubusercontent.com/62322848/78120459-308eae80-7434-11ea-80d7-88bd10d55aae.png)


kemudian kita buka file app.component.ts pada penyimpanan **C:\Users\ASUS\tekweb1800016105\src\app** tergantung penyimpanan kita masing-masing
dan kita copy > 
import { Pratikum1Component } from './pages/pratikum1/pratikum1.component';
import { Pratikum2Component } from './pages/pratikum2/pratikum2.component';
import { Pratikum3Component } from './pages/pratikum3/pratikum3.component';
dan kita pindahkan ke app.routing.module.ts seperti berikut

![](https://user-images.githubusercontent.com/62322848/78118864-cb39be00-7431-11ea-8068-02bef028d533.png)

kemudian kita buat path baru praktikum1 , praktikum2 , praktikum3 seperti berikut

![](https://user-images.githubusercontent.com/62322848/78118877-cf65db80-7431-11ea-8561-52d9252c0548.png)

kemudian pada file html kita tadi kita tambahkan link

 agar bisa dipanggil, dan jangan lupa pada bagian bawah kita ketik (router-outlet)(/router-outlet)
agar semua navigasi bisa tersinkron
seperti gambar berikut

![](https://user-images.githubusercontent.com/62322848/78118899-d4c32600-7431-11ea-8f60-fef110e51852.png)


dan kita akan menambahkan tombol atau perintah untuk kembali, cara adalah dengan mengetikkan seperti pada gambar berikut


![](https://user-images.githubusercontent.com/62322848/78122760-63867180-7437-11ea-88a5-f09d946a69f7.png)


maka hasilnya pada localhost4200 akan seperti berikut

![](https://user-images.githubusercontent.com/62322848/78118909-d987da00-7431-11ea-9ead-62658ac02384.png)

apabila kita klik praktikum 1 tampilannya

![](https://user-images.githubusercontent.com/62322848/78118927-df7dbb00-7431-11ea-905e-111dd561b82b.png)

apabila kita klik praktikum 2 tampilannya

![](https://user-images.githubusercontent.com/62322848/78120443-2967a080-7434-11ea-9db3-cc553fa296a5.png)

apabila kita klik praktikum 3 tampilannya

![](https://user-images.githubusercontent.com/62322848/78120452-2d93be00-7434-11ea-9a3d-cade3f14b558.png)
apabila kita klik back maka akan kembali ke awal

![](https://user-images.githubusercontent.com/62322848/78121526-afd0b200-7435-11ea-887b-aa1c38d6edb6.png)


sekian dulu pada pertemuan kali ini dadaah