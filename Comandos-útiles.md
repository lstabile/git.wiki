# Registrar un nuevo usuario

```console
lulu:~ lstabile$ git config --global user.name "lstabile"
lulu:~ lstabile$ git config --global user.email "lstabile@gmail.com"
```

Verificamos las variables user.name y user.email con los siguientes comandos:

```console
lulu:~ lstabile$ git config user.name
Luis Stábile
lulu:~ lstabile$ git config user.email
lstabile@gmail.com
```

# Definir el nombre de la **Rama Principal**

Otros nombres utilizados son, aparte de **main**, trunk y development.

```console
lulu:~ lstabile$ git config --global init.defaultBranch main
```

En caso de no haberla definido previamente para el respositorio actual, lo podemos modificar a posteriori de la siguiente forma:

```console
lulu:proyecto lstabile$ git branch -m main
```

# Iniciar un repositorio y verificar el estado

Iniciamos el repositorio dentro de un directorio que llamaremos _proyecto_.

```console
lulu:~ lstabile$ mkdir proyecto
lulu:~ lstabile$ cd proyecto
lulu:proyecto lstabile$ git init
```

Podemos chequear que se ha creado el directorio _.git_. Deshacer el comando _git init_ simplemente borramos ese directorio. 

```console
lulu:proyecto lstabile$ ls -la
total 0
drwxr-xr-x   3 lstabile  staff   102 Feb 16 12:32 .
drwxr-xr-x+ 97 lstabile  staff  3298 Feb 16 12:32 ..
drwxr-xr-x   9 lstabile  staff   306 Feb 16 12:32 .git
```

Con el comando status vemos el estado del respositorio recientemente creado. 

```console
lulu:proyecto lstabile$ git status
On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

# Ciclo para el primer commit

```console
lulu:proyecto lstabile$ git init
Initialized empty Git repository in /Users/lstabile/proyecto/.git/
lulu:proyecto lstabile$ touch file.txt
lulu:proyecto lstabile$ git add .
lulu:proyecto lstabile$ git status -s
A  file.txt
lulu:proyecto lstabile$ git commit -m "Primer commit"
[main (root-commit) 73b44ef] Primer commit
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 file.txt
lulu:proyecto lstabile$ git log --oneline
73b44ef (HEAD -> main) Primer commit
```
En primer lugar iniciamos el repositorio dentro del directorio proyecto. Luego, agregamos un archivo llamado file.txt y lo agregamos al control de versiones. Por medio de la opción _status -s_ podemos ver de forma resumida los archivos modificados, en este caso _A_ indica que el mismo ha sido agregado (Add). Hacemos commit de proyecto y vemos a continuación el _log_ utilizando la opción _oneline_ de modo de verlo de forma resumida. En la línea vemos el identificador del commit, la rama (_main_) donde nos encontramos y el mensaje de commit. 

# Crear un repositorio remoto

A continuación creamos un repositorio remoto en GitHub. Simplemente vamos al sitio web y en _New_ elegimos _New Repository_. El mismo puede ser público o privado. Para subir nuestro proyecto allí debemos ejecutar el siguiente comando una vez realizado el commit.

```console
lulu:proyecto lstabile$ git remote add origin https://github.com/lstabile/proyecto.git
lulu:proyecto lstabile$ git push -u origin main
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100% (3/3), 218 bytes | 218.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/lstabile/proyecto.git
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

# Clonar un repositorio

Clonar un repositorio nos permite descargarnos el código del mismo desde el repositorio remoto. 

```console
lulu:~ lstabile$ git clone https://github.com/lstabile/proyecto.git
Cloning into 'proyecto'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 3 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), done.
```
A su vez para ver a que repositorio estamos conectados ejecutamos _git remote -v_:

```console
lulu:proyecto lstabile$ git remote -v
origin	https://github.com/lstabile/proyecto.git (fetch)
origin	https://github.com/lstabile/proyecto.git (push)
```

# Ignorar archivos o carpetas con gitignore

Para no hacer seguimiento de carpetas o archivos, debemos crear en el directorio raíz el archivo _.gitignore_. Su estructura de ejemplo sería así:

```file
arhivo.js // Ignora el archivo en cuestion
*.js // Ignora todos los arhivos con extensión .js
node_modules/ //Ignora toda la carpeta
```

# Revisar un commit antiguo

Para revisar un commit antiguo (sin modificarlo) utilizamos _git checkout_ y le pasamos el identificador del mismo que podemos obtenerlo con el commando _git log --oneline_. 

```console
lulu:proyecto lstabile$ git log --oneline
9dc559a (HEAD -> main) agregamos .gitignore
73b44ef (origin/main, origin/HEAD) Primer commit
lulu:proyecto lstabile$ git checkout 73b44ef
lulu:proyecto lstabile$ git log --oneline
73b44ef (HEAD, origin/main, origin/HEAD) Primer commit
```

Notar que en este caso viajamos al commit 73b44ef pero el mismo no pertenece a ninguna rama. A diferencia de lo que teníamos antes con el commit 9dc559a que decía `(HEAD -> main)`, ahora el anterior dice solo `HEAD`. Esto quiere decir que no podemos hacer cambios sobre ese commit si abrir una rama (pues es un _detached HEAD_) o de lo contrario todo lo que hagamos a partir de ahí será descartado. Por esta razón lo más común es que el checkout lo usaremos generalmente solo para viajar en el tiempo, revisar el commit pero sin hacer cambios. Para volver a la rama main ejecutamos _git checkout main_.

```console
lulu:proyecto lstabile$ git checkout main
Previous HEAD position was 73b44ef Primer commit
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)
lulu:proyecto lstabile$ git log --oneline
9dc559a (HEAD -> main) agregamos .gitignore
73b44ef (origin/main, origin/HEAD) Primer commit
```

# Volver a un commit anterior 

## Git reset
Es posible ir a un commit anterior dentro de una rama con el objetivo de modificarla. Esto lo realizamos con _git reset_. Por ejemplo:

```console
lulu:proyecto lstabile$ git reset 73b44ef
lulu:proyecto lstabile$ git log --oneline
73b44ef (HEAD -> main, origin/main, origin/HEAD) Primer commit
```

Luego de ir al commit 73b44ef, veremos que los archivos que se agregaron en commit posteriores aparecerán con U si hacemos _git status -s_. Con la opción --hard estos archivos desaparecen localmente. Luego, si quisiéramos deshacer el cambio necesitamos saber el identificador del commit posterior. Este lo podemos obtener por medio del comando _git reflog_.

```console
lulu:proyecto lstabile$ git log --oneline
73b44ef (HEAD -> main, origin/main, origin/HEAD) Primer commit
lulu:proyecto lstabile$ git reflog
73b44ef (HEAD -> main, origin/main, origin/HEAD) HEAD@{0}: reset: moving to 73b44ef
9dc559a HEAD@{1}: checkout: moving from 9dc559ac6b9ee0950750b0c5bd3537c9e5d68e7e to main
9dc559a HEAD@{2}: checkout: moving from main to 9dc559a
9dc559a HEAD@{3}: checkout: moving from 73b44ef1de8bc68c09bba46d0c3f2c7fcf83aeda to main
73b44ef (HEAD -> main, origin/main, origin/HEAD) HEAD@{4}: checkout: moving from main to 73b44ef
9dc559a HEAD@{5}: commit: agregamos .gitignore
73b44ef (HEAD -> main, origin/main, origin/HEAD) HEAD@{6}: clone: from https://github.com/lstabile/proyecto.git
lulu:proyecto lstabile$ git reset 9dc559a
lulu:proyecto lstabile$ git log --oneline
9dc559a (HEAD -> main) agregamos .gitignore
73b44ef (origin/main, origin/HEAD) Primer commit
```

![git reset](https://github.com/lstabile/git/blob/main/images/reset.png?raw=true)

`Cuidado:` tanto _git revert_ como _git reset_, deshacen commits anteriores. Si ya has subido tu commit a un repositorio remoto, se recomienda que **no uses git reset**, ya que reescribe el historial de commits. Esto puede hacer que trabajar en un repositorio con otros desarrolladores y mantener un historial consistente de commits sea muy difícil.

`Solución:` Restaurar a la última versión remota 

```console
lulu:proyecto lstabile$ git pull origin NOMBRE_RAMA
```

## Git revert

A diferencia de _git reset_, _git revert_ deshace los cambios realizados por un commit (**elimina el commit**) anterior creando un commit completamente nuevo, todo esto sin alterar el historial de commits. Ver la diferencia en las imágenes de abajo. Por un lado el reset nos lleva a ese commit y por otro el revert elimina ese en cuestión y crea un nuevo commit "al final de la rama". 

![git revert](https://github.com/lstabile/git/blob/main/images/revert.png?raw=true)

[Fuente](https://www.atlassian.com/es/git/tutorials/undoing-changes/git-revert)

### Ventajas

Revert presenta dos ventajas importantes con respecto a reset: 
1. En primer lugar, no cambia el historial del proyecto, lo que la convierte en una operación "segura" para los commit que ya se han publicado en un repositorio compartido.
2. El comando git revert puede dirigirse a un solo commit en un punto arbitrario del historial, mientras que git reset solo puede volver hacia atrás desde el commit actual. Por ejemplo, si quisieras deshacer un commit anterior mediante git reset, tendrías que eliminar todas los commit que se hubieran realizado después del commit a la que va destinada la acción, eliminarla y, acto seguido, volver a hacer commit todas las commits posteriores.

# Eliminar un archivo bajo control de versiones

Para eliminar un archivo que ya fue commiteado ejecutamos el comando de abajo. De esta forma lo sacamos del control de versiones pero el mismo no se elimina local. Quedaría si ejecutamos _git status -s_ con ?? al lado del nombre. Luego podemos agregarlo a .gitignore si quisiéramos.

```console
lulu:proyecto lstabile$ git rm --cached <PATH-TO-FILE>
```

# Ramas (Branches)

Las ramas nos permiten copiar el proyecto y seguir desarrollos en paralelo. Para saber en que rama estamos ejecutamos el siguiente comando.

```console
lulu:git-doc lstabile$ git branch
* main
```

Para crear una nueva rama y  movernos a la misma ejecutamos los siguientes comandos dado que por defecto seguiremos en la misma que estábamos. Lo podemos corroborar con _git branch_.

```console
lulu:proyecto lstabile$ git branch
* main
lulu:proyecto lstabile$ git branch NOMBRE_RAMA
lulu:proyecto lstabile$ git branch
  NOMBRE_RAMA
* main
lulu:proyecto lstabile$ git checkout NOMBRE_RAMA
Switched to branch 'NOMBRE_RAMA'
```

Si en el branch ejecutamos _git log --oneline_ veremos la información media entreverada pero con la opción _--graph_ se aprecia bastante mejor las ramas.

Luego, para subir el branch al repositorio remoto ejecutamos:

```console
lulu:proyecto lstabile$ git push --set-upstream origin NOMBRE_RAMA
```

## Eliminar una rama

Para eliminar una rama ejecutamos:

```console
lulu:proyecto lstabile$ git branch -d NOMBRE_RAMA
```

## Merge

Para realizar el _merge_ (unir dos ramas) debemos posicionarnos en la rama que va a recibir los cambios de otra. Por ejemplo en la main.

```console
lulu:proyecto lstabile$ git branch
  NOMBRE_RAMA
* main
lulu:proyecto lstabile$ git merge NOMBRE_RAMA
Updating 79e8f47..b534bb4
Fast-forward
 .env     | 0
 file.txt | 0
 2 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 .env
 create mode 100644 file.txt
```

Notar arriba el **Fast-forward** lo cual quiere decir que no hubieron conflictos al hacer el merge.

## Solucionando conflictos del _merge_

Resolvemos el conflicto o bien utilizando la herramienta de visual studio code o a mano. Luego de solucionado siempre hay que hacer un commit para que quede actualizado en el repositorio local. 

Luego chequeamos que todo haya quedado bien con:

```console
lulu:proyecto lstabile$ git log --oneline --all --graph
```

# Tags

Los _tags_ sirven para hacer versiones de nuestro proyecto. La sintaxis es la siguiente: 

```console
lulu:proyecto lstabile$ git tag 1.0 -m "Version 1.0"
```

Para ver todos los tags de un proyecto simplemente ejecutamos _git tag_. También podemos verlo con _git log --oneline_ o mejor con:

 ```console
lulu:proyecto lstabile$ git show 1.0
```

Para borrar un tag ejecutamos:

 ```console
lulu:proyecto lstabile$ git tag -d 1.0
```

Siendo 1.0 el nombre de la versión del tag. 

Podemos hacer un tag también de un commit anterior con:

 ```console
lulu:proyecto lstabile$ git tag -a NOMBRE_TAG ID_COMMIT -m "Comentario del tag"
```

Para poder subirlo al repositorio remoto debemos especificarlo de forma explícita con la opción _--tag_.

```console
lulu:proyecto lstabile$ git push --tag
```

# Push 

Al ejecutar el comando `git push` estaremos subiendo todos los cambios locales a un repositorio remoto de GitHub. Para esto tenemos que estar enlazados con ese servidor remoto. Para verificarlo podemos ejecutar:

```console
lulu:proyecto lstabile$ git remote -v
origin	https://github.com/lstabile/proyecto.git (fetch)
origin	https://github.com/lstabile/proyecto.git (push)
```

Luego ejecutamos:

```console
lulu:proyecto lstabile$ git push
```

# Pull

Cuando realizamos cambios directamente en github pero no de forma local, es esencial realizar un `pull`, donde descargaremos los cambios realizados para seguir trabajando normalmente. Es importante estar enlazados remotamente, puedes verificar con: `git remote -v` y luego ejecuta:

```console
lulu:proyecto lstabile$ git pull
Already up to date.
```



