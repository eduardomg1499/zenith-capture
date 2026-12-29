# Timelapse y seguimiento de montura

## Preparar la sesión

1. Selecciona la cámara y abre la vista previa. Ajusta exposición, ganancia, formato del sensor y encuadre. Para grabar un fotograma por intervalo, desactiva **Lucky imaging**.
2. En **Captura**, elige el objeto, el formato de salida y un destino con espacio para toda la sesión. Un timelapse usa el filtro seleccionado durante todas las tomas. La secuencia convencional admite además ruedas RGB y LRGB.
3. Abre **Timelapse** y elige el modo. Para 120 imágenes separadas por 30 segundos, escoge **un fotograma por toma**, 120 tomas e intervalo de 30 s. El último inicio previsto está a 59 min 30 s del primero.
4. Si usarás montura, configura el seguimiento antes de iniciar. Deja la aplicación abierta y el ordenador despierto. Comprueba las primeras tomas y el destino antes de prolongar la sesión.

| Modo | Cuándo se solicita la siguiente toma | Qué se guarda |
| --- | --- | --- |
| Clips con pausa | Tras confirmar el archivo y esperar la pausa indicada | Clips limitados por segundos, fotogramas o el primero de ambos |
| Timelapse de fotogramas | En la siguiente marca disponible del intervalo | Un único fotograma de la cámara por toma |
| Timelapse de clips | En la siguiente marca disponible del intervalo | Un clip por toma, con sus límites de segundos o fotogramas |

El plan admite de 1 a 999 tomas e intervalos de 1 segundo a 24 horas. Cada toma produce su propia salida SER, AVI o carpeta FITS, con los metadatos de captura. Para montar el vídeo acelerado hay que combinar las tomas posteriormente.

El intervalo mide el tiempo entre **solicitudes de grabación**. La cámara continúa transmitiendo. El momento real de la exposición depende de la cámara, el controlador y el sistema. El programa usa un reloj monotónico y conserva las marcas previstas a partir de la primera solicitud. Antes de abrir otra salida espera el cierre confirmado de la anterior. Si se retrasa, omite las marcas vencidas y continúa hasta completar las tomas solicitadas. Esto puede alargar la sesión. La pestaña **Revisión** permite localizar el informe de la sesión, con el intervalo, los saltos, la tasa de seguimiento y los archivos confirmados.

## Sesiones largas

Durante la grabación, la escritura final y las pausas de un plan, Zenith solicita al sistema que evite la suspensión automática por inactividad. La pantalla puede apagarse. En macOS se utiliza una [solicitud temporal de IOKit](https://developer.apple.com/documentation/iokit/kiopmassertiontypepreventuseridlesystemsleep) que se libera al detener la sesión y vence si el visor deja de consultar el motor. En Windows se renueva el [temporizador de actividad](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-setthreadexecutionstate). No se cambian las preferencias de energía.

Mantén la aplicación abierta, con la ventana visible, el equipo alimentado y la tapa del portátil abierta. El cierre de la tapa, la suspensión manual o una pausa de la interfaz pueden interrumpir la cadencia o la supervisión. Se comprueba el espacio del destino antes de cada toma. Una captura de un fotograma omite la prueba de escritura sostenida que se aplica a los clips.

## Elegir la conexión en la MeLE o la MacBook

| Qué quieres hacer | Qué elegir en **Equipo** | Conexión física |
| --- | --- | --- |
| Seguir el movimiento medio y vigilar la toma | Sky-Watcher EQ · módulo USB directo | Módulo al equipo que ejecuta Capture |
| Usar el adaptador inalámbrico de motores | Sky-Watcher EQ · módulo Wi-Fi directo | Equipo conectado a la red del módulo |
| Corregir la deriva con la imagen de captura | ASCOM Alpaca con PulseGuide | Servidor en la MeLE o controlador Alpaca compatible en la red |

**Un solo controlador por puerto.** Si utilizas SynScan, EQMOD u otro programa para manejar el módulo, deja que ese programa controle el puerto y comparte la montura con Capture por Alpaca. Para pasar al modo directo, detén el seguimiento en el controlador anterior, desconéctalo y ciérralo. Si la aplicación está en la MacBook y el puerto está en la MeLE, configura Alpaca en la MeLE. El listado USB solo muestra puertos del equipo local.

### Primera prueba directa con una EQM-35

1. Comprueba el equilibrado, la alineación polar, los topes, el trípode y la holgura del cable. Centra un objeto nocturno fácil. Mantente al alcance de la parada física. La placa de motores carece de coordenadas celestes y de estado de aparcado fiable para este modo. Capture no hace GOTO ni volteo de meridiano en conexión directa.
2. En **Equipo**, elige el enlace correcto. En USB usa la velocidad de tu interfaz. Son habituales 115200 bps para USB integrado y 9600 para EQDIR clásico. Un mando compatible debe estar en modo PC Direct. Usa el cable indicado para el módulo. En Wi-Fi confirma la IP privada del adaptador de motores, normalmente `192.168.4.1` en modo punto de acceso, con UDP 11880. Un servidor SynScan o Alpaca utiliza otro protocolo.
3. Elige el hemisferio del lugar de observación y confirma las comprobaciones. **Ver puertos USB** lista posibles adaptadores serie, incluidos los de otros dispositivos. Identifica el correcto en el Administrador de dispositivos de Windows o en Información del Sistema de macOS. Si falta, comprueba el cable de datos y el controlador del adaptador. Usa **Conectar**. La consulta de placa no mueve los motores. Si hay control externo, detén el movimiento desde el programa que lo inició.
4. Abre el mando con **M**. Comprueba placa, hemisferio y estado. Selecciona **Lunar** para la Luna o **Sideral** para una primera prueba planetaria. Con los ejes en reposo, cambiar de tasa no inicia el motor. Pulsa **Activar seguimiento** y verifica la dirección y el movimiento de AR. Prueba **Parar AR** y confirma que se detuvo antes de continuar.
5. Activa de nuevo el seguimiento. En **Captura → Timelapse**, elige la misma tasa y prueba cinco fotogramas a intervalos de diez segundos. Revisa el desplazamiento y los archivos antes de alargar el plan. El seguimiento de base no corrige errores de alineación, deriva en declinación ni diferencias entre la velocidad media y la del objeto. Para corregirlos utiliza el guiado por imagen descrito abajo.

**Parada y pérdida del enlace.** Acabar o cancelar un plan conserva el seguimiento. En modo directo, parar, desconectar o cerrar solicita detener el seguimiento que inició Capture. Una desconexión física puede dejar la placa en movimiento. Ante una parada sin confirmar, detén físicamente la montura y verifica los dos ejes. Solo entonces confirma en **Equipo** que se han detenido y libera la conexión. Vuelve a conectar y comprueba la dirección. Nunca dejes el equipo sin supervisión.

Consulta el [protocolo de motores de Sky-Watcher](https://www.skywatcher.com/download/manual/application-development/) y la [guía de conexiones de SynScan](https://inter-static.skywatcher.com/downloads/synscan_app_manual_en_20230525.pdf#page=20). La compatibilidad depende de la placa, el firmware y el adaptador. Esta versión se ha probado con transportes, montura e imágenes simulados. La EQM-35 física sigue pendiente de validación.

## Seguir el objeto con ASCOM Alpaca

- Conecta una montura desde **Equipo** o **Conectar montura**. Alinea y centra el objeto con los controles de la montura. El GOTO, si está disponible, requiere revisión y confirmación por separado.
- En **Seguimiento con montura** selecciona una tasa anunciada por el controlador. Las opciones ASCOM son sideral, lunar, solar y King. Usa **Aplicar tasa** si la tasa difiere de la actual y **Activar seguimiento** si el seguimiento está apagado. Cada acción física requiere una pulsación y se comprueba mediante una lectura posterior. Si el controlador solo permite consultar el estado, activa el seguimiento desde el mando.
- **Sin supervisión** permite capturar sin depender de una montura. En los otros modos, la aplicación comprueba identidad, conexión, aparcado, desplazamiento, seguimiento y tasa antes de cada toma. Durante la sesión también consulta el estado periódicamente. Un cambio de tasa, una desconexión, una parada solicitada, un desplazamiento o una lectura sin confirmar durante 10 s detienen el plan y solicitan cerrar el archivo activo.
- **Cancelar** interrumpe la secuencia. En el visor ampliado con la tecla **H**, usa **Cancelar plan** junto a los controles de grabación, incluso entre tomas. El plan conserva la configuración de seguimiento de la montura. Para desactivarlo usa el mando flotante **Montura** o el controlador físico. La parada de movimientos y el seguimiento son funciones independientes en Alpaca.

## Centrado automático por imagen

El seguimiento de base lo proporciona la montura. Para añadir correcciones en ambos ejes activa **Centrar con la cámara de captura** en el timelapse. Zenith analiza una copia reducida de la vista previa y no cambia los píxeles grabados. Requiere un disco aislado, estable, bien expuesto, con suficiente contraste y completamente dentro del campo. Elige **Planeta**, **Luna** o **Sol**. El ajuste circular utiliza el borde iluminado para estimar el centro incluso con fases parciales. Un campo de detalle lunar, los anillos dominantes, las ocultaciones o las nubes pueden impedir una medición fiable.

**Precaución solar** · Antes de apuntar revisa el filtro solar de apertura completa, adecuado para tu óptica y fijado por delante del objetivo. Protege también el buscador. La aplicación no puede detectar si hay un filtro colocado. Consulta la [guía de seguridad de NASA](https://science.nasa.gov/eclipses/safety/).

### Primera sesión con una Sky-Watcher EQM-35 Pro

1. Revisa los límites, el equilibrio y los cables. Haz la puesta en estación y la alineación conforme al [manual de la EQM-35](https://inter-static.skywatcher.com/downloads/eqm-35_manual.pdf). Conecta la montura con [SynScan Pro](https://www.skywatcher.com/download/software/synscan-app/about/) por un medio compatible con tu equipo. Evita que otro programa envíe pulsos simultáneos.
2. Si el controlador no ofrece Alpaca directamente, en Windows instala la plataforma ASCOM, [SynScan App Driver](https://www.skywatcher.com/download/software/ascom-driver/) y [ASCOM Remote Server](https://ascom-standards.org/help/html/0254d2da-144b-49dd-8172-b03cd8048bec.htm). Configura el telescopio con el driver de la app y arranca el servidor. Para usarlo desde Mac, habilita la interfaz de la red local de confianza en ese servidor y comprueba su puerto. Evita exponer el servidor a Internet.
3. En **Equipo → Buscar en red** selecciona el servidor o escribe su dirección real, por ejemplo `192.168.1.20:11111`. Elige **Buscar equipos → Conectar**. La IP del adaptador Wi-Fi SynScan o el puerto serie de la montura por sí solos no constituyen un servidor Alpaca. Elige la tasa **Lunar** si el controlador la ofrece. Para planetas empieza con la tasa **Sideral**. La opción **Solar** requiere un filtro adecuado antes de apuntar.
4. Con la vista previa física activa, desactiva el autocentrado del ROI y deja el disco cerca del centro con margen. Usa una exposición corta y fija. El anillo verde marca el borde y la cruz el centro del campo. Empieza con 5 fotogramas separados 10 segundos. Marca la opción de centrado, despeja el recorrido y pulsa **Iniciar timelapse**.
5. Zenith mide ambos ejes por separado con pulsos de ida y vuelta de 500 ms, hasta tres por sentido. La captura empieza cuando confirma el retorno y el centro. La calibración se repite en cada plan. Si falla, revisa la holgura, la respuesta del controlador y la exposición. Reencuadra manualmente antes de reiniciar. Evita ajustar o girar la cámara durante el plan.
6. Comprueba las primeras tomas y el espacio de escritura. El informe registra la matriz, la tolerancia en píxeles de la imagen de análisis, el desvío final y la cantidad de pulsos y correcciones. Para interrumpir usa **Cancelar plan**. Si hay una anomalía de movimiento usa **Parar motores** y el mando físico si es necesario. Un pulso ya transmitido puede completar su breve recorrido.

Cada corrección usa un solo eje, dura entre 50 y 500 ms y requiere dos imágenes recientes y estables. Las correcciones se hacen antes de las tomas y durante las pausas. Durante un clip actúa la tasa base. Se permiten hasta 20 pulsos por minuto incluida la calibración. El plan se interrumpe si desaparece la referencia, cambia el lado del meridiano informado, cambia la conexión, se oculta la ventana o la respuesta es incoherente. Un error al enviar un pulso requiere revisar el equipo. El guiado nunca recurre a MoveAxis ni repite una orden de resultado incierto.

El soporte depende del controlador y del firmware. Para centrar se necesita un servidor que anuncie CanPulseGuide, confirme IsPulseGuiding y proporcione los estados y la tasa de seguimiento. Se comprueba SideOfPier cuando el controlador lo comunica. Una montura sin esas capacidades puede seguir con su tasa propia según lo que permita. Zenith no calcula efemérides ni realiza un volteo de meridiano. Mantén margen antes del meridiano y supervisa la sesión.
