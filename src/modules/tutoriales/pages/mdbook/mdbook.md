# mdBook


## Requisitos previos

Antes de comenzar, es indispensable instalar y configurar las siguientes aplicaciones:

* [Docker](https://docs.docker.com/engine/install/)
* [Docker Compose](https://docs.docker.com/compose/install/)
* [Git](https://git-scm.com/book/es/v2/Inicio---Sobre-el-Control-de-Versiones-Instalaci%C3%B3n-de-Git)


## Clonar el repositorio

Clone el repositorio en el que se encuentra la configuración de mdBook:

```bash
$ git clone git@github.com:LSVP-UAMI/yoltla-kb-mdbook.git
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
|       |    ├──pages
|       |    |   ├── mdbook
|       |    |   ├── ngonx
|       |    |   ├── reframe
|       |    |   ├── :
|       |    |   └── :
|       |    ├── examples
|       |    ├── images
|       |    :
|       |    :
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


## Iniciar el servidor

Desde el directorio raíz del proyecto ejecute:

```bash
$ docker compose up -d
```

o simplemente ejecute: 

```bash
$ docker compose up
```

Durante este proceso Docker:

* Descarga la imagen base;
* Instala mdBook;
* Instala los preprocessors configurados;
* Genera la imagen que será utilizada para construir y servir el sitio.

Al finalizar deberá observar un mensaje similar al siguiente:

```text
[+] Running 2/2
 ✔ Container Yoltla_Kb_Mdbook  Recreated
 ✔ Container Yoltla_Kb_Mdbook  Started
```

El parámetro `-d` ejecuta el contenedor en segundo plano.


## Verificar el contenedor

Para verificar que el contenedor se encuentra en ejecución ejecute:

```bash
$ docker ps
```

Obtendrá una salida similar a:

```text
CONTAINER ID   IMAGE                         STATUS          PORTS
b3c7f09ad4ae   peaceiris/mdbook:latest       Up 20 seconds   0.0.0.0:3000->3000/tcp
```


## Acceder al contenedor

Para ingresar al contenedor ejecute:

```bash
$ docker exec -it <CONTAINER ID> sh
```

Una vez dentro del contenedor aparecerá un prompt similar a:

```bash
/book #
```

Para salir del contenedor ejecute:
```
# exit
```


## Ingresar al sitio

Abra un navegador web e ingrese a la siguiente dirección:

```text
http://localhost:4000
```

Desde esta dirección podrá navegar por toda la documentación generada por mdBook.


## Detener el servidor

1. Si inició el servidor con `docker compose up -d`, ó el contenedor fue iniciado mediante 
Docker Compose, desde otra terminal ejecute:
    ```
    $ docker compose down
    ```

2. si inició el servidor con `docker compose up`, presione:
    ```
    Ctrl + c
    ```

Obtendrá una salida similar a:

```text
[+] Running 2/2
  ✔ Container Yoltla_Kb_Mdbook         Remove
  ✔ Network yoltla-kb-mdbook_default   Remove
```


## Actualizar el repositorio

Para obtener los cambios más recientes del proyecto ejecute:

```bash
$ git checkout develop
```

```bash
$ git pull
```

Posteriormente puede [iniciar el servidor](#iniciar-el-servidor): 

```bash
$ docker compose up -d
```

