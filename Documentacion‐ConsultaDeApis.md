# **ConsultaDeApis.py**

Este script está diseñado para consultar la reputación de una dirección ip utilizando la API de VirusTotal. Realiza la validación de la IP, consulta su reputación en la pagina VirusTotal y guarda los resultados en un archivo de texto(txt).

## Bibliotecas importadas.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/932d7b48-d873-47a7-8d42-aa70cd913fc5)


**requests:** Es usada para realizar solicitudes HTTP a VirusTotal.

**logging:** Es usada para registrar eventos e información en un archivo log.

**argparse:** Es usada para manejar argumentos en la línea de comandos(cmd).

**re:** Es usada para validar la ip.

**os:** Es usada para manejar rutas del sistema operativo

## Variable a cambiar.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/c60976ea-badf-4c91-9d1d-b5a0a2932b9c)

En este caso la API usada es de un integrante del equipo, si quieren usar el código tendrán que generar su API en la página de VirusTotal.

## Logging.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/07d697b1-b825-44f4-bff3-28a286526bcd)

Configuración de logging en el script, los eventos que ocurran se guardaran en “Consulta_Ips.log”

## Validación de la IP.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/86993d24-0241-48c8-b7a1-35d54702e7a1)

Función usada para validar que la ip exista y este expresada correctamente.

## Consulta de la IP.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/c9d0d220-8834-4502-b16b-bb3b8900e672)

Función usada para consultar la ip con la pagina de VirusTotal, en dado caso que no se pueda conectar, arrojara un mensaje diciendo “Error al consultar la ip”.

## Guardar la IP.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/c0d6702b-2477-433c-9c67-3452dbce1aaf)

Función usada para guardar los resultados de la consulta en archivo de texto(txt). A su vez verifica si la ip está en la BlackList.

## Principal.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/f3bacf0f-19d3-4803-928e-7e71348dd549)

Aquí viene lo primordial, parsea los argumentos que se van a mandar en la línea de comandos(cmd), después de ello valida que la ip ingresada este expresada correctamente, después realiza la consulta con la pagina VirusTotal y por último guarda los resultados de la consulta en un archivo de texto(txt) e imprime un mensaje en la línea de comandos(cmd).

## Uso del script.

![imagen](https://github.com/Iorsharck/PIA-pc/assets/163347745/0d73ef65-72d4-49b3-a458-f2eb73dfc9ef)

Cambia "--ip" por la ip a consultar.


