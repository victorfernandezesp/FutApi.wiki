# Manual de Despliegue de FutApi

## Requisitos del sistema

### Requisitos de la instalación

Instalación de Node versión: v20.11.0
Instalación de Angular versión: 17.0.0
Instalación de Python versión: v3.12
Instalación de NPM versión: v10.2.4
OS: win32 x64


Puertos necesarios:

- 4200: Para alojar la aplicación web

- 5000: Para el servicio de la api

## Despliegue en local


* Backend: Para el backend primero se tendrá que descargar las siguientes librerias con los siguientes comandos:

```bash
pip install flask flask-cors pandas scikit-learn numpy
```

Una vez instaladas esas librerias se tendrá que ubicar mediante consola ya sea de bash, cmd, powershell... en la ruta donde se aloja el programe.py (../backend/) y lanzar el siguiente comando para levantar el servicio de la API:

```bash
python programe.py
```

* Frontend: Para el frontend lo primero es ubicarse en el directorio raiz (donde se encuentren la carpeta de modulos, src, package.json...) e instalar los modulos de node necesarios.

```bash
npm i
```

Una vez instaladas solo quedaría levantar la web con el siguiente comando:

```bash
ng serve -o
```

## Despliegue en Host

* Backend

El backend de nuestra aplicación se encuentra desplegado en una máquina virtual proporcionada por el servidor del I.E.S Gran Capitán. Esta máquina virtual está configurada para manejar las solicitudes y ejecutar los servicios necesarios para el funcionamiento del backend.

Para el despliegue del backend hemos utilizado ngrok.
Ngrok es una herramienta que crea tuneles seguros desde un servidor hacia internet.
En el caso del proyecto, hemos creado un enlace estático que apunta al localhost:5000 de nuestra máquina virtual,
que es la que usa Flask.

```bash
ngrok http 5000
```

+ Framework utilizado para nuestra API:
    * Hemos utilizado Flask sobre otros frameworks para crear APIS en python debido a su simplicidad, flexibilidad y menor sobrecarga. Ofrece un control más granular y es ideal para proyectos más ágiles y personalizados.

* Frontend
  
El frontend de nuestra aplicación está alojado en Vercel, una plataforma de despliegue optimizada para aplicaciones web estáticas y dinámicas. Vercel proporciona una integración continua y despliegue automático desde el repositorio del proyecto.
