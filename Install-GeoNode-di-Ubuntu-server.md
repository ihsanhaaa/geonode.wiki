## 1. Pastikan bahwa sistem operasi Anda sudah terupdate:

ketikkan perintah `sudo apt-get update` dan `sudo apt-get upgrade`

## 2. Instal dependensi GeoNode:

`sudo apt-get install build-essential python3-dev python3-pip libgdal-dev libproj-dev libxml2-dev libxslt1-dev libgeos-dev libpq-dev libffi-dev zlib1g-dev libjpeg-dev libfreetype6-dev python3-gdal`

## 3. Buat virtual environment:

`sudo pip3 install virtualenv`

`virtualenv geonode-env`

`source geonode-env/bin/activate`

## 4. Clone GeoNode source code dari GitHub:

`git clone https://github.com/GeoNode/geonode.git` lalu `cd geonode`

## 5. Instal GeoNode:

`pip3 install -r requirements.txt` dan `pip3 install -e .`

## 6. Buat database GeoNode:

`createdb geonode`

## 7. Konfigurasi GeoNode:

`python3 manage.py collectstatic`

`python3 manage.py migrate`

`python3 manage.py loaddata sample_admin`

## 8. Jalankan GeoNode:

`python3 manage.py runserver`

## 9. Akses GeoNode

melalui browser dengan mengetikkan URL `http://localhost:8000`





