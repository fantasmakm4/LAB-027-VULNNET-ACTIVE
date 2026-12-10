# TryHackMe VulnNet: Active | LAB-027 | FANTASMA eJPT

![Portada FANTASMA — TryHackMe VulnNet: Active, LAB-027](04-Imagenes/LAB-027-VULNNET-ACTIVE.png)

Guía técnica educativa del laboratorio Windows de TryHackMe. La ruta trabajada encadenó Redis, lectura Lua, SMB con permisos de escritura, un script PowerShell programado y GodPotato para llegar a SYSTEM.

| Dato | Resultado |
|---|---|
| Plataforma | TryHackMe |
| Máquina | VulnNet: Active |
| LAB | 027 |
| Dificultad | Media |
| IP final observada | 10.67.147.147 — IP temporal asignada por la sala el 10-12-2026 |
| Sistema | Windows / Active Directory |
| Servicios de interés | Redis 2.8.2402 (6379), SMB (445), DNS (53), MSRPC (135), NetBIOS (139), kpasswd5 (464), ADWS (9389) |
| Acceso de usuario | Cuenta de laboratorio `enterprise-security`; valor de contraseña omitido |
| Escalada | GodPotato invocado desde el script PowerShell de `Enterprise-Share` |
| Estado | Máquina completada, según confirmación del alumno |
| Alcance | Instancia asignada por TryHackMe; uso educativo autorizado |

## Resumen de la cadena

Redis respondió `PONG` sin pedir autenticación en las pruebas. `EVAL` con `dofile` leyó `user.txt` como si fuera código Lua; el error de análisis reveló el contenido necesario para recuperar la flag. La cuenta de laboratorio permitió acceder a `Enterprise-Share`, donde estaba `PurgeIrrelevantData_1826.ps1`. El recurso aceptó cargas, así que se subió GodPotato y se modificó el script para leer `C:\Users\Administrator\Desktop\system.txt` y guardar el resultado en el recurso compartido. El alumno confirmó luego la finalización de la sala.

**Aprendizaje clave:** un recurso SMB escribible que contiene un script ejecutado automáticamente puede convertir un permiso de escritura en ejecución de código. GodPotato se usó en este laboratorio para elevar desde el contexto de la cuenta de servicio a SYSTEM.

## Hallazgos principales

| Fase | Hallazgo |
|---|---|
| Reconocimiento | Redis 2.8.2402 y SMB destacaron frente a los servicios Windows habituales. |
| Redis | `PING` devolvió `PONG`; `INFO keyspace` no mostró claves. |
| Lectura | Lua `dofile` permitió recuperar el valor de `user.txt` mediante el error de análisis. |
| SMB | `Enterprise-Share` negó el acceso anónimo; la cuenta válida pudo listar y escribir archivos. |
| Script | `PurgeIrrelevantData_1826.ps1` eliminaba elementos en `C:\Users\Public\Documents\`. |
| Escalada | GodPotato fue preparado para ejecutar la lectura de `system.txt` bajo SYSTEM. |
| Validación | El alumno confirmó la sala como completada; el valor final de system.txt no quedó transcrito en el registro compartido. |

## Archivos

- [Informe técnico](01-Informes/INFORME-TECNICO.md)
- [Reconocimiento](02-Reconocimiento/RECONOCIMIENTO.md)
- [Cadena de acceso](03-Explotacion/CADENA-DE-ACCESO.md)
- [Escalada a SYSTEM](03-Explotacion/ESCALADA-A-SYSTEM.md)
- [Hallazgos públicos sanitizados](05-Evidencias/publico/HALLAZGOS.md)
- [Comandos explicados](06-Comandos/COMANDOS.md)

Las contraseñas, hashes y valores de flags no se publican. La carpeta `05-Evidencias/privado` está excluida por `.gitignore`.

## Referencias

- [Sala oficial TryHackMe: VulnNet: Active](https://tryhackme.com/room/vulnnetactive)
- [GodPotato — repositorio del proyecto](https://github.com/BeichenDream/GodPotato)

---

**FANTASMA — Pentesting & Red Team**  
*LAB-027 | VulnNet: Active | TryHackMe*
