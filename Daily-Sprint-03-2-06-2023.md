# En esta ceremonia se analizo levantar DJango compartido con virtual env y conectar a Angular
## como levantar DJango compartido por virtual env
Crear Entorno virtual: py -m venv nombreEntorno
Instalar requerimientos: pip install -r requirements.txt
Ver programas instalados: pip freeze
MySQL: crear Base de Datos, abm_salusE3
Ir a settings.py - en Database configurar NAME (abm_salusE3), y si tienen clave ponerle la misma en password
Crear Script: 
py manage.py makemigrations
py manage.py migrate
https://youtu.be/eB--2t0G4ZY



## como conectar API Rest con Angular
Correr Servidor angular configurado:
npm run start:proxy
* Parte I
https://youtu.be/yHKUGDfFIZM
* Parte II
https://youtu.be/dfw3yY0ZBCQ


