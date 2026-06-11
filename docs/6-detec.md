# Cómo detectar la inyección de comandos del sistema operativo
Encontrar la inyección de comandos del sistema operativo requiere un enfoque en capas que combine pruebas previas al despliegue con visibilidad en tiempo de ejecución.

## Pruebas de seguridad de aplicaciones estáticas (SAST)
Según OWASP Top 10, la revisión de código fuente es el mejor método para encontrar vulnerabilidades de inyección. Las herramientas SAST señalan llamadas a system(), exec(), popen(), shell_exec() y otras APIs peligrosas cuando reciben entrada controlada por el usuario. Los patrones clave a señalar incluyen la concatenación de cadenas que alimentan funciones de ejecución de comandos del sistema operativo y el uso de escapeshellcmd() en PHP en lugar del más seguro escapeshellarg().

Debe ejecutar SAST en su pipeline CI/CD para detectar fallas de inyección antes del despliegue. Su principal limitación es que no puede encontrar vulnerabilidades que solo se manifiestan en tiempo de ejecución.

## Pruebas de seguridad de aplicaciones dinámicas (DAST)
DAST valida lo que realmente es explotable probando la aplicación en ejecución. Web Security Academy documenta tres técnicas DAST:

Inyección directa de salida: Inyecte & echo uniquestring & y verifique si la cadena aparece en la respuesta.
Inyección ciega basada en tiempo: Inyecte & sleep 10 & y mida el retardo de la respuesta.
Inyección fuera de banda (OAST): Inyecte comandos de callback DNS y monitoree solicitudes externas a un servidor controlado. Esta es la técnica más confiable para inyección ciega.
Visibilidad de comportamiento a nivel de proceso
A nivel de host, NIST SP 800-53 (Monitoreo de Sistemas de Información) establece el marco para la identificación de anomalías de comportamiento. Su SOC debe buscar estos indicadores específicos:

Procesos de servidor web (apache, nginx, tomcat) que generan procesos de shell (bash, sh, cmd.exe, powershell)
Llamadas inesperadas a execve() o system() originadas en contextos de procesos de aplicaciones web
Conexiones de red salientes iniciadas por procesos de aplicación hacia IPs externas
Reglas de firewall de aplicaciones web (WAF)
El OWASP ModSecurity Core Rule Set señala metacaracteres de shell (;, |, &, backticks, $()) y comandos comunes del sistema operativo (whoami, cat /etc/passwd, nslookup) en entradas HTTP. Las reglas WAF pueden ser evadidas mediante codificación y variación de mayúsculas/minúsculas, por lo que deben considerarse solo una fuente de señal, no un control completo.

## Comparación de métodos
Método |	Momento |	Detecta inyección ciega	| Limitación clave
SAST	Previo al despliegue	N/A (estático)	No puede encontrar problemas solo en tiempo de ejecución
DAST	Pre/post-despliegue	Sí (vía OAST)	Puede omitir flujos complejos
Visibilidad de comportamiento	Producción	Sí	Requiere ajuste de línea base
WAF	Producción	Parcialmente	Se puede evadir, no soluciona la causa raíz
Encontrar vulnerabilidades por sí solo es insuficiente. La prevención requiere eliminar la causa raíz en su código y arquitectura.