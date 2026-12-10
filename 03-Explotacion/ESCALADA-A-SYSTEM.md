# Escalada a SYSTEM — LAB-027

El paso final usó `GodPotato-NET4.exe` con la opción `-cmd`. Se subió el ejecutable a `Enterprise-Share` y se cambió `PurgeIrrelevantData_1826.ps1` para lanzar: `cmd /c type C:\Users\Administrator\Desktop\system.txt > C:\Enterprise-Share\system.txt`.

El archivo de salida no existía cuando se consultó por primera vez; el alumno confirmó más tarde que la máquina quedó completada. No se afirma que la primera consulta validara SYSTEM ni se transcribe una bandera que no está en la evidencia compartida.

## Interpretación

GodPotato intenta aprovechar el privilegio `SeImpersonatePrivilege` del proceso para crear un proceso con identidad SYSTEM. En este ejercicio, la escalada debía ejecutarse desde el proceso PowerShell de la cuenta de laboratorio.
