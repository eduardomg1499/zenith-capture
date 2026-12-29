# Zenith Capture

Captura planetaria, lunar y solar para el ecosistema Zenith Astro Code.

[Descargar instaladores y actualizaciones](https://github.com/eduardomg1499/zenith-capture/releases/latest) · [Zenith Astro Code](https://www.zenith-astro.com)

Este repositorio contiene instaladores públicos y el manifiesto de actualización.

## Zenith Capture 0.2.4

Los controles de señal y grabación se acoplan junto al visor. Con **G** puedes ajustar la señal en una ventana flotante. En **Equipo** elige la placa Sky-Watcher EQ por USB o Wi-Fi para el seguimiento de base, o un servidor Alpaca con PulseGuide para corregir la deriva con la cámara.

## Timelapse con la cámara de captura

En **Captura → Timelapse** programa una secuencia de fotogramas o clips. Con una montura ASCOM Alpaca compatible, puedes activar **Centrar con la cámara de captura**. Zenith mide la respuesta de los dos ejes al iniciar y aplica correcciones breves entre tomas. Requiere seguimiento y PulseGuide confirmados. Supervisa la sesión y los límites de la montura. El seguimiento de base puede continuar activo al terminar.

Consulta la [guía de conexión y primera prueba con una EQM-35](GUIADO.md). El guiado se ha probado en simulación. Para apuntar al Sol utiliza un filtro solar adecuado fijado delante de la óptica. Consulta la [guía de seguridad de NASA](https://science.nasa.gov/eclipses/safety/).

## Windows

Descarga el instalador terminado en `x64-setup.exe` para Windows de 64 bits. El actualizador de Zenith verifica una firma de la aplicación. Windows puede mostrar una advertencia de editor desconocido porque el instalador no dispone de certificado Authenticode. En el equipo de captura, instala los controladores de tu cámara si el fabricante los requiere.

## macOS

Requiere macOS 13.3 o posterior. Abre el DMG y arrastra la app a Aplicaciones.

| Archivo | Equipo y SDK |
| --- | --- |
| `*_aarch64.dmg` | Apple Silicon, AVFoundation y SDK compatibles con ARM64. |
| `*_x86_64.dmg` | Intel o Apple Silicon con Rosetta para SDK Intel, incluidos los actuales de SVBONY, ASI y QHY. |

