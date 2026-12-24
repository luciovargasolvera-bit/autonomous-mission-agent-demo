# Autonomous Mission Agent (AMA)

Un agente de misiones autónomo con candados: recibe una meta, la planea,
la ejecuta con workers especializados, junta evidencia y cierra solo cuando
la evaluación pasa. Puede ver la pantalla y actuar en el escritorio, pero
nunca sin aprobación humana.

> Estado honesto: proyecto personal en desarrollo activo. Lo de abajo
> distingue lo **verificado en vivo** de lo que sigue siendo límite o
> trabajo pendiente. Nada de esto es un producto comercial ni está
> pensado para correr sin supervisión.

## Qué hace

- **Meta sola → plan → ejecución.** Un planner con cerebro (LLM local)
  convierte la meta en un plan de tareas validado: tipos de worker en
  allowlist, dependencias sin ciclos, presupuesto y permisos respetados.
  Sin cerebro disponible, falla cerrado: no inventa un plan de relleno.
- **Workers especializados.** Escritura, código, pruebas en sandbox,
  investigación (solo con allowlist), despliegue a staging y escritorio.
- **Cierre con evidencia.** Cada tarea produce evidencia; al terminar,
  la misión pasa por evidencia → evaluación → finalización. Si algo no
  cuadra, no se finge el éxito.
- **Escritorio con visión.** Captura la pantalla solo en memoria, un
  modelo de visión local propone acciones (click, teclear, atajos,
  scroll), se ejecutan con aprobación y un loop
  visión → acción → verificación repite rondas acotadas hasta que la
  meta se ve cumplida o se agotan las rondas (eso es fallo, no éxito).

## Arquitectura

```
                 ┌──────────────────────────────┐
   Meta ───────► │  API de misiones (nube)      │
                 │  + base de datos Postgres    │
                 └──────────────┬───────────────┘
                                │  misiones, planes,
                                │  evidencia, evaluación
                 ┌──────────────▼───────────────┐
                 │  Worker / dispatcher (local) │
                 │  cerebro híbrido:            │
                 │   1. LLM local (Ollama)      │
                 │   2. API LLM si se configura │
                 │   3. fallback determinista   │
                 └───┬───────────────┬──────────┘
                     │               │
        ┌────────────▼───┐   ┌───────▼────────────────┐
        │ Sandbox Docker │   │ Agente de escritorio   │
        │ firmado (HMAC, │   │ visión local, acciones │
        │ nonce, ventana │   │ aprobadas, kill switch │
        │ de tiempo)     │   └────────────────────────┘
        └────────────────┘
```

- La API guarda misiones, planes, tareas con leases/reintentos,
  presupuestos, artefactos y evidencia.
- El Worker corre en la computadora del operador y despacha las tareas.
- El Sandbox ejecuta comandos en contenedores con imagen fijada por
  digest, límites de memoria/CPU/procesos y peticiones firmadas.
- El cerebro es híbrido: primero un modelo local (sin salir de la
  máquina), después una API solo si el operador configura su clave, y
  al final un fallback determinista honesto.

## Candados

- **Escritorio apagado por defecto.** Solo el operador lo habilita por
  entorno; la misión no puede auto-habilitarse ni auto-aprobarse.
- **Aprobación humana.** Cada acción de escritorio requiere aprobación;
  una aprobación de sesión tiene vencimiento y máximo de acciones.
- **Acciones sensibles bloqueadas.** Contraseñas, pagos, borrados,
  envíos o transferencias nunca quedan cubiertos por la aprobación de
  sesión: exigen aprobación explícita por acción.
- **Kill switch** por entorno o archivo, revisado antes de cada paso,
  más el failsafe del backend de escritorio.
- **La pantalla no se guarda.** La captura vive solo en memoria y va
  únicamente al modelo de visión local; en evidencia quedan solo hash,
  dimensiones y tamaño. El texto tecleado tampoco se guarda: solo su
  longitud y hash.
- **Límites que solo bajan.** Pasos, segundos y rondas tienen topes
  duros; los metadatos de una misión pueden bajarlos, nunca subirlos.
- **Fail-closed en todo.** Planner sin cerebro, visión sin modelo,
  propuesta inválida, verificación ambigua o permiso faltante = la
  tarea falla sin ejecutar, no se improvisa.
- **Sandbox firmado.** Token + firma HMAC con nonce anti-replay y
  ventana de tiempo corta; comandos en allowlist estricta, sin shell
  libre.
- **Secretos fuera del código.** Claves solo por variables de entorno
  del operador; nunca en el repo, la interfaz ni los logs.

## Verificado en vivo (2026-12-23)

Todo esto corrió de verdad, punta a punta, el 23 de diciembre de 2026:

- **Misión completa API → Worker → Sandbox:** tareas de escritura y de
  terminal en sandbox terminaron `succeeded` con ejecución firmada.
- **Cerebro local generando:** el LLM local respondió en vivo dentro de
  una misión y el artefacto quedó marcado con proveedor/modelo.
- **Cierre evidencia → evaluación → finalización:** verificado completo,
  misión `succeeded` con evidencia registrada.
- **Escritorio real:** observar pantalla (sin guardar imagen), click y
  teclear en el Bloc de notas, confirmado en pantalla.
- **Misión de escritorio desde la API:** plan con permiso de escritorio,
  ejecución aprobada y cierre completo.
- **Acciones propuestas por el cerebro:** sin acciones declaradas, el
  modelo propuso click + texto desde la meta y la misión cerró bien.
- **Visión real:** el modelo de visión local miró la pantalla, propuso
  las acciones y escribió el texto pedido en el Bloc de notas.
- **Loop visión-acción-verificación:** rondas acotadas con recaptura y
  verificación; la meta se cumplió y la misión cerró `succeeded`.
- **Meta sola punta a punta:** solo se dio la meta; el planner local
  generó el plan (2 tareas), el Worker las ejecutó con el LLM local y
  la misión cerró con 2 evidencias. Un primer intento falló cerrado
  porque el plan metió investigación sin fuente permitida; se corrigió
  el permiso y la segunda corrida pasó completa.
- **Suite de pruebas:** 173 pruebas automatizadas en verde (incluye
  planner, visión, loop, candados de escritorio y fail-closed).

## Límites honestos

- **Depende de la computadora del operador.** Worker, Sandbox, modelos
  locales y escritorio viven ahí: si la máquina duerme o se apaga, el
  agente se detiene. No es una VM aislada de producción; el host del
  Sandbox comparte máquina con el uso diario, así que no se presenta
  como aislamiento de grado productivo.
- **La visión puede equivocarse de coordenadas.** La validación,
  aprobación y límites siguen aplicando, pero un click puede caer
  donde no era; por eso la pantalla debe estar visible y supervisada.
- **Detección de sensibles por intención.** Se marca por el tipo e
  intención declarada de la acción, no leyendo la pantalla con
  semántica perfecta; sesiones cortas y supervisadas.
- **Teclear es ASCII** en la práctica (acentos pueden fallar según el
  layout), un solo monitor y coordenadas absolutas en píxeles.
- **El planner en la nube no alcanza el LLM local.** Donde corre la
  API, el planner necesita una API LLM configurada; el modelo local
  solo sirve donde el Worker sí lo alcanza.
- **Investigación apagada por defecto.** Solo con allowlist y proxy de
  salida que haga cumplir la política, probados antes de habilitarla.
- **Despliegue a producción no implementado.** Solo reporte de staging
  por hook; un health check en verde no prueba que el binario
  desplegado sea el artefacto enviado.
- **Concurrencia del Sandbox acotada.** Bajo varias misiones a la vez
  se vieron errores intermitentes de capacidad (máx. 2 trabajos);
  causa raíz aún sin confirmar.
- **Sin dinero real ni acciones externas autónomas.** Nada de pagos,
  envíos o publicaciones sin el sí explícito del operador.

## Filosofía

El agente que no puede hacer nada sin tu sí: autonomía acotada por
permisos, presupuesto, evidencia y aprobación humana, con fallos
honestos en vez de éxitos fingidos.
