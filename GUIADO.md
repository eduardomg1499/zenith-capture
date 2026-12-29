# Timelapse y seguimiento de montura

Desde **Zenith Capture 0.2.5**, el guiado experimental por USB permite mantener centrado un disco con la cámara de captura en módulos Sky-Watcher EQ compatibles, sin instalar Alpaca. El seguimiento de base compensa la rotación del cielo. El guiado mide además la deriva en la imagen y mueve la montura antes de grabar y entre tomas. **La compatibilidad con una EQM-35 física aún no se ha validado.** Haz primero una prueba corta y vigilada.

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
| Seguimiento y centrado experimental con la cámara, sin Alpaca | Sky-Watcher EQ · módulo USB y centrado | Módulo USB en el mismo equipo que ejecuta Capture |
| Solo seguimiento sideral, lunar o solar | Sky-Watcher EQ · Wi-Fi directo y seguimiento | Equipo conectado a la red del módulo |
| Seguimiento y centrado con PulseGuide | ASCOM Alpaca · guiado por imagen y accesorios | Servidor en la MeLE o controlador Alpaca compatible en la red |

**Un solo controlador por puerto.** Si utilizas SynScan, EQMOD u otro programa para manejar el módulo, deja que ese programa controle el puerto y comparte la montura con Capture por Alpaca. Para pasar al modo directo, detén el seguimiento en el controlador anterior, desconéctalo y ciérralo. Si la aplicación está en la MacBook y el puerto está en la MeLE, configura Alpaca en la MeLE. El listado USB solo muestra puertos del equipo local.

### Primera prueba vigilada con una EQM-35

1. Configura la montura en modo ecuatorial con ambos ejes motorizados. Sigue el [manual de la EQM-35](https://inter-static.skywatcher.com/downloads/eqm-35_manual.pdf#page=11) para equilibrarla y hacer la puesta en estación. Revisa topes, trípode y cables. Centra un planeta brillante o la Luna completa, lejos del meridiano. Mantente al alcance de la parada física. En modo directo los contadores indican pasos de motor. Capture no conoce las coordenadas celestes, el estado de aparcado ni el lado del meridiano y no hace apuntado automático ni volteo.
2. En **Equipo**, elige el enlace correcto. En USB usa la velocidad de tu interfaz. Son habituales 115200 bps para USB integrado y 9600 para EQDIR clásico. Un mando compatible debe estar en modo PC Direct. Usa el cable indicado para el módulo. En Wi-Fi confirma la IP privada del adaptador de motores, normalmente `192.168.4.1` en modo punto de acceso, con UDP 11880. Un servidor SynScan o Alpaca utiliza otro protocolo.
3. Elige el hemisferio del lugar de observación y confirma las comprobaciones. **Ver puertos USB** lista posibles adaptadores serie, incluidos los de otros dispositivos. Identifica el correcto en el Administrador de dispositivos de Windows o en Información del Sistema de macOS. Si falta, comprueba el cable de datos y el controlador del adaptador. Usa **Conectar**. La consulta de placa no mueve los motores. Si hay control externo, detén el movimiento desde el programa que lo inició.
4. Abre el mando **Montura** con **M**. Comprueba placa, hemisferio y estado. Selecciona **Lunar** para la Luna o **Sideral** para un planeta. Con los ejes en reposo, cambiar de tasa no inicia el motor. Pulsa **Activar seguimiento** en Capture y verifica la dirección y el movimiento de ascensión recta (AR). Prueba **Parar ejes** y confirma físicamente que la montura se detuvo.
5. Reactiva el seguimiento desde Capture. En **Captura → Timelapse**, elige **Timelapse · un fotograma por toma**, 5 tomas, intervalo de 10 s y la misma tasa en **Seguimiento con montura**. Deja el centrado desmarcado y pulsa **Iniciar timelapse**. Comprueba las cinco salidas y la deriva. Si la dirección, la velocidad o las lecturas son incorrectas, detén los ejes y revisa la configuración antes de probar el guiado.

**Parada y pérdida del enlace.** Al terminar un plan normalmente, el seguimiento continúa. **Cancelar plan** interrumpe las tomas y las correcciones. Si cancelas durante una corrección USB, AR puede quedar detenido. Comprueba el estado en **Montura**. Para detener los movimientos que inició Capture usa **Parar ejes** o **Parar motores**. Desconectar desde la aplicación o cerrarla también solicita la parada. Si se corta el enlace, los motores pueden seguir moviéndose. Ante **Parada sin confirmar**, detén físicamente la montura y comprueba los dos ejes. Solo después marca la confirmación en **Equipo** y pulsa **Liberar conexión sin enviar órdenes**. Vuelve a conectar y repite la comprobación inicial. Nunca dejes el equipo sin supervisión.

Consulta el [protocolo de motores de Sky-Watcher](https://www.skywatcher.com/download/manual/application-development/) y la [guía de conexiones de SynScan](https://inter-static.skywatcher.com/downloads/synscan_app_manual_en_20230525.pdf#page=20). La compatibilidad depende de la placa, el firmware y el adaptador. Esta versión se ha probado con transportes, montura e imágenes simulados. La EQM-35 física sigue pendiente de validación.

## Seguir el objeto con ASCOM Alpaca

- Conecta una montura desde **Equipo** o **Conectar montura**. Alinea y centra el objeto con los controles de la montura. El GOTO, si está disponible, requiere revisión y confirmación por separado.
- En **Seguimiento con montura** selecciona una tasa anunciada por el controlador. Las opciones ASCOM son sideral, lunar, solar y King. Usa **Aplicar tasa** si la tasa difiere de la actual y **Activar seguimiento** si el seguimiento está apagado. Cada acción física requiere una pulsación y se comprueba mediante una lectura posterior. Si el controlador solo permite consultar el estado, activa el seguimiento desde el mando.
- **Sin supervisión** permite capturar sin depender de una montura. En los otros modos, la aplicación comprueba identidad, conexión, aparcado, desplazamiento, seguimiento y tasa antes de cada toma. Durante la sesión también consulta el estado periódicamente. Un cambio de tasa, una desconexión, una parada solicitada, un desplazamiento o una lectura sin confirmar durante 10 s detienen el plan y solicitan cerrar el archivo activo.
- **Cancelar** interrumpe la secuencia. En el visor ampliado con la tecla **H**, usa **Cancelar plan** junto a los controles de grabación, incluso entre tomas. El plan conserva la configuración de seguimiento de la montura. Para desactivarlo usa el mando flotante **Montura** o el controlador físico. La parada de movimientos y el seguimiento son funciones independientes en Alpaca.

## Centrado automático por imagen

Disponible en los dos modos de timelapse. Zenith analiza una copia reducida de la vista previa y conserva los píxeles grabados. Requiere un disco aislado, estable, bien expuesto, con suficiente contraste y completamente dentro del campo. Elige **Planeta**, **Luna** o **Sol**. El ajuste circular utiliza el borde iluminado para estimar el centro incluso con fases parciales. Un campo de detalle lunar, los anillos dominantes, las ocultaciones o las nubes pueden impedir una medición fiable. Este modo no sigue estrellas ni objetos arbitrarios.

**Precaución solar** · Antes de apuntar revisa el filtro solar de apertura completa, adecuado para tu óptica y fijado por delante del objetivo. Protege también el buscador. La aplicación no puede detectar si hay un filtro colocado. Consulta la [guía de seguridad de NASA](https://science.nasa.gov/eclipses/safety/).

### Comprobar la placa

Consulta la versión de firmware en el mando de montura. Las [notas de Sky-Watcher para la placa MC019](https://inter-static.skywatcher.com/downloads/mc019_firmware_v0347a.zip) documentan un error en los pasos por vuelta de Dec de la EQM-35 que se corrigió en 3.15. Capture conserva el seguimiento de base y bloquea el centrado USB en las placas de la serie 3 anteriores a esa revisión. Las versiones 3.46 y 3.47 también corrigieron problemas de guiado con programas de terceros. Comprueba la [compatibilidad del firmware con tu placa](https://skywatcher.com/download/software/motor-control-firmware/) antes de considerar una actualización. Capture no instala firmware.

### Prueba de guiado USB experimental con la EQM-35

1. Completa la prueba de seguimiento anterior por **USB**. Confirma que el mando muestre **Seguimiento activo · AR** y que declinación (Dec) esté en reposo. Usa una cámara real, vista previa activa, exposición corta y fija y encuadre estable. Desactiva **Autocentrado del planeta** para mantener fija la región del sensor (ROI). Deja el disco cerca del centro y con margen en todos los bordes.
2. En el mando pulsa **Centrado por USB · Timelapse** o entra por **Captura → Timelapse**. Repite la configuración de 5 tomas a intervalos de 10 s. Confirma la misma tasa y marca **Centrar con la cámara · USB directo**. Elige el disco que corresponda. Espera el anillo verde, la cruz central y el aviso **listo para calibrar**. Abrir el panel no inicia movimientos.
3. Comprueba que ambos ejes tengan recorrido libre y pulsa **Iniciar timelapse**. La calibración mueve primero AR y después Dec, con ida y vuelta en cada eje. Vigila la montura y la imagen. La primera toma espera a que Capture compruebe la respuesta, el retorno y el centrado. La calibración se repite en cada plan.
4. Comprueba en el visor que el desvío disminuya y que AR recupere su seguimiento después de cada corrección. Si el disco se aleja, hay movimientos inesperados o falta una confirmación, pulsa **Parar motores** y verifica físicamente ambos ejes. Revisa el equilibrado, la holgura, la escala de imagen y el enlace antes de reencuadrar. Mantén visible la ventana y evita modificar el ROI, la cámara o su orientación durante el plan.
5. Revisa los cinco archivos y el informe de **Revisión**. El informe incluye el tipo de conexión, la calibración, la tolerancia y el desvío en píxeles de la imagen de análisis, además de la cantidad de correcciones. Compara la deriva con la prueba sin centrado. Comprueba el seguimiento y detén los ejes al terminar.

**Límites del módulo USB.** La placa debe admitir el [protocolo de motores Sky-Watcher](https://inter-static.skywatcher.com/downloads/skywatcher_motor_controller_command_set.pdf), comunicar la resolución y el reloj de cada eje y confirmar movimientos relativos de baja velocidad. Conectar y seguir en AR no garantiza que la placa permita guiar en ambos ejes. El botón de centrado indica que el enlace USB permite intentarlo. La compatibilidad efectiva se comprueba durante la calibración.

Capture ordena un desplazamiento finito en un solo eje y comprueba el modo, el sentido, la velocidad, el reposo y el contador final. En AR interrumpe brevemente la tasa de base durante una ventana de 800 ms, avanza la distancia calculada y verifica las condiciones de reanudación. En Dec mantiene el seguimiento de AR. Si la respuesta llega tarde, falta el reloj de Dec o el contador no coincide, el plan se interrumpe. Comprueba el estado de los ejes antes de reiniciar. Para seguir solo con la tasa de base, desmarca el centrado y verifica de nuevo el seguimiento.

### Alternativa con ASCOM Alpaca y PulseGuide

1. Revisa los límites, el equilibrio y los cables. Haz la puesta en estación y la alineación conforme al [manual de la EQM-35](https://inter-static.skywatcher.com/downloads/eqm-35_manual.pdf). Conecta la montura con [SynScan Pro](https://www.skywatcher.com/download/software/synscan-app/about/) por un medio compatible con tu equipo. Evita que otro programa envíe pulsos simultáneos.
2. Si el controlador no ofrece Alpaca directamente, en Windows instala la plataforma ASCOM, [SynScan App Driver](https://www.skywatcher.com/download/software/ascom-driver/) y [ASCOM Remote Server](https://ascom-standards.org/help/html/0254d2da-144b-49dd-8172-b03cd8048bec.htm). Configura el telescopio con el driver de la app y arranca el servidor. Para usarlo desde Mac, habilita la interfaz de la red local de confianza en ese servidor y comprueba su puerto. Evita exponer el servidor a Internet.
3. En **Equipo → Buscar en red** selecciona el servidor o escribe su dirección real, por ejemplo `192.168.1.20:11111`. Elige **Buscar equipos → Conectar**. La IP del adaptador Wi-Fi SynScan o el puerto serie de la montura por sí solos no constituyen un servidor Alpaca. Elige la tasa **Lunar** si el controlador la ofrece. Para planetas empieza con la tasa **Sideral**. La opción **Solar** requiere un filtro adecuado antes de apuntar.
4. Con la vista previa física activa, desactiva el autocentrado del ROI y deja el disco cerca del centro con margen. Usa una exposición corta y fija. El anillo verde marca el borde y la cruz el centro del campo. Empieza con 5 fotogramas separados 10 segundos. Marca la opción de centrado, despeja el recorrido y pulsa **Iniciar timelapse**.
5. Zenith mide ambos ejes por separado con pulsos de ida y vuelta de 500 ms, hasta tres por sentido. La captura empieza cuando confirma el retorno y el centro. La calibración se repite en cada plan. Si falla, revisa la holgura, la respuesta del controlador y la exposición. Reencuadra manualmente antes de reiniciar. Evita ajustar o girar la cámara durante el plan.
6. Comprueba las primeras tomas y el espacio de escritura. El informe registra la matriz, la tolerancia en píxeles de la imagen de análisis, el desvío final y la cantidad de pulsos y correcciones. Para interrumpir usa **Cancelar plan**. Si hay una anomalía de movimiento usa **Parar motores** y el mando físico si es necesario. Un pulso ya transmitido puede completar su breve recorrido.

En Alpaca cada pulso dura entre 50 y 500 ms. El guiado nunca recurre a MoveAxis ni repite una orden de resultado incierto.

El soporte depende del controlador y del firmware. Para centrar se necesita un servidor que anuncie CanPulseGuide, confirme IsPulseGuiding y proporcione los estados y la tasa de seguimiento. Se comprueba SideOfPier cuando el controlador lo comunica. Una montura sin esas capacidades puede seguir con su tasa propia según lo que permita. Zenith no calcula efemérides ni realiza un volteo de meridiano. Mantén margen antes del meridiano y supervisa la sesión.

### Límites comunes del guiado

Cada corrección requiere dos imágenes recientes y estables. Se corrige antes de las tomas y durante las pausas. Durante un clip actúa únicamente la tasa de base. Se admiten hasta 20 órdenes de guiado por minuto, incluida la calibración. Si el centrado tarda más que el intervalo, el plan puede omitir marcas. El plan se interrumpe si se pierde la referencia, cambia la conexión, se oculta la ventana, la respuesta es incoherente o cambia el lado del meridiano cuando el controlador lo comunica. La seguridad del recorrido depende de quien supervisa la sesión.
