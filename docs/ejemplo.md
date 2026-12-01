# Ejemplo de entrega

Caso ficticio de la tienda Patio. Este ejemplo muestra qué datos necesita quien recibe el issue.

## El botón «Agregar al carrito» deja el carrito vacío

**Página:** `https://patio.example/plantas/monstera`

**Destino elegido:** `patio/tienda`

**Pedido del autor**

«Hice clic en Agregar al carrito y el carrito siguió vacío. Quiero que se agregue la planta».

**Evidencia**

00:08–00:14 · la grabación muestra la ficha de Monstera y un clic en el botón. En 00:14 se ve «Carrito (0)». La captura T01-a identifica el botón. T01-b muestra el contador posterior.

**Criterio de aceptación confirmado por el autor**

Desde un carrito vacío, al agregar una Monstera se ve una unidad en el carrito.

**Duda abierta**

El video muestra una sesión de escritorio. No hay evidencia sobre mobile.

## Lo que recibe el agente local

El ZIP contiene los siguientes archivos cuando el autor aprueba ambas imágenes y el video. Un reporte de texto sólo necesita los archivos Markdown y JSON.

```text
feedback-prompt.md
feedback-pegar.md
feedback.json
imagenes/T01-a.png
imagenes/T01-b.png
original/recorrida.webm
```

El Markdown enlaza a los archivos relativos. El JSON usa el mismo ID para el mismo tema y expresa los tiempos en milisegundos. Por ejemplo:

```json
{
  "schemaVersion": 1,
  "feedbackId": "example-patio-001",
  "mode": "video",
  "page": "https://patio.example/plantas/monstera",
  "repository": "patio/tienda",
  "topics": [{
    "id": "T01",
    "type": "bug",
    "startMs": 8000,
    "endMs": 14000,
    "quote": "Hice clic en Agregar al carrito y el carrito siguió vacío. Quiero que se agregue la planta",
    "frames": ["imagenes/T01-a.png", "imagenes/T01-b.png"],
    "openQuestions": ["¿También pasa en mobile?"]
  }],
  "recording": "original/recorrida.webm"
}
```

El issue publicado contiene el contenido aprobado y enlaces al visor cuando hay servicio conectado. La grabación cruda se excluye salvo elección expresa. La hipótesis sobre qué parte del código falla corresponde a quien investiga el issue.

## Una feature y su aclaración

En una preview de Patio, el autor navega de «Pedidos» a un detalle y vuelve con el botón Atrás. Señala la barra de la tabla y dice «Quiero descargar estos pedidos en CSV». El lápiz prepara el título **Exportar pedidos a CSV**, incluye la ruta `/admin/pedidos` y vincula el pedido a la barra que existe hoy. El botón Exportar todavía no existe.

| Tiempo | Página | Contexto observado |
| --- | --- | --- |
| 00:02 | /admin/pedidos | Clic en el enlace «Ver pedido». |
| 00:06 | /admin/pedidos/ejemplo | Se abre el detalle. |
| 00:09 | /admin/pedidos | Vuelta a la lista. |
| 00:12 | /admin/pedidos | Selección de la barra con rol toolbar y test ID ficticio `orders-toolbar`. |

El desarrollador pregunta en GitHub «¿Exportamos todo o sólo los resultados filtrados?». El autor lee la pregunta en el lápiz y responde «Sólo los filtrados, con las columnas que estoy viendo». Esa respuesta queda como comentario en el mismo issue y aporta el criterio de aceptación. Cuando hay una preview nueva, puede volver a ese hilo y adjuntar otra captura.
