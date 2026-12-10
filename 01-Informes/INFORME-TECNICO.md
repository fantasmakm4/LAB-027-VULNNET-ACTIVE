# Protocolo Fantasma — LAB-027: VulnNet: Active

**Plataforma:** TryHackMe  
**Dificultad:** Media  
**Sistema:** Windows / entorno de dominio  
**IP final indicada:** `10.67.147.147`  
**Fecha de cierre:** 10 de diciembre de 2026  
**Estado:** Completada, según confirmación del alumno. Los valores de las flags no se incluyen en esta copia.

## Objetivo

Obtener las flags `user.txt` y `system.txt` en el laboratorio autorizado de TryHackMe.

## Resumen de la ruta

La enumeración mostró una instancia Windows con SMB y Redis accesibles. Redis permitió leer `user.txt` a través de una ejecución Lua de `dofile`; el contenido produjo un error de análisis que reveló el valor de la flag. Después, las credenciales de `enterprise-security` permitieron escribir en `Enterprise-Share`. Allí se encontró un script PowerShell de limpieza que podía modificarse. Se subió GodPotato y se ajustó el script para intentar leer `system.txt` con el contexto SYSTEM. El alumno confirmó luego la finalización de la máquina.

## Reconocimiento

En las enumeraciones de la misma sala se reportaron estos servicios TCP:

| Puerto | Servicio identificado | Lectura práctica |
|---:|---|---|
| 53 | Simple DNS Plus | DNS del entorno Windows |
| 135 | MSRPC | RPC de Windows |
| 139 | NetBIOS-SSN | SMB/NetBIOS heredado |
| 445 | SMB | Compartición de archivos |
| 464 | kpasswd5 | Cambio de contraseña Kerberos |
| 6379 | Redis 2.8.2402 | Servicio anómalo y útil para la ruta inicial |
| 9389 | .NET Message Framing / ADWS | Servicio asociado a Active Directory |

La IP cambió durante la sesión. Las enumeraciones iniciales se hicieron contra IP anteriores; `10.67.147.147` fue la IP final compartida por el alumno y usada para acceder a `Enterprise-Share`.

## Explotación y escalada

1. **Redis:** `PING` devolvió `PONG`, confirmando que el servicio respondía.
2. **Lectura de la flag de usuario:** `EVAL` con `dofile` intentó interpretar `user.txt` como Lua. El error `malformed number near ...` mostró el valor hexadecimal que formaba la flag.
3. **SMB:** el acceso anónimo no permitió abrir `Enterprise-Share`. Con el usuario de laboratorio `enterprise-security` se listó el archivo `PurgeIrrelevantData_1826.ps1` y se verificó que el recurso aceptaba cargas.
4. **Tarea PowerShell:** el script existente eliminaba archivos de `C:\Users\Public\Documents\`. Se reemplazó con una versión que invocaba GodPotato y redirigía la lectura de `C:\Users\Administrator\Desktop\system.txt` a `C:\Enterprise-Share\system.txt`.
5. **SYSTEM:** el usuario confirmó después que completó la máquina. En el registro de esta conversación no aparece el último contenido de `system.txt`, por lo que la bandera no se transcribe.

## Hallazgos principales

- Redis 2.8.2402 estaba accesible sin autenticación para las consultas que se probaron.
- `Enterprise-Share` permitía escribir con una cuenta válida.
- El script de limpieza en la carpeta compartida era modificable.
- GodPotato fue utilizado para la etapa final de elevación a SYSTEM.

## Aprendizajes

- `PING` prueba conectividad y respuesta, pero no enumera claves; para eso se consultó `INFO keyspace` y `--scan`.
- `dofile` evalúa el archivo como código Lua. Un error de sintaxis puede revelar parte de un archivo de texto, pero `io.popen` no estuvo disponible por el sandbox Lua.
- `NT_STATUS_OBJECT_NAME_NOT_FOUND` al descargar `system.txt` significaba que aún no existía ese archivo en el recurso compartido en ese instante; no demostraba que la carga del ejecutable hubiera fallado.
- Un cambio de IP en el laboratorio exige actualizar el objetivo en los comandos; no implica que debamos repetir todo el reconocimiento sin comprobar primero los servicios relevantes.

## Recomendaciones defensivas

- Restringir Redis a interfaces confiables, habilitar autenticación y actualizarlo.
- Quitar permisos de escritura al recurso compartido para usuarios que no administren la tarea.
- Guardar scripts programados en una ubicación protegida y controlar su integridad.
- Revisar qué cuentas tienen `SeImpersonatePrivilege` y reducir privilegios innecesarios.
- Registrar cambios en scripts y ejecuciones de herramientas de elevación.

## Evidencia

La ficha recoge salidas de terminal compartidas durante la sesión. No se adjuntó una captura de la validación final de TryHackMe; el cierre se registra según la confirmación del alumno. No se incluyen contraseñas ni valores de flags.

---

**FANTASMA — PentestLab-ES**  
Práctica autorizada en TryHackMe. Uso educativo.
