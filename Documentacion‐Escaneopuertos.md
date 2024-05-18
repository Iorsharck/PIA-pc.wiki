# Escaneopuertos.py

Este script realiza un escaneo de puertos en una dirección IP especificada, identificando los puertos abiertos y registrando los resultados en un archivo de log.

## Bibliotecas importadas.
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/b4f8d998-2560-43ba-b828-6a47fbfba828)

socket: Es usada para proporcionar acceso a la red para realizar conexiones.

logging: Es usada para registrar eventos e información en un archivo log.

argparse: Es usada para manejar argumentos en la línea de comandos(cmd).

## Logging.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/97785a94-9287-4270-8bcd-a56971d5bf12)

Configuración de logging en el script, los eventos que ocurran se guardaran en “port_scanner.log”

# Argumentos en línea de comandos(cmd).

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/03b56ba4-7a21-41fe-9779-b93897235047)

Parsea los argumentos que se van a mandar en la línea de comandos(cmd), en esta parte se debe de mandar la dirección IP.

## Puertos.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/8d3ba495-c1a4-48d5-984c-67c947c25399)

Contiene una lista extensa de puertos con sus nombres correspondientes.

## Escaneo de puertos.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/fdfacd29-6646-4f1d-80d8-29bc6eb55911)

Con la variable “host” metemos la dirección ip y esta va agarrando cada puerto de la lista y los va escaneando para ver si es que esta abierto o cerrado.

## Principal.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/34f6cef8-f29d-4647-8439-cf681a73c14d)

Con esto, ejecutamos la función “scan_ports” con la dirección ip que elegimos poner en el parseo de la línea de comandos(cmd).

## Uso del script.
 
![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/2141faf7-6bd8-4d91-ac1f-9674248a901f)

Reemplaza “DIRECCIONIP” con la dirección ip del host que desees escanear.
