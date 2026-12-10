# TryHackMe VulnNet: Active | LAB-027 | FANTASMA eJPT

![Portada FANTASMA — TryHackMe VulnNet: Active, LAB-027](04-Imagenes/LAB-027-VULNNET-ACTIVE.svg)

Informe y guía educativa del laboratorio Windows de TryHackMe. La ruta documentada parte de Redis, pasa por SMB y un script PowerShell modificable, y termina con GodPotato preparado para la etapa de SYSTEM. El alumno confirmó que completó la sala.

| Dato | Resultado |
|---|---|
| Plataforma | TryHackMe |
| Máquina | VulnNet: Active |
| LAB | 027 |
| Dificultad | Media |
| IP final compartida | 10.67.147.147 — asignación temporal del 10-12-2026 |
| IP anteriores durante la sesión | 10.66.187.4 y 10.66.130.10 |
| Sistema | Windows / Active Directory |
| Servicios destacados | Redis 2.8.2402 (6379), SMB (445), DNS (53), MSRPC (135), NetBIOS (139), kpasswd5 (464), ADWS (9389) |
| Acceso de laboratorio | Cuenta enterprise-security; contraseña omitida |
| Resultado | Completada según confirmación del alumno |
| Alcance | Instancia temporal asignada por TryHackMe |

## Resumen de la cadena

La enumeración de una IP anterior encontró Redis y servicios Windows. Redis respondió a PING y permitió ejecutar Lua con EVAL. Al pasar user.txt a dofile, Lua intentó analizar el texto como código y el error mostró el valor que formaba la flag de usuario. La consulta directa a system.txt desde Redis recibió Permission denied, y el sandbox Lua bloqueó io.popen.

Después, una cuenta válida permitió escribir en Enterprise-Share. Allí se encontró PurgeIrrelevantData_1826.ps1, un script que limpiaba Public\Documents. Se subió GodPotato y se reemplazó el PS1 para que intentara guardar system.txt en el recurso compartido. La primera consulta del archivo de salida respondió que todavía no existía. El alumno confirmó más tarde que la sala quedó completada; el contenido de la validación final no aparece en el registro compartido.

**Aprendizaje clave:** una cuenta con escritura en un recurso compartido puede afectar un script si una tarea privilegiada lo ejecuta desde allí. La relación entre permisos de escritura y ejecución periódica es el punto que convierte un acceso de archivos en una posible escalada.

## Hallazgos principales

| Fase | Hallazgo |
|---|---|
| Reconocimiento | La enumeración de 10.66.187.4 destacó Redis, SMB y servicios de Windows/Active Directory. |
| Redis | PING devolvió PONG; INFO keyspace y SCAN no mostraron claves útiles. |
| Archivo de usuario | dofile intentó ejecutar user.txt como Lua y el error dejó ver el valor de la flag. |
| SMB | El acceso anónimo a Enterprise-Share fue denegado; con la cuenta válida se listó y escribió en el recurso. |
| Script | PurgeIrrelevantData_1826.ps1 borraba elementos de C:\Users\Public\Documents\. |
| Escalada | Se preparó el script para invocar GodPotato y escribir el resultado de system.txt en el recurso. |
| Cierre | La finalización fue confirmada por el alumno; la última salida y el valor de la flag no quedaron transcritos. |

## Archivos

- [Informe técnico](01-Informes/INFORME-TECNICO.md)
- [Reconocimiento](02-Reconocimiento/RECONOCIMIENTO.md)
- [Cadena de acceso](03-Explotacion/CADENA-DE-ACCESO.md)
- [Escalada a SYSTEM](03-Explotacion/ESCALADA-A-SYSTEM.md)
- [Hallazgos públicos sanitizados](05-Evidencias/publico/HALLAZGOS.md)
- [Comandos explicados](06-Comandos/COMANDOS.md)

Esta versión pública omite contraseñas y valores de flags. La carpeta 05-Evidencias/privado está excluida por .gitignore.

## Referencias

- [Sala oficial TryHackMe: VulnNet: Active](https://tryhackme.com/room/vulnnetactive)
- [GodPotato — repositorio del proyecto](https://github.com/BeichenDream/GodPotato)

---

**FANTASMA — Pentesting & Red Team**  
*LAB-027 | VulnNet: Active | TryHackMe*
