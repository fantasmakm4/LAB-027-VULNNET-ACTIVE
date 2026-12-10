# Cadena de acceso — LAB-027 VulnNet: Active

## 1. Identificar Redis

El escaneo de una IP anterior mostró Redis 2.8.2402 en TCP/6379. La comprobación posterior contra 10.66.130.10 devolvió:

~~~text
PING
PONG
~~~

PING solo confirma que Redis está disponible. INFO keyspace y SCAN no mostraron claves útiles. EVAL con return 1+1 devolvió 2, demostrando que se ejecutaban expresiones Lua.

## 2. Recuperar la flag de usuario mediante el error Lua

Se usó dofile con la ruta del user.txt de enterprise-security. dofile no es una lectura de texto: Lua abre el archivo y trata de ejecutarlo como programa. Como el contenido de user.txt era un valor hexadecimal que no formaba código Lua válido, el parser devolvió un error que incluía ese valor.

El valor de la flag se omite de esta copia pública. Este resultado corresponde a la respuesta de Redis en 10.66.130.10.

## 3. Entender el límite de system.txt

El intento de dofile sobre C:\Users\Administrator\Desktop\system.txt devolvió Permission denied. Eso indica que el proceso Redis no tenía permiso de lectura directa sobre el archivo protegido. Un intento de ejecutar comandos con io.popen tampoco funcionó: el modo estricto de Lua bloqueó el acceso a la variable global io.

También se intentó cambiar el directorio de Redis a una ruta UNC. El servidor respondió Changing directory: No such file or directory; la sesión no llegó a establecer una ruta de escritura por esa vía.

## 4. Acceder a Enterprise-Share

En la IP final 10.67.147.147, la conexión anónima a Enterprise-Share recibió NT_STATUS_ACCESS_DENIED. La cuenta válida enterprise-security sí permitió listar el recurso. La contraseña se omite.

El archivo hallado, PurgeIrrelevantData_1826.ps1, tenía 69 bytes y contenía un comando de limpieza:

~~~powershell
rm -Force C:\Users\Public\Documents\* -ErrorAction SilentlyContinue
~~~

La copia local permitió examinar el comportamiento antes de reemplazarlo.

## 5. Confirmar escritura y preparar el script

smbclient confirmó que la cuenta podía cargar archivos al recurso. Se subió GodPotato-NET4.exe y después un PS1 preparado para invocarlo y redirigir el contenido de system.txt al propio recurso:

~~~powershell
$exe = 'C:\Enterprise-Share\GodPotato-NET4.exe'
$out = 'C:\Enterprise-Share\system.txt'
& $exe -cmd "cmd /c type C:\Users\Administrator\Desktop\system.txt > $out"
~~~

La carga del ejecutable y del script modificado aparece en las salidas de smbclient. La salida compartida no incluye un registro de ejecución del PS1.

## 6. Interpretar la primera recuperación

La primera consulta al archivo de salida devolvió NT_STATUS_OBJECT_NAME_NOT_FOUND. En SMB, ese estado significa que el archivo no estaba disponible en esa ruta en ese instante; no es una confirmación de que el script ya se hubiera ejecutado.

El alumno confirmó posteriormente que la máquina quedó completada. Como no está la última descarga correcta ni una comprobación de identidad SYSTEM en el registro compartido, el estado final se documenta como confirmación del alumno, sin inventar su contenido.

## 7. Lecciones

- PING, INFO keyspace y SCAN responden preguntas distintas: conectividad, estado de bases y enumeración de claves.
- dofile evalúa el archivo como Lua; un error puede exponer texto del archivo, pero no equivale a una lectura normal y fiable.
- El sandbox de Lua bloqueó io.popen, y los permisos del servicio Redis no permitieron leer system.txt.
- Una respuesta de SMB con OBJECT_NAME_NOT_FOUND describe el estado de ese archivo en ese momento.
- Una cuenta con escritura en un recurso compartido puede cambiar un script que otra tarea confía y ejecuta; ese permiso debe tratarse como sensible.
- Las IP temporales cambiaron varias veces. Cada resultado se asocia a la dirección en la que realmente se observó.

## Referencias

- Sala TryHackMe: https://tryhackme.com/room/vulnnetactive
- Proyecto GodPotato: https://github.com/BeichenDream/GodPotato

---

FANTASMA — Pentesting & Red Team  
LAB-027 | VulnNet: Active | TryHackMe
