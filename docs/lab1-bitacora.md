# Laboratorio 1 — Bitácora de auditoría de la cadena de suministro

- **Autor/a:** Bernardino Sánchez Lorca
- **Repositorio:** https://github.com/bernisl/reportaudit-lab
- **Sistema operativo y versión de Python usados:** Ubuntu 26.04.1 LTS (WSL2) · Python 3.14.4
- **Compañero revisor:** ninguno (trabajo individual). La regla de `main` exige PR, conversaciones resueltas y checks en verde, con 0 aprobaciones, porque GitHub no permite aprobar un PR propio.

> Completa cada sección en el momento en que la guía te lo pide, no al final.
> Una bitácora escrita "de memoria" al terminar no sirve como evidencia.

---

## Parte B — Auditoría manual (antes de usar ninguna herramienta)

Durante la revisión del código he encontrado varios puntos que pueden suponer un problema de seguridad. He seguido los datos desde donde entran en la aplicación hasta donde se utilizan, para comprobar si podían provocar algún comportamiento peligroso.

| # | Función | Línea | Qué sospechas | Dato de entrada (*source*) | Destino peligroso (*sink*) |
|---|---|---|---|---|---|
| 1 | `buscar_reportes_cliente` | 40-42 | Posible inyección SQL. El nombre del cliente se añade directamente a la consulta SQL, sin utilizar parámetros. | `request.args["cliente"]` (servicio.py:41) | `cursor.execute(query)` |
| 2 | `convertir_a_pdf` | 50-51 | Posible inyección de comandos. El nombre del archivo que recibe la aplicación se utiliza para construir un comando que después se ejecuta en el sistema. | `request.args["archivo"]` (servicio.py:53) | `os.system(comando)` |
| 3 | `cargar_configuracion` | 33 | Deserialización insegura. Se utiliza `yaml.load` con un Loader que permite construir objetos Python, lo que podría ser peligroso si el archivo de configuración contiene contenido malicioso. | Contenido del archivo `config.yaml` | `yaml.load(f, Loader=yaml.Loader)` |
| 4 | `hash_password_legacy` | 57 | Se utiliza MD5 para guardar las contraseñas. Es un algoritmo antiguo y demasiado rápido para este uso, además de que no se añade una sal. | Contraseña recibida | `hashlib.md5(...)` |
| 5 | Constantes del módulo y `notificar_cliente` | 21, 22 y 62 | Hay credenciales escritas directamente en el código (`NOTIFICATION_API_KEY` y `SMTP_PASSWORD`, valores [REDACTED]). Además, parte de una de las claves se muestra en los registros mediante un `print`. | Las propias credenciales incluidas en el código | Repositorio Git y registros de ejecución |

**Síntoma observado (C.2):** al probar la dirección `/reportes?cliente=o'brien_ltd`, el servicio devuelve un error 500. En la terminal aparece el error `sqlite3.OperationalError: near "brien_ltd": syntax error`.

Esto ocurre porque el apóstrofo del nombre del cliente altera la consulta SQL que se está construyendo. Es una señal de que los datos se están introduciendo directamente en la consulta, sin estar separados correctamente de las instrucciones SQL.

**Impacto en el negocio:**

1. Un atacante podría acceder a información de otros clientes o incluso modificar datos de la base de datos.
2. Se podrían ejecutar comandos no deseados en el servidor, llegando a comprometer el sistema.
3. Si alguien consigue modificar el archivo YAML, podría ejecutar código Python con los permisos del servicio.
4. Si se filtrase la base de datos, sería mucho más fácil obtener las contraseñas originales, ya que MD5 no es adecuado para almacenarlas.
5. Las personas que tengan acceso al repositorio podrían utilizar las credenciales para acceder a los servicios de la empresa. Además, los registros muestran parte de una clave.

---

## Matriz de detección (se completa a lo largo del laboratorio)

En esta parte he comparado los problemas encontrados manualmente con los resultados de las distintas herramientas de análisis. La idea es comprobar cuáles son capaces de detectar cada problema y cuáles pasan por alto algunos de ellos.

| Hallazgo | Manual (B) | SonarQube for IDE sin conexión (D) | SonarQube for IDE en Connected Mode (E) | SonarQube Cloud (F) | CodeQL (F) | Semgrep (G) | Trivy (K) |
|---|---|---|---|---|---|---|---|
| H1 Inyección SQL en `buscar_reportes_cliente` | ✓ | ✗ | ✓ S3649 | ✓ `pythonsecurity:S3649` | ✓ `py/sql-injection` | ✗ | n/a |
| H2 Inyección de comandos en `convertir_a_pdf` | ✓ | ✗ | ✓ S2076 | ✓ `pythonsecurity:S2076` | ✓ `py/command-line-injection` | ✗ | n/a |
| H3 Deserialización YAML insegura en `cargar_configuracion` | ✓ | ✗ | ✗ | ✗ | ✗ | ✓ `avoid-pyyaml-load` | n/a |
| H4 Hash MD5 en `hash_password_legacy` | ✓ | ✓ S4790 | ✓ S4790 | ✓ `python:S4790` | ✓ `py/weak-sensitive-data-hashing` | ✓ `insecure-hash-algorithm-md5`, `md5-used-as-password` | n/a |
| H5 Clave de API escrita en el código | ✓ | ✗ | ✗ | ✗ | ~ `py/clear-text-logging-sensitive-data` (línea 62) | ✗ | ✗ |
| H6 Contraseña SMTP escrita en el código | ✓ | ✓ S2068 | ✓ S2068 | ✓ `python:S2068`, `secrets:S7552` | ✗ | ✗ | ✗ |

**Otros resultados encontrados:** además de los problemas que había anotado manualmente, SonarCloud señala un posible problema relacionado con CSRF (`python:S4502`) en la línea 25 de `servicio.py`.

CodeQL también detecta el registro de información sensible en la línea 62. En este caso, detecta que se está imprimiendo información sensible, pero no identifica directamente la API Key escrita en el código.

**Conclusión de la matriz:** después de comparar los resultados, se puede ver que ninguna herramienta detecta todos los problemas. Por ejemplo, Semgrep encuentra el problema de YAML que no detectan los análisis de SonarQube ni CodeQL.

También hay problemas con las credenciales que pasan desapercibidos para varias herramientas. En el caso de las inyecciones SQL y de comandos, el análisis conectado de SonarQube y CodeQL consigue detectar el recorrido de los datos entre archivos.

Por tanto, considero que utilizar varias herramientas es importante, ya que cada una analiza el código de una forma diferente. Aun así, la revisión manual sigue siendo necesaria para encontrar problemas que los analizadores automáticos pueden pasar por alto.

---

## Parte J — SBOM: el iceberg medido

Después de generar el SBOM con Syft, he revisado los componentes que forman parte del proyecto. Los resultados muestran lo siguiente:

| Dato | Valor |
|---|---|
| Dependencias directas (`requirements.in`) | 2: Flask y PyYAML |
| Componentes Python en el SBOM | 9: blinker, click, colorama, flask, itsdangerous, jinja2, markupsafe, pyyaml, werkzeug |
| Otros componentes que aparezcan en el SBOM (si los hay) y de dónde salen | 4 GitHub Actions: `actions/checkout v6`, `sonarqube-scan-action v7`, `codeql-action/init v4` y `codeql-action/analyze v4` (salen de `.github/workflows/cadena-suministro.yml`) |
| Formato y versión de especificación del SBOM (`bomFormat`, `specVersion`) | CycloneDX 1.7 |

**Conclusión:** lo más llamativo es la diferencia entre las dependencias que se instalan directamente y todas las que realmente necesita el proyecto para funcionar.

Aunque solamente se han añadido dos dependencias en `requirements.in`, el SBOM muestra nueve componentes Python. Esto significa que hay siete dependencias transitivas que llegan a través de las principales.

Es importante tenerlas en cuenta porque también pueden contener vulnerabilidades, aunque no las hayamos añadido directamente nosotros.

---

## Parte J — Triage de vulnerabilidades de dependencias (Grype)

Una vez generado el SBOM y realizado el análisis con Grype, he revisado las vulnerabilidades que aparecen en las dependencias del proyecto. Para cada una hay que tener en cuenta el paquete afectado, su versión, la gravedad del problema y si realmente se puede aprovechar en ReportAudit.

| Paquete | Versión | ¿Directa o transitiva? (usa `# via`) | CVE / GHSA | Severidad | Corregida en | ¿Explotable en ReportAudit? ¿Por qué? | Decisión |
|---|---|---|---|---|---|---|---|
| werkzeug | 3.0.1 | Transitiva (`# via flask`) | CVE-2024-34069 (GHSA-2g68-c3qc-8985) | High | 3.0.3 | En principio, no en la configuración actual. La vulnerabilidad está relacionada con el depurador interactivo de Werkzeug, pero el servicio se inicia con `debug=False` y escucha únicamente en `127.0.0.1`. | Actualizar mediante el PR de Dependabot y documentar el motivo con un VEX |
| werkzeug | 3.0.1 | Transitiva (`# via flask`) | CVE-2024-49766, CVE-2024-49767, CVE-2025-66221, CVE-2026-21860, CVE-2026-27199, CVE-2026-102598 | Medium | Entre 3.0.6 y 3.1.9, según el aviso | Hay que revisar cada vulnerabilidad por separado. Algunas afectan a funciones como `safe_join` o al procesamiento multipart, que no se utilizan en ReportAudit. | Actualizar mediante el PR de Dependabot |
| jinja2 | 3.1.2 | Transitiva (`# via flask`) | CVE-2024-22195, CVE-2024-34064, CVE-2024-56201, CVE-2024-56326, CVE-2025-27516 | Medium | Entre 3.1.3 y 3.1.6, según la vulnerabilidad | No parece explotable, ya que ReportAudit no utiliza la generación de plantillas de Jinja2. Las respuestas se devuelven mediante `jsonify` (servicio.py:31 y 43). | Actualizar mediante el PR de Dependabot |
| flask | 3.0.0 | Directa (`# via -r requirements.in`) | CVE-2026-27205 | Low | 3.1.3 | No parece afectar al uso actual, ya que el problema está relacionado con la caché de datos de sesión y la aplicación no utiliza `session`. | Actualizar mediante el PR de Dependabot |

**Conclusión del triage:** después de revisar los avisos, considero que lo más adecuado es actualizar las dependencias que tienen versiones corregidas disponibles. Aunque algunas vulnerabilidades no parecen explotables con la configuración actual del proyecto, es preferible no mantener versiones antiguas innecesariamente.

También es importante dejar documentado por qué una vulnerabilidad no afecta a la aplicación, en lugar de descartar una alerta sin explicar el motivo.

**Comparación con Dependabot** (Parte I): sí coinciden. Dependabot abrió 13 alertas (7 de Werkzeug, 5 de Jinja2 y 1 de Flask), las mismas 13 que encontraron Grype y Trivy. La única diferencia es el identificador: Grype muestra los avisos de GitHub (GHSA-…), mientras que Dependabot y Trivy muestran el CVE. Dependabot, además, no se queda en la alerta: abrió el PR #20 con la corrección agrupada.

**Hallazgo extra en la Parte M:** al abrir el PR #21, el Quality Gate de SonarQube Cloud detectó `pythonsecurity:S6350` (inyección de argumentos) en la corrección propuesta por la guía, porque la lista blanca solo validaba `Path(nombre_archivo).name` y un valor como `--opcion/informe.html` o `../../tmp/informe.html` la pasaba. Lo corregí en un segundo commit validando el nombre completo con `fullmatch`; ahora esas dos peticiones devuelven 400.

**Revisión manual en SonarQube Cloud:** `python:S4502` (CSRF en `servicio.py:25`) lo marqué como *Accepted*, porque el servicio solo expone endpoints GET de lectura y no usa cookies ni sesiones.

**Documento VEX:** [`docs/evidencias/reportaudit.openvex.json`](evidencias/reportaudit.openvex.json)

Para esta parte he utilizado el formato OpenVEX con el objetivo de dejar documentada una vulnerabilidad que, aunque aparece en el análisis de dependencias, no parece afectar al funcionamiento actual de ReportAudit.

He elegido la vulnerabilidad `CVE-2024-34069`, relacionada con Werkzeug 3.0.1. La he marcado como `not_affected` porque el problema está relacionado con el depurador interactivo de Werkzeug y, en nuestro caso, el servicio se inicia con `debug=False`. Además, está configurado para escuchar únicamente en `127.0.0.1`, por lo que el depurador no se carga en la configuración utilizada.

- **Vulnerabilidad:** CVE-2024-34069.
- **Paquete afectado:** Werkzeug 3.0.1 (`pkg:pypi/werkzeug@3.0.1`).
- **Estado:** `not_affected`.
- **Justificación:** `vulnerable_code_not_in_execute_path`.
- **Motivo:** la funcionalidad vulnerable no se utiliza en la ejecución actual de la aplicación.

Para comprobar que el documento está correctamente formado he utilizado `python -m json.tool docs/evidencias/reportaudit.openvex.json > /dev/null && echo "JSON válido"`. De esta forma se comprueba que el archivo tiene una estructura JSON correcta y que puede ser leído por otras herramientas.

Aunque esta vulnerabilidad no parece explotable en la configuración actual, también se mantiene la decisión de actualizar Werkzeug mediante Dependabot para evitar conservar una versión vulnerable.

---

## Parte L y M — Antes y después

| Medida | Antes | Después |
|---|---|---|
| Hallazgos de Semgrep en `app/` | 3 | 0 |
| Alertas abiertas de CodeQL (Security → Code scanning) | 4 | 0 (las 4 cerradas como *Fixed*) |
| Vulnerabilidades en SonarQube Cloud (rama main) | 6 | 0 (S4502 revisado y aceptado) |
| Security Hotspots por revisar en SonarQube Cloud | 0 (en este proyecto SonarQube Cloud los muestra como issues) | 0 |
| Vulnerabilidades de Grype sobre el SBOM | 13 | 0 |
| Alertas abiertas de Dependabot | 13 | 0 |

Evidencias: `grype-antes.txt` / `grype-despues.txt`, `trivy-antes.txt` / `trivy-despues.txt`, `sbom.cyclonedx.json` / `sbom-despues.cyclonedx.json` en `docs/evidencias/`.

---

## Preguntas de comprobación (Sección 7 de la guía)

1. **¿Qué vive en Windows, en Ubuntu y en GitHub?** En Windows tengo VS Code, el navegador y el Word donde guardo las capturas. En Ubuntu tengo el proyecto y las herramientas que he utilizado para trabajar y analizar el código. En GitHub está el repositorio, los PRs, los Issues y las acciones automáticas. Trabajo desde Ubuntu porque las herramientas funcionan en Linux y así es más parecido al entorno que utiliza GitHub Actions.

2. **Dependencia directa y transitiva.** Una dependencia directa es la que instalamos nosotros, mientras que una transitiva viene incluida porque otra dependencia la necesita. Por ejemplo, Flask es directa y Werkzeug es transitiva. Lo curioso es que la vulnerabilidad más importante estaba precisamente en Werkzeug, que no había instalado directamente.

3. **Source y sink.** El source es el lugar por donde entra un dato y el sink es donde se utiliza. Por ejemplo, el nombre del cliente entra desde la URL y acaba utilizándose en una consulta SQL. El problema era que se utilizaba directamente, sin controlar cómo se introducía ese dato.

4. **El caso `o'brien_ltd`.** El problema era que la consulta SQL se construía directamente con el nombre del cliente. Al llevar un apóstrofo, la consulta daba error porque interpretaba mal el texto. Esto demuestra que podía existir una inyección SQL. Después de corregirlo mediante consultas parametrizadas, el reporte ya funciona correctamente.

5. **Qué aporta el hook de Semgrep.** Permite revisar el código antes de hacer un commit, directamente desde mi ordenador. Además, fue la única herramienta que detectó el problema del YAML. Su principal inconveniente es que se puede saltar o que otro usuario no lo tenga instalado, por eso también es importante tener controles en GitHub.

6. **¿Es un error que no detecten lo mismo?** No, es normal porque cada herramienta funciona de una manera diferente. Por ejemplo, Semgrep detectó el YAML inseguro, mientras que otras encontraron las inyecciones SQL y de comandos. Esto demuestra que no es suficiente con utilizar una sola herramienta.

7. **Por qué un PR no cierra las alertas del otro.** Porque cada uno soluciona problemas diferentes. El PR de CodeQL corrige problemas del propio código, mientras que el de Dependabot actualiza las dependencias. Por eso, aunque se cierre uno, las alertas del otro pueden seguir apareciendo.

8. **Borrar un secreto frente a corregir el problema.** Si simplemente borramos una contraseña del código, sigue estando guardada en el historial de Git. Lo correcto es cambiar esa contraseña para que la antigua deje de funcionar y utilizar variables de entorno para no volver a escribirla directamente en el código.

9. **Qué resuelve un VEX.** Sirve para dejar explicado por qué una vulnerabilidad no afecta a nuestro proyecto. Así queda constancia de la decisión y de los motivos. En mi caso, he utilizado CVE-2024-34069 de Werkzeug, porque afecta al depurador y nuestro servicio se ejecuta con `debug=False`. Aun así, también se ha actualizado la dependencia.

10. **Qué comprueba el instalador.** Comprueba que los archivos descargados coinciden con sus sumas SHA-256 antes de instalarlos. Esto permite detectar si un archivo se ha modificado durante la descarga. Sin embargo, no garantiza que el archivo original sea seguro, como ocurrió con el problema de Trivy en 2026.

11. **¿Por qué el código actual está limpio para Gitleaks y su historial no? ¿Qué medida cierra realmente el riesgo?**

`gitleaks dir app` revisa los archivos actuales y no encuentra credenciales porque ahora se usan variables de entorno. Sin embargo, `gitleaks git .` revisa también los commits antiguos y encuentra las claves que se subieron al principio. Borrarlas no las elimina del historial. La solución real es cambiarlas para que las antiguas dejen de funcionar. La regla propia y `.gitleaksignore` ayudan a evitar que vuelva a pasar.

12. **¿Por qué no se exigió pip-audit desde la Parte G? Explica el ratchet con tu repositorio.**

Porque al principio había 13 vulnerabilidades y, si `pip-audit` hubiera sido obligatorio, ningún PR habría podido fusionarse. La idea del ratchet es ir añadiendo controles poco a poco, cuando el proyecto ya está preparado para cumplirlos.

En mi repositorio se hizo así:
- Parte G.2: PR obligatorio y conversaciones resueltas.
- Parte G.6: los dos checks de SAST.
- Parte P.4: pip-audit y Gitleaks, cuando las alertas de Dependabot ya estaban a cero.

Desde entonces no se ha quitado ninguna regla.

13. **¿Qué diferencia hay entre una alerta de Dependabot y el check obligatorio SCA - pip-audit?**

Dependabot avisa de las vulnerabilidades y propone actualizaciones, pero no bloquea los PR. En cambio, `pip-audit` es obligatorio y no permite fusionar un PR si detecta dependencias vulnerables. Se vio en el PR #27, donde al volver a Werkzeug 3.0.1 el check falló y bloqueó la fusión.

14. **¿Qué demuestra gh attestation verify sobre reportaudit-1.0.0.tar.gz y qué no? ¿Por qué no basta con SHA256SUMS?**

Demuestra que el archivo se generó mediante el workflow de publicación de mi repositorio y que corresponde a la etiqueta `v1.0.0`. También permite comprobar que no se ha modificado después. Pero no demuestra que el código sea seguro.

SHA256SUMS por sí solo no es suficiente, porque alguien podría cambiar tanto el archivo como su suma. La atestación permite comprobar también quién lo generó y cómo. En la prueba con el archivo alterado, la verificación falló porque no tenía una atestación válida.

15. **¿Por qué un investigador debe usar el canal privado y no un Issue? ¿Qué papel cumple SECURITY.md?**

Porque si se publica un fallo en un Issue, cualquiera puede verlo y aprovecharlo antes de que se solucione. El canal privado permite comunicarlo al responsable sin hacerlo público.

`SECURITY.md` explica cómo informar de vulnerabilidades, los plazos de respuesta, el período de divulgación y las versiones que tienen soporte. También incluye la protección legal para quienes informan de fallos de buena fe.

16. **Scorecard da un 0 en Maintained a ReportAudit. ¿Es un problema de seguridad? ¿Qué te enseña sobre leer métricas?**

No necesariamente. En este caso, el 0 aparece porque el repositorio tiene menos de 90 días, no porque esté abandonado. También sale un 0 en Code-Review porque he trabajado solo.

Esto demuestra que no hay que quedarse únicamente con la nota global. Hay que mirar por qué falla cada apartado y tener en cuenta el contexto antes de sacar conclusiones. Las puntuaciones también sirven para saber qué aspectos se pueden mejorar.

17. **Compara tu expediente con tu respuesta B5 de la Práctica 2.**

En la B5 de la Práctica 2 relacioné seis requisitos del Anexo I con prácticas y herramientas, pero eran evidencias imaginadas. En este laboratorio la mayoría existen de verdad y se pueden comprobar:

- **I.2.a (sin vulnerabilidades explotables):** propuse SAST, SCA y VEX con CodeQL/SonarQube y Trivy. Ahora existen los checks SAST y SCA en verde, `grype-despues.txt`, `trivy-despues.txt` y el VEX de CVE-2024-34069 (fila 1 del expediente).
- **I.2.b (configuración segura por defecto):** propuse secretos externos y menor privilegio. Ahora existen el PR #21 (`yaml.safe_load`, credenciales en variables de entorno) y los permisos mínimos de los workflows (fila 2). Las pruebas con pytest y KICS que imaginé no existen.
- **II.1 (SBOM):** propuse un SBOM CycloneDX por versión con Syft. Ahora existe y además está firmado en la Release v1.0.0, algo que no había previsto (fila 4).
- **II.2 (corregir sin demora):** propuse Dependabot, CI e Issue + PR. Ahora existen el PR #20 de Dependabot y la puerta obligatoria pip-audit (fila 5); no hay tests de regresión.
- **II.5–6 (divulgación coordinada y contacto):** propuse SECURITY.md y un tracker. Ahora existen SECURITY.md, el canal privado y el borrador GHSA-4jjh-4g4p-x7ff del simulacro (filas 7–9).
- **I.2.j (superficie de ataque):** propuse Threat Dragon y Semgrep. Semgrep existe como hook, pero no hay modelo de amenazas ni mapa de endpoints.

Siguen sin existir la evaluación de riesgos documentada, la documentación técnica del Anexo VII, la declaración UE de conformidad y el marcado CE.

## Backlog del laboratorio (Issues)

| Issue | Título | PR o evidencia de cierre |
|---|---|---|
| #1 | Adopt an international pull request template | PR #14 |
| #2 | Run SAST (SonarQube Cloud and CodeQL) on every pull request | PR #15 |
| #3 | Block insecure commits with a Semgrep pre-commit hook | PR #16 |
| #4 | Enable Dependabot alerts and security updates | PR #17 + cierre manual (I.3) |
| #5 | Remediate the findings of the security audit | PR #21 |
| #6 | Upgrade the vulnerable dependencies | PR #20 (Dependabot) |
| #7 | Publish the audit log and the before/after evidence | PR #22 |
| #8 | Detect ReportAudit credentials in the whole Git history | PR #23 |
| #9 | Make SCA and secret scanning required checks on main | PR #24, PR #26, prueba PR #27 (sin fusionar) + cierre manual |
| #10 | Publish a security policy and a private vulnerability reporting channel | PR #28 + borrador GHSA-4jjh-4g4p-x7ff + cierre manual |
| #11 | Release v1.0.0 with an SBOM and signed provenance | PR #29 + release v1.0.0 + cierre manual |
| #12 | Measure supply-chain maturity with OpenSSF Scorecard | PR #30 |
| #13 | Build the CRA evidence index | PR de la Parte T |
---

## Bloque final — Publicar y demostrar (Partes O–T)

### O. Secretos en el historial (Gitleaks)

| Escaneo | Comando | N.º de hallazgos | Commit(s) donde aparecen |
|---|---|---|---|
| Código actual, reglas por defecto | `gitleaks dir app` | 0 | — |
| Historial, reglas por defecto | `gitleaks git .` | 1 (`generic-api-key`, solo NOTIFICATION_API_KEY, línea 21) | `243a9a5` (importación) |
| Historial, con regla propia | `gitleaks git . -c .gitleaks.toml` | 2 (`reportaudit-hardcoded-credential`, líneas 21 y 22) | `243a9a5` (importación) |
| Historial, tras .gitleaksignore | `gitleaks git . -c .gitleaks.toml` | 0 | — |

¿Por qué el código actual está limpio y el historial no? ¿Qué medida de la Parte M cierra el riesgo
y cuál no lo cierra?

`gitleaks dir app` revisa los archivos actuales y no encuentra credenciales porque ahora se usan variables de entorno. Sin embargo, `gitleaks git .` revisa también los commits antiguos y encuentra las claves que se subieron al principio. Borrarlas no las elimina del historial. La solución real es cambiarlas para que las antiguas dejen de funcionar. La regla propia y `.gitleaksignore` ayudan a evitar que vuelva a pasar.

### P. Puertas obligatorias en main

| Check | ¿Exigido en main? | Resultado en el PR de prueba (test/puerta-sca) |
|---|---|---|
| SAST - SonarQube Cloud | Sí | ✓ Verde |
| SAST - CodeQL | Sí | ✓ Verde |
| SCA - pip-audit | Sí | ✗ **Rojo**: werkzeug 3.0.1 con PYSEC-2026-2043 (corregida en 3.0.3) y otros avisos. PR #27 bloqueado y cerrado sin fusionar |
| Secretos - Gitleaks | Sí | ✓ Verde |

Nota: en el primer intento (PR #25) pip-audit falló por un conflicto de instalación y no por la vulnerabilidad, porque `gh-action-pip-audit@v1.1.0` no tiene la entrada `disable-pip` que propone la guía y la ignoraba. Lo corregí en el PR #26 pasando `--disable-pip` por `internal-be-careful-extra-flags` y repetí la prueba en el PR #27.

### Q. Divulgación coordinada (simulacro)

- Informe recibido de (usuario de GitHub): ninguno. Trabajo individual sin compañero, así que el borrador lo abrí yo mismo como responsable del producto desde Security → Advisories, sin pasar por el formulario «Report a vulnerability».
- Identificador del borrador de aviso (GHSA-…): GHSA-4jjh-4g4p-x7ff (estado *draft*, no publicado y sin CVE solicitado)
- Severidad y vector CVSS: Critical 9.1 — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`
- CWE: CWE-89 (SQL Injection)
- Versiones afectadas / versión corregida: `reportaudit` (pip) `< 1.0.0` / `1.0.0`

### R. Versión 1.0.0 verificable

| Comprobación | Comando | Resultado |
|---|---|---|
| Huellas SHA-256 | `sha256sum -c SHA256SUMS` | OK para `reportaudit-1.0.0.tar.gz` y `reportaudit-sbom.cdx.json` |
| Procedencia (SLSA) | `gh attestation verify reportaudit-1.0.0.tar.gz --repo bernisl/reportaudit-lab` | ✓ Verification succeeded (predicate `https://slsa.dev/provenance/v1`, workflow `.github/workflows/publicar-version.yml@refs/tags/v1.0.0`) |
| SBOM atestado | `gh attestation verify … --predicate-type https://cyclonedx.org/bom` | ✓ Verification succeeded (mismo repositorio, workflow y etiqueta) |
| Archivo alterado | `gh attestation verify alterado.tar.gz --repo bernisl/reportaudit-lab` | ✗ Falla: huella `11dd28ec…` distinta de la original `a9721970…`, y GitHub devuelve HTTP 404, porque no existe ninguna atestación para ese archivo |

Release: https://github.com/bernisl/reportaudit-lab/releases/tag/v1.0.0. Nota: el `gh` 2.46.0 de Ubuntu no tiene el comando `attestation` (llegó en la 2.49), así que descargué gh 2.103.3 en `tools/`, verificando antes su SHA-256 igual que con Gitleaks.

### S. Madurez (OpenSSF Scorecard)

| Check | Puntuación (0–10) | Qué la explica |
|---|---|---|
| Puntuación global | 6.2 | Resultado publicado el 2026-11-29 (https://scorecard.dev/viewer/?uri=github.com/bernisl/reportaudit-lab) |
| Code-Review | 0 | «Found 0/13 approved changesets»: trabajo individual, así que ningún PR tiene la aprobación de otra persona (la regla de `main` exige 0 aprobaciones) |
| Maintained | 0 | «project was created within the last 90 days»: el repositorio es nuevo; no indica un problema de seguridad |
| Pinned-Dependencies | 0 | «dependency not pinned by hash»: las acciones usan etiquetas (`@v6`) y no hashes de commit (reto opcional S.3, no realizado) |
| License | 0 | No hay archivo LICENSE en el repositorio |
| Branch-Protection | ? (-1) | Sin datos: con reglas clásicas, Scorecard necesita un token de administrador que no se ha creado; la protección sí existe (PR obligatorio y 4 checks) |

Bien puntuados: Security-Policy 10, Token-Permissions 10, Dependency-Update-Tool 10, Vulnerabilities 10, Dangerous-Workflow 10, Binary-Artifacts 10, SAST 9, CI-Tests 9 y Signed-Releases 8 (reconoce los `.sigstore.json` de la v1.0.0).

### T. Expediente de evidencias

Ver `docs/cra/expediente-evidencias.md`.

Compara el expediente con tu respuesta B5 de la Práctica 2: ¿qué evidencia imaginaste que ahora
existe de verdad, y cuál sigue sin existir?

En la B5 de la Práctica 2 relacioné seis requisitos del Anexo I con prácticas y herramientas, pero eran evidencias imaginadas. En este laboratorio la mayoría existen de verdad y se pueden comprobar:

- **I.2.a (sin vulnerabilidades explotables):** propuse SAST, SCA y VEX con CodeQL/SonarQube y Trivy. Ahora existen los checks SAST y SCA en verde, `grype-despues.txt`, `trivy-despues.txt` y el VEX de CVE-2024-34069 (fila 1 del expediente).
- **I.2.b (configuración segura por defecto):** propuse secretos externos y menor privilegio. Ahora existen el PR #21 (`yaml.safe_load`, credenciales en variables de entorno) y los permisos mínimos de los workflows (fila 2). Las pruebas con pytest y KICS que imaginé no existen.
- **II.1 (SBOM):** propuse un SBOM CycloneDX por versión con Syft. Ahora existe y además está firmado en la Release v1.0.0, algo que no había previsto (fila 4).
- **II.2 (corregir sin demora):** propuse Dependabot, CI e Issue + PR. Ahora existen el PR #20 de Dependabot y la puerta obligatoria pip-audit (fila 5); no hay tests de regresión.
- **II.5–6 (divulgación coordinada y contacto):** propuse SECURITY.md y un tracker. Ahora existen SECURITY.md, el canal privado y el borrador GHSA-4jjh-4g4p-x7ff del simulacro (filas 7–9).
- **I.2.j (superficie de ataque):** propuse Threat Dragon y Semgrep. Semgrep existe como hook, pero no hay modelo de amenazas ni mapa de endpoints.

Siguen sin existir la evaluación de riesgos documentada, la documentación técnica del Anexo VII, la declaración UE de conformidad y el marcado CE.
