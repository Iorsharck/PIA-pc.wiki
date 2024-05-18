# metadatos_imag.py

Este script se encarga de manipular los metadatos de las imágenes jpeg. A su vez, en este script puedes leer, borrar y modificar los metadatos de las imágenes.

## Bibliotecas importadas.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/dc99ad09-f665-4cd4-96e9-c9ad1f1e2f88)

PIL.ExifTags, PIL.Image y exif.Image: Son usados para trabajar con imágenes y los metadatos de estas.

os: Es usada para manejar rutas del sistema operativo.

logging: Es usada para registrar eventos e información en un archivo log.

## Logging.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/bba78a84-0cba-4fba-a26e-ebda0e05f6a9)

Configuración de logging en el script, los eventos que ocurran se guardaran en “metadatos_imag.log”

## Imprimir metadatos.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/15d1abb2-a54c-47a4-9ee4-1d4ef502418a)

En esta función, abre una imagen y extrae los metadatos que tiene, a su vez guarda los metadatos en un archivo de texto(txt).

## Metadatos originales.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/7228dffc-4e61-48f8-a96f-8b4e8b998da4)

Imprime los metadatos originales de la imagen.

## Borrar metadatos.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/1a2f58d0-d6c6-4002-a905-af524a88c01e)

En esta función, borra los metadatos de la imagen para dejar lista la imagen para introducir un mensaje en los siguientes pasos.

## Meter metadatos.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/78d9023d-c40d-4286-9500-d2271d15a300)

En esta función, se modifica los metadatos EXIF de la imagen para acto seguido introducir un mensaje personalizado.

## Imprimir los metadatos modificados.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/b3ae27fe-f2cc-45fc-96e8-1fde4835a2b2)

Imprime los metadatos que han sido modificados y los muestra en la línea de comandos(cmd).
 
## Meta y ejecución.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/7c945f06-7e45-45ad-a709-48fa5c831a3a)

En este apartado, se escanea en el directorio actual las imágenes que tengan formato jpeg, imprime los metadatos originales y después de ello los borra completamente. En cuanto a la ejecución, el script se ejecutará llamando a la función “meta()”.

## Uso de script.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/fc4e3cc6-45f2-4238-9a0e-d48e599672de)

