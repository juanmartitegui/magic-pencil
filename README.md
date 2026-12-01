# Magic Pencil ✏️

Recorré una web, señalá cambios y llevate **un prompt editable con todos los pedidos y sus imágenes** para tu agente. Cada tema conserva su página, sus citas y las capturas que lo explican. Después podés convertir la recorrida en una checklist, uno o varios issues o una implementación.

**Estado del proyecto:** diseño de producto y arquitectura. Licencia [MIT](LICENSE). La extensión y el servicio todavía están por implementar.

## La experiencia

1. Iniciás una recorrida. Podés grabar la pestaña y sumar notas o capturas en varias pantallas, incluso al volver a una anterior. El material queda en el navegador.
2. Al terminar, revisás el índice de pedidos. Cada tema muestra su cita y una tira de imágenes etiquetadas. Podés corregir, juntar, reordenar o quitar temas.
3. **Exportar recorrida** descarga un ZIP con el prompt y los archivos de imagen. También podés copiar el texto o exportar un PDF con imágenes para agentes que lo admitan. GitHub es un destino opcional después de revisar el paquete.

| 1 · El lápiz sobre una tienda | 2 · La captura antes de publicar |
| --- | --- |
| [Ver la pantalla de captura](https://drive.google.com/file/d/1W-LdAq0ShkS4Omw04Jt-rptPMEqf6tBB/view) | [Ver la pantalla de revisión](https://drive.google.com/file/d/1edswZ05lyOs4XgdYW0wO0T5BYenZeZ7G/view) |

## Para construirlo

- [Especificación de producto](docs/producto.md) · recorridos, alternativas, alcance y pruebas de aceptación.
- [Arquitectura](docs/arquitectura.md) · permisos de Chrome, grabación, evidencia, identidad, Vercel y agentes.
- [Pantallas de referencia](docs/pantallas.md) · estados, controles y originales.
- [Ejemplo de issue y paquete para un agente](docs/ejemplo.md) · qué recibe quien va a trabajar.
- [Fuentes técnicas](docs/arquitectura.md#fuentes-primarias).

El primer piloto se acepta cuando otra persona puede abrir una recorrida exportada, identificar todos los cambios y encontrar sus imágenes sin acceso al navegador original. El contrato de almacenamiento y entrega está en [Recorrida para un agente](docs/recorrida.md).
