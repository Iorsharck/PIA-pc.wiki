# imagenAPI.py

Este script descarga imágenes de la API de Pexels haciendo uso de palabras random de un diccionario. Las imágenes que se descargan se guardan en el directorio donde se este corriendo el script con un nombre basado en la búsqueda.

## Bibliotecas importadas.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/95b6cccb-368c-4ec5-8eb0-cc8f0c21f5cd)

pexelsapi.pexels: API de tercero donde hace búsqueda de una imagen a un centro de imágenes.

requests: Es usada para realizar solicitudes HTTP a VirusTotal.

PIL.Image: Es usados para trabajar con imágenes y los metadatos de estas.

shutil: Es usada para la manipulación de archivos y guardar información.

os: Es usada para manejar rutas del sistema operativo.

argparse: Es usada para manejar argumentos en la línea de comandos(cmd).

logging: Es usada para registrar eventos e información en un archivo log.

random: Es usada para la creación de números random.

## Logging.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/458c8969-2fec-4630-b3d2-d88ba14d87d7)

Configuración de logging en el script, los eventos que ocurran se guardaran en “imagenAPIPY.log”

## Formato. 
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/7e61e1ab-436a-45ad-ba50-da20e482e569)

En esta parte se da un ejemplo de uso, para que puedas ver como es el funcionamiento del código.

## Argumentos en línea de comandos(cmd).
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/2850a6e7-4497-4039-998e-98cf56833c1e)

Parsea los argumentos que se van a mandar en la línea de comandos(cmd), en esta parte se debe de mandar lo que viene siendo la apikey, el prompt de las imágenes y el número de imágenes que quieres obtener.

## PalabrasRandom.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/cb8a7ce1-8160-43cb-88c0-3d431c6e7239)

En esta función, selecciona una palabra aleatoria del diccionario. Es de importancia que esta función este activa para que no se encuentren patrones o palabras repetidas en las imágenes.

## Sacar las imágenes.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/7bb22b2a-0126-4f1d-8ccc-99fb73a54717)

En esta función se hace uso de requests en la API, a su vez en esta función podemos hacer la busqueda de mas de una imagen, esto es posible gracias a la ayuda de requests y shutil. 

## Principal.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/5c80fc3e-990e-434f-9725-e67ab510d00f)

En principal, se invoca y guarda el diccionario en una variable, acto después se hace uso de random para que muestre una palabra totalmente “random” y así llamar al sacado de imagen junto a su manejo de errores.

## Uso de script.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/61d1d743-6858-4635-9f8f-e8ab097fbcef)

Reemplaza “1” por el animal o cosa que quieres que se muestre en imágenes.

Reemplaza “2” por el número de imágenes que quieras obtener.

Reemplaza “3” por tu apikey.
