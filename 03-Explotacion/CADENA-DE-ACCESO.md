# Cadena de acceso — LAB-027: VulnNet: Active

## 1. Redis y user.txt

Redis respondió `PONG`. La versión detectada fue 2.8.2402. La instancia permitía ejecutar una expresión Lua con `EVAL`; `dofile` abrió el archivo objetivo y lo interpretó como Lua. Como `user.txt` es texto plano, el error de sintaxis reveló el valor de la bandera. Este mecanismo fue lectura de archivo por efecto del error, no ejecución de comandos del sistema: el sandbox bloqueó `io.popen`.

## 2. Credenciales y SMB

El acceso anónimo no permitió abrir `Enterprise-Share`. Con la cuenta válida `enterprise-security` se listó el recurso y el archivo `PurgeIrrelevantData_1826.ps1`. La contraseña no se incluye aquí. El contenido observado era un comando PowerShell de limpieza para `C:\Users\Public\Documents\*`.

## 3. Recurso escribible y ejecución programada

`put` confirmó que la cuenta podía cargar archivos al recurso compartido. El script de limpieza se sustituyó para invocar un ejecutable que también se había subido. La hipótesis operativa fue que una tarea periódica ejecutaba el PS1. La primera descarga de `system.txt` devolvió `NT_STATUS_OBJECT_NAME_NOT_FOUND`, es decir, el archivo todavía no estaba en el recurso en ese momento.

## 4. Escalada a SYSTEM

Se preparó GodPotato-NET4 para leer `C:\Users\Administrator\Desktop\system.txt` y redirigir el resultado a `C:\Enterprise-Share\system.txt`. El alumno confirmó después la finalización de la sala. La conversación no conserva la salida de la última descarga, así que esta evidencia se marca como confirmación del alumno y no se inventa el valor de la bandera.
