**Membuat Aplikasi Login dan Buku Alamat di Angular**
1. Install angular. jika belum installah terlebih dahulu, dengan ketikkan perintah " npm install -g @angular/cli " 
2. Membuat project baru angular "loginn-crud" dengan ketikkan perintah "ng new loginn-crud" pilih CSS untuk membuat pengaturan style desain
3. Masuk ke folder loginn-crud yang sudah dibuat. Setelah itu ketikkan perintah "ng serve" Buka browser localhost:4200
4. Memasang template untuk mendesain tampilan, dengan ketikkan perintah "ng add @angular/material" akan muncul beberapa pilihan tema, pilihlah sesuai
   selera
5. Membuat komponen desain pada app.component.html

   ![1](https://user-images.githubusercontent.com/62318272/88665245-8d5f5480-d108-11ea-945d-c5e762bb99ce.PNG)
   ![1a](https://user-images.githubusercontent.com/62318272/88665250-8fc1ae80-d108-11ea-91b7-4eb292518116.PNG)
6. Menambahkan CSS pada file app.component.css
   
   ![2](https://user-images.githubusercontent.com/62318272/88665252-90f2db80-d108-11ea-86a5-a3a1e97e9f96.PNG)

5. Menambahkan komponen pada app.module.ts, seperti dibawah ini

   ![3](https://user-images.githubusercontent.com/62318272/88665256-918b7200-d108-11ea-8eff-22c05ac742a5.PNG)
   ![3a](https://user-images.githubusercontent.com/62318272/88665258-92bc9f00-d108-11ea-8a32-2719823a2ec9.PNG)

6. Membuat Dialog Penambahan
   - Membuat komponen baru untuk membuat desain dialog melalui CMD. Ketikkan perintah "ng generate component tambah-alamat"
   - Membuat desain HTML dengan menambahkan alamat baru pada tambah-alamat.component.html 
     
     ![4](https://user-images.githubusercontent.com/62318272/88665263-93553580-d108-11ea-9b38-17246bb19015.PNG)

   - Menambahkan beberapa modul pada app.module.ts seperti dibawah ini

     ![5](https://user-images.githubusercontent.com/62318272/88665265-94866280-d108-11ea-96cf-06dd61797a72.PNG)
     ![5a](https://user-images.githubusercontent.com/62318272/88665272-95b78f80-d108-11ea-8d6c-c88df43aea19.PNG)

   - Menambahkan perintah untuk menampilkan dialog pada file app.component.ts

     ![6](https://user-images.githubusercontent.com/62318272/88665274-96502600-d108-11ea-92f1-3f0c52574acb.PNG)
7. Membuat Dialog Detail Alamat
   - Membuat komponen baru pada CMD dengan ketikkan perintah "ng generate component detail-alamat" 
   - Menambahkan kode HTML pada detail-alamat.component.html

     ![7](https://user-images.githubusercontent.com/62318272/88665278-96e8bc80-d108-11ea-9b44-1dc670ee4714.PNG)
   - Menambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts 

     ![8](https://user-images.githubusercontent.com/62318272/88665284-9819e980-d108-11ea-8d9c-6abd85ad1e25.PNG)

   - Menambahkan komponen DetailAlamatComponent pada app.component.ts
     
     ![9](https://user-images.githubusercontent.com/62318272/88665286-98b28000-d108-11ea-8db9-9642f92a52c5.PNG)
8. Membuat Dialog Konfirmasi Hapus Data
   - Membuat komponen dialog konfirmasi di CMD dengan ketikkan perintah "ng generate component dialog-konfirmasi" 
   - Menambahkan kode HTML pada file dialog-konfirmasi.component.html

     ![10](https://user-images.githubusercontent.com/62318272/88665287-994b1680-d108-11ea-9920-6ec835f0aad1.PNG)
   - Menambahkan DialogKonfirmasiComponent pada atribut EctryComponents pada file app.module.ts

     ![11](https://user-images.githubusercontent.com/62318272/88665288-99e3ad00-d108-11ea-91c3-26aa16bcea6c.PNG)
   - Menambahkan fungsi konfirmasi() pada dialog-konfirmasi.component.ts

     ![12](https://user-images.githubusercontent.com/62318272/88665292-9a7c4380-d108-11ea-8851-57b5a84521a9.PNG)
   - Menambahkan import komponen DialogKonfirmasiComponent pada app.component.ts

     ![13](https://user-images.githubusercontent.com/62318272/88665296-9bad7080-d108-11ea-85a3-9e820c253f30.PNG)
9. Membuat Api menggunakan Codeigniter
   - Install Codeigniter
   - Membuat api.service.ts dengan menjalankn di CMD ketikkan perintah "ng g service api"
   - Memasang modul HTTP pada app.module.ts

     ![14](https://user-images.githubusercontent.com/62318272/88665298-9c460700-d108-11ea-8f8a-c3ac96012ea0.PNG)
   - Membuat fungsi pada api.service.ts

     ![15](https://user-images.githubusercontent.com/62318272/88665303-9d773400-d108-11ea-9427-1e246cf474b1.PNG)
   - Memanggil data pada server melalui komponen app.component.ts

     ![16](https://user-images.githubusercontent.com/62318272/88665306-9ea86100-d108-11ea-8742-e0730cf79729.PNG)
10. Menampilkan data pada server
    - Membuat Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. 
      Membuat database baru dengan nama "buku-alamat" setelah itu membuat table

      ![61](https://user-images.githubusercontent.com/62318272/79411306-c1d15980-7fcc-11ea-86d8-98e81039971d.PNG)
    - Buka file pada application/config/database.php dan isikan buku-alamat pada atribut database

       ![62](https://user-images.githubusercontent.com/62318272/79411308-c39b1d00-7fcc-11ea-8b42-d86618aa8546.PNG)
11. Menambah Data Baru
    - Menambahkan modul Form pada app.module.ts dan pada imports (FormsModule)

      ![17](https://user-images.githubusercontent.com/62318272/88665310-9fd98e00-d108-11ea-9e8a-278704146abd.PNG)
    - Membuat List Daftar Alamat Otomatis Diperbarui. Membuka file app.component.ts

     ![18](https://user-images.githubusercontent.com/62318272/88665316-a1a35180-d108-11ea-9191-25153ee6f46c.PNG)

12. Memperbarui Data
    - Membuat fungsi untuk menampilkan dialog formulir pada app.component.ts

      ![20](https://user-images.githubusercontent.com/62318272/88665321-a2d47e80-d108-11ea-8cf8-f2f563f3980b.PNG)
17. Membuat Form Login
    - Menambahkan modul pada app.module.ts

      ![21](https://user-images.githubusercontent.com/62318272/88684090-ae32a480-d11e-11ea-9119-dd7bf1de6cf4.PNG)

    - Membuat HTML pada login.component.html

      ![22](https://user-images.githubusercontent.com/62318272/88684097-b12d9500-d11e-11ea-8789-a7556dcc704a.PNG)
    - Menambahkan CSS pada file login.component.css

      ![23](https://user-images.githubusercontent.com/62318272/88684102-b25ec200-d11e-11ea-8693-f41672592ceb.PNG)
18. untuk menampilkan haslnya ketikkan http://localhost:4200

![24](https://user-images.githubusercontent.com/62318272/88684107-b38fef00-d11e-11ea-9f1a-a8854c7b32a6.PNG)

![25](https://user-images.githubusercontent.com/62318272/88684119-b4288580-d11e-11ea-9a8f-c7dfd4a915af.PNG)

![26](https://user-images.githubusercontent.com/62318272/88684126-b559b280-d11e-11ea-835d-5d137b0d548b.PNG)

![27](https://user-images.githubusercontent.com/62318272/88684132-b5f24900-d11e-11ea-96c9-e8e3bad2ea3e.PNG)

**Mengunggah File ke Github**

![28](https://user-images.githubusercontent.com/62318272/88684139-b7237600-d11e-11ea-8970-a469d919f425.PNG)
![29](https://user-images.githubusercontent.com/62318272/88684142-b7bc0c80-d11e-11ea-90ec-8108a9b9ca50.PNG)
![30](https://user-images.githubusercontent.com/62318272/88684147-b8ed3980-d11e-11ea-8b42-5b995a4c62bb.PNG)
