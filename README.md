# Reparador del actualizador · SOLL Racing Launcher

Repara un launcher que dejó de actualizarse porque su archivo de configuración
de actualizaciones (`app-update.yml`) quedó dañado. Pasa cuando Windows se apaga
a la fuerza mientras se instala una versión. El síntoma es este error al buscar
actualizaciones:

```
Updater: null byte is not allowed in input (1:1)
```

## Descarga

**[reparar-actualizador.zip](https://github.com/Sterling200004/Launcher_Reparador/releases/latest/download/reparar-actualizador.zip)**

## Uso (una vez por equipo)

1. Copia el zip al equipo y descomprímelo.
2. Doble clic en `reparar-actualizador.cmd` y acepta el aviso de permisos de Windows.
3. Cuando diga *Listo*, pide la actualización del launcher.

## Qué hace

- Busca dónde está instalado el launcher.
- Guarda aparte el archivo dañado y escribe uno sano (el mismo que pone el
  instalador, para Windows 7 o Windows 10/11 según el equipo).
- Reinicia solo el launcher: la carrera sigue proyectando.
- Si el archivo ya estaba bien, no cambia nada.

Funciona en Windows 7, 8, 10 y 11 (PowerShell 2.0 o superior).

Desde la versión 2.15.1 el launcher repara este archivo por su cuenta al
arrancar, y desde la 2.15.3 también se puede reparar desde el dashboard. Este
reparador es para los equipos con una versión anterior.
