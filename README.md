# Marketplace de segunda mano · Grupo 8

Arquitectura de Software · UFPS · 2026-II · Ing. Daniel Andres Esteban

Plataforma regional de compraventa de artículos usados que conecta a compradores y vendedores de la misma zona; la venta y la entrega ocurren en persona, fuera del sistema.

## Examen final: el contrato del flujo

Escribimos qué viaja por la flecha entre quien usa el sistema y la API: el contrato del flujo «marcar un artículo como vendido», sin implementación.

| Entregable | Qué tiene |
|---|---|
| [docs/openapi.yaml](docs/openapi.yaml) | Seis operaciones en OpenAPI 3.1. El recurso que no es una tabla es `/articulos/{id}/venta`: un hecho del negocio que se crea al marcar vendido y se deshace al reactivar. Las dos reglas de negocio están en las descripciones de `POST /articulos/{id}/conversaciones` y `POST /articulos/{id}/venta`. Captura de editor.swagger.io: `docs/openapi-swagger.png` |
| [docs/prueba-contrato.md](docs/prueba-contrato.md) | La tarea, la respuesta del agente y los tres cambios que llevaron el contrato de la versión 1.0.0 a la 1.1.0 |
| [docs/cierre.md](docs/cierre.md) | La decisión que tomaríamos distinto (ADR-001) y el atajo que queda (ADR-003) |

**Video del examen final:** https://www.youtube.com/watch?v=yh5_ZKNdgtE 

| Integrante | Código | Parte del video | En el repositorio |
|---|---|---|---|
| Alison Brigitte Martinez Machado | 1152299 | 1 · El flujo y los recursos | Actualización del flujo y revisión de que las operaciones salgan de él |
| Juan David Ortiz Cano | 1152298 | 2 · Una operación completa | `docs/openapi.yaml` |
| Jorge Andres Forero Serrano | 1152328 | 3 · Las reglas y la prueba | `docs/prueba-contrato.md` |
| Maria Fernanda Corzo Castro | 1152300 | 4 · La mirada atrás | `docs/cierre.md` |
| Sarith Valentina Parada Ramón | 1152253 | No habla | Vista de contenedores actualizada y captura de editor.swagger.io |
| Viviana Katherine Ortiz Gafaro | 1152331 | No habla | Edición del video, revisión contra el repositorio y este README |

El video se armó con imágenes generadas a partir de los archivos de este repositorio y con las voces de los cuatro integrantes que lo explican.

## Segundo previo: el escenario que probamos

Elegimos **QA-3, el aviso al destinatario ausente**. Con el proveedor de notificaciones caído 20 s y el broker entregando al menos una vez, ningún aviso se pierde ni se duplica, y los pendientes salen en ≤ 10 s (p95) desde que el proveedor vuelve. Va antes que QA-1 y QA-2 porque es el primero en la prelación del ADR-000 y protege la función esencial F4: un aviso perdido no se reconstruye, mientras que una búsqueda desactualizada se corrige con la siguiente consulta y el costo de QA-2 se mide por mes. El escenario en seis partes, el origen de cada número y la ventana están en [docs/escenario-qa3.md](docs/escenario-qa3.md).

Táctica y costo: [ADR-003](docs/adr/ADR-003-reintento-e-idempotencia-del-aviso.md) · Modelo de lenguaje: [ADR-002](docs/adr/ADR-002-revision-previa-de-publicaciones.md) · Patrón: [ADR-001](docs/adr/ADR-001-evento-articulo-vendido.md). Lo que queda pendiente está al final del ADR-003 y en la verificación del ADR-001.

## Cómo correr la prueba

Requisito: Node.js 20.6 o superior; no hay dependencias que instalar.

| Comando | Qué hace |
|---|---|
| `npm test` | Corre el escenario sin la falla |
| `npm run test:falla` | Corre el escenario con la falla: proveedor caído 20 s y 1 de cada 10 confirmaciones perdida |
| `npm run medir` | Mide el costo, sin la falla y con ella |

Para ver la prueba en rojo, antes de la táctica: `git checkout sin-tactica` y `npm run test:falla`. Se vuelve con `git checkout main`.

## Video de sustentación del segundo previo

Enlace: https://youtu.be/c5XVvg50lpU 

## Quién hizo qué en el segundo previo

| Integrante | Código | Parte del video | En el repositorio |
|---|---|---|---|
| Viviana Katherine Ortiz Gafaro | 1152331 | 1 · El escenario | `docs/escenario-qa3.md` |
| Sarith Valentina Parada Ramón | 1152253 | 2 · El ADR-002 | ADR-002 y vista de contenedores |
| Jorge Andres Forero Serrano | 1152328 | 3 · La prueba fallando | Código del camino y prueba del escenario |
| Juan David Ortiz Cano | 1152298 | 4 · La táctica | Reintento e idempotencia en el notificador |
| Maria Fernanda Corzo Castro | 1152300 | 5 · El costo | Medición y ADR-003 |
| Alison Brigitte Martinez Machado | 1152299 | 6 · Lo pendiente | ADR-001 final, flujo, visión y este README |

## Documentación

[Visión del sistema](docs/vision.md) · [ADR-000](docs/adr/ADR-000-atributos-y-frontera.md) · [Flujo](docs/flujo-marcar-vendido.md) · [Vista de contenedores](docs/contenedores.dsl) (imagen: `docs/contenedores.png`, exportada desde playground.structurizr.com; en rojo, el camino del escenario) · [Contrato de la API](docs/openapi.yaml) · [Prueba del contrato](docs/prueba-contrato.md) · [Cierre](docs/cierre.md)
