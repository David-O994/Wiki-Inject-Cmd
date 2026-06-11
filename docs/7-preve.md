# Cómo prevenir la inyección de comandos del sistema operativo
La prevención se centra en eliminar la causa raíz: la invocación directa del shell del sistema operativo con entrada controlada por el usuario. Donde no se puedan eliminar las llamadas al shell, los controles en capas reducen la superficie de ataque.

## Defensa principal: evitar completamente los comandos del sistema operativo
Según PortSwigger, la prevención más sólida es no invocar comandos del sistema operativo desde el código de la capa de aplicación. En casi todos los casos, puede implementar la funcionalidad requerida utilizando APIs nativas de la plataforma más seguras. Si necesita enviar correo electrónico, use una biblioteca SMTP. Si necesita resolución DNS, use una biblioteca DNS. Elimine el shell como intermediario.

## Utilice APIs de comandos parametrizados
Cuando la ejecución de comandos del sistema operativo sea inevitable, utilice mecanismos estructurados que impongan la separación entre datos y comando. En Python, esto significa usar la forma de lista de subprocess.run():

Parameterized Command APIs
La forma basada en listas evita que el shell interprete metacaracteres en cualquier argumento.

## Validación de entrada mediante listas de permitidos
La hoja de referencia de OWASP recomienda la validación basada en listas de permitidos como segunda capa de defensa. Defina los caracteres permitidos y la longitud máxima de la cadena utilizando expresiones regulares estrictas. OWASP proporciona el ejemplo ^[a-z0-9]{3,10}$, excluyendo todos los metacaracteres y espacios en blanco.

PortSwigger advierte explícitamente: nunca intente sanear la entrada escapando metacaracteres de shell. Este enfoque es propenso a errores y vulnerable a evasión por atacantes experimentados. La lista de permitidos siempre es preferible.

## Aplique el principio de mínimo privilegio (NIST AC-6)
NIST SP 800-53 exige emplear el principio de mínimo privilegio. Para la defensa contra inyección de comandos:

Ejecute los procesos de aplicaciones web como cuentas de servicio dedicadas y sin privilegios
Restrinja los permisos de la cuenta de servicio solo a las rutas de archivos necesarias
Deniegue el acceso al shell (/bin/sh, /bin/bash) a las cuentas de servicio de aplicaciones web
Aplique perfiles seccomp en Linux para restringir las llamadas al sistema disponibles
Implemente sandboxing y contenedores
El aislamiento mediante contenedores con sistemas de archivos raíz de solo lectura, namespaces y cgroups de Linux, y perfiles de control de acceso obligatorio (AppArmor o SELinux) reducen el radio de impacto si ocurre una inyección. Estos controles se alinean con los principios de mínima funcionalidad de NIST CM-7.

## Controles específicos para PHP
Si trabaja en PHP y debe invocar comandos de shell, utilice escapeshellarg() en lugar de escapeshellcmd(), ya que limita la entrada a un solo parámetro y previene la inyección de argumentos.

Estos controles de codificación y arquitectura forman la base, pero las herramientas proporcionan la visibilidad necesaria para hacerlos cumplir a escala.

# Herramientas para la detección y prevención de la inyección de comandos del sistema operativo
Una defensa eficaz requiere herramientas que abarquen pruebas de seguridad de aplicaciones, protección en tiempo de ejecución y visibilidad en el endpoint. Una alerta conjunta de CISA y FBI dirigida a la inyección de comandos del sistema operativo recomienda específicamente funciones de biblioteca integradas que separen los comandos de sus argumentos, la parametrización de entradas y la validación de toda entrada proporcionada por el usuario.

## Herramientas de pruebas de seguridad de aplicaciones
Las herramientas SAST analizan el código fuente en busca de llamadas a APIs peligrosas que reciben entrada del usuario. Puede integrarlas en su pipeline CI/CD para detectar fallas de inyección antes del despliegue.
Las herramientas DAST como Burp Suite prueban aplicaciones en ejecución en busca de puntos de inyección explotables. Las capacidades OAST de Burp Suite son especialmente eficaces para encontrar inyección de comandos ciega que no produce salida visible.
Protección en tiempo de ejecución y red
Soluciones WAF que utilizan el OWASP ModSecurity Core Rule Set proporcionan filtrado a nivel de red de metacaracteres de shell y cargas útiles de inyección comunes. Actúan como una capa de defensa en profundidad pero no deben reemplazar la corrección de la causa raíz.
Las soluciones RASP instrumentan las aplicaciones en tiempo de ejecución y pueden bloquear intentos de inyección con contexto completo de la aplicación, sirviendo como control compensatorio para aplicaciones heredadas difíciles de remediar.
Visibilidad en endpoint y comportamiento
Las plataformas de seguridad de endpoint que monitorean la creación de procesos, relaciones padre-hijo y argumentos de línea de comandos son críticas para detectar actividad post-explotación. Cuando un proceso de servidor web genera un shell inesperado, el análisis de comportamiento a nivel de kernel se convierte en su última línea de defensa.