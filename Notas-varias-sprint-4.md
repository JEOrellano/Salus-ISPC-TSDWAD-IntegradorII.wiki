# Back de la demo
### El backend funcional con el frontend mostrado en la demo se denomina: "entornoSalus"
### Los metodos para levantar el mismo son los siguientes declarados en las siguientes instrucciones (solo se modifica el nombre del entorno).


# Levantar back knox

https://youtu.be/L62hPST8-MI

* python -m venv entornoKanox
### desde la carpeta Script/
* python -m pip install mysqlclient
* python -m pip install Django
* python -m pip install djangorestframework
* python -m pip install django-cors-headers
* python -m pip install django-rest-knox
* python -m pip install mercadopago
### desde el proyecto (crear la base de datos)
* python manage.py makemigrations
* python manage.py migrate
* python manage.py createsuperuser
* python manage.py runserver