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
feedback.md
feedback.json
evidencia/T01-a.png
evidencia/T01-b.png
evidencia/recorrida.webm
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
    "frames": ["evidencia/T01-a.png", "evidencia/T01-b.png"],
    "openQuestions": ["¿También pasa en mobile?"]
  }],
  "recording": "evidencia/recorrida.webm"
}
```

El issue publicado contiene el contenido aprobado y enlaces al visor cuando hay servicio conectado. La grabación cruda se excluye salvo elección expresa. La hipótesis sobre qué parte del código falla corresponde a quien investiga el issue.
