## Instalación de Python en Windows

### Descargar e instalar Python

Para descargar Python debes ir al siguiente [link](https://www.python.org/downloads/windows/). Ahí puedes bajar la última versión estable de Python y luego ejecutar el instalador. Si tu computador lo permite, deberías bajar la versión de 64 bit. Debes recordar la carpeta en donde instalaste Python para el siguiente paso, que es muy importante.

### Agregar Python a las variables de entorno

Para agregar Python a las variables de entorno debes seguir los siguientes pasos:

- Para empezar, debes saber la dirección de la carpeta en donde instalaste Python. En general, esta va a ser `C:\Python3X`, donde la X corresponde a la versión concreta de Python 3. 
- Luego tienes que ir a la opción "Editar variables de entorno del sistema", puedes encontrar esto en el buscador de Windows. Una vez abierta la opción tienes que hacer click a "Variables de entorno...".
- Una vez ahí debes seleccionar la variable del sistema Path (**ojo**, tiene que ser la variable del sistema, no del usuario) y darle click a editar.
- Una vez dentro, debes hacer click en nuevo, y ahí agregar la carpeta de Python (en este ejemplo, `C:\Python3X`).

## Instalación de Python en OSX

Si quieres instalar (o reinstalar) Python 3 en OSX, recomendamos usar [Homebrew](https://brew.sh/). Para esto, primero explicaremos cómo instalar esta administrador de paquetes.

### Instalar Homebrew

- Primero necesitas abrir tu terminal, luego necesitas instalar las *command-line tools* de XCode. Para esto corre el comando `xcode-select --install`.
- Luego debes correr el siguiente comando en la terminal

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

Te recomendamos de todas formas comprobar en la [Página de Homebrew](https://brew.sh/) el comando antes de ejecutarlo.


### Instalar Python

Para instalar Python 3 con Homebrew debes correr el comando `brew install python3`