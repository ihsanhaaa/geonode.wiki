## 1. Install dependensi yang dibutuhkan:

`sudo apt-get update`

`sudo apt-get install python-pip python-dev libpq-dev postgresql postgresql-contrib nginx git`

## 2. Buat database dan pengguna untuk Geonode:

download disini: https://drive.google.com/file/d/1lJFbFPRMsL6gP-aUwSaYljng62bvYbJg/view?usp=share_link

## 3. Buat virtual environment Python:

`sudo pip install virtualenv`

`virtualenv geonodeenv`

`source geonodeenv/bin/activate`

## 4. Install Geonode:

`pip install geonode`

## 5. Konfigurasi Geonode:

`sudo nano /etc/geonode/local_settings.py`

## 6. Tambahkan informasi database:

download disini: https://drive.google.com/file/d/1sjzOKYgJ_YPmx2cVdtf4z-vjClGXmeSS/view?usp=share_link

## 7. Migrasi database:

`geonode migrate`

## 8. Buat superuser:

`geonode createsuperuser`

## 9. Jalankan Geonode:

`geonode runserver 0.0.0.0:8000`

## 10. Konfigurasi Nginx sebagai reverse proxy:

`sudo nano /etc/nginx/sites-available/default`

## 11. Tambahkan konfigurasi berikut:

download disini: https://drive.google.com/file/d/1e4g6gLogjwh0xwY27X2Kijff7xYp2aCt/view?usp=share_link

## 12. Restart Nginx:

`sudo systemctl restart nginx`












