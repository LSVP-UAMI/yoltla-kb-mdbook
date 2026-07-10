# mdBook


## Requisitos previos

Antes de comenzar, es indispensable instalar y configurar las siguientes aplicaciones:

* [Docker](https://docs.docker.com/engine/install/)
* [Docker Compose](https://docs.docker.com/compose/install/)
* [Git](https://git-scm.com/book/es/v2/Inicio---Sobre-el-Control-de-Versiones-Instalaci%C3%B3n-de-Git)


## Clonar el repositorio

Clone el repositorio en el que se encuentra la configuración de mdBook:

```bash
git clone git@github.com:LSVP-UAMI/yoltla-kb-mdbook.git
```

Navegue al directorio raíz del repositorio:

```bash
$ cd yoltla-kb-mdbook/
```

y cambie a la rama `develop`:

```bash
$ git checkout develop
```


## Estructura del proyecto

La estructura general del proyecto es similar a la siguiente:

```text
yoltla-kb-mdbook
├── book
├── book.toml
├── compose.yml
├── Dockerfile
├── README.md
|   :
|   :
├── src
│   ├── SUMMARY.md
│   └── modules
|       ├── tutoriales
|       |   ├── attachments
|       |   ├── exmples
|       |   ├── images
|       |   ├── pages
|       |   ├── :
|       |   └── :
|       ├── mantenimineto
|       ├── :
|       └── :
|
└── theme
```


### Descripción de los archivos principales

* **book.toml**

  Archivo principal de configuración de mdBook. Define el título del libro, idioma, directorio fuente, preprocessors, opciones de salida y temas.

* **compose.yml**

  Define el servicio Docker que ejecutará mdBook, así como los puertos, volúmenes y configuración necesaria para el entorno de desarrollo.

* **src/**

  Contiene toda la documentación escrita en Markdown.

* **SUMMARY.md**

  Define la estructura del libro y el menú de navegación.

* **theme/**

  Contiene las personalizaciones del tema, hojas de estilo (CSS), JavaScript e imágenes.



## Construir la imagen

Desde el directorio raíz del proyecto ejecute:

```bash
$ docker compose build
```

o, si utiliza Docker Compose clásico:

```bash
$ docker-compose build
```

Durante este proceso Docker:

* descarga la imagen base;
* instala mdBook;
* instala los preprocessors configurados;
* genera la imagen que será utilizada para construir y servir el sitio.

Al finalizar deberá observar un mensaje similar al siguiente:

```text
Successfully built xxxxxxxxxxxx
Successfully tagged yoltla-kb-mdbook:latest
```


## Iniciar el servidor

Desde el directorio raíz del proyecto ejecute:

```bash
$ docker compose up -d
```

o

```bash
$ docker-compose up -d
```

Deberá obtener una salida similar a la siguiente:

```text
Creating network "yoltla-kb-mdbook_default" ...
Creating mdbook ... done
```

El parámetro `-d` ejecuta el contenedor en segundo plano.

---

## Verificar el contenedor

Para verificar que el contenedor se encuentra en ejecución ejecute:

```bash
$ docker ps
```

Obtendrá una salida similar a:

```text
CONTAINER ID   IMAGE                  STATUS          PORTS
b3c7f09ad4ae   yoltla-kb-mdbook       Up 20 seconds   0.0.0.0:3000->3000/tcp
```

---

## Acceder al contenedor

Para ingresar al contenedor ejecute:

```bash
$ docker exec -it <CONTAINER ID> bash
```

o, si la imagen utiliza Alpine Linux:

```bash
$ docker exec -it <CONTAINER ID> sh
```

Una vez dentro del contenedor aparecerá un prompt similar a:

```bash
root@container:/workspace#
```

---

## Construir el libro

Dentro del contenedor ejecute:

```bash
$ mdbook build
```

Este comando:

* procesa todos los archivos Markdown;
* genera la tabla de contenido definida en `SUMMARY.md`;
* ejecuta los preprocessors configurados;
* convierte el contenido a HTML;
* genera el sitio completo dentro del directorio:

```text
book/
```

Si la construcción finaliza correctamente observará un mensaje similar a:

```text
Book building has finished successfully.
```

---

## Ejecutar el servidor de desarrollo

Para visualizar automáticamente los cambios mientras se edita la documentación, ejecute:

```bash
$ mdbook serve --hostname 0.0.0.0
```

Cada vez que un archivo Markdown sea modificado, mdBook reconstruirá automáticamente el sitio.

---

## Ingresar al sitio

Abra un navegador web e ingrese a la siguiente dirección:

```text
http://localhost:3000
```

Desde esta dirección podrá navegar por toda la documentación generada por mdBook.

---

## Detener el servidor

Para detener el servidor presione:

```text
Ctrl + C
```

si se ejecutó manualmente.

Si el contenedor fue iniciado mediante Docker Compose, desde otra terminal ejecute:

```bash
$ docker compose down
```

o

```bash
$ docker-compose down
```

Obtendrá una salida similar a:

```text
Stopping mdbook ... done
Removing mdbook ... done
Removing network yoltla-kb-mdbook_default
```

---

## Actualizar el repositorio

Para obtener los cambios más recientes del proyecto ejecute:

```bash
$ git checkout develop
```

```bash
$ git pull
```

Posteriormente reconstruya el libro:

```bash
$ docker compose up -d
```

y vuelva a ejecutar:

```bash
$ mdbook build
```

o

```bash
$ mdbook serve --hostname 0.0.0.0
```

según el flujo de trabajo que desee utilizar.
