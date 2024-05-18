# Webscraping.py

Este script realiza una extracción de imágenes desde una pagina web y obtiene los metadatos de esta. A su vez, guarda las imágenes en una carpeta y realiza un reporte con los metadatos de todas las imágenes.

## Bibliotecas importadas.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/b8997c09-6b62-4d85-9ee9-6f09c1a8721d)

os: Es usada para manejar rutas del sistema operativo

PIL.ExifTags y PIL.Image: Son usados para trabajar con imágenes y los metadatos de estas.

logging: Es usada para registrar eventos e información en un archivo log.

requests: Es usada para realizar solicitudes HTTP.

bs4: Es usado para analizar y extraer datos de contenido HTML.

sys: Maneja la salida del script.

argparse: Es usada para manejar argumentos en la línea de comandos(cmd).

## Argumentos en línea de comandos(cmd).

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/74e0ae22-fcb5-40df-b546-73c29ca5167f)

Parsea los argumentos que se van a mandar en la línea de comandos(cmd), se usa para especificar la URL de la página web a consultar.

## Logging.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/b17c8307-acb7-43ba-acd4-5cd2a25a80cd)

Configuración de logging en el script, los eventos que ocurran se guardaran en “webscrappy_imag.log”

## Checador.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/8ecd6f24-8359-436c-997d-4c19a0b0bef5)

Comprueba que la URL empiece con “http://” o “https://”.

## Verificación de HTML.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/cdbb9b82-10a5-4ff2-abfb-08e5f0fbefa8)

Verifica que la pagina web a consultar tenga HTML valido.
 
## Conexión 

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/139faa55-a1f2-47a4-8bec-383e6c6442a9)

Realiza la conexión con la pagina web y saca los datos HTML, después de ello lee el HTML y lo parsea, al final extrae y guarda las imágenes.
 
## Imprimir los metadatos.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/fb8128b0-6378-4369-bd3e-c14468caa643)

Imprime y guarda los metadatos de la imagen.

## Metadatos.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/f5706423-f15a-4ab4-a893-e7705cd0c413)

Llama a la función “imprimir_metadatos()” para cada imagen que este en la carpeta “imagen_segura”.
 
## Meta.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/c9743da3-e79b-449b-bfb2-dc1a66bb3eac)

Verifica que existan imágenes en la carpeta y de ser así, obtiene los metadatos de las imágenes.

## Menu.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/370d59d3-418b-42d3-bc45-4de12c73057d)

Hace ejecución de todas las funciones antes mencionadas. También el script se ejecuta llamando a la función menú con la URL proporcionada como argumento de línea de comandos.
## Uso del script.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/e0525df1-0e1c-4013-8f7d-e3972275f32e)

Reemplaza “URL” con la dirección de la página web.
