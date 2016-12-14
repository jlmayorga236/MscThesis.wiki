# Tutorial de Git & Github para Ubuntu 14.04

## Instalar Git en Ubuntu
Para instalar Git en ubuntu con apt-get se pueden usar los siguentes comandos:

    $ sudo apt-get update
    $ sudo apt-get install git

## Crear y Clonar Repositorios
Para crear un repositorio en Github (tendras que tener cuenta) tienes que usar:

	$ touch README.md
	$ git init
	$ git add README.md
	$ git commit -m "comentario"
	$ git remote add origin https://github.com/LuchoCastillo/Repositorio.git
	$ git push -u origin master
Para clonar un repositorio bastara con:

	$ git clone https://github.com/libgit2/libgit2
## Subir Archivos al Repositorio
Para subir un archivo es necesario que se ejecuten las siguentes 3 secuencias de comandos:
	    `git add archivo
	    git commit -m "comentario"
	    git push`