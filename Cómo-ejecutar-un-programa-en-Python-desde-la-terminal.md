En este tutorial hablaremos sobre cómo ejecutar un programa en Python desde la terminal. Para esto ya tienes que tener instalado Python en tu computador. Si estás en Windows, además debes haber agregado Python a la variable de entorno `Path`.

Cuando crees un programa en Python y lo guardes como un archivo con extensión `.py` lo puedes ejecutar en la terminal. Supongamos que creas un programa llamado `hello_world.py` que tiene el siguiente contenido:

```Python
print('Hello World!')
```

Para ejecutarlo lo que tienes que hacer es lo siguiente:

- Debes abrir la terminal (o CMD/Power Shell en Windows).
- Debes moverte hacia la carpeta donde está el archivo. Si sabes como usar una terminal, puedes usar el comando `cd` junto al *path* absoluto de la carpeta en la que se encuentra el archivo.
- Luego debes escribir `python3 hello_world.py` y el programa se va a ejecutar en tu terminal.

## Cómo navegar usando la terminal

Para navegar por la terminal tienes que usar el comando `cd`, y probablemente, también `ls` (o `dir` en Windows). Cuando abres una terminal, vas a llegar a la carpeta `home` de tu computador. Si ejecutas el comando `ls` (`dir` en Windows) vas a ver una lista de todas las carpetas de la ubicación en la que estás (inicialmente `home`). Si, por ejemplo, quieres moverte al escritorio desde `home`, deberías ejecutar el comando `cd Desktop`. Si quieres moverte a la carpeta padre, puedes hacer `cd ..`. Con esto, deberías ser capaz de llegar a cualquier carpeta de tu computador. Cuando llegas a la carpeta que contiene tu programa en Python, lo puedes ejecutar con el comando `python3`. 

Si quieres aprender más de la terminal, puedes revisar [este video](https://www.youtube.com/watch?v=vaaiNE9BH5c&t=252s).