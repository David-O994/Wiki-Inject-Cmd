# Cómo Funciona

## 1. Entrada Insegura
Un atacante introduce caracteres especiales (como |, &, ;, o `) seguidos de un comando del sistema (por ejemplo, whoami o cat /etc/passwd) en una entrada de la aplicación.

## 2. Ejecución de Privilegios
La aplicación concatena esta entrada a su propio código y la ejecuta en el servidor. El comando malicioso se ejecutará con los mismos permisos que tenga la aplicación en ese momento.

MITRE identifica dos subtipos de inyección de comandos del sistema operativo.

## Subtipo 1: Directa (inyección de separador de comandos)
La aplicación pretende ejecutar un solo programa fijo, utilizando la entrada externa solo como argumentos. Los atacantes inyectan separadores de comandos (;, |, &&, || o saltos de línea) para agregar comandos adicionales.

Considere una aplicación web que realiza búsquedas DNS:

(Java)
    String cmd = "nslookup" + request.getParameter("domain");
    Runtime.getRuntime().exec(cmd);

Un atacante suministra example.com; cat /etc/passwd como parámetro de dominio. El shell ejecuta tanto nslookup example.com como cat /etc/passwd, devolviendo el archivo de contraseñas del servidor.

## Subtipo 2: Indirecta (control total del comando)
La aplicación acepta una entrada que determina completamente qué programa ejecutar. El atacante controla el comando completo, no solo sus argumentos:

(Java)
    String script = System.getProperty("SCRIPTNAME");
    if (script != null)
        System.exec(script);

Si un atacante controla la propiedad SCRIPTNAME, puede apuntarla a cualquier ejecutable en el sistema.

# Flujo del ataque
Un ataque típico de inyección de comandos del sistema operativo sigue esta secuencia:

1. El atacante identifica un campo de entrada, como un parámetro de formulario, encabezado HTTP, cookie o cadena de consulta de URL, que alimenta un comando del lado del servidor.
2. El atacante inyecta metacaracteres de shell combinados con un comando malicioso en esa entrada.
3. La aplicación pasa la entrada no saneada al shell del sistema operativo.
4. El shell interpreta los metacaracteres y ejecuta el comando inyectado con los mismos privilegios que el proceso de la aplicación. Si la aplicación se ejecuta como root, el atacante obtiene esos mismos privilegios.
Cada uno de estos pasos depende de que el shell interprete caracteres específicos como instrucciones de control. Los operadores que hacen esto posible varían según la plataforma.