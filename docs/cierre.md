# Una mirada atrás

Examen final · Parte C · Grupo 8 · Marketplace de segunda mano

## 1. La decisión que tomaríamos distinto: el chat publica sin outbox (ADR-001)

En el ADR-001 descartamos «publicar directo al broker después de guardar» para el catálogo (alternativa C): si el broker falla entre las dos escrituras, el artículo queda vendido y el evento no sale. Para el chat aceptamos justo eso. El chat guarda el mensaje y después publica `MensajeNuevo`, sin outbox.

**Qué cambiaríamos.** El chat escribiría el mensaje y el evento en la misma transacción de su almacén, y un publicador lo entregaría al broker, igual que hace el backend.

**Qué aprendimos después.** Cuando escribimos el ADR-001 creíamos que un aviso se perdía por culpa del proveedor de notificaciones, y ahí pusimos el esfuerzo. La prueba del ADR-003 nos corrigió: con reintento e idempotencia el notificador pasó de perder 595 de 600 avisos a perder 0, y al revisar qué no cubría la prueba vimos que el único punto donde un aviso todavía se pierde está antes del broker, donde ninguna de las dos tácticas llega. QA-3 es el primero en nuestra prelación y le dejamos el camino menos protegido que a QA-1.

**Qué costaría.** Una tabla outbox y un publicador más que vigilar en el chat. Además, el aviso sumaría la espera del publicador, que tiene que caber en los 10 s de QA-3.

## 2. El atajo que queda: el registro de avisos enviados es un fichero local

Para no duplicar avisos, el notificador guarda en un fichero en disco el id de cada mensaje ya avisado (ADR-003). Lo dejamos simple a propósito: hay una sola instancia del notificador, pesa 37 bytes por aviso y no exigió montar una base para la prueba. A cambio, cada instancia tendría su propio fichero y este crece sin límite.

**La señal de que ya toca corregirlo.** Cualquiera de estas tres:

- Se necesita una segunda instancia del notificador. Lo diría la alarma que ya definimos: el aviso pendiente más viejo pasa de 10 s con el proveedor sano. Con dos instancias y dos ficheros, el mismo aviso puede salir dos veces.
- El proveedor reporta el primer aviso duplicado en su webhook de resultado.
- El fichero guarda ids de más de 7 días, la retención que propusimos y no implementamos.

Ese día el registro pasa a un almacén compartido con clave única por id de mensaje y con vencimiento.
