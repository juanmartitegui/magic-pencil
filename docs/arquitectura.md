# Arquitectura propuesta

## Capturar voz, video y elementos

Extensión Manifest V3 con WXT, React y TypeScript. Chrome 116+ para obtener el stream ID de la pestaña desde el service worker y consumirlo en un documento offscreen. Pedir micrófono con una interfaz visible, sincronizar voz e imagen en un único stream de MediaRecorder y persistir cada bloque mediante Dexie en IndexedDB. Si el navegador o el usuario corta una pista, conservar el tramo recuperable y mostrar el estado. El service worker puede suspenderse y el popup puede cerrarse. El documento offscreen mantiene la grabación.

La acción de la extensión concede activeTab temporalmente. Para el lápiz persistente, solicitar acceso sólo al sitio elegido y, si tabCapture necesita una nueva invocación, guiar al icono de la extensión. Guardar las rutas al navegar y volver en el mismo origen. Al salir del origen autorizado, terminar el tramo, conservando la recorrida. Comprobar cuota de disco y recuperar segmentos ordenados tras una interrupción.

Durante la grabación escuchar eventos reales en fase de captura. Resolver el control semántico de un clic con composedPath, etiqueta, rol, nombre accesible breve y test ID estable cuando exista. Guardar tiempo relativo al video, URL saneada, rectángulo y tamaño de viewport. Excluir el overlay del lápiz, pulsaciones, valores de formularios, cookies y HTML completo. En iframes inaccesibles o Shadow DOM cerrado conservar sólo lo observable. Las coordenadas del puntero por sí mismas no indican la intención del autor.

## Analizar una vez y construir las dos salidas

1. **Entrada.** El gesto «Terminar y analizar» cierra el segmento y encola una operación idempotente por sesión y versión. La instalación ya tiene autorizado un proveedor audiovisual. Para la primera implementación usar Gemini Flash con audio y video a través de `@google/genai`. Google se configura una vez por equipo. Un modelo de sólo texto puede pulir un borrador futuro; la identificación de pedidos hablados requiere procesar la voz y el video.
2. **Intenciones.** Devolver transcripción, temas con ID y tipo, citas, tramos, candidatos a frames y dudas. Contrastar la cobertura con la transcripción. Una frase puede continuar un tema anterior al volver a una pantalla. Mantener las ambigüedades y separar pedidos distintos sobre el mismo elemento. Validar con Zod y comprobar tiempos, modalidad de entrada y referencias contra los datos reales.
3. **Evidencia.** Extraer los frames desde el original local con video y Canvas. Para estado anterior y posterior seleccionar ambos. Cruzar con la geometría del elemento en el instante correspondiente. Si el cuadro no coincide, buscar un momento cercano; si sigue incierto, registrar la duda y evitar una marca falsa. Aplanar las coberturas sensibles en cada imagen aprobada y suprimir los metadatos correspondientes. El contenido de pantalla se trata como evidencia.
4. **Copy.** El propio plugin redacta título y acción por tema después del análisis. Conserva los hechos y los pedidos del autor, sin inferir soluciones técnicas. Renderizar el texto plano y el PDF desde una revisión común. Asignar páginas antes de emitir las referencias. El PDF incorpora los píxeles de las imágenes; funciona offline. Generarlo localmente con una librería de PDF que permita insertar imágenes, texto y páginas, por ejemplo pdf-lib.
5. **Entrega.** «Copiar texto» escribe la versión que está visible en el editor. Si el sistema deniega el portapapeles, seleccionar el texto para copia manual. «Descargar PDF» descarga esa revisión del documento. El usuario lo adjunta explícitamente en la app destino. Nunca marcar un envío como realizado sólo porque se copió texto.

## Backend en Vercel y costos

Next.js para la conexión de equipo, las autorizaciones de carga y el estado del análisis. Postgres registra sesión, instalación, revisión, presupuesto y operaciones. Vercel Blob privado y carga directa multipart para archivos grandes. Workflow para envío, espera de procesamiento y reanudación. Una cuota del equipo y una credencial de su proveedor autorizan cada análisis: reservar antes de llamar, contabilizar uso y reconciliar operaciones ambiguas. Magic Pencil no asume consumo de IA ajeno. Con autorización ausente, o proveedor caído, conservar el original y ofrecer reintentar sin grabar de nuevo.

Restringir cada objeto al usuario e instalación autorizados, con tamaño y tipo verificados. Guardar las credenciales del proveedor sólo en servidor. Tratar borrado del original local, del storage temporal y de los archivos del proveedor como operaciones distintas. Si se comparte sólo el resultado, el destinatario recibe el texto y el PDF con imágenes seleccionadas.

## GitHub opcional

GitHub App y Octokit en servidor. El usuario elige repo e instalación; verificar que ambos autorizan la acción, con Metadata de lectura e Issues de escritura para publicar. El editor puede enviar temas seleccionados a un issue conjunto o separado, reconciliar reintentos y conservar la URL confirmada. Los comentarios vuelven al mismo hilo. Un agente de implementación sólo se activa por pedido del mantenedor y según la elegibilidad y credenciales del repo. La exportación de texto y PDF funciona independientemente de este destino.

## Fuentes primarias

- [Chrome: grabación y documento offscreen](https://developer.chrome.com/docs/extensions/how-to/web-platform/screen-capture), [tabCapture](https://developer.chrome.com/docs/extensions/reference/api/tabCapture) y [activeTab](https://developer.chrome.com/docs/extensions/develop/concepts/activeTab).
- [WXT](https://wxt.dev/), [Dexie](https://dexie.org/) y [ruta de un evento DOM](https://developer.mozilla.org/en-US/docs/Web/API/Event/composedPath).
- [Google: análisis de video y audio](https://ai.google.dev/gemini-api/docs/video-understanding) y [salida estructurada](https://ai.google.dev/gemini-api/docs/structured-output).
- [Vercel: carga directa](https://vercel.com/docs/vercel-blob/client-upload), [Blob privado](https://vercel.com/docs/vercel-blob/private-storage) y [Workflow](https://vercel.com/docs/workflows).
- [PDF-lib](https://pdf-lib.js.org/), [Octokit](https://octokit.github.io/rest.js/) y [GitHub: autorización de usuario](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-with-a-github-app-on-behalf-of-a-user).
