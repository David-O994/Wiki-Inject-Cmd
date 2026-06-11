# Operadores y metacaracteres comunes de inyección
La inyección de comandos del sistema operativo depende de metacaracteres de shell que alteran cómo el sistema operativo interpreta una cadena de comandos. Los operadores disponibles para un atacante dependen de la plataforma objetivo.

## Separadores de comandos y ejecución en línea
Operador	Función	Plataforma
;	Ejecuta comandos secuencialmente	Unix
&	Ejecuta el segundo comando en segundo plano	Unix y Windows
&&	Ejecuta el segundo comando solo si el primero tiene éxito	Unix y Windows
||	Ejecuta el segundo comando solo si el primero falla	Unix y Windows
|	Redirige la salida del primer comando al segundo	Unix y Windows
` (acento grave)	Ejecución en línea; la salida reemplaza la expresión	Unix
$()	Ejecución en línea; funcionalmente equivalente a acentos graves	Unix
0x0a (salto de línea)	Inicia un nuevo comando en algunos shells	Unix
Cuando la entrada del usuario se encuentra dentro de una cadena entre comillas en el comando original, el atacante debe primero cerrar la comilla (" o ') antes de que cualquier separador surta efecto. Técnicas de codificación como la codificación de URL, doble codificación y normalización Unicode también pueden evadir filtros que buscan estos caracteres en su forma literal. Estos operadores llegan al shell debido a patrones de codificación específicos que no mantienen separados los datos del usuario de la sintaxis del comando.