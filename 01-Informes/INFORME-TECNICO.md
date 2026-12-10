# Informe técnico — LAB-027 VulnNet: Active

## Alcance y estado

**Plataforma:** TryHackMe  
**Sala:** VulnNet: Active  
**IP final indicada:** 10.67.147.147  
**IPs anteriores usadas en la misma sesión:** 10.66.187.4 y 10.66.130.10  
**Sistema:** Windows / entorno Active Directory  
**Estado:** completada según confirmación del alumno. La salida final de system.txt no quedó guardada en la conversación.

El trabajo se limitó a la instancia temporal asignada por TryHackMe. Las direcciones cambiaron durante la sesión, así que cada hallazgo de red se asocia abajo con la IP a la que se observó. Se omiten la contraseña de la cuenta y los valores de las flags.

## Resumen ejecutivo

El primer reconocimiento de 10.66.187.4 encontró servicios Windows y un Redis 2.8.2402 en el puerto 6379. La sesión Redis respondió PONG sin autenticación en las pruebas realizadas. Una expresión EVAL sencilla confirmó que Lua se ejecutaba. La función dofile abrió user.txt y trató su contenido como código Lua; el error de análisis reveló el texto hexadecimal que formaba la flag de usuario. La consulta de system.txt, en cambio, devolvió Permission denied. El sandbox estricto también impidió usar io.popen.

La segunda etapa aprovechó SMB. El acceso anónimo no pudo abrir Enterprise-Share, pero una cuenta válida sí permitió listar y cargar archivos. En el recurso estaba PurgeIrrelevantData_1826.ps1, cuyo contenido observado era un comando de limpieza para C:\Users\Public\Documents\. Se subió GodPotato-NET4.exe y se reemplazó el PS1 con una versión que intentaba leer system.txt desde el escritorio de Administrator y guardar el resultado en el recurso compartido.

La primera descarga de system.txt devolvió NT_STATUS_OBJECT_NAME_NOT_FOUND. Esa salida solo indica que el archivo no estaba disponible en el recurso en ese instante. El alumno confirmó después que completó la sala, pero el registro compartido no contiene la salida final que permita verificar aquí el contenido o la flag de system.txt. Por eso el cierre se atribuye expresamente a su confirmación.

## Información técnica

| Elemento | Resultado observado |
|---|---|
| IP de reconocimiento | 10.66.187.4 |
| Redis verificado después | 10.66.130.10 — PING devolvió PONG |
| IP final de SMB | 10.67.147.147 — Enterprise-Share respondió |
| Puertos dirigidos | 53, 135, 139, 445, 464, 6379 y 9389 en un objetivo anterior de la sesión |
| Servicio de interés | Redis 2.8.2402 / TCP 6379 |
| Recurso SMB | Enterprise-Share |
| Cuenta SMB | enterprise-security; contraseña omitida |
| Script observado | PurgeIrrelevantData_1826.ps1 |
| Herramienta de escalada preparada | GodPotato-NET4.exe |
| Validación final | Finalización informada por el alumno; salida de system.txt no transcrita |

## Reconocimiento de red

El escaneo de los 100 puertos comunes contra 10.66.187.4 tardó 27.42 segundos. Encontró 53/tcp, 135/tcp, 139/tcp y 445/tcp abiertos; 96 puertos aparecieron filtrados. Un escaneo dirigido de siete puertos tardó 18.19 segundos e identificó además 464/tcp, 6379/tcp y 9389/tcp. Redis se identificó como versión 2.8.2402.

El escaneo de todos los puertos contra una IP anterior tardó 132.21 segundos. El registro compartido contiene la duración, pero no una tabla de resultados, así que no se usa como prueba de que no hubiera otros puertos. Tras cambiar la IP a 10.67.147.147 se comprobó SMB y se accedió a Enterprise-Share, pero no se compartió un escaneo Nmap nuevo contra esa última dirección.

## Cadena observada

1. **Redis disponible.** PING devolvió PONG. INFO keyspace y SCAN no mostraron claves útiles en las salidas compartidas.
2. **Prueba de Lua.** EVAL con return 1+1 devolvió el entero 2, confirmando que el servidor aceptaba la ejecución de expresiones Lua.
3. **Lectura de user.txt.** dofile abrió el archivo e intentó analizarlo como código Lua. El error malformed number incluyó el valor hexadecimal que componía la flag. No se publica el valor.
4. **Límite de acceso a system.txt.** La misma técnica contra el archivo de Administrator devolvió Permission denied. El intento de io.popen falló porque el sandbox no exponía la variable global io.
5. **SMB con credencial válida.** La sesión anónima recibió NT_STATUS_ACCESS_DENIED al abrir Enterprise-Share. Con enterprise-security se listó el recurso y el PS1 de limpieza.
6. **Escritura en el recurso.** Se descargó el PS1, se subió GodPotato-NET4.exe y luego se cargó un PS1 preparado para ejecutar GodPotato y redirigir system.txt a C:\Enterprise-Share\system.txt.
7. **Cierre reportado.** La primera lectura remota del archivo de salida falló porque todavía no existía. El alumno confirmó después que la sala estaba completada; no quedó guardada la salida final.

## Evidencia técnica conservada

### Redis

~~~text
PING
PONG

EVAL return 1+1
(integer) 2
~~~

Al ejecutar dofile sobre user.txt, Redis devolvió un error de análisis Lua que contenía el valor hexadecimal del archivo. Al ejecutar dofile sobre system.txt, devolvió Permission denied. Esto diferencia la lectura alcanzable de la cuenta de servicio Redis de la lectura del archivo de Administrator.

### SMB y script

La conexión anónima a Enterprise-Share fue rechazada. Con la cuenta válida se listó PurgeIrrelevantData_1826.ps1, de 69 bytes. Su contenido observado fue:

~~~powershell
rm -Force C:\Users\Public\Documents\* -ErrorAction SilentlyContinue
~~~

La carga de GodPotato y del PS1 modificado fue confirmada por smbclient. El contenido configurado para el script buscaba leer C:\Users\Administrator\Desktop\system.txt y guardar la salida en el recurso.

## Pruebas que no funcionaron y qué enseñaron

- **CONFIG SET dir hacia la ruta UNC:** Redis devolvió Changing directory: No such file or directory. La ruta introducida no fue aceptada como directorio válido por el proceso remoto; la causa concreta no se aisló.
- **Lectura directa de system.txt desde Redis:** Permission denied indicó que el contexto del servicio no podía leer el archivo de Administrator.
- **io.popen en Lua:** el error de variable global inexistente confirmó que el sandbox restringía la interfaz de sistema.
- **Responder:** el programa no pudo enlazar TCP/53. La salida compartida no contiene una captura de hash, así que Responder no se presenta como fuente de la credencial.
- **Primera descarga de system.txt:** NT_STATUS_OBJECT_NAME_NOT_FOUND significa que el archivo no existía todavía en el recurso en ese momento; no confirma ni descarta por sí solo la ejecución posterior.

## Impacto

La combinación de una cuenta válida con permiso de escritura en Enterprise-Share y un script PowerShell asociado al flujo de limpieza permitió preparar una ruta de ejecución con privilegios superiores. En un entorno real, un script privilegiado que pueda modificarse desde un recurso compartido crea una frontera de confianza insegura. Redis expuesto también amplió la superficie y permitió leer archivos accesibles al contexto del servicio.

## Recomendaciones

1. Restringir Redis a las interfaces y redes que realmente lo necesiten, habilitar autenticación y actualizar la versión.
2. Aplicar ACL mínimas a los recursos SMB y retirar escritura a usuarios que no administren los scripts.
3. Guardar tareas y scripts privilegiados en directorios locales con permisos de modificación limitados.
4. Firmar scripts PowerShell o verificar su integridad antes de ejecutarlos.
5. Revisar la concesión de SeImpersonatePrivilege y otros privilegios de suplantación en cuentas de servicio.
6. Auditar quién modifica archivos en recursos compartidos y quién ejecuta esos archivos después.
7. Separar permisos de lectura, escritura y ejecución en los recursos que usan tareas automatizadas.

## Evidencia y límites

La sala se marca como completada según la confirmación del alumno. El historial aquí disponible conserva los comandos de preparación y los errores intermedios, pero no la última descarga satisfactoria de system.txt ni su contenido. No se inventa una salida de whoami /all ni un valor de flag que no esté en el registro. No hay constancia compartida de limpieza de los archivos subidos al terminar.

---

**FANTASMA — Pentesting & Red Team**  
LAB-027 | VulnNet: Active | TryHackMe
