oke kembali lagi bersama saya di Tekweb Lanjut
pada pertemuan ini kita akan membahas tentang Integrasi Angular 2+ Dengan UI FRAMEWORKS
tanpa bertanya pasti kita semua sudah paham apa saja yang perlu kita lakukan sampai pada tahap sekarang ini
dan tanpa basa basi mari kita langsung saja 
pertama kita download instal dulu Angular Bootstrap dengan cara searching di google seperti berikut

1

pilih Angular Powered Bootstrap

2

klik installation untuk melihat cara atau langkah unutk menginstallnya atau untuk lebih gampang klik link berikut [link](https://ng-bootstrap.github.io/#/getting-started)

3

copy teks "npm install --save @ng-bootstrap/ng-bootstrap" kemudian buka folder project kita, klik kanan dan buka gitbash,
lalu paste/tempel teks yang kita copy tadi untuk perintah menginstall angular bootstrap pada folder project kita

4

tunggu sampai selesai dan jika telah selesai akan muncul seperti ini

5

selanjutnya, kita akan mendownload file css bootsrap agar kita bisa memasang stylesheet yang dimiliki oleh bootstrap
dengan cara yang sama seperti sebelumnya searching di google dengan katakunci bootstrap 4 kemudian setelah masuk pada halamannya klik download
untuk lebih gampang ini linknya [https://getbootstrap.com/](disini)

6

kemudia kita buka file download tersebut, kita copy file yang bernama bootstrap.css dan kita copy di file project kita, saya copy di directory "C:\Users\ASUS\tekweb1800016105\src\assets\css"

7

selanjutnya file css tersebut akan kita include-kan kedalam aplikasi kita dengan cara kita masukan ke file sylesheet.css yang ada di project kita dengan cara ketikan "@import "assets/css/bootstrap.css";"

8

selanjutnya navigasi yang berada aplikasi kita ini, akan kita piindahkan ke navbar dengan cara kita copy codingan yang berada pada halaman ==> [https://getbootstrap.com/docs/4.0/components/navbar/](berikut)

9

dan kita pastek/tempel pada file html utama aplikasi/project kita

10

setelah kita cek hasilnya, taraaa berubah guys

11

nah selanjutnya kita akan memindahkan navigasi home,student dan teacher keatas, dengan cara kita hapus codingan-codingan yang ga penting kemudian kita ganti dengan ketika navigasi yang kita inginkan, seperti berikut

12

nah hasilnya akan seperti akan seperti ini

13

jika kita klik Home tampilannya

14

jika kita klik Student tampilannya

15

jika kita klik Teacher tampilannya
 
16

jika kita klik gambar / back tampilannya
