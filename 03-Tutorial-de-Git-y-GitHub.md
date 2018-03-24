# Git y GitHub

**Git** es el software de control de versión. Con él, se pueden trazar todos los cambios realizados en un proyecto, hacer ramas para cambios experimentales, antes de decidir incluirlos en la línea de desarrollo principal, y colaborar con muchas otras personas en un mismo proyecto de manera ordenada.

**GitHub** es un sitio web donde se almacenan tus proyectos para colaborar con otras personas, o simplemente, para tener un respaldo en la nube. Uno no necesita de GitHub para trabajar con Git, es decir, uno puede llevar un control local de un proyecto en un ordenador determinado.

Una excelente guía, en inglés, para utilizar Git, GitHub y RStudio se encuentra [aquí](http://r-pkgs.had.co.nz/git.html).

## Crea una cuenta en GitHub

Crear una cuenta en [**GitHub**](https://github.com/) es un procedimiento estándar. Has un perfil de usuario, elige un nombre corto (por si vas a participar con otros) y listo.

# Configura RStudio con Git

Lo primero es ir a *Inicio* y escribir "Git CMD", para abrir la consola de Git. Ahora, debes decirle un nombre de usuario (idealmente, el mismo usuario de GitHub), y un correo electrónico.

```
git config --global user.name "TU NOMBRE COMPLETO"
git config --global user.email "TU DIRECCION DE E-MAIL"
```

Si te gustó **Git**, y lo va a seguir utilizando, es recomendable instalar **Notepad ++** y utilizarlo como editor por defecto de **Git**. Esto se puede hacer desde el instalador, o en la consola con las siguientes líneas:

```
$ git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multilnst -notabbar -nosession -noPlugin"
```
Esto hace que editar los comentarios sea más fácil, que con el editor por defecto.


Revisa que esté bien, con el siguiente comando:

```
git config --global --list
```
***

**NOTA:** Más adelante necesitaremos resolver conflictos, cuando se cambien las mismas líneas en un archivo.  Por esto, ahora que estamos en la consola **Git CMD** escribimos:

```
git config --global merge.conflictstyle diff3
```

***


Luego, en **RStudio**, genera una clave SSH para comunicarte con GitHub. Para ello ve a `Tools --> Global Options --> Git\SVN --> Create RSA key`. Luego, en la misma ventana ve a `View public key`, y copia el contenido.

En GitHub, ve a configuración (esta en un menú debajo de la foto de perfil). Busca la opción `SSH and GPG keys`. Da un click en `New SSH key`. En el espacio *Key* pega la clave que se generó en RStudio, y dale un nombre (como el nombre de tu computador, para saber que estás subiendo los cambios desde ahí). Finalmente haz click en `Add key`.

Ahora, RStudio puede comunicarse de manera segura con GitHub. Esto impide que cualquier otra persona modifique tu repositorio.

# Lenguaje Git

## Commit

Uno puede modificar un archivo y guardarlo las veces que uno quiera. Pero para que Git siga tus cambios, es necesario indicarle al software mediante un *commit*. Supongamos que trabajamos en un reporte, en la revisión bibliográfica; podemos guardar el documento cada 5 minutos, como buena práctica, pero solo queremos decirle a Git que guarde los cambios, cuando hemos finalizado la revisión de literatura. Entonces seguimos estos pasos:

1. Marcamos el archivo, o los archivos, que queremos registrar. Para ello marcamos la caja a la par del archivo, el cual debe aparecer bajo la columna *staged*

1. Hacemos un comentario de una oración, breve y conciso, sobre los cambios efectuados. Se debe pensar en que un posible colaborador debe entender lo que se hizo. En nuestro ejemplo, podemos escribir algo como *revisión bibliográfica completada*.

1. Se da click a `commit`.

![Commit](https://github.com/dawidh15/dinPob/blob/master/figuras/Commit.png)

## Push y Pull

**Push** es el equivalente de *cargar cambio* o *upload*. Quiere decir, que desde nuestro ordenador local, 'empujamos' los cambios al repositorio.

**Pull** es el equivalente a *descargar cambios*. Hacemos esto si trabajamos en varios ordenadores, o con varios colaboradores. Esto 'hala' los cambios más recientes, y los fusiona con nuestro documento. De esta manera, nos aseguramos de trabajar siempre con la última versión.

![Push, Pull](https://github.com/dawidh15/dinPob/blob/master/figuras/push%20and%20pull.png)

## Branch

Cuando tenemos un proyecto con una línea principal de desarrollo, pero queremos introducir cambios experimentales, o que puedan impactar fuertemente la versión final, podemos crear una línea de desarrollo alternativo, o *ramas*. Podemos trabajar en las ramas de la forma que queramos, sin alterar la línea principal. Incluso, podemos mantener actualizada la rama de desarrollo con la principal en cualquier momento.

Si creemos que los cambios que hemos realizado en la rama, merecen incluirse en la línea de desarrollo principal, podemos hacerlo mediante un **pull request**.

## Pull request

Un *pull request* indica que nosotros, o algún colaborador quiere incorporar cambios a la línea de desarrollo principal del documento o proyecto. En GitHub, el pull request puede realizarse desde el sitio web, con la ventaja de que ofrece ventanas para discutir los cambios. Una vez que el desarrollador principal se ha puesto de acuerdo con los contribuyentes y acepta el *pull request*, se procede a un **merge** (fusión).

## Merge

Este es el paso más crítico en todo el flujo de trabajo de Git. Una fusión de cambios, o *merge* puede traer conflictos, si la misma línea de desarrollo principal es modificada en los cambios propuestos. Entonces, el desarrollador principal debe corregir esos conflictos en un nuevo documento. Cuando todo esté resuelto, se realiza un **commit**, con el cual se aceptan los cambios propuestos con el **pull request**. En ese momento, la línea principal de desarrollo, ahora incluye todos los cambios propuestos y desarrollados en ramas (*branches*). Hasta ese momento, es seguro eliminar las ramas, ya que han dejado de cumplir una función.


# Inicia un proyecto

Hay varias formas de iniciar un proyecto en GitHub. Si uno lleva un documento avanzado, se puede crear un espacio en GitHub, y subir los documentos a la página (hacer un **commit** y luego un **push**). Pero, esto requiere ciertas lineas de programación en la consola de Git, por lo que no usaremos esta opción por ahora.

La opción más sencilla es ir a GitHub, e iniciar un nuevo proyecto desde ahí. Asegúrate de marcar la opción de *iniciar proyecto con un README*.

Una vez que tienes tu proyecto en GitHub, busca la pestaña de `Clone or download`. Y copia el enlace que viene allí.

Luego ve a RStudio. En `File --> New Project`, sigue estos pasos:

-  escoge la opción de *Version Control* 

-  escoge *Git* 

-  pega el URL de GitHub en la casilla `Repository URL:`

-  confirma el nombre del repositorio

-  confirma la carpeta donde guardarás el repositorio

Has creado una carpeta con los elementos necesarios para Git.