# Hallazgos públicos — LAB-027: VulnNet: Active

## Riesgos observados

1. Redis aceptaba consultas sin autenticación en la configuración probada.
2. Una cuenta válida podía escribir en `Enterprise-Share`.
3. Un script PowerShell alojado en un recurso compartido era modificable por esa cuenta.
4. La cadena de elevación a SYSTEM pudo completarse en el laboratorio mediante GodPotato.

## Recomendaciones defensivas

- Restringir Redis a interfaces confiables, habilitar autenticación y actualizar la versión.
- Retirar permisos de escritura innecesarios en recursos compartidos.
- Proteger scripts ejecutados por tareas programadas y verificar su integridad.
- Revisar la asignación de `SeImpersonatePrivilege` y reducir privilegios innecesarios.
- Mantener registros de cambios en scripts y ejecuciones de herramientas de elevación.

Este documento está sanitizado: omite contraseñas, hashes y flags.
