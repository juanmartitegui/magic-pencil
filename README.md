# Magic Pencil ✏️

Un lápiz para señalar algo en una web y convertirlo en un issue de GitHub que alguien pueda resolver. Sirve para escribir una nota, marcar una captura o grabar una pestaña mientras explicás qué pasa.

**Estado del proyecto:** diseño de producto y arquitectura. Licencia [MIT](LICENSE). La extensión y el servicio todavía están por implementar.

## La experiencia

1. Abrís el lápiz en la página que estás probando. Podés empezar sin cuenta y sin cambiar el código del sitio.
2. Señalás un elemento, explicás un problema o pedís una feature. El borrador queda en tu navegador, incluso si cerrás el editor.
3. Revisás qué se va a compartir. Podés exportarlo para tu agente, abrir un borrador en GitHub o publicar en un repo conectado. Podés leer y responder aclaraciones en el mismo issue. Una implementación por agente es opcional y termina en una propuesta revisable.

| 1 · El lápiz sobre una tienda | 2 · La captura antes de publicar |
| --- | --- |
| [Ver la pantalla de captura](https://drive.google.com/file/d/1W-LdAq0ShkS4Omw04Jt-rptPMEqf6tBB/view) | [Ver la pantalla de revisión](https://drive.google.com/file/d/1edswZ05lyOs4XgdYW0wO0T5BYenZeZ7G/view) |

## Para construirlo

- [Especificación de producto](docs/producto.md) · recorridos, alternativas, alcance y pruebas de aceptación.
- [Arquitectura](docs/arquitectura.md) · permisos de Chrome, grabación, evidencia, identidad, Vercel y agentes.
- [Pantallas de referencia](docs/pantallas.md) · estados, controles y originales.
- [Ejemplo de issue y paquete para un agente](docs/ejemplo.md) · qué recibe quien va a trabajar.
- [Fuentes técnicas](docs/arquitectura.md#fuentes-primarias).

El primer piloto asocia cada pedido a su página y a los controles señalados. Usa el modelo local de Chrome cuando está disponible y una plantilla en los demás equipos. El autor revisa, publica y puede continuar la conversación desde el lápiz. Para procesamiento remoto, el administrador conecta la cuenta de IA de su equipo una sola vez. El video con voz puede analizarse con Gemini o exportarse al agente del equipo.
