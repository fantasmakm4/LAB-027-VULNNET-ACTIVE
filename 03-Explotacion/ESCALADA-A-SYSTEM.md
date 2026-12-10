# Escalada a SYSTEM — LAB-027 VulnNet: Active

## Punto de partida

La primera lectura de Redis permitió recuperar el valor de user.txt, pero el mismo servicio no pudo leer el system.txt de Administrator. El error Permission denied mostró que el contexto de Redis no tenía acceso directo a ese archivo.

La ruta final pasó por SMB: la cuenta enterprise-security pudo escribir en Enterprise-Share, un recurso que contenía PurgeIrrelevantData_1826.ps1. La cuenta podía reemplazar el script y subir un ejecutable al mismo recurso.

## 1. Revisar el script de limpieza

El archivo original eliminaba el contenido de C:\Users\Public\Documents\. Esa acción sugería que el script formaba parte de un proceso de limpieza automatizado. La salida del alumno no conserva la definición de la tarea ni la frecuencia de ejecución, así que la existencia y configuración exacta de esa tarea no se afirman como evidencia independiente.

## 2. Preparar GodPotato

Se subió GodPotato-NET4.exe y se modificó el PS1 para lanzar la herramienta e intentar copiar C:\Users\Administrator\Desktop\system.txt a C:\Enterprise-Share\system.txt. GodPotato es una herramienta de laboratorio que busca obtener un token privilegiado mediante privilegios de suplantación de Windows, comúnmente SeImpersonatePrivilege.

El historial compartido no contiene una salida de whoami /all ni de otra consulta que confirme qué privilegios tenía el proceso antes de ejecutar el script. Se describe aquí como la técnica preparada para el cierre, no como una medición directa de los privilegios de la cuenta.

## 3. Leer el resultado

La primera descarga del archivo de salida devolvió NT_STATUS_OBJECT_NAME_NOT_FOUND. Esa consulta ocurrió antes de que el alumno confirmara que la sala estaba terminada. La confirmación posterior establece el estado de la sala según el alumno, pero no aporta el contenido de system.txt ni una salida de whoami.

Por este motivo, el informe mantiene dos niveles de evidencia:

- **Comprobado en las salidas compartidas:** acceso SMB con cuenta válida, listado del PS1, permiso de carga y reemplazo de archivos.
- **Confirmado por el alumno:** sala completada.
- **No conservado en el registro:** salida final de system.txt, flag y prueba textual de identidad SYSTEM.

## Interpretación

El hallazgo central es el cruce entre permisos de escritura sobre un recurso compartido y la confianza en un script PowerShell que se guarda allí. Si una tarea privilegiada consume un archivo modificable por una cuenta menos privilegiada, esa cuenta puede influir en el código que ejecuta la tarea. La defensa debe proteger tanto el script como el proceso que lo invoca y auditar los cambios del recurso.

## Recomendaciones defensivas

- Mantener los scripts de tareas privilegiadas en directorios locales con permisos de escritura restringidos.
- Evitar que cuentas de servicio o de laboratorio puedan modificar el código ejecutado por una tarea privilegiada.
- Verificar firma o hash de scripts antes de su ejecución.
- Revisar los privilegios de suplantación asignados a cada cuenta y servicio.
- Alertar sobre cambios de archivos ejecutables o scripts en recursos compartidos.
- Confirmar cada escalada con identidad efectiva y registro de salida, evitando basarse solo en que un comando se haya preparado.

---

FANTASMA — Pentesting & Red Team  
LAB-027 | VulnNet: Active | TryHackMe
