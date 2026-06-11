# Causas de la inyección de comandos del sistema operativo
La inyección de comandos del sistema operativo se origina en prácticas de codificación que permiten que la entrada del usuario llegue a un shell del sistema sin controles adecuados. Cinco causas raíz explican la mayoría de las vulnerabilidades.

## Validación insuficiente de la entrada
Esta es la causa más directa. Según la guía de OWASP, los ataques de inyección de comandos son posibles cuando una aplicación pasa datos no seguros proporcionados por el usuario, como formularios, cookies y encabezados HTTP, a un shell del sistema sin saneamiento. Cuando se confía en que los usuarios proporcionarán valores esperados, puede omitirse la validación por completo.

## Uso de ejecución de shell en lugar de APIs nativas del lenguaje
Llamar a system(), exec(), shell_exec() u os.system() invoca el shell del sistema operativo como intermediario. Cada invocación de shell crea una superficie de inyección. La hoja de referencia de OWASP(https://cwe.mitre.org/data/definitions/184.html) identifica APIs peligrosas en los principales lenguajes:

Lenguaje	|   APIs peligrosas
    Java	Runtime.exec()
    C / C++	system(), exec(), ShellExecute()
    Python	exec(), eval(), os.system(), os.popen(), subprocess.Popen(), subprocess.call()
    PHP	system(), shell_exec(), exec(), proc_open(), eval(), passthru()
    Node.js	child_process.exec(), execSync(), spawn()
## Dependencia de filtrado por lista de denegación
Puede intentar bloquear caracteres peligrosos específicos en lugar de definir lo que está permitido. Este enfoque, clasificado como CWE-184 (Lista de denegación incompleta), falla de forma consistente. OWASP documenta explícitamente que escapeshellcmd() de PHP previene la ejecución de comandos adicionales pero aún permite la inyección de argumentos. Los atacantes pueden inyectar flags como --output-document= para lograr escritura de archivos sin usar separadores de comandos.

## Manipulación de variables de entorno
Cuando las aplicaciones no especifican rutas absolutas para los ejecutables y no limpian las variables de entorno, los atacantes pueden redirigir $PATH para apuntar a binarios maliciosos. Si la aplicación se ejecuta con privilegios setuid root, el binario del atacante se ejecuta con acceso root.

## Violación del principio de mínimo privilegio
Las aplicaciones que se ejecutan con privilegios elevados amplifican cada falla de inyección. Una inyección de comandos contra una aplicación que se ejecuta como www-data limita al atacante a los permisos de ese usuario. La misma inyección contra un proceso a nivel root otorga control total del sistema. Cuando cualquiera de estas causas no se aborda, el impacto resultante se extiende mucho más allá de la aplicación vulnerable en sí.