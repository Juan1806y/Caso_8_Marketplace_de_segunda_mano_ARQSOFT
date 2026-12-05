# Prueba del contrato con un agente

Examen final · Parte B · Grupo 8 · Marketplace de segunda mano

Le dimos el contrato a un agente que no conocía el caso y le pedimos cumplir una tarea en la que algo sale mal. Lo que tuvo que suponer es lo que le faltaba al contrato.

- **Contrato probado:** `docs/openapi.yaml`, versión 1.0.0.
- **Agente:** Astra de GPT, en una conversación nueva, el 30 de noviembre de 2026. Solo recibió el contenido del archivo y la instrucción de abajo; no vio el caso, los ADR ni el repositorio.
- **Resultado:** tres cambios al contrato, que quedó en la versión 1.1.0.

## La tarea

> Camila busca un escritorio de madera en la zona norte por menos de 300.000 pesos y quiere escribirle al vendedor del primero que aparezca. Cuando envía el mensaje, la aplicación no recibe respuesta. Al reintentar, resulta que el artículo se vendió hace unos segundos. Camila quiere saber qué pasó con su mensaje y escribirle al vendedor de otro escritorio parecido.

La elegimos porque junta las dos cosas que pueden salir mal en el paso 2 de nuestro flujo: una respuesta que se pierde y un artículo que se vende mientras la búsqueda todavía lo muestra (el desfase de hasta 5 s que acepta QA-1).

## La instrucción

> Este es el contrato de una API. No tienes más información que este archivo. Para la tarea que sigue, dame: 1) la secuencia exacta de peticiones que harías (verbo, ruta, parámetros, encabezados y cuerpo) y qué harías con cada respuesta posible; 2) la lista de todo lo que tuviste que suponer porque el contrato no lo decía.

## La respuesta del agente

Copiada tal como llegó.

> Para la tarea de Camila, aquí está el detalle que necesitas:
>
> ---
>
> ### 1) Secuencia exacta de peticiones y manejo de respuestas
>
> #### Paso 1: Buscar escritorios de madera en zona norte por menos de 300.000 pesos
>
> - **Petición:**
>   - Verbo: `GET`
>   - Ruta: `/articulos`
>   - Parámetros query:
>     - `q`: "escritorio madera"
>     - `zona`: "norte"
>     - `precioMax`: 300000
>     - `categoria`: `muebles` (suponiendo esta categoría para escritorios)
>     - `orden`: `relevancia` (por defecto)
>     - `pagina`: 1 (por defecto)
>   - Encabezados: ninguno, no requiere sesión.
>
> - **Respuestas posibles:**
>   - `200`: Recibe lista de artículos que cumple filtros.
>     - Si el resultado es vacío, informar que no hay escritorios disponibles en esos filtros.
>     - Si no es vacío, tomar el primer artículo en `resultados[0]` para el siguiente paso.
>   - `400`: Parâmetros inválidos (por ejemplo `precioMax` menor a `precioMin`).
>     - Corregir parámetros y repetir.
>   - `503`: Falló el buscador.
>     - Informar al usuario y pedir que intente más tarde.
>
> #### Paso 2: Intentar escribirle al vendedor del primer artículo encontrado
>
> - **Petición:**
>   - Verbo: `POST`
>   - Ruta: `https://chat.marketplace.example/v1/articulos/{id}/conversaciones` (reemplazando `{id}` con el id del artículo del paso 1)
>   - Encabezados:
>     - `Authorization`: `Bearer <token_de_sesion_de_Camila>`
>     - `Idempotency-Key`: `<UUID_generado_único>`
>   - Cuerpo:
>     ```json
>     { "texto": "Hola, ¿el escritorio sigue disponible? ¿Lo dejas en 220000?" }
>     ```
>
> - **Respuestas posibles:**
>   - `201`: Mensaje guardado con éxito.
>     - Confirmar a Camila que el mensaje fue enviado.
>   - No recibe respuesta o timeout:
>     - Reintentar con la misma `Idempotency-Key` para evitar duplicados.
>   - `409` (ARTICULO_VENDIDO):
>     - Informar a Camila que el artículo ya se vendió y que el mensaje no se guardó.
>     - Pasar al paso 3 para buscar otro escritorio.
>   - `422` (ARTICULO_PROPIO):
>     - No es el caso, porque Camila es compradora.
>   - `401` o `404`: Problemas de sesión o artículo inexistente.
>     - Informar y corregir sesión o id.
>
> #### Paso 3: Buscar otro escritorio parecido
>
> - Repetir paso 1 con mismo o similares filtros (tal vez modificando la búsqueda para excluir el id ya vendido o desplazarse a la siguiente página):
>
>   - Parámetros query (por ejemplo):
>     - Igual que antes, pero con `pagina=2` para obtener otros resultados.
>
> - Manejar respuestas igual que en paso 1.
>
> - Tomar el primer artículo disponible para intentar escribirle al vendedor (volver a paso 2).
>
> ---
>
> ### 2) Supuestos que tuve que hacer porque el contrato no lo dice
>
> - El tipo de token de sesión que tiene Camila y cómo obtenerlo (supongo que ya lo tiene).
> - Qué UUID usar para `Idempotency-Key`, asumo que la app genera uno único por mensaje.
> - La categoría exacta para "escritorio madera" es `muebles` (no está explícito).
> - Cómo la aplicación identifica que un artículo ya no debe ser contactado (en práctica, usar el código `409 ARTICULO_VENDIDO`).
> - Que Camila puede mover páginas en la búsqueda para obtener más resultados.
> - El formato y contenido del mensaje que Camila quiere enviar (lo puse de ejemplo).
> - El manejo de errores específicos y mostrar mensajes útiles al usuario.
> - Supongo que el primer artículo en la lista de búsqueda es el más relevante para Camila.
> - Asumo que la búsqueda sin sesión está permitida y que la escritura requiere sesión (token).
> - No está definido cómo la aplicación detecta y maneja los mensajes duplicados si no hay respuesta (uso la `Idempotency-Key` para evitar duplicados, como dice la documentación).

## Las tres suposiciones que usamos

| Qué supuso el agente | Qué le faltaba al contrato | Qué cambiamos |
|---|---|---|
| «La categoría exacta para "escritorio madera" es `muebles` (no está explícito)», y la mandó como filtro. | El parámetro `categoria` era una lista de cinco palabras sin explicación: no decía qué entra en cada una ni si había que mandarla junto con `q`. Si el agente adivina mal, la búsqueda devuelve una lista vacía con 200 y Camila cree que no hay escritorios. | En `GET /articulos`, `categoria` ahora dice que es opcional, que sin ella `q` busca en todas y que es mejor omitirla que adivinarla. El esquema `Categoria` describe qué entra en cada valor. |
| «No está definido cómo la aplicación detecta y maneja los mensajes duplicados si no hay respuesta.» En su paso 2, además, le dice a Camila que «el mensaje no se guardó» al recibir el 409 del reintento. Acertó, pero lo dedujo: el contrato no lo afirmaba. | La v1 decía que una clave repetida recibe la misma respuesta, pero no decía cómo leer el reintento cuando el primer intento se quedó sin respuesta, que es justo lo que Camila pregunta: qué pasó con su mensaje. Tampoco decía cuánto tiempo vale la clave. | En `POST /articulos/{id}/conversaciones` agregamos el apartado «Si no llega respuesta»: un 201 en el reintento significa guardado una sola vez; un 409 significa que el primer intento no se guardó y el vendedor no recibió nada. La clave se recuerda 24 horas, y un mensaje para otro artículo lleva una clave nueva. |
| Para el «otro escritorio parecido» propuso «excluir el id ya vendido o desplazarse a la siguiente página» y pidió `pagina=2`. También anotó como suposición «que Camila puede mover páginas». | El contrato no decía cómo seguir después de un 409. No existe un filtro para excluir un artículo, y saltar a la página 2 se salta los otros 19 resultados de la página 1, que son los más parecidos. Además, el vendido puede seguir saliendo en la búsqueda hasta 5 s (p95), y un agente que tome otra vez el primero recibe otro 409. | En `GET /articulos` agregamos el apartado «Para ver más resultados o buscar una alternativa»: cómo se pagina con `hayMas`, que no hay filtro de exclusión, y que tras un 409 se repite la búsqueda, se descarta ese `id` y se toma el siguiente resultado de la misma página. |

## Lo que no cambiamos y por qué

- **Cómo se obtiene el token.** Es un vacío real, pero el inicio de sesión no es parte del flujo principal; el contrato ya lo declara como supuesto del equipo. Queda fuera de este contrato.
- **Suposiciones que el contrato sí respondía.** Que la aplicación genera el UUID, que buscar no pide sesión y escribir sí, que el 409 indica que el artículo se vendió y que el orden por defecto es por relevancia estaban escritos en la v1. Que el agente los liste como suposiciones nos muestra que estaban dichos, pero no lo bastante a la vista.
- **El texto del mensaje y cómo mostrar los errores.** Son decisiones de la aplicación, no del contrato.

## Lo que aprendimos de la prueba

El contrato describía bien cada operación por separado y mal el paso de una a otra. Los tres vacíos están en las costuras: qué filtro mandar antes de saber la categoría, qué significa la respuesta de un reintento y qué hacer después de un 409. Una persona lo pregunta; el agente lo supone.

Un dato del cambio es nuevo y es decisión nuestra: las 24 horas que el servicio recuerda una clave de idempotencia. Alcanza de sobra para un reintento por falla de red y acota cuánto crece ese registro, el mismo problema de retención que ya anotamos en el ADR-003.
