## 1. Buka file konfigurasi DNS:

`sudo nano /etc/resolv.conf`

## 2. Tambahkan server DNS:

`nameserver 8.8.8.8`

`nameserver 8.8.4.4`

## 3. Simpan perubahan dan keluar dari file.

## 4. Restart network interface untuk menerapkan perubahan:

`sudo systemctl restart networking`