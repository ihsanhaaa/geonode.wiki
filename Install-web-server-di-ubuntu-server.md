## 1. Update sistem:

`sudo apt-get update` dan `sudo apt-get upgrade`

## 2. Instal Apache:

`sudo apt-get install apache2`

## 3. Cek instalasi Apache:

`sudo systemctl status apache2`

## 4. Buka browser dan masukkan alamat IP server Anda.

cek alamat ip dengan perintah `ip a`, Jika Anda melihat halaman default Apache, berarti instalasi berhasil.

## 5. Konfigurasi file default Apache:

`sudo nano /etc/apache2/sites-available/000-default.conf`

## 6. Ubah direktori root web server:

`DocumentRoot /var/www/html`

## 7. Restart Apache untuk menerapkan perubahan:

`sudo systemctl restart apache2`





