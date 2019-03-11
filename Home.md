¡Bievenido a la wiki de Four leaves!
===

### Instalación y configuración de Git

Antes que nada, debemos tener instalado el sistema de control de versiones, por ello procedemos a instalar con los siguientes comandos.
```sh
four-leaves@me:~$ sudo apt update
four-leaves@me:~$ sudo apt install git-core
four-leaves@me:~$ git config --global user.name "testuser"
four-leaves@me:~$ git config --global user.email "testuser@example.com"
```

### Descargando el proyecto

Ahora, con los permisos de colaborador que se les concedió, clonaremos el repositorio con la opción de descarga de submódulos que usaremos más adelante.
```sh
four-leaves@me:~$ git clone --recursive git@github.com:evenhold/four-leaves.git
```

### Actualizando el proyecto
Muy bien,
```sh
four-leaves@me:~$ git pull origin master	# Extracción y fusión
four-leaves@me:~$ git fetch --all		# Extraer todas las ramas
four-leaves@me:~$ git pull --all
```

### Colaborando con el proyecto

```sh
four-leaves@me:~$ git checkout -b pull-request-demo
four-leaves@me:~$ git push origin pull-request-demo
```

### Construyendo el proyecto :green_book:

```sh
four-leaves@me:~$ chmod +x start.sh # Dando permisos al script
four-leaves@me:~$ sh start.sh # Limpieza y compilación del manual.
```

> :warning: En caso de obtener un error en la compilación debe crear un issue.
> 
> :bulb: Cualquier sugerencia es bievenida.