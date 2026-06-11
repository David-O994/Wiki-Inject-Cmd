# Impacto y riesgo de la inyección de comandos del sistema operativo
La inyección de comandos del sistema operativo obtiene puntuaciones consistentemente altas en los sistemas de clasificación de vulnerabilidades. El OWASP Top 10:2021(https://owasp.org/Top10/2021/A03_2021-Injection/index.html) identifica la inyección como una categoría de riesgo importante y persistente. El impacto funcional es directo: un atacante obtiene la capacidad de ejecutar comandos arbitrarios en su servidor con los mismos privilegios que el proceso de la aplicación comprometida.

## Gravedad por categoría de impacto
Impacto	 | Evidencia
Ejecución remota de código	CVE-2024-3400(https://nvd.nist.gov/vuln/detail/CVE-2024-3400)
Compromiso completo del sistema	Informe SANS: "compromiso completo del sistema, exfiltración de datos o infiltración de red"(https://www.sans.org/newsletters/newsbites/xxvii-8)
Movimiento lateral	Aviso de CISA: inyección de comandos del sistema operativo combinada con recorrido de rutas que permite una intrusión en varias etapas(https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-022a)
Reclutamiento de botnets	Variante de Mirai(https://www.securityweek.com/mirai-variant-iz1h9-adds-13-exploits-to-arsenal/)
Entrega de ransomware	Aviso de CISA(https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-165a)