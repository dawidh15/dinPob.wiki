# Guía para un *Pull Request*

Describe cómo hacer un Pull Request

Tomado de [Hadley Wickhamh, R packages](http://r-pkgs.had.co.nz/git.html#git-pullreq).

## General

Un *Pull request* es un procedimiento utilizado para colaborar en un repositorio que no te pertenece. Es decir, si colaboras en el repositorio de otra persona, y crees que los cambios que has hecho son relevantes para el trabajo del autor principal, puedes pedir que acepte tus cambios mediante un *pull request*. Para hacer un *pull request*, hay que seguir estos pasos:

1.  Hacer una copia personal del repositorio de otra persona (*Fork*).

1.  Sincronizar tu copia con el repositorio original externo.

1. Crear una rama para proponer tus cambios, y cuidar que siempre esté sincronizada con el original.

1. Subir a **GitHub** los cambios de tu rama, y crear un *Pull Request*

1. Esperar a que el autor del repositorio original revise los cambios y los acepte, o te proponga otra línea de acción.

1. Sincronizar todo de nuevo.


## Pasos para hacer un *Fork*

Un *Fork* es una copia **estática** del repositorio de otra persona. Es decir, para cualquier repositorio, puedes crear una copia para ti mismo, y modificarla (*si los permisos aplican*). También es utilizado para mantener una copia de un proyecto en tu disco duro, y mantenerla actualizada con los cambios del desarrollador principal, para lo cual, se debe sincronizar con el repositorio original.

Desde tu usuario de **GitHub**, busca el repositorio externo en el que quieres colaborar. Una vez dentro del repositorio externo, busca el botón de `Fork`, presiona y escoge la cuenta a la cual vas a clonar el repositorio.

![Fork, paso 1](https://github.com/dawidh15/dinPob/blob/master/figuras/Fork.png)

Una vez que **GitHub** ha clonado el repositorio externo a tu cuenta, abre el repositorio y busca el botón de `clone or download`, luego copia la dirección URL.

![Fork, paso 2](https://github.com/dawidh15/dinPob/blob/master/figuras/Fork2.png)

## Sincroniza el fork en un repositorio local

Entra a **RStudio**. Luego, ve a  `New --> Project from Version Control`. Pega el URL que copiaste en el paso anterior, deja el nombre del repositorio por defecto, y escoge una carpeta para la copia local de los archivos.

El siguiente paso es muy importante. Tienes que decirle a **Git** que éste repositorio tiene un origen externo. Luego, que quieres volver a descargar todo desde el origen externo para mantener los archivos sincronizados. Para ello, ve a la consola **Git CMD**, y digita las siguientes líneas, cambiando los nombres correspondientes al repositorio externo.

```
git remote add upstream git@github.com:<autor-original>/<repo-externo>.git

git fetch upstream

git merge upstream/master 
```

Ahora **Git** sabe del repositorio original, de manera que puedes estar al día con los cambios que haga el autor principal.  Cada vez que quieras actualizar tu repositorio local con el repositorio externo, debes decirle a **Git** que se ubique en una rama especial, digitando en el **Git CMD**:

```
git branch -u upstream/master  
```

Luego, haces un *pull*, con la particularidad de que estás tomando los archivos del repositorio externo y no del tuyo:

```
git checkout master

git pull
```

Se recomienda crear una rama (`<my-branch>`) para trabajar en un *pull request*; ya que, realmente no estás trabajando sobre la línea principal de desarrollo. Para mantener `<my-branch>` actualizada, digita en **Git CMD**:

```
git checkout <my-branch>
git merge master
```

Si hay conflictos durante el *merge* se deben resolver, y comunicar a **Git** mediante un *commit*.

Una vez que los cambios en tu rama local estén listos, y hayas decidido que tu contribución merece ser vista por el autor principal del repo, haz un *push*, y en tu página de **GitHub** sigue los pasos para hacer un *Pull Request* al repo original.

![New Pull request, paso 1](https://github.com/dawidh15/dinPob/blob/master/figuras/PullRequest1.png)


![New Pull request, paso 2](https://github.com/dawidh15/dinPob/blob/master/figuras/PullRequest2.png)


# Actualizar el Fork

*** 

**NOTA:** Recomiendo reiniciar **RStudio** como administrador, cada vez que vayas a actualizar tu *Fork* con el repositorio externo original. De lo contrario, puede existir un conflicto con permisos que impida la actualización del *Fork*. Esto es probablemente un error en mi flujo de trabajo, así que se escuchan sugerencias.

***

En la consola de **git CMD**, indica a **Git** que vas a leer desde el repositorio externo, para actualizar los cambios hechos por el autor principal (que deberían incluir aquellos que propusiste en un *pull request* si el autor los aceptó):

```
git branch -u upstream/master
```

Luego, descarga los cambios:

```
git pull
```

Luego, dile a **Git** que ahora vas a leer y escribir en el repositorio local, y *empuja* los cambios:

```
git branch -u origin/master

git push
```


### Confirma que todo salió bien

Aquí se muestra una sesión exitosa en el **Git CMD** donde se actualizó un *Fork*, para comparación.

```

$ git branch -u upstream/master
Branch master set up to track remote branch master from upstream.


$ git merge upstream/master
Already up-to-date.


$ git pull
Enter passphrase for key '/c/Users/David/.ssh/id_rsa':
remote: Counting objects: 1, done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (1/1), done.
From github.com:davidmartinezcascante/pullRequestGuia
   a65ccec..b9a7264  master     -> upstream/master
Updating ea776ca..b9a7264
Fast-forward


$ git branch -u origin/master

Branch master set up to track remote branch master from origin.


$ git push

Counting objects: 1, done.
Writing objects: 100% (1/1), 675 bytes | 0 bytes/s, done.
Total 1 (delta 0), reused 0 (delta 0)
To https://github.com/dawidh15/pullRequestGuia.git
   ea776ca..b9a7264  master -> master


```

## Borrar ramas antiguas


Una vez que se ha aceptado un *pull request*, ya no es necesario seguir trabajando en esa rama. Esta puede borrarse localmente al escribir `git branch -d <my-branch>`.  Y para borrarlo del repositorio en línea se utiliza:

```
 git push origin --delete <my-branch>
 ```
 
Siempre y cuado `origin` apunte al repositorio remoto. 