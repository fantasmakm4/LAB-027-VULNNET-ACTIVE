# Reconocimiento — LAB-027 VulnNet: Active

## Objetivo y alcance

Objetivo final indicado por el alumno: 10.67.147.147, IP temporal entregada por TryHackMe. Durante la misma sesión se compartieron dos direcciones anteriores, 10.66.187.4 y 10.66.130.10. Los escaneos citados abajo corresponden a esas direcciones previas; no se atribuyen automáticamente al objetivo final.

La ruta observada para la IP anterior 10.66.187.4 salió por tun0, usando 192.168.150.160 como IP de origen. La máquina estaba dentro del laboratorio VPN de TryHackMe.

## Escaneo de puertos comunes

~~~bash
nmap -Pn --top-ports 100 -sV 10.66.187.4
~~~

El escaneo tardó 27.42 segundos. El host respondió, se mostraron cuatro puertos abiertos y 96 puertos filtrados:

| Puerto/TCP | Estado | Servicio detectado |
|---:|---|---|
| 53 | open | Simple DNS Plus |
| 135 | open | Microsoft Windows RPC |
| 139 | open | Microsoft Windows NetBIOS |
| 445 | open | Microsoft-DS / SMB, versión no identificada por Nmap |

## Escaneo dirigido

~~~bash
nmap -Pn -sV -p 53,135,139,445,464,6379,9389 10.66.187.4
~~~

La consulta de esos siete puertos tardó 18.19 segundos. Además de los anteriores, detectó:

| Puerto/TCP | Estado | Servicio detectado |
|---:|---|---|
| 464 | open | kpasswd5 |
| 6379 | open | Redis key-value store 2.8.2402 |
| 9389 | open | .NET Message Framing / servicio asociado a ADWS |

Redis fue el resultado menos habitual y se probó enseguida con redis-cli. El hecho de que 6379 apareciera abierto en 10.66.187.4 no demuestra por sí solo que estuviera abierto en 10.67.147.147 después del cambio de IP.

## Escaneo completo TCP

~~~bash
nmap -Pn -p- --open -T4 --min-rate 1000 --max-retries 1 10.66.187.4
~~~

Nmap informó 132.21 segundos de duración. En el texto compartido no aparece una tabla de puertos, por lo que este informe no añade resultados que no quedaron visibles.

## Comprobaciones de Redis

Contra 10.66.130.10, redis-cli PING respondió PONG. INFO keyspace mostró el encabezado Keyspace sin bases con claves listadas, y SCAN no imprimió claves. EVAL con return 1+1 devolvió el entero 2.

Estas consultas comprobaron que Redis respondía y aceptaba Lua en esa IP. No prueban el estado del servicio en la IP final.

## SMB en la IP final

Contra 10.67.147.147:

- La enumeración anónima de recursos no mostró una compartición utilizable.
- La conexión anónima directa a Enterprise-Share terminó en NT_STATUS_ACCESS_DENIED.
- Con la cuenta válida de laboratorio se listó Enterprise-Share y apareció PurgeIrrelevantData_1826.ps1.
- smbclient confirmó la carga de archivos en ese recurso.

No se compartió un nuevo Nmap de todos los puertos contra esta última IP; por ello la confirmación de SMB se basa en smbclient y no se extrapola a otros servicios.

## Decisión de reconocimiento

La enumeración de los 100 puertos comunes y luego de los siete puertos de interés tomó menos tiempo que el escaneo completo, que tardó algo más de dos minutos. Una vez identificados Redis y SMB, la prioridad pasó a validar esos servicios. Cuando TryHackMe reasignó la IP, se comprobó directamente el servicio que se necesitaba en lugar de atribuirle sin verificación todos los resultados de la dirección anterior.

---

FANTASMA — Pentesting & Red Team  
LAB-027 | VulnNet: Active | TryHackMe
