# Evidencia pública sanitizada — LAB-027 VulnNet: Active

Esta evidencia resume las salidas que se compartieron durante la sesión. No incluye contraseñas ni valores de flags.

## Reconocimiento

~~~text
10.66.187.4 — host activo
53/tcp, 135/tcp, 139/tcp, 445/tcp abiertos
96 puertos filtrados en el escaneo de los 100 más comunes
6379/tcp — Redis key-value store 2.8.2402
~~~

Las direcciones cambiaron después. La información anterior corresponde a la IP indicada y no se atribuye automáticamente a 10.67.147.147.

## Redis

~~~text
PING -> PONG
EVAL return 1+1 -> (integer) 2
~~~

INFO keyspace y SCAN no mostraron claves útiles. dofile sobre user.txt produjo un error de análisis Lua que incluyó el valor del archivo; se omite aquí. dofile sobre system.txt devolvió Permission denied. io.popen no estaba disponible en el sandbox estricto.

## SMB

El acceso anónimo a Enterprise-Share recibió NT_STATUS_ACCESS_DENIED. Con la cuenta válida enterprise-security se listó el recurso y apareció:

~~~text
PurgeIrrelevantData_1826.ps1    69 bytes
~~~

Contenido del PS1 original:

~~~powershell
rm -Force C:\Users\Public\Documents\* -ErrorAction SilentlyContinue
~~~

smbclient confirmó cargas al recurso compartido. Se cargaron GodPotato-NET4.exe y una versión modificada del script que intentaba guardar system.txt en Enterprise-Share.

## Cierre

La primera consulta de system.txt devolvió NT_STATUS_OBJECT_NAME_NOT_FOUND. El alumno confirmó después que completó la máquina, pero el registro no contiene la descarga final, el valor de la flag ni una salida de identidad SYSTEM.

## Recomendaciones

1. Restringir Redis y actualizarlo.
2. Aplicar permisos mínimos en Enterprise-Share.
3. Proteger los scripts ejecutados por tareas privilegiadas.
4. Revisar y reducir privilegios de suplantación en cuentas de servicio.
5. Registrar cambios y ejecuciones desde recursos compartidos.

---

FANTASMA — Pentesting & Red Team  
LAB-027 | VulnNet: Active | TryHackMe
