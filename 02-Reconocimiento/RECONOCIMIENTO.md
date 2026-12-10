# Reconocimiento — LAB-027: VulnNet: Active

**Objetivo final:** `10.67.147.147` (dirección temporal de TryHackMe). Durante la resolución se usaron IP anteriores de la misma sala, por lo que los resultados de servicios de abajo representan la enumeración compartida a lo largo de la sesión, no un único escaneo final contra la última IP.

| Puerto/TCP | Servicio detectado | Nota |
|---:|---|---|
| 53 | Simple DNS Plus | DNS del entorno Windows |
| 135 | Microsoft Windows RPC | RPC |
| 139 | NetBIOS-SSN | SMB/NetBIOS |
| 445 | Microsoft-DS / SMB | Recurso `Enterprise-Share` |
| 464 | kpasswd5 | Cambio de contraseña Kerberos |
| 6379 | Redis 2.8.2402 | Servicio relevante para la lectura inicial |
| 9389 | .NET Message Framing / ADWS | Servicio asociado a Active Directory |

## Resultados útiles

- `redis-cli ... PING` devolvió `PONG`.
- `INFO keyspace` indicó que no había claves en las bases consultadas.
- `smbclient -L ... -N` no enumeró un recurso accesible; el acceso anónimo a `Enterprise-Share` recibió `NT_STATUS_ACCESS_DENIED`.
- Con las credenciales de laboratorio se pudo listar y escribir en `Enterprise-Share`.

## Decisión de escaneo

El escaneo de todos los puertos en una IP anterior tardó 132 segundos. Tras identificar Redis, SMB y los puertos Windows/AD habituales, el escaneo dirigido aportó resultados más rápido. Cuando la IP cambió, primero se probaron los servicios relevantes de la nueva instancia.
