# Iniciar un repositorio y ver el estado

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

