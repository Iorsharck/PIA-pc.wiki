# Documentación de Menu2.PS1, el menu hecho en PowerShell
## Variables a cambiar

Son las variables $msg en los cuales ocupa que atienda el humano, en esta variable se ingresa el mensaje secreto que se quiere ingresar para cifrar y descifrar.
$ip en la opción 3 del menu escaneo puertos, y en la opción 5 checa si es inofensiva esa ip.
$web es la pagina web que se puede ingresar para guardar todas las imágenes de esta.
Estas variables a cambiar se meten mediante inputs en la terminal de Powershell.


## Funciones

### Main Menu
![image](https://github.com/Iorsharck/PIA-pc/assets/56987309/8bdccb62-97a2-4235-b04d-317cf261fe27)

En esta parte solo imprime el menu principal, sin embargo solo es la impresión de este
### EjecutarScriptConArgparse
![image](https://github.com/Iorsharck/PIA-pc/assets/56987309/f8fcaf3b-95e8-4c34-9bdd-6574bccb1580)


En esta función el primer argumento pone la ruta, y todos los demás entran al $argsPython, esto es para que podamos poner tantos argumentos como queramos. Y al final de este ejecutamos python con & que es la manera de ejecución de pipe, junto con su ruta y la lista de argumentos espaciados.
### ObtenerSaludo
![image](https://github.com/Iorsharck/PIA-pc/assets/56987309/8981ae36-0cfb-435e-986e-cf36d4a7269e)


Este es unicamente estético, checa la hora y dependiendo de esta cambia la contestación que imprime
### MostrarMensajeDeHorario
![image](https://github.com/Iorsharck/PIA-pc/assets/56987309/e0499370-d7ab-4d13-94c9-443da1d0d960)

Aqui manda a llamar a ObtenerSaludo, y da paso a el menu, al menos, en términos estéticos.
### EsperarDosSegundos
![image](https://github.com/Iorsharck/PIA-pc/assets/56987309/2428006d-12f4-438b-ad4a-80c0e1097a6d)

Literalmente duerme la maquina dos segundos.

## Principal
![image](https://github.com/Iorsharck/PIA-pc/assets/56987309/39964f97-5267-415d-ad04-3111cf346a03)

Aqui para empezar mandamos a llamar todo lo estéticos por ahora, aparte de declarar un Array de nombres de los programas de Python para ser ejecutados posteriormente.

![image](https://github.com/Iorsharck/PIA-pc/assets/56987309/28fe65de-f9f9-4d2e-88c5-123acd6a461a)

Aqui tenemos un ciclo siempre corriendo, refrescando las opciones (para que no se cicle en la primera elección), preguntando que opción quisiera del menu. En estas opciones usamos la función de ejecución con ArgParse, y las igualamos a una variable, debido a que estos códigos tienen de salida contenido que es importante para el siguiente código.
Tenemos un manejo de excepciones y errores, porque pese a que todo teóricamente debería ir bien, el problema es que cuando el código de python de la primera opción escoge una palabra aleatoria, la base de imágenes que usamos no tiene imágenes, normalmente estas variables serán usadas para las siguientes opciones, debido a que podemos reutilizar esta información para ser metidos al argparse. 
También en algunas opciones pide que le ingreses una entrada, normalmente es porque esas funciones son independientes unas de otras.
Este código se enfoca más en llamar y escoger información y mandarla hacia los argumentos para mandar a llamar códigos de python. Al final también hay un default y un exit, para que siempre se repita este ciclo.

## Uso del script
![image](https://github.com/Iorsharck/PIA-pc/assets/56987309/47225f66-c138-4b49-a34e-7e0b419d7e0d)

Este es un ejemplo de usar el inciso 6, la mayoría de las opciones tienen valores por default.