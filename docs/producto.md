# Especificación de producto

**Decisión de arranque · 1 de diciembre de 2026.** Empezar con Chrome de escritorio para la persona que mantiene un repo y prueba su propia web o una preview. Queremos que pueda señalar un problema, proponer una capacidad o hacer una pregunta en contexto y continuar la conversación hasta resolverla.

## Qué instalar

| Opción | Qué tiene que hacer el dueño del sitio | Qué hace cada persona que reporta | Dónde gana |
| --- | --- | --- | --- |
| **Extensión Chrome** | Nada para capturar. Vincula el repo cuando quiere publicar desde el lápiz. | Instala una vez. La usa también en localhost y en previews que ya puede visitar. | Equipos técnicos que dan feedback en varios sitios. |
| Script o SDK embebido | Integra, despliega, define quién puede ver el lápiz y relaciona el sitio con su repo. | Entra al sitio y usa el lápiz si está habilitado. | Muchos revisores ocasionales o clientes externos por cada sitio. |
| Página web de grabación | Nada. | Abre otra página, elige qué compartir, vuelve al sitio y después al editor. | Recibir un video puntual mediante un enlace. Falta el lápiz dentro de la página. |
| Bookmarklet | Nada. | Guarda el marcador y lo vuelve a ejecutar. CSP y navegación pueden interrumpirlo. | Pruebas de concepto de texto. |
| Vercel Toolbar / Comments | Habilita la colaboración de Vercel y controla el acceso al despliegue. | Comenta sobre el preview. | Equipo que ya revisa todo dentro de Vercel. Magic Pencil apunta también a producción, localhost y otros hosts. |

La extensión amortiza la instalación en todos los sitios de un mismo revisor. **Cambiar a SDK primero** si, en la prueba con equipos, la mayoría de los reportes esperados viene de invitados que entran una vez y rechazan instalar una extensión. Un enlace de invitación con SDK compartiría editor, formato de evidencia y backend.

## Del primer clic a la entrega

| Momento | Acción visible | Qué queda resuelto |
| --- | --- | --- |
| Primera visita | Instalar desde la tienda. En la página a revisar, abrir Magic Pencil desde Extensiones o la barra. | Se abre el menú sobre esa pestaña. Fijar el icono es opcional. Para el piloto técnico se puede cargar sin empaquetar. |
| Captura | Elegir **Escribir nota**, **Anotar captura** o **Grabar pestaña**. | Borrador local, origen y ruta revisables. Ningún login interrumpe la captura. |
| Exportar recorrida | Revisar los temas y elegir **Exportar recorrida**. | Un prompt con toda la lista y sus archivos de imagen. Funciona sin GitHub. |
| Envío opcional a GitHub | Ingresar el repo una vez. Elegir **Abrir borrador en GitHub**, revisar y publicar allí. | Usa la sesión que el usuario ya tenga en GitHub. Si hay una imagen, descargarla y pegarla o arrastrarla al formulario. También se puede exportar todo. |
| Conexión duradera | Desde el editor, elegir **Conectar GitHub**, autorizar la identidad, elegir los repos de la instalación y confirmar sitio → repo. | Los próximos reportes usan ese destino. Un equipo puede requerir aprobación del administrador. El borrador espera. |
| Uso repetido | Opcionalmente activar **Mostrar siempre en este sitio** y aceptar el permiso del origen. | Lápiz al entrar con conexión vigente. En la revisión aparece **Crear issue** y, al recibir confirmación de GitHub, **Ver issue #N**. |
| Delegación | Tras crear el issue, elegir **Pedir implementación** si el repo tiene un agente compatible conectado. | Enlace a la sesión o al PR cuando exista. Si falla el agente se conserva el issue. |

**Presupuesto de interacción.** Con la extensión instalada y el repo recordado, la meta para una nota es abrir el lápiz, elegir nota y crear el issue desde el editor: tres acciones de producto más la escritura. En modo manual se suma confirmar en GitHub. Primera instalación, permisos del navegador, login, organización y arrastre de archivos se cuentan aparte en la medición real. El dominio se asocia a un repo después de una elección explícita. Las previews y localhost pueden compartir host entre proyectos, por eso el destino siempre es visible y editable.

## Un issue puede ser una conversación de producto

El lápiz acepta bugs, features, mejoras de UX y preguntas. Sugiere un tipo editable y conserva la nota literal. Un bug documenta lo observado y lo esperado cuando se conoce. Una feature describe para quién, qué quiere poder hacer y cómo reconocerá que está lista, siempre que esos datos estén en el pedido. Una pregunta conserva el interrogante y el elemento relacionado. Los datos faltantes pueden quedar como dudas para resolver en el hilo.

Al señalar un elemento o grabar un recorrido se adjunta automáticamente su contexto revisable. Para pedir algo que todavía no existe se puede marcar un contenedor, elegir un área vacía o usar sólo la página. Desde el lápiz, el autor puede leer una pregunta del desarrollador o agente, responderla y añadir evidencia en el mismo issue. Probar con una feature sobre una tabla, una aclaración desde GitHub y una segunda captura desde la preview. Debe quedar un solo issue con las tres intervenciones y sus autores.

## Comportamiento de las tres entradas

- **Nota.** Texto del autor y página de origen. Un texto de una línea ya sirve. El título inicial se deriva de la primera línea y se puede editar. El estado esperado o los pasos se agregan sólo si el autor los aportó.
- **Captura.** Congelar el viewport visible sin el lápiz encima. Lápiz, rectángulo, cobertura opaca y deshacer. Antes de exportar o publicar, mostrar la imagen final aplanada. Al retirar una cobertura en el editor, mostrar de nuevo el original sólo de forma local.
- **Video.** Pestaña actual con narración opcional. Cuenta de tiempo visible, parar, reproducir, descartar y descargar. Sin cámara en la primera versión. Si se deniega el micrófono, ofrecer grabar en silencio. Si no hay voz ni nota, pedir una descripción antes de inferir qué quiere cambiar el autor.
- **Revisión de la recorrida.** Ver un índice de temas y, al abrir cada uno, todas sus imágenes ordenadas, cita, ubicación y dudas. Permitir volver al instante del video, asociar otra captura al mismo tema y corregir el pedido. Al cerrar, exportar el prompt completo y los adjuntos. Publicar en GitHub es una acción separada.
- **Accesibilidad.** Botones con nombre accesible, menú operable con teclado, Escape para cerrar y devolución del foco. Grabación identificada con texto y tiempo. El color acompaña al estado.

## Entregas y criterio de salida

| Entrega | Prueba sobre el producto en funcionamiento |
| --- | --- |
| **1. Una recorrida exportable** · notas y varias capturas sin cuenta | Señalar dos cambios en páginas distintas, adjuntar dos imágenes diferentes al primero y volver a una página anterior. Cerrar, reabrir y exportar. Otra persona recibe el prompt y ubica cada imagen en una máquina distinta. Una imagen quitada no queda en el ZIP ni el PDF. |
| **2. Recorrida grabada** · video, clics, voz y extracción de imágenes | Recuperar un video de varias pantallas y elegir distintos momentos de un mismo pedido. Con el modelo de video del equipo habilitado, comprobar cobertura de todos los pedidos hablados, separar temas y revisar las imágenes contra el original. Sin proveedor, permitir marcar temas manualmente y entregar el mismo paquete. |
| **3. Análisis de video conectado** · temas con evidencia y publicación | Dos usuarios con permisos diferentes ven únicamente los destinos y evidencia autorizados. Un video con dos pedidos da dos temas editables con frames y marcas de tiempo. Reintentar un envío después de un corte entrega el mismo enlace al issue. Un fallo del proveedor del equipo permite exportar el original sin recurrir a una cuenta de Magic Pencil. |
| **4. Agente conectado** · del issue al PR | En un repo de prueba habilitado, un mantenedor pide el arreglo y obtiene una referencia verificable de la sesión o PR. Dos clics no disparan dos trabajos. Una cuenta sin permiso de escritura puede reportar según la política del repo y no puede encargar el arreglo. |

**Métrica principal de la recorrida.** Contra una lista humana de pedidos, medir cuántos temas quedaron representados, cuántos enlaces abren la imagen correcta y qué ambigüedades quedaron visibles. En la primera prueba exigir el 100 % de los pedidos del caso de ensayo y cero referencias rotas. Medir el tiempo hasta que otro agente puede leer el paquete.

**Métrica secundaria para quienes eligen GitHub.** Medir en cinco mantenedores nuevos el tiempo desde abrir la ficha de instalación hasta el primer issue publicado con evidencia utilizable. Registrar clics, avisos del sistema, desvíos y abandono por etapa. Medir por separado el segundo reporte. Umbral propuesto: cuatro de cinco llegan sin ayuda, mediana menor a dos minutos para la primera captura publicada y menos de treinta segundos para una nota repetida. Baseline y resultado pendientes de una implementación y prueba observada. En pilotos locales se puede cronometrar sin instrumentar las páginas de los usuarios.
