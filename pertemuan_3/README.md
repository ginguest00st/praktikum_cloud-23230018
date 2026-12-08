Tabel identitas jaringan antarmuka, ip, gateway dns server

Alamat IP
![alt text](image-1.png)

Gateway
![alt text](image-2.png)

DNS Server
![alt text](image-3.png)

Hasil dig untuk example.com dan unriyo.ac.id
![alt text](image-8.png)

Daftar port yang terbuka
![alt text](image-5.png)

Login SSH berhasil
![alt text](image-6.png)

Langkah 5c
![alt text](image-7.png)

Jawaban evaluasi nomor 1-5
1. Antara 0.0.0.0:80 dan 127.0.0.1:80 yang bisa menerima koneksi dari semua antarmuka adalah 0.0.0.0:80 sedangkan 127.0.0.1:80 hanya menerima dari dalam server local.
2. Sesuai namanya private key bersifat private/pribadi jadi hanya public key yang akan dibagikan ke server.
3. Izin tersebut ditolak karena private key berisiko dicuri dan disalahgunakan orang lain.
4. Peringatan tersebut muncul karena sertifikat tidak terverifikasi oleh pihak yang terpercaya.
5. Yang sebaiknya dibuka untuk publik adalah port 80 dan 433 agar user atau pelanggan bisa mengakses website. Untuk yang dibatasi untuk IP Kantor adalah port 22 agar tidak sembarangan orang bisa mengakses server.