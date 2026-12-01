# Especificación de producto

Magic Pencil convierte una explicación hablada mientras se usa una web en instrucciones editables para un agente. Sirve tanto para un cambio de tres segundos como para una recorrida con varios bugs, features, mejoras y preguntas.

## Recorrido principal

1. **Grabar con voz.** Abrir el lápiz en la pestaña e iniciar. En el primer uso, autorizar el micrófono. El indicador muestra grabación, tiempo transcurrido, nivel de voz y el botón **Terminar y analizar**. El usuario sigue usando la web. Los clics se observan durante la sesión.
2. **Terminar y analizar.** La extensión conserva el original, dispara el análisis audiovisual y muestra progreso. El usuario puede cerrar el editor y retomar. El modelo escucha cada pedido, lo relaciona con la pantalla y propone momentos de evidencia. El plugin extrae y marca los fotogramas, valida las referencias y redacta toda la lista automáticamente.
3. **Tu recorrida.** Mostrar el número de pedidos y de imágenes, el texto ya redactado y el PDF marcado. Se puede copiar tal cual o editarlo. Al eliminar un tema desde la revisión del plugin, se pueden excluir también sus imágenes antes de generar el par definitivo.
4. **En el agente.** Copiar el texto, descargar el PDF, pegar en el chat elegido, ajustar el pedido y adjuntar el PDF. El agente recibe dos cosas: el alcance escrito y su evidencia visual. La extensión nunca necesita acceso al portapapeles del chat ni permiso para escribir allí.

## Qué identifica

Un tema corresponde a una intención expresada en la voz. Dos pedidos sobre el mismo botón siguen siendo dos temas. Un solo problema puede atravesar varias páginas y necesitar varias imágenes. Un clic ayuda a localizar el elemento. La frase del usuario determina qué quiere. Identificar temas no crea issues en GitHub.

El autor puede pedir algo que aún no existe. En ese caso el PDF muestra el lugar al que se refiere la solicitud. Si el elemento señalado no se puede verificar, el texto conserva la duda. Un silencio largo no recibe tareas inventadas. Si el micrófono está denegado o sin señal, mostrar cómo habilitarlo o volver a grabar el tramo.

## Decisiones de alcance

- Extensión Chrome para capturar producción, previews y localhost sin modificar el sitio. Acceso manual inicial y permiso opcional por origen para mostrar el lápiz al entrar.
- Una sola entrada audiovisual. Las capturas, marcas y borrador de texto son resultados automáticos del análisis. Las correcciones del usuario son opcionales.
- El primer valor termina en el chat del agente, incluso sin repo vinculado. Después se puede conectar GitHub para crear un issue conjunto o por tema y continuar las aclaraciones en su hilo. Lanzar una implementación requiere elección explícita y permisos de escritura.
- Cada equipo aporta una vez el proveedor audiovisual que usa la instalación. Si no está configurado o se quedó sin cuota, mantener la grabación local y ofrecer reintentar cuando vuelva a estar disponible.

## Criterio de salida del piloto

Grabar de verdad un recorrido con cinco pedidos conocidos, incluido un antes y después y una feature sobre un control inexistente. Sin pedir notas ni screenshots, el plugin debe producir cinco bloques correctos, todas las imágenes necesarias y sus referencias válidas. Una segunda persona, desde otro equipo, debe entender y ubicar los cinco cambios usando sólo el texto pegado y el PDF. Probar también un clip con un único pedido, interrupción de red y una edición posterior al pegado. Métricas: cobertura contra el guion humano, afirmaciones inventadas, referencias rotas y tiempo desde detener hasta tener ambos entregables. La medición end-to-end queda pendiente de implementación.
