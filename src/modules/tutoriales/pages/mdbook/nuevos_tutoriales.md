# Nuevos tutoriales


## Requisitos previos

Para agregar un nuevo tutorial a **Yoltla Knowledge Base** utilizando **mdBook** es 
necesario contar con:

* [Docker](https://docs.docker.com/engine/install/)
* [Docker Compose](https://docs.docker.com/compose/install/)
* [Git](https://git-scm.com/book/es/v2/Inicio---Sobre-el-Control-de-Versiones-Instalaci%C3%B3n-de-Git)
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

Desde el directorio raíz del repositorio, navegue al directorio donde se almacenan 
los tutoriales.

```bash
$ cd src/modules/tutoriales/pages
```

Cree un nuevo archivo Markdown:

```bash
$ vim nuevo_tutorial.md
```

Escriba el contenido del nuevo tutorial y guarde los cambios.


## Actualizar la navegación

Para que el nuevo tutorial aparezca en el menú lateral de mdBook es necesario modificar 
el archivo `SUMMARY.md`:

Ubicación del archivo `SUMMARY.md`: 
```text
yoltla-kb-mdbook
├── book
├── book.toml
|   :
├── src
│   ├── SUMMARY.md
│   └── modules
|       ├── tutoriales
|       |    ├──pages
|       |    |   ├── mdbook
|       |    |   ├── ngonx
|       |    |   └── :
|       |    ├── examples
|       |    ├── images
|       |    :
|       |    :
|       ├── mantenimineto
|       ├── :
└── theme
```

Desde el directorio raíz del repositorio ejecute: 

```bash
$ vim src/SUMMARY.md
```

Agregue una nueva entrada con el siguiente formato:

```markdown
- [Nuevo tutorial](./modules/tutoriales/pages/nuevo_tutorial.md)
```

Guarde los cambios.


## Subir los cambios al repositorio

Agregue los archivos modificados:

```bash
$ git add src/modules/tutoriales/pages/nuevo_tutorial.md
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


## Verificar el sitio web

Abra un navegador y acceda a:

```text
http://localhost:4000
```

Compruebe que el nuevo tutorial aparece en el menú de navegación y que su contenido 
se visualiza correctamente.
