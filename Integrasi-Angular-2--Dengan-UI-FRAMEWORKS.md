oke kembali lagi bersama saya di Tekweb Lanjut
pada pertemuan ini kita akan membahas tentang Integrasi Angular 2+ Dengan UI FRAMEWORKS
tanpa bertanya pasti kita semua sudah paham apa saja yang perlu kita lakukan sampai pada tahap sekarang ini
dan tanpa basa basi mari kita langsung saja 

ini adalah tampilan sebelum kita beri integrasi

![](https://user-images.githubusercontent.com/62322848/78446951-d7c54d00-76a3-11ea-8c2a-3a3507b0c197.png)

***

pertama kita download instal dulu Angular Bootstrap dengan cara searching di google seperti berikut

![](https://user-images.githubusercontent.com/62322848/78447034-dd229780-76a3-11ea-90bd-47ddaf92e30f.png)
***
pilih Angular Powered Bootstrap

![](https://user-images.githubusercontent.com/62322848/78447102-e14eb500-76a3-11ea-9175-3b5248826df6.png)
***
klik installation untuk melihat cara atau langkah untuk menginstallnya atau untuk lebih gampang klik [Disini](https://ng-bootstrap.github.io/#/getting-started)

![](https://user-images.githubusercontent.com/62322848/78447187-e6abff80-76a3-11ea-9cc6-1f7214b543aa.png)
***
copy teks "npm install --save @ng-bootstrap/ng-bootstrap" kemudian buka folder project kita, klik kanan dan buka gitbash,
lalu paste/tempel teks yang kita copy tadi untuk perintah menginstall angular bootstrap pada folder project kita

![](https://user-images.githubusercontent.com/62322848/78445710-7e5d1e00-76a3-11ea-99a6-0565c7275fa5.png)
***
tunggu sampai selesai dan jika telah selesai akan muncul seperti ini

![](https://user-images.githubusercontent.com/62322848/78445982-9339b180-76a3-11ea-89d3-77baa1072a80.png)
***
selanjutnya, kita akan mendownload file css bootsrap agar kita bisa memasang stylesheet yang dimiliki oleh bootstrap
dengan cara yang sama seperti sebelumnya searching di google dengan katakunci bootstrap 4 kemudian setelah masuk pada halamannya klik download
untuk lebih gampang  [klik Disini](https://getbootstrap.com/)

![](https://user-images.githubusercontent.com/62322848/78446034-9634a200-76a3-11ea-8699-679b7ba21231.png)
***
kemudia kita buka file download tersebut, kita copy file yang bernama bootstrap.css dan kita copy di file project kita, saya copy di directory "C:\Users\ASUS\tekweb1800016105\src\assets\css"

![](https://user-images.githubusercontent.com/62322848/78446116-9c2a8300-76a3-11ea-99a1-bb76d933f109.png)
***
selanjutnya file css tersebut akan kita include-kan kedalam aplikasi kita dengan cara kita masukan ke file sylesheet.css yang ada di project kita dengan cara ketikan "@import "assets/css/bootstrap.css";"

![](https://user-images.githubusercontent.com/62322848/78446147-9fbe0a00-76a3-11ea-8a26-03ccef829a0e.png)
***
selanjutnya navigasi yang berada aplikasi kita ini, akan kita piindahkan ke navbar dengan cara kita copy codingan yang berada pada halaman ==> [klik disini](https://getbootstrap.com/docs/4.0/components/navbar/)

![](https://user-images.githubusercontent.com/62322848/78446201-a3519100-76a3-11ea-85d7-284089a2272d.png)
***
dan kita paste/tempel pada file html utama aplikasi/project kita

![](https://user-images.githubusercontent.com/62322848/78446328-ab113580-76a3-11ea-91b3-2b1837759be1.png)
***
setelah kita cek hasilnya, taraaa berubah guys

![](https://user-images.githubusercontent.com/62322848/78446462-b5333400-76a3-11ea-809d-cdac18c8fc35.png)
***
nah selanjutnya kita akan memindahkan navigasi home,student dan teacher keatas, dengan cara kita hapus codingan-codingan yang ga penting kemudian kita ganti dengan ketika navigasi yang kita inginkan, seperti berikut

![](https://user-images.githubusercontent.com/62322848/78446504-b82e2480-76a3-11ea-9a82-51abc72a7758.png)
***
nah hasilnya akan seperti akan seperti ini

![](https://user-images.githubusercontent.com/62322848/78446883-d3009900-76a3-11ea-99e5-2203bdee3d4d.png)
***
jika kita klik Home tampilannya

![](https://user-images.githubusercontent.com/62322848/78446600-bfedc900-76a3-11ea-93fd-f6c668540b15.png)
***
jika kita klik Student tampilannya

![](https://user-images.githubusercontent.com/62322848/78446680-c5e3aa00-76a3-11ea-95ff-f7e4cbb1b2f9.png)
***
jika kita klik Teacher tampilannya

![](https://user-images.githubusercontent.com/62322848/78446786-cd0ab800-76a3-11ea-8b83-bae52a0c74b3.png)
***
jika kita klik gambar / back tampilannya

 
![](https://user-images.githubusercontent.com/62322848/78446883-d3009900-76a3-11ea-99e5-2203bdee3d4d.png)
***
