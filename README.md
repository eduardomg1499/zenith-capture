# Zenith Capture

Captura planetaria, lunar y solar para el ecosistema Zenith Astro Code.

[Descargar instaladores y actualizaciones](https://github.com/eduardomg1499/zenith-capture/releases/latest) · [Zenith Astro Code](https://www.zenith-astro.com/capture)

Este repositorio contiene instaladores públicos y el manifiesto de actualización.

## Zenith Capture 0.2.6

**Horizonte** reúne las herramientas en una barra lateral y mantiene el visor en el centro. Pulsa **G** para ajustar exposición y ganancia en una ventana flotante, **M** para la montura y **H** para ampliar el visor.

Arrastra una ventana hasta un borde para alinearla. Mantén **Alt** (Opción en Mac) para moverla libremente. Haz doble clic en el título para plegarla. El botón de los dos cuadrados abre **Ventanas y efectos**, donde puedes ajustar el color del vidrio o desactivar las transparencias.

El timelapse puede corregir la deriva con la misma cámara de captura y un módulo Sky-Watcher EQ compatible conectado por **USB directo** a la MeLE o a la MacBook. El guiado USB es experimental.

En **Equipo** conecta el módulo y activa el seguimiento. En **Captura → Timelapse**, selecciona la misma tasa y activa **Centrar con la cámara · USB directo**. Capture calibra los dos ejes al inicio y aplica correcciones entre tomas. Supervisa el recorrido y el meridiano. El seguimiento puede continuar al finalizar. También se admite Alpaca con PulseGuide y seguimiento de base por Wi-Fi directo.

Consulta la [guía de conexión y primera prueba con una EQM-35](GUIADO.md). El guiado se ha probado en simulación. Para apuntar al Sol utiliza un filtro solar adecuado fijado delante de la óptica. Consulta la [guía de seguridad de NASA](https://science.nasa.gov/eclipses/safety/).

## Windows

Descarga el instalador terminado en `x64-setup.exe` para Windows de 64 bits. El actualizador de Zenith verifica una firma de la aplicación. Windows puede mostrar una advertencia de editor desconocido porque el instalador no dispone de certificado Authenticode. En el equipo de captura, instala los controladores de tu cámara si el fabricante los requiere.

## macOS

Requiere macOS 13.3 o posterior. Abre el DMG y arrastra la app a Aplicaciones.

| Archivo | Equipo y SDK |
| --- | --- |
| `*_aarch64.dmg` | Apple Silicon, AVFoundation y SDK compatibles con ARM64. |
| `*_x86_64.dmg` | Intel o Apple Silicon con Rosetta para SDK Intel, incluidos los actuales de SVBONY, ASI y QHY. |

