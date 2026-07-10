# Nuevos tutoriales

## Requisitos previos

Para agregar un nuevo tutorial a **Yoltla Knowledge Base** utilizando **mdBook** es necesario contar con:

* Git
* Docker
* Docker Compose
* El entorno de mdBook previamente configurado.

## Clonar el repositorio

Clone el repositorio donde se encuentra la documentación:

```bash
$ git clone git@github.com:LSVP-UAMI/yoltla-kb-mdbook.git
```

Navegue al directorio raíz del repositorio:

```bash
$ cd yoltla-kb-mdbook/
```

Cambie a la rama `develop`:

```bash
$ git checkout develop
```

## Agregar un nuevo tutorial

Navegue al directorio donde se almacenan los tutoriales.

```bash
$ cd src/tutoriales
```

Cree un nuevo archivo Markdown:

```bash
$ vim nuevo_tutorial.md
```

Escriba el contenido del nuevo tutorial y guarde los cambios.

## Actualizar la navegación

Para que el nuevo tutorial aparezca en el menú lateral de mdBook es necesario modificar el archivo:

```bash
$ vim ../SUMMARY.md
```

Agregue una nueva entrada con el siguiente formato:

```markdown
- [Nuevo tutorial](tutoriales/nuevo_tutorial.md)
```

Guarde los cambios.

## Subir los cambios al repositorio

Agregue los archivos modificados:

```bash
$ git add src/tutoriales/nuevo_tutorial.md
$ git add src/SUMMARY.md
```

Realice el commit:

```bash
$ git commit -m "Agregar nuevo tutorial"
```

Suba los cambios al repositorio remoto:

```bash
$ git push
```

## Actualizar el sitio web

Si el contenedor de mdBook ya se encuentra en ejecución, verifique su identificador mediante:

```bash
$ docker ps
```

Obtendrá una salida similar a:

```text
CONTAINER ID   IMAGE                STATUS          PORTS
b3c7f09ad4ae   yoltla-kb-mdbook     Up 5 minutes    0.0.0.0:3000->3000/tcp
```

Ingrese al contenedor:

```bash
$ docker exec -it <CONTAINER ID> bash
```

o, si la imagen utiliza Alpine Linux:

```bash
$ docker exec -it <CONTAINER ID> sh
```

Una vez dentro del contenedor ejecute:

```bash
$ mdbook build
```

Si la construcción finaliza correctamente observará un mensaje similar a:

```text
Book building has finished successfully.
```

Si el servidor de desarrollo está ejecutándose mediante:

```bash
$ mdbook serve --hostname 0.0.0.0
```

el sitio se reconstruirá automáticamente cada vez que se modifique un archivo Markdown, por lo que no será necesario ejecutar nuevamente `mdbook build`.

## Verificar el sitio web

Abra un navegador y acceda a:

```text
http://localhost:3000
```

Compruebe que el nuevo tutorial aparece en el menú de navegación y que su contenido se visualiza correctamente.
