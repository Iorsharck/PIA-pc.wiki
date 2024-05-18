**imagen_fernet.py**

Este script está diseñado para encriptar y desencriptar mensajes utilizando una imagen como clave de encriptación con el algoritmo Fernet.

**Bibliotecas importadas:**

* argparse: Utilizada para manejar argumentos en la línea de comandos.
* base64: Utilizada para codificar y decodificar datos en formato base64.
* hashlib: Utilizada para realizar funciones hash criptográficas, en este caso, SHA-256.
* logging: Utilizada para registrar eventos e información en un archivo log.
* cryptography.fernet: Importa la clase Fernet para la encriptación y desencriptación de mensajes.
* PIL: Importa la clase Image para trabajar con imágenes.
* metadatos_imag: Módulo personalizado para manejar metadatos de imágenes.
* os: Utilizada para manejar rutas del sistema operativo.

![image](https://github.com/Iorsharck/PIA-pc/assets/163353644/d15c2d1b-4a75-4e5b-9ff8-52248497e22c)

**Descripción del Funcionamiento:**

* generate_key(path_image): Función para generar una clave a partir de una imagen. Convierte la imagen a escala de grises, obtiene los datos de los píxeles en forma de bytes, genera un hash SHA-256 y asegura que la clave tenga una longitud de 32 bytes.

![image](https://github.com/Iorsharck/PIA-pc/assets/163353644/ced38de8-6c08-4beb-869d-c99debc33d3f)

* encrypt_message(message, key): Función para encriptar un mensaje utilizando la clave generada. Utiliza la clase Fernet para la encriptación y retorna el mensaje encriptado.

![image](https://github.com/Iorsharck/PIA-pc/assets/163353644/b3a55693-da3d-4557-981b-5b185c1a6642)

* decrypt_message(encrypted_message, key): Función para desencriptar un mensaje encriptado utilizando la clave generada. Utiliza la clase Fernet para la desencriptación y retorna el mensaje desencriptado.

![image](https://github.com/Iorsharck/PIA-pc/assets/163353644/ae795c5a-b190-4d0a-8375-3a10936e45cb)

* path_image: Ruta de la imagen especificada por el usuario.

![image](https://github.com/Iorsharck/PIA-pc/assets/163353644/c6a2915c-b96e-49b1-ba77-6283c539839b)

**Uso del script:**

Para encriptar un mensaje: **python imagen_fernet.py -p imagen.jpg -me "Hola mundo" -m encriptar**

Para desencriptar un mensaje: **python imagen_fernet.py -p imagen.jpg -me "xQlhn=" -m desencriptar**

**Consideraciones:**

**Reemplaza "--path" por la ruta de la imagen a utilizar.**

**Reemplaza "--mensaje" por el mensaje que deseas encriptar o desencriptar.**
