Nama : Tia Susanti

NIM  : 1800016130

Kelas Tekweb Lanjut : C

Kelas Praktikum : Tekweb Lanjut C

Langkah - langkah untuk membuat Form Login dengan CodeIgniter4:

- Pertama, download souce CodeIgniter 4 di https://github.com/CodeIgniter4/framework/releases/latest dan Extract file. Letakkan di document root web yang akan dibuat (misal:htdocs di XAMPP) dan rename folder tersebut ketik dengan login_form

![image](https://user-images.githubusercontent.com/62322069/86797604-0f280900-c09a-11ea-8941-e95c5fa1951e.png)

- Selanjutnya, buka xampp lalu nyalakan Apache dan MySQL

![image](https://user-images.githubusercontent.com/62322069/86797639-1c44f800-c09a-11ea-9355-e474e6ab1318.png)

- Kemudian, bikin database di localhost/phpmyadmin

![image](https://user-images.githubusercontent.com/62322069/86899120-c91f8380-c133-11ea-911b-be092c02860a.png)

- Dan, berikut adalah data yg dimasukkan pada user_id, user_nama, user_email, user_pass

![image](https://user-images.githubusercontent.com/62322069/86899163-d63c7280-c133-11ea-9525-2be05d53650b.png)

![image](https://user-images.githubusercontent.com/62322069/86899190-e05e7100-c133-11ea-91d4-21a53820aa4d.png)

![image](https://user-images.githubusercontent.com/62322069/86899214-ebb19c80-c133-11ea-8082-53b2dcc43968.png)

- Berikut adalah  data pengguna yang terdaftar di database 

![image](https://user-images.githubusercontent.com/62322069/86799649-6038fc80-c09c-11ea-818c-11da1dcdf34a.png)

- Setelah itu, koding user_view untuk home page

![image](https://user-images.githubusercontent.com/62322069/86802478-44832580-c09f-11ea-9fc9-9349a80b3d48.png)

- Dan, koding user_form.php untuk halaman form login

![image](https://user-images.githubusercontent.com/62322069/86801886-adb66900-c09e-11ea-9995-9f0950d267ac.png)

![image](https://user-images.githubusercontent.com/62322069/86802106-ddfe0780-c09e-11ea-85ec-89a16b5ef466.png)

![image](https://user-images.githubusercontent.com/62322069/86802278-0e45a600-c09f-11ea-8e7e-6265be24e465.png)

- Selanjutnya, koding user.php untuk peringatan bahwa username dan password belum dimasukkan

![image](https://user-images.githubusercontent.com/62322069/86801659-78118000-c09e-11ea-8f10-ad31d4371977.png)

- Dan, koding Login.php untuk mengarahkan pengguna ke home page dengan mengisi email dan password dengan benar, jika ada ketidak sesuaian dengan data di database maka akan tampil peringatannya

![image](https://user-images.githubusercontent.com/62322069/86801344-19e49d00-c09e-11ea-9143-68c25057ca52.png)

![image](https://user-images.githubusercontent.com/62322069/86801500-44365a80-c09e-11ea-93d3-287ce5f2aaeb.png)

- Selanjutnya, koding Database.php untuk menghubungkan database ke form

![image](https://user-images.githubusercontent.com/62322069/86802903-af346100-c09f-11ea-82db-232f9d47fdd3.png)

![image](https://user-images.githubusercontent.com/62322069/86803054-d723c480-c09f-11ea-841e-1e7dd4a848d6.png)

![image](https://user-images.githubusercontent.com/62322069/86803246-00dceb80-c0a0-11ea-8db9-9a0297df7482.png)

![image](https://user-images.githubusercontent.com/62322069/86803399-25d15e80-c0a0-11ea-919d-8c8f0b6e87d6.png)

- Setelah itu, koding M_user.php untuk menghubungkan data pengguna yang sudah terdaftar di database ke form

![image](https://user-images.githubusercontent.com/62322069/86802711-7c8a6880-c09f-11ea-8c9f-717b31bdf20e.png)

- Kemudian, seluruh file digabungkan dalam satu folder dan letakkan di C:\xampp\htdocs  

![image](https://user-images.githubusercontent.com/62322069/86900220-43043c80-c135-11ea-997b-1fed153fa285.png)

- Selanjutnya, buka cmd di tempat yang sama dan ketikkan php spark serve untuk memastikan instalasi Codeigniter berhasil

![image](https://user-images.githubusercontent.com/62322069/86900282-531c1c00-c135-11ea-9c85-a8d210d46592.png)

![image](https://user-images.githubusercontent.com/62322069/86900306-5e6f4780-c135-11ea-9407-699bb148405d.png)

- Dan, untuk membuka di browser ketik http://localhost:8080 

![image](https://user-images.githubusercontent.com/62322069/86900336-6af3a000-c135-11ea-8af7-bc99140327d1.png)

- Berikut tampilan hasil dari form login yang sudah dibuat

![image](https://user-images.githubusercontent.com/62322069/86900641-c6be2900-c135-11ea-96df-6a2c1b98aa54.png)

- Jika kita klik Login maka tampilan akan menjelaskan seperti dibawah

![image](https://user-images.githubusercontent.com/62322069/86901303-a2af1780-c136-11ea-97c7-d4f311cc9620.png)

- Selanjutnya, test Login dengan data yang di buat pada database menggunakan password yang beda

![image](https://user-images.githubusercontent.com/62322069/86901366-b8244180-c136-11ea-8294-343703fea680.png)

- Lalu, muncul tampilan penjelasan seperti gambar berikut

![image](https://user-images.githubusercontent.com/62322069/86901438-cd996b80-c136-11ea-9c2c-8ed22687bc2f.png)

- Kemudian, test Login dengan data yang di buat pada database menggunakan password yang benar

![image](https://user-images.githubusercontent.com/62322069/86901472-d8540080-c136-11ea-97a9-c9a8a414cd0a.png)

- Setelah Login kembali sesuai dengan data email dan password yang dibuat pada database berhasil menuju halaman HOME. Lalu juga bisa klik Logout untuk kembali pada tampilan sebelumnya

![image](https://user-images.githubusercontent.com/62322069/86901492-e30e9580-c136-11ea-9f10-8cf28b12fc06.png)

- Dan, jangan lupa push ke git hub seperti gambar di bawah

![image](https://user-images.githubusercontent.com/62322069/86901523-f02b8480-c136-11ea-8a37-bf165cd78178.png)

![image](https://user-images.githubusercontent.com/62322069/86901557-fb7eb000-c136-11ea-9345-561826d61937.png)

![image](https://user-images.githubusercontent.com/62322069/86901586-06394500-c137-11ea-9346-32c4a4ee4e61.png)

![image](https://user-images.githubusercontent.com/62322069/86901621-0fc2ad00-c137-11ea-8d16-137efa30da41.png)

![image](https://user-images.githubusercontent.com/62322069/86901643-19e4ab80-c137-11ea-82e7-f9e0be5c26c0.png)

![image](https://user-images.githubusercontent.com/62322069/86901675-2406aa00-c137-11ea-8ba2-a0a69ba0587f.png)

- Terakhir, untuk memastikan apakah project yang kita buat sudah berhasil push ke github klik Code

![image](https://user-images.githubusercontent.com/62322069/86901829-544e4880-c137-11ea-9e97-ef1bf1e1bd16.png)

![image](https://user-images.githubusercontent.com/62322069/86901855-5f08dd80-c137-11ea-9fab-50a2817d3074.png)
