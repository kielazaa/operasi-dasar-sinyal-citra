##### Eksperimen Operasi Dasar pada Sinyal dan Citra



Nama Mahasiswa

Nama : ZEEDA AKIELA AHMAD

NIM : 452024618105

Program Studi : TEKNIK INFORMATIKA



###### Deskripsi Project



Project ini dibuat untuk memenuhi tugas mata kuliah Pengolahan Sinyal Digital. Eksperimen dilakukan menggunakan Python untuk mempelajari operasi dasar pada sinyal 1D dan citra 2D, serta melakukan pengujian sifat sistem linier melalui uji homogenitas dan additivitas.



Operasi yang diimplementasikan meliputi:



Pembuatan sinyal diskrit

Penjumlahan sinyal

Penggeseran sinyal

Amplifikasi sinyal

Penjumlahan citra

Penggeseran citra

Amplifikasi citra

Uji homogenitas

Uji additivitas

Perbandingan sistem linier dan non-linier

Library yang Digunakan



###### Library Python yang digunakan dalam project ini adalah:



numpy

matplotlib

opencv-python (cv2)



###### Cara Menjalankan Notebook



Buka Google Colab atau Jupyter Notebook.

Upload file notebook (.ipynb).

Upload file gambar:

eskrim.jpg

eskrim2.jpg

Jalankan seluruh cell secara berurutan dari atas ke bawah.

Hasil visualisasi dan analisis akan muncul pada setiap bagian eksperimen.



###### Struktur Folder Project



Project/

│

├── Tugas1\_PSD.ipynb

├── README.md

├── laporan.pdf

├── eskrim.jpg

└── eskrim2.jpg



Keterangan:



Tugas1\_PSD.ipynb : Notebook utama berisi seluruh implementasi program.

README.md : Dokumentasi project.

laporan.pdf : Laporan hasil eksperimen.

eskrim.jpg : Citra utama yang digunakan pada eksperimen citra.

eskrim2.jpg : Citra kedua yang digunakan untuk operasi penjumlahan citra.



###### Ringkasan Hasil Eksperimen



*Operasi Sinyal 1D*

Penjumlahan sinyal menghasilkan kombinasi amplitudo dari dua sinyal yang berbeda.

Penggeseran sinyal mengubah posisi sinyal tanpa mengubah bentuknya.

Amplifikasi sinyal memperbesar atau memperkecil amplitudo sesuai faktor pengali.



*Operasi Citra 2D*

Penjumlahan citra menghasilkan citra yang lebih terang karena kombinasi intensitas piksel.

Penggeseran citra memindahkan posisi objek tanpa mengubah bentuk objek.

Amplifikasi citra memengaruhi tingkat kecerahan (brightness) gambar.



*Uji Sistem Linier*

Sistem T(x)=2x memenuhi sifat homogenitas.

Sistem T(x)=2x memenuhi sifat additivitas.

Sistem T(x)=2x termasuk sistem linier.

Sistem T(x)=x² tidak memenuhi homogenitas maupun additivitas sehingga termasuk sistem non-linier.



###### Kesimpulan



Berdasarkan eksperimen yang dilakukan, operasi dasar pada sinyal dan citra memberikan pengaruh yang berbeda terhadap data yang diproses. Penjumlahan digunakan untuk menggabungkan informasi, penggeseran digunakan untuk mengubah posisi atau waktu, sedangkan amplifikasi digunakan untuk mengubah amplitudo atau intensitas piksel. Hasil pengujian menunjukkan bahwa sistem T(x)=2x merupakan sistem linier karena memenuhi sifat homogenitas dan additivitas, sedangkan sistem T(x)=x² merupakan sistem non-linier. Eksperimen ini memberikan pemahaman mengenai konsep dasar yang menjadi fondasi dalam pengolahan sinyal digital.

