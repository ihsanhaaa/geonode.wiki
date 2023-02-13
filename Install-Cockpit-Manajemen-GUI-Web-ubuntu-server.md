## 1. Perbarui indeks paket Anda:

`sudo apt update`

## 2. Install Cockpit menggunakan perintah berikut:

`sudo apt install cockpit`

## 3. Setelah instalasi selesai, mulai layanan Cockpit:

`sudo systemctl start cockpit`

## 4. Aktifkan Cockpit untuk memulai secara otomatis saat boot:

`sudo systemctl enable cockpit`

## 5. Buka peramban web dan arahkan ke https://<your-server-ip>:9090. Anda harus melihat halaman login Cockpit.

## 6. Masuk menggunakan credentials akun pengguna Ubuntu Anda.

## 7. Anda seharusnya sekarang dapat mengakses dan mengelola server Ubuntu Anda menggunakan antarmuka web Cockpit.