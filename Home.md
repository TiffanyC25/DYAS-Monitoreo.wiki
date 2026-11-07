# Taller de Monitoreo y Observabilidad

Integrantes: Nicolas Salazar, Victor Luna y Tiffany Cardona.

Propósito: instrumentar una tienda de dos servicios con métricas, trazas y logs correlacionados, provocar fallas a propósito y usar esas tres señales para encontrar dónde y por qué falla.

## Arquitectura de observabilidad

```mermaid
flowchart LR
    K6[k6<br/>tráfico] -->|POST /api/pedidos| P[pedidos :8081]
    P -->|reserva + traceparent| I[inventario :8082]
    P -- spans OTLP --> J[Jaeger :16686]
    I -- spans OTLP --> J
    PR[Prometheus :9090] -- scrape cada 5 s --> P
    PR -- scrape cada 5 s --> I
    G[Grafana :3000] -- PromQL --> PR
    G -- traceId --> J
```

Pedidos recibe el pedido y le pide a inventario que reserve las unidades. Cada servicio publica sus métricas en /actuator/prometheus, y Prometheus las va a buscar cada 5 segundos (pull); con ellas también evalúa las reglas de alerta. Las trazas van al revés: cada servicio envía sus spans a Jaeger por OTLP (push). Grafana no guarda nada, solo consulta a Prometheus y a Jaeger y dibuja. Los logs salen por la consola de cada contenedor con el bloque [traceId-spanId] que agrega Spring Boot.

## Métricas

Los dos servicios aparecen en UP en el job tienda.

![targets](imagenes/targets.png)

Consulta 3, peticiones por segundo. Con k6 a 10 iteraciones por segundo, inventario recibe unas 20 req/s (la consulta de stock más la reserva) y pedidos unas 18 (el pedido más su consulta, que k6 solo hace cuando el pedido se confirma; por eso no llega a 20).

![consulta 3](imagenes/promql-3-rate.png)

Consulta 6, latencia p95. En condiciones normales el 95 % de las peticiones de pedidos tarda menos de 2,4 ms y las de inventario menos de 1 ms. Pedidos siempre es más lento porque su tiempo incluye la llamada a inventario.

![consulta 6](imagenes/promql-6-p95.png)

Consulta 7, pedidos de los últimos 5 minutos por resultado. Unos 2.550 confirmados frente a unos 220 de cada tipo de rechazo (sin stock y producto inexistente), que son los casos de error de negocio que genera k6 a propósito.

![consulta 7](imagenes/promql-7-pedidos.png)

Consulta 5, fracción de peticiones con error 5xx. Sin fallas no devuelve nada, porque no hay ninguna serie 5xx que dividir. Con el 30 % de fallas activado, inventario queda entre 0,28 y 0,33 y pedidos entre 0,16 y 0,20. Pedidos queda más abajo porque solo falla cuando falla la reserva; la consulta de stock y los 404 y 409 no cuentan como error.

![consulta 5](imagenes/promql-5-errores.png)

## Dashboard

El dashboard se aprovisiona desde grafana/dashboards/tienda.json. La primera fila es el método RED (peticiones, errores y duración por servicio), la segunda son las métricas de negocio propias (pedidos por resultado y stock) y la tercera el método USE de la JVM (memoria y CPU).

![dashboard](imagenes/dashboard.png)

Panel nuevo del equipo: Peticiones de inventario por endpoint. Separa el tráfico que recibe inventario entre la reserva que hace pedidos y la consulta directa de stock. Está versionado en el JSON del repositorio, así que aparece al levantar el stack desde cero.

![panel del equipo](imagenes/dashboard-panel-equipo.png)

## Trazas

Una traza normal de POST /api/pedidos tiene 3 spans de 2 servicios: la petición que recibe pedidos, la llamada saliente que hace pedidos y la petición que llega a inventario. Dura 1,8 ms, de los cuales inventario solo usa 203 µs; el resto es trabajo de pedidos y la red entre contenedores.

![traza normal](imagenes/traza-normal.png)

Con 800 ms de latencia simulada en inventario, la traza dura 802 ms y la barra de inventario ocupa casi todo el ancho. Sin trazas solo sabríamos que pedidos tarda; con ella se ve que pedidos está esperando y el tiempo se va en inventario.

![traza lenta](imagenes/traza-lenta.png)

## Alertas

Con el 30 % de errores, TasaDeErroresAlta pasó a Firing con dos instancias, una por servicio, porque la regla agrupa por application. El panel de errores supera la línea roja del 5 % en el mismo intervalo.

![alerta de errores](imagenes/alerta-errores-firing.png)

![panel de errores](imagenes/dashboard-errores.png)

Con 800 ms de latencia, LatenciaP95Alta pasó a Firing con un p95 de 0,80 s en inventario y 0,797 s en pedidos, contra un umbral de 0,5 s.

![alerta de latencia](imagenes/alerta-latencia-firing.png)

Después de DELETE /api/fallas, y con k6 todavía generando tráfico, las dos volvieron a Inactive.

![alertas inactivas](imagenes/alertas-inactive.png)

Un detalle que aprendimos: la primera vez que esperamos LatenciaP95Alta salió Inactive aunque la latencia seguía activa. k6 había terminado su corrida de 30 minutos y sin peticiones la consulta del p95 queda vacía, así que la alerta no tiene nada que evaluar. Una alerta inactiva no siempre significa que el sistema esté bien.

## Correlación

La métrica avisó con TasaDeErroresAlta. En los logs de pedidos buscamos una línea ERROR ("El inventario respondió 500") y tomamos su traceId, 9c505b798fc30d3580883cf62528f6e0. El mismo traceId aparece en una línea ERROR de inventario ("Falla simulada en el servicio de inventario"), con otro spanId porque cada servicio registra su propio span.

![logs](imagenes/correlacion-logs.png)

En Jaeger, esa traza tiene los tres spans marcados con error, y el de inventario muestra la excepción FallaSimuladaException. Su SpanID, 99b8631a6edec2c2, es exactamente el que aparece en la línea de log de inventario: el log no solo apunta a la traza sino al span concreto.

![traza del error](imagenes/correlacion-traza.png)

## Reflexión

Monitoreo y observabilidad. Monitorear es vigilar condiciones que ya sabemos que importan: la alerta de errores sobre el 5 % es monitoreo, y nos dijo que algo estaba mal. Observabilidad es poder responder preguntas que no habíamos previsto con los datos que el sistema ya emite. La alerta no decía por qué fallaba pedidos; el traceId del log nos llevó a la traza y la traza mostró que el error nacía en inventario. No había ninguna alerta que respondiera eso.

Percentiles y no promedio. El promedio esconde la cola. Si 19 de cada 20 peticiones tardan 2 ms y una tarda 800 ms, el promedio da unos 42 ms y parece sano, pero uno de cada veinte usuarios espera casi un segundo. El p95 dice cuánto espera ese usuario.

Por qué 404 y 409 no cuentan. Un 404 de un producto que no existe o un 409 sin stock son respuestas correctas del sistema: hizo su trabajo y le dijo al cliente que no. Los 5xx son el servicio fallando. Si los 4xx entraran en la alerta, cada usuario pidiendo algo agotado acercaría a alguien a una alarma sin que haya nada que arreglar.

Si InventarioClienteHttp usara RestClient.create(). Ese cliente no pasa por el builder que configura Spring, así que no queda instrumentado: no crea el span de la llamada saliente ni envía el encabezado traceparent. Inventario arrancaría una traza nueva en cada reserva y en Jaeger veríamos dos trazas sueltas en vez de un árbol. La correlación también se rompería, porque el traceId del log de pedidos ya no aparecería en los logs de inventario.

Qué le falta a nuestro proyecto para la bonificación de la entrega 3. Nuestro servidor de juego LAN no es Spring, así que habría que instrumentarlo con Micrometer y exponer un endpoint para Prometheus con jugadores conectados, mensajes por segundo y la latencia entre un movimiento y su confirmación, que ya medimos con k6. Con eso, un dashboard aprovisionado como el de este taller y una alerta sobre el p95 de movimiento, con el umbral de 150 ms de nuestro ADR-001. Para pasar de monitoreo a observabilidad faltaría lo demás: trazas OpenTelemetry en join y move, logs con el identificador del jugador y de la petición, y Alertmanager para que las alertas avisen a alguien en vez de quedarse en la página de Prometheus.
