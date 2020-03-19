## ¿Qué es un notebook?

Un notebook es una aplicación que corre en tu navegador web, de forma local o en la nube, que te permite correr código. En nuestro caso correremos Python, pero puedes instalar *plugins* para correr otros lenguajes. Si quieres correr un Noteebook de forma local debes instalar Jupyter y ejecutar el comando en consola `Jupyter Notebook`. Si estás interesado en esto, puedes revisar la documentación oficial [aquí](https://jupyter-notebook.readthedocs.io/en/stable/index.html).

Sin embargo, nosotros utilizaremos una herramienta de Google, llamada Google Colab, que nos permite correr código en la nube. Esta herramienta es muy famosa, ya que sus notebooks permiten correr código en GPU, algo muy importante en el área de inteligencia artifical. Puedes pensar en esta herramienta como un documento en Drive para correr código. De hecho, los programas que crees en Google Colab se almacenarán en tu Drive.

Estos notebooks funcionan de la siguiente forma: tú creas celdas que pueden ser de [Markdown](https://es.wikipedia.org/wiki/Markdown) (que sirven para escribir el texto de los notebooks) o celdas de Python. Para ejecutar las celdas debes presionar `cmd + Enter` en OSX o `ctrl + Enter` Windows o Linux.

Si quieres aprender en detalle cómo usar un Jupyter Notebook, puedes leer la [documentación oficial](https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/What%20is%20the%20Jupyter%20Notebook.html#).

## Crear tu propio notebook en Google Colab

Para crear tu propio notebook en Google Colab puedes ingresar a [la página de Google Colab](https://colab.research.google.com/). Para esto, tienes que tener iniciada tu sesión de Google. Aquí debes hacer click en la opción "Nuevo Cuaderno". Se abrirá un cuaderno en blanco con una celda. Intenta escribir en ella:

```Python
print('Hello World!')
```

Y ejecutar esa celda con `cmd/ctrl + Enter`. Deberías ver el resultado en la pantalla.

## Importar un notebook desde GitHub a Google Colab