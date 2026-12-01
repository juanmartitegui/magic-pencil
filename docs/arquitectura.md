# Arquitectura propuesta

**Decisión.** La captura pertenece al navegador. El servidor interviene cuando el autor elige analizar o compartir. La extensión debe seguir sirviendo como herramienta local aunque el operador no configure un backend.

## Stack del piloto y credenciales

| Pieza | Elección | Responsabilidad |
| --- | --- | --- |
| Extensión | WXT, React y TypeScript | Empaquetar Manifest V3 y compartir componentes entre lápiz y editor. |
| Captura y almacenamiento local | APIs de Chrome, Canvas 2D, MediaRecorder y Dexie sobre IndexedDB | Capturar la pestaña real, dibujar y tapar datos, guardar borradores y bloques de video. |
| Servicio | Next.js en Vercel, Postgres y `@vercel/blob` | Autenticar, vincular el repo y servir la evidencia privada. Incorporar Workflow para el análisis largo de video. |
| Análisis | Chrome Prompt API (Gemini Nano) y Zod. Opcionales por equipo: DeepSeek Flash para texto o Gemini Flash mediante `@google/genai` para video con voz. | Validar el resultado contra el tipo de pedido, los elementos observados y las referencias de evidencia. |
| Issues | Octokit y GitHub App | Publicar el título y el Markdown aprobados con la identidad autorizada, guardar y devolver la URL del issue. |

**Quién paga y qué se instala.** Presupuesto de inferencia de Magic Pencil para terceros: USD 0. Para una nota y el contexto de los elementos, probar `LanguageModel.availability()` en el editor de la extensión con el idioma y las modalidades que se van a usar. Si el modelo está listo, redacta en el dispositivo. Si necesita descargarse, la descarga es opcional y el usuario puede preparar el ticket de inmediato con una plantilla. Aplicar la misma salida cuando el equipo sea incompatible, la respuesta sea inválida o demore demasiado. La plantilla conserva nota, URL, elementos y evidencias. El procesamiento local del piloto admite texto y metadatos de clic, y adjunta las imágenes revisadas. La evaluación visual local es una capacidad a probar aparte.

**Nube opcional por equipo.** Quien administra una instalación puede conectar una credencial propia de DeepSeek para redactar desde texto y contexto de interfaz, o de Google para analizar el video y su audio. Un equipo con Google puede usar el mismo proveedor para texto. Un solo proveedor alcanza para activar la función que cubre. Secreto cifrado por instalación, selección y presupuesto explícitos, sin credencial compartida de respaldo. El backend verifica la pertenencia al repo antes de cada uso, reserva presupuesto de esa instalación, contabiliza el costo y deja rotar o revocar la clave. Los integrantes sólo conectan GitHub. Si no hay proveedor para video, conservar la grabación, los clics y la posibilidad de exportarlos al agente del equipo. Gastos de Vercel, almacenamiento y transferencia son independientes: para el piloto público, el modo local exporta adjuntos o permite agregarlos al formulario de GitHub; habilitar media alojada sólo para instalaciones con almacenamiento y cuota asignados.

**De la página al ticket.** Al empezar la nota o congelar la imagen, guardar la URL del documento activo en ese instante. Para video, guardar también los cambios de ruta con tiempo. Conservar de base origen y ruta, retirar credenciales, parámetros y fragmento, y permitir editar rutas sensibles o incluir sólo un parámetro o una ruta hash necesarios. Mostrar la URL final al autor. El servidor usa esa referencia tal cual en el issue. El modelo recibe la evidencia elegida y el contexto de página aprobado; no necesita abrir la URL, acceder al sitio privado ni recibir cookies. Si no hay evidencia para el resultado esperado, dejar una pregunta. Renderizar a Markdown el resultado validado y permitir editar antes de publicar.

**Prueba del primer corte.** Sobre una preview autenticada, escribir «acá hago clic en pagar y me vuelve al carrito», adjuntar una captura y elegir preparar el ticket. Esperamos un título concreto, la URL revisada, el resultado observado y una referencia válida a la imagen. Rechazar una causa técnica inventada. Al confirmar, comprobar el issue en el repo y verificar que jamás se pidió una clave al reportante. Probar el flujo también en una máquina incompatible con Nano y sin credencial del equipo: entrega inmediata con plantilla, mismo contexto y cero llamadas de inferencia remota. Repetir con una solicitud de feature y verificar que el issue describe la capacidad pedida.

Referencias de las bibliotecas: [WXT](https://wxt.dev/), [Dexie](https://dexie.org/), [SDK de Google para video](https://ai.google.dev/gemini-api/docs/video-understanding), [salida estructurada](https://ai.google.dev/gemini-api/docs/structured-output) y [Octokit](https://octokit.github.io/rest.js/).

## 1. Extensión y permisos

Usar TypeScript, Manifest V3 y una página de revisión propia de la extensión. Un content script monta el lápiz en Shadow DOM para aislar los estilos. El service worker coordina acciones. El editor y el grabador viven fuera del documento del sitio.

| Necesidad | Implementación | Límite que afecta a la UX |
| --- | --- | --- |
| Abrir el lápiz ad hoc | Acción de la extensión, `activeTab` y `scripting` sobre la pestaña invocada | Chrome concede acceso temporal tras un gesto. En páginas internas o restringidas, explicar la limitación. |
| Mostrar el lápiz automáticamente | Permiso opcional solicitado para el host elegido, script registrado dinámicamente, asociación al origen exacto y sesión válida | El permiso de host puede abarcar varios puertos. La asociación incluye esquema, host y puerto. Al desconectar o revocar, quitar el script y ocultar el lápiz existente. |
| Captura visible | Ocultar overlay, esperar repintado, verificar que la pestaña objetivo siga activa en su ventana y usar `tabs.captureVisibleTab`. Descartar si cambia la pestaña durante la operación. Escalar anotaciones según las dimensiones reales del bitmap. | El permiso de un solo host que muestra el lápiz no sustituye la invocación requerida para una captura. Desde un lápiz persistente, si falta el permiso temporal, guiar al icono de la extensión para completar el gesto. |
| Video y voz opcional | Chrome 116+ para obtener el stream ID de la pestaña invocada y consumirlo en un documento offscreen. Capturar video con `tabCapture`, voz opcional vía `getUserMedia` y grabar con `MediaRecorder`. Solicitar micrófono desde una interfaz visible. | El popup puede cerrarse y el service worker dormir. Ninguno es el dueño del stream. Si falta la invocación de la extensión, pedirla antes de iniciar. Probar el flujo desde el lápiz persistente con permisos recién concedidos. |

**Evidencia de elementos.** La extensión registra automáticamente clics durante una captura activa. En modo selección, el clic elige un elemento sin ejecutar su acción; en grabación, observar sin interferir con la página. Fuera de una sesión no se registra actividad. Usar un listener en fase de captura antes de que el sitio reemplace el DOM, ignorar el propio lápiz y resolver el control semántico más cercano en `event.composedPath()`. Así un clic en el SVG de un botón puede referenciar el botón. Guardar por evento un ID, ruta saneada, tiempo, etiqueta, rol, nombre accesible corto, test ID o selector estable si existe, rectángulo y viewport. Si falta identificador estable, dejar esa parte vacía. Excluir valores de campos, pulsaciones, cookies, HTML completo y atributos fuera de la lista permitida. Permitir quitar o editar etiquetas y eventos antes del envío. Una cobertura sobre la imagen también debe retirar del paquete los metadatos de elementos que solape. Probar navegación atrás/adelante y asociar cada evento a su página en ese instante. En Shadow DOM cerrado o iframe inaccesible registrar únicamente lo observable.

Guardar durante la grabación los clics en el documento superior con tiempo relativo, coordenadas CSS, viewport y escala. Normalizar al rectángulo de captura para vincularlos al frame. Si cambia el viewport, guardar su nueva geometría. En iframes sin acceso o páginas donde se pierde el permiso, marcar hueco de evidencia. El clic registrado prueba dónde se hizo clic. Sólo la voz, la nota o la selección del autor indican a qué se refería.

**Persistencia local.** IndexedDB del origen de la extensión, con un ID por borrador. Guardar bloques de MediaRecorder con número de secuencia y MIME real. Objetivos del piloto: cinco minutos o 100 MiB, lo que llegue primero. Estimar espacio al empezar, guardar durante la grabación y detenerse al alcanzar el límite. Finalizar al cerrar la pestaña o al cambiar a otro origen. Probar contenedores truncados tras un cierre brusco y ofrecer los bloques recuperables si el archivo quedó incompleto. La migración del esquema preserva borradores. Borrar o exportar desde el editor. Desinstalar la extensión puede eliminar esos datos.

## 2. Un paquete que se pueda usar sin Magic Pencil

Cada borrador tiene `schemaVersion`, `feedbackId`, origen y ruta revisados, modo, nota literal y evidencia identificada por nombre. Un tema de video contiene tipo, cita, inicio y fin en ms, referencias a frames y dudas. Se distinguen texto del autor, observación visual y corrección posterior. La fecha técnica, navegador y viewport son opcionales y visibles en la revisión.

**Exportar para agente** descarga un ZIP con `feedback.md`, `feedback.json` y `evidencia/`. La captura exportada está aplanada con las coberturas aplicadas. Para video, el autor elige incluir el original local: tachar un frame no protege los demás frames ni la voz. **Copiar texto** copia el Markdown y avisa cuando quedan adjuntos por descargar. Un agente local puede abrir el ZIP descomprimido. Para un agente web se adjuntan los archivos admitidos por ese servicio. [Ejemplo](ejemplo.md).

**Issue manual.** Abrir el formulario `/issues/new` con título y cuerpo mediante parámetros codificados. Mostrar el destino. Para contenido sensible o largo, copiar el cuerpo y abrir el formulario limpio para pegarlo; los parámetros pueden quedar en historial. Los binarios se descargan por separado para adjuntarlos en GitHub. El estado local al abrir el formulario es «Borrador abierto». El usuario confirma la publicación en GitHub.

## 3. Servicio opcional en Vercel

Una sola aplicación Next.js para conexión, revisión de evidencia alojada y API. Postgres guarda instalaciones, asociaciones origen–repo, borradores alojados y operaciones. Vercel Blob privado guarda media autorizada. Usar el almacenamiento del navegador para el piloto y agregar estos componentes al habilitar la conexión. El operador puede reemplazar el almacenamiento por uno compatible con S3; el formato exportado es público. Extensión, aplicación, trabajador y contratos se distribuyen bajo MIT. Los costos de hosting, inferencia y agentes pertenecen a la instalación que los habilita.

**Identidad y repo.** Una GitHub App para todos los usuarios del servicio alojado. Separar instalación en repos seleccionados y autorización del usuario; combinar ambas en la vuelta de GitHub cuando sea posible. El callback HTTPS valida estado de un solo uso, liga instalación, identidad y flujo de extensión, y entrega un código de intercambio temporal vinculado al cliente. Secretos y tokens de GitHub quedan en el servidor. La extensión recibe una sesión revocable. Derivar repos elegibles de la intersección entre instalación y usuario y verificar acceso al ejecutar cada envío. El operador self-hosted configura una GitHub App propia. En producción conviene ofrecer registro vía manifest para reducir campos manuales.

**Permisos iniciales de la app.** Metadata de repositorio en lectura e Issues en escritura. Al enviar, usar credencial en nombre del usuario para respetar sus permisos; el backend nunca acepta como autoridad un `repoId` informado sólo por el navegador. Verificar firma y entrega de webhooks de desinstalación/cambio de repos, revocar asociaciones y sesiones afectadas. GitHub puede tener Issues deshabilitado o exigir aprobación de la organización. En ambos casos preservar la exportación local.

**Camino de un video conectado:**

1. En revisión se elige «Analizar video». Mostrar quién lo procesa, tiempo de retención y estimación contra el presupuesto del operador. Requerir autorización antes de subir el original.
2. El servidor valida usuario, repo, tipo, tamaño y presupuesto. Emite autorización acotada a una ruta privada aleatoria del borrador. El navegador sube directo a Blob, en multipart si corresponde. El archivo grande nunca atraviesa el body de una Function.
3. Al finalizar, el servidor verifica ruta, dueño, tamaño y tipo real; registra una operación durable. Separar los pasos de envío al proveedor, consulta de estado, validación y presentación. Un webhook autenticado o una reanudación programada completa el trabajo. En Vercel, usar Workflow para los pasos. No mantener una petición abierta mientras analiza el video.
4. Para la primera implementación, extraer los frames pedidos desde el video local con un elemento de video y canvas en la página de revisión. Si faltan timestamps navegables, crear y guardar miniaturas con tiempo durante la grabación. Si se cerró el editor, reanudar al abrir el borrador. Así el backend no necesita empaquetar FFmpeg para mostrar evidencia del piloto.
5. El editor presenta temas y frames para corregir, cubrir o excluir. Al publicar se suben únicamente los derivados aprobados y se crea el issue con texto y enlaces estables al visor. La ruta del visor autentica y vuelve a comprobar acceso al repo para los adjuntos privados. Evitar URLs firmadas que expiren dentro de un issue. Mostrar la visibilidad pública del texto cuando corresponda y mantener privados los originales.
6. Política inicial propuesta: eliminar originales alojados al finalizar la revisión o tras 24 h, incluidos los del proveedor cuando su API lo permita. Exigir que el adaptador documente su retención efectiva antes de habilitarlo. Conservar los derivados vinculados al issue hasta eliminación explícita o desconexión según política visible del operador. Un enlace a evidencia eliminada muestra ese estado. La copia local queda bajo control del autor.

**Operaciones.** `POST /drafts` registra el borrador remoto; `POST /drafts/:id/uploads` autoriza un objeto; `POST /drafts/:id/analyze` devuelve un job; `GET /drafts/:id` recupera el progreso; `POST /drafts/:id/publish` recibe la revisión aprobada y devuelve la URL confirmada del issue. `POST /issues/:id/agent-runs` queda para la integración opcional. Aplicar cuotas por instalación y usuario al crear trabajos. Las credenciales de inferencia opcionales pertenecen al equipo que las conecta y se guardan en el servidor.

**Reintentos.** Clave única por repo, borrador, revisión y operación. Guardar estado y marcador estable en el cuerpo del issue. Si GitHub pudo aceptar el POST pero se perdió la respuesta, reconciliar contra issues recientes del repo, incluidos los cerrados, antes de repetir. Ante un resultado ambiguo, mantener «Verificando envío» con recuperación manual; nunca duplicar por un timeout. Reanudar las partes faltantes de una carga. Un fallo de análisis conserva nota, originales locales y opción de edición manual.

## 4. Del video a un issue fiel

El analizador recibe audio y video. Devuelve un tema por pedido, cita con tramo, frames candidatos y dudas. Un segundo paso contrasta cada pedido con la transcripción, revisa si dos pedidos quedaron fusionados y valida que cada frame muestre lo señalado. Verificar tiempos contra la duración efectiva. Una pantalla puede mostrar la palabra «Comprar» sin que el autor haya pedido tocar ese botón.

Usar las marcas de clic reales si están disponibles. Si el usuario sólo apuntó, no colocar una flecha inventada. Mostrar el frame con su contexto, permitir ajustar la marca y dejar la referencia como dudosa si la imagen no alcanza. Revisar datos visibles y transcripción antes del issue. Ejecutar el análisis sin herramientas de publicación; el texto de pantalla y el audio se tratan como evidencia citada.

El analizador remoto de video es optativo por instalación. Comprobar que el adaptador pueda escuchar y ver una grabación de control en español antes de habilitarlo. La extensión describe qué material sale del navegador al elegir el análisis remoto. El modo local y el de nube usan el mismo contrato de evidencia.

## Conversación sobre el mismo issue

GitHub conserva la conversación. El borrador local guarda el identificador estable del repo y del issue devuelto por GitHub. Al abrir el panel, listar los comentarios actuales con Octokit. Para el piloto, refrescar mientras el panel está abierto y al recuperar foco. Quien responde desde el lápiz ve el destino y envía un comentario al mismo issue con su identidad autorizada. Mantener la respuesta en borrador si pierde acceso; reconciliar por ID de operación si la red se corta. Indicar estado abierto/cerrado y comentarios bloqueados según GitHub. Una respuesta a una pregunta no inicia automáticamente un trabajo de agente. Para pedir cambios en una preview ya entregada, elegir el issue vinculado, adjuntar otra captura y continuar el hilo. Los comentarios de agentes, autores y mantenedores conservan su autoría.

## 5. Del issue al arreglo

Primer destino propuesto: GitHub Copilot cloud agent para repos que ya lo tienen habilitado. Comprobar elegibilidad y permiso de escritura del usuario. Botón separado **Pedir arreglo** después del enlace al issue, con opción de activarlo por repo en una etapa posterior. Enviar el issue aprobado, indicar la rama base y pedir un PR con verificación. Una imagen privada requiere un mecanismo de lectura autorizado para ese agente; si falta, adjuntar sólo el texto aprobado y señalar la limitación antes de lanzar.

La API de tareas está en preview y requiere un token en nombre del usuario. Verificar permisos adicionales con el endpoint vigente al habilitar la integración. Reconciliar el identificador de la sesión antes de reintentar. Estados visibles: solicitado, en curso, PR disponible, fallo o resultado desconocido. El PR se revisa por el flujo normal del repo. El paquete exportable sirve para agentes alternativos sin habilitar Copilot.

## Pruebas que despejan el riesgo técnico

- Perfil limpio de Chrome: probar nota, captura y video desde el icono y desde el lápiz persistente. Registrar cada gesto real, incluida la concesión del micrófono. Verificar que un sitio ajeno sigue sin lápiz.
- Grabar una SPA y una navegación completa; mover la ventana a un monitor con otra escala; cambiar de pestaña durante la captura. Inspeccionar encuadre, clics anteriores y audio.
- En video con dos pedidos verbales y un elemento ambiguo, exigir dos temas trazables, una duda visible y cero citas inventadas. Comparar contra una revisión humana, incluida una sesión sin voz.
- Reproducir caída de red, entrega duplicada, revocación de instalación y borrado de media. Comprobar ausencia de issues duplicados y acceso denegado a evidencia desde otra cuenta.
- Medir tiempo hasta el primer issue junto con las pruebas de [producto](producto.md). Probar distribución de piloto sin empaquetar y distribución normal por tienda por separado.

## Fuentes primarias

- [Chrome Prompt API, requisitos y detección de disponibilidad](https://developer.chrome.com/docs/ai/prompt-api), [tarifas de DeepSeek](https://api-docs.deepseek.com/quick_start/pricing/) y [tarifas de Gemini](https://ai.google.dev/gemini-api/docs/pricing).
- [Ruta de un evento DOM](https://developer.mozilla.org/en-US/docs/Web/API/Event/composedPath) y [API de comentarios de issues](https://docs.github.com/en/rest/issues/comments).

- [Chrome · activeTab](https://developer.chrome.com/docs/extensions/develop/concepts/activeTab) y [permisos opcionales](https://developer.chrome.com/docs/extensions/develop/concepts/declare-permissions).
- [Chrome · captura visible](https://developer.chrome.com/docs/extensions/reference/api/tabs#method-captureVisibleTab), [grabación y documento offscreen](https://developer.chrome.com/docs/extensions/how-to/web-platform/screen-capture) y [tabCapture](https://developer.chrome.com/docs/extensions/reference/api/tabCapture).
- [Chrome Web Store · proceso de revisión](https://developer.chrome.com/docs/webstore/review-process). La publicación de la tienda tiene un ciclo propio.
- [GitHub · formulario de issue por URL](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue#creating-an-issue-from-a-url-query), [creación por REST](https://docs.github.com/en/rest/issues/issues#create-an-issue) y [autorización de usuario para GitHub Apps](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-with-a-github-app-on-behalf-of-a-user).
- [GitHub · registro desde un manifest](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app-from-a-manifest) y [API de Copilot cloud agent](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-via-the-api).
- [Vercel · cargas directas](https://vercel.com/docs/vercel-blob/client-upload), [Blob privado](https://vercel.com/docs/vercel-blob/private-storage), [Workflow](https://vercel.com/docs/workflows) y [Comments](https://vercel.com/docs/comments).
