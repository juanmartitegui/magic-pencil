# Recorrida para un agente

Un borrador puede contener varios videos, capturas y notas de una misma revisión. La unidad que recibe el agente es la recorrida completa. Un pedido puede comparar varias pantallas o reaparecer al volver atrás; cada imagen mantiene su propia página y momento.

## Dónde queda cada cosa

| Momento | Lugar y contenido | Quién puede abrirlo |
| --- | --- | --- |
| Captura | IndexedDB del perfil de Chrome, dentro de la extensión: video original por bloques, capturas originales, marcas, clics y notas. | El autor desde la extensión, incluso tras cerrar el editor. Limpiar el perfil o desinstalar puede eliminar el borrador. |
| Revisión | En el mismo almacenamiento local se guardan los temas y cada imagen seleccionada o extraída del video. Se aplana una copia con los datos tapados. | El autor puede comparar el frame con el original, corregir y descartar. |
| Entrega | ZIP en Descargas o en la carpeta elegida en Chrome. Contiene Markdown, JSON y archivos de imagen. Un PDF con las imágenes insertadas ofrece una entrega de un solo archivo. | El destinatario puede abrir la copia aunque esté en otra máquina, sin Chrome, cuenta ni acceso al repo. |
| Análisis remoto elegido | Sólo con proveedor y almacenamiento habilitados por el equipo, el original se sube a almacenamiento privado y al proveedor autorizado. Mostrar su retención al enviar. | Equipo autorizado. El original alojado se elimina al terminar la revisión o tras 24 h según la política propuesta; la retención efectiva del proveedor debe mostrarse por separado. |

En una instalación sin nube, se pueden señalar temas durante la recorrida o al reproducirla, agregar notas y seleccionar imágenes manualmente. El agente del equipo puede recibir el video si el autor lo incluye. Para identificar automáticamente cada pedido hablado se necesita el analizador de audio y video habilitado. El simple registro de clics por sí solo no revela la intención.

## Qué viaja

- **feedback-prompt.md** contiene instrucciones al agente, resumen del recorrido, índice editable, pedidos, preguntas del autor y dudas. Cada tema identifica tipo, cita o nota literal, página, tramo y todas las imágenes aprobadas. El prompt invita al agente a resumir, aclarar dudas y acordar cómo procesar la lista antes de ejecutar.
- **feedback-pegar.md** contiene la versión compacta para el chat y enumera las imágenes que acompañan al texto. Copiar texto no adjunta los archivos.
- **imagenes/** contiene un archivo real por imagen seleccionada, como T01-a.png y T01-b.png. Un tema puede usar una vista general, un detalle, un antes y un después. Capturas tomadas a mano y frames del video pueden convivir. Para una idea sin evidencia visual se indica «sin imagen»; un frame dudoso se identifica como tal.
- **feedback.json** conserva los IDs, el orden de temas, los tiempos y las asociaciones. El Markdown y el PDF se producen a partir de la misma revisión aprobada. **original/** se incluye únicamente al elegir adjuntar el video sin editar.
- Al exportar, verificar que cada referencia tenga un archivo legible y que el ZIP y el PDF incluyan sólo evidencia seleccionada y revisada. Revisar que las frases relevantes de la transcripción queden en un tema, una pregunta o una duda. Permitir reordenar temas sin romper IDs ni mezclar imágenes.
- Para un agente local, descomprimir el ZIP y darle la ruta de feedback-prompt.md. En un chat que admita imágenes, pegar el prompt y adjuntar todos los PNG del paquete. Si admite PDF con lectura visual, se puede adjuntar un solo PDF. La lectura de ZIP o de imágenes dentro de PDF depende del cliente.

## Caso de aceptación

Una recorrida ficticia contiene una feature de exportar pedidos filtrados y un bug de conservación del filtro al volver desde el detalle. Aparecen en la misma lista de pedidos, pero expresan intenciones independientes. La feature usa dos imágenes y el bug compara otras dos. La entrega conserva dos temas, cuatro archivos bien referenciados y una pregunta sobre qué columnas exportar. Un agente en otra máquina debe poder explicar los dos pedidos e identificar qué cambió entre las dos últimas imágenes sin volver a ver el video.
