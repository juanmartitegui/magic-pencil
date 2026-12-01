# El texto y el PDF marcado

## Forma del texto copiado

Una línea sitúa el repo o proyecto, si el autor lo vinculó. Una instrucción indica que los pedidos vigentes son los del texto editado y que el PDF aporta el contexto visual. Luego se repite este bloque por intención:

```text
T01 · [Tipo] · [Título concreto]
[Acción, pregunta o resultado esperado en palabras claras.]
Evidencia: PDF pág. [N] · [T01-a, T01-b…].
```

El texto incluye una duda sólo cuando falta información que cambia el pedido. Para una pregunta, conservar el interrogante como tal. Si falta una imagen válida, decir qué se pudo comprobar y qué sigue dudoso. [Ejemplo completo de cinco pedidos](ejemplo.md).

## Organización del PDF

Cada tema empieza en una página, con ID, título, cita, tramo de la grabación e imágenes. Cada imagen lleva su propio ID, página web, tiempo y una frase que explica qué muestra. Marcar el control con un rectángulo visible cuando se puede comprobar; agregar zoom o un segundo frame si ayudan a distinguir estados. Si hacen falta más páginas para un mismo tema, paginar antes de generar el texto y referenciar el rango efectivo. El original del video queda fuera del envío.

Los IDs de temas y frames son estables. En el plugin, al excluir un tema o imagen, regenerar el texto y el PDF desde la misma revisión, conservando ediciones del autor y actualizando las páginas. Al editar una copia ya pegada en un chat, el PDF adjunto conserva su contenido y sus IDs. La lista editada determina el alcance: eliminar T03 del chat deja T04 y T05 con sus referencias originales. Para retirar material sensible hay que excluirlo en el plugin y descargar un PDF nuevo.

## Dónde se guarda

Durante la grabación, guardar bloques de video con voz, eventos y geometría en IndexedDB del origen de la extensión. Las imágenes extraídas y el borrador resultante viven allí hasta que se exportan o eliminan. Cerrar y reabrir el editor debe recuperar la sesión. Limpiar el perfil o desinstalar la extensión puede borrar el material local. En el equipo del autor el PDF queda en Descargas o en la carpeta elegida. Se puede abrir sin cuenta ni acceso al equipo original.

Para análisis remoto autorizado, transferir el original al almacenamiento privado y al proveedor del equipo. Mostrar destino y retención real antes del primer envío. Política propuesta para el almacenamiento temporal de la app: eliminar al cerrar la revisión o en 24 horas. Confirmar aparte la retención del proveedor. Borrar originales remotos no debe romper un PDF ya descargado.
