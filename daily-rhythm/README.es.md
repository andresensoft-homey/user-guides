<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Todas las guías](../README.es.md)

# Ritmo diario para Homey – Guía

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · **Español** · [Svenska](README.sv.md) · [Norsk](README.no.md) · [Dansk](README.da.md)

<img src="bilder/icon-app.png" alt="Icono de la app Ritmo diario: barras y reloj sobre fondo naranja" width="96">

**Versión 2.1.0** · Actualizado en diciembre de 2026 · [App en la Homey App Store](https://homey.app/a/com.andresensoft.dailyrhythm/) · [Preguntas en el foro](https://community.homey.app/t/161782)

**Ritmo diario** aprende cuándo ocurre algo cada día en tu casa, por ejemplo cuándo llegas o te levantas, e inicia tus Flows con suficiente antelación.

> ℹ️ En la App Store está la versión 2.0.3. Todo lo que lleva la indicación **«a partir de la versión 2.1.0»** ya está en la [versión de prueba](https://homey.app/a/com.andresensoft.dailyrhythm/test/) y llegará más adelante a la tienda.

> 🔁 **¿Todavía usas la app antigua «Ritmo diario Legacy»** (icono gris)? La nueva toma tus eventos y todo lo aprendido. Cómo se hace está en [capítulo 12](#12-mudanza-desde-la-app-antigua).

## Contenido

1. [Para qué sirve la app](#1-para-qué-sirve-la-app)
2. [Instalación](#2-instalación)
3. [Añadir un evento](#3-añadir-un-evento)
4. [Avisar de eventos](#4-avisar-de-eventos)
5. [Cómo aprende la app](#5-cómo-aprende-la-app)
6. [Ajustes de un evento](#6-ajustes-de-un-evento)
7. [Tarjetas de Flow](#7-tarjetas-de-flow)
8. [Ejemplos](#8-ejemplos)
9. [Vacaciones, días libres y excepciones](#9-vacaciones-días-libres-y-excepciones)
10. [Página de ajustes de la app](#10-página-de-ajustes-de-la-app)
11. [Widgets para el panel](#11-widgets-para-el-panel)
12. [Mudanza desde la app antigua](#12-mudanza-desde-la-app-antigua)
13. [Preguntas frecuentes](#13-preguntas-frecuentes)
14. [Novedades de las últimas versiones](#14-novedades-de-las-últimas-versiones)

**Ayuda rápida:** [Añadir un evento](#3-añadir-un-evento) · [Precalentar](#8-ejemplos) · [Vacaciones y días libres](#9-vacaciones-días-libres-y-excepciones) · [Mudarse desde la app antigua](#12-mudanza-desde-la-app-antigua) · [Preguntas frecuentes](#13-preguntas-frecuentes)

Toca las imágenes para ampliarlas.

## 1. Para qué sirve la app

Muchas cosas ocurren cada día más o menos a la misma hora: llegas a casa, te levantas, te acuestas. Ritmo diario aprende cuándo suelen ocurrir estos eventos cada día de la semana e inicia tus Flows con suficiente antelación. Si un evento no ocurre, también puede iniciar un Flow.

Ejemplos:

- **Llegada:** El suelo radiante empieza a precalentar dos horas antes.
- **Levantarse:** El agua caliente o el toallero están listos a tiempo.
- **Acostarse:** La luz se atenúa y el dormitorio se ventila.

La app no controla ningún dispositivo. Solo ofrece la previsión. Lo que ocurre después lo decides tú en tus Flows. En el panel, los widgets te muestran lo que está previsto hoy ([capítulo 11](#11-widgets-para-el-panel)). Todos los datos se quedan en tu Homey.

[↑ Índice](#contenido)

## 2. Instalación

Necesitas un **Homey Pro** con Homey 12.4.5 o posterior.

1. Abre la página en la Homey App Store: https://homey.app/a/com.andresensoft.dailyrhythm/
2. Toca **Instalar** y elige tu Homey.

Al instalar, Homey muestra un permiso para la app antigua Ritmo diario. La nueva app lo usa para recoger tus datos en la mudanza. No puede hacer nada más.

No necesitas ningún dispositivo. A partir de la versión 2.1.0 puedes añadir, si quieres, dos interruptores para vacaciones y días libres ([capítulo 9](#9-vacaciones-días-libres-y-excepciones)).

La app está disponible en alemán, inglés, neerlandés, francés, italiano, español, sueco, noruego y danés. Usa el idioma de tu Homey, y el inglés para los demás idiomas.

[↑ Índice](#contenido)

## 3. Añadir un evento

1. En la app de Homey abre **Más → Apps → Ritmo diario → Ajustes** y toca **Añadir evento**.
2. Elige una **plantilla** (ver abajo).
3. Escribe un **nombre**, p. ej. «Llegada» o «Llegada Alex», y toca **Crear**.

Puedes añadir tantos eventos como quieras, p. ej. uno por persona.

| Plantilla | Ajuste predeterminado |
|---|---|
| **Llegada** | Estado: encendido = en casa, apagado = fuera. Un «apagado» largo cuenta como vacaciones. |
| **Levantarse** | Momento: primer aviso entre las 4:00 y las 12:00 |
| **Acostarse** | Momento: último aviso entre las 19:00 y las 4:00 |
| **Evento propio como momento** | primer aviso del día |
| **Evento propio con estado encendido/apagado** | como Llegada, pero sin vacaciones |

La diferencia entre estado y momento está en [capítulo 4](#4-avisar-de-eventos).

[↑ Índice](#contenido)

## 4. Avisar de eventos

La app solo sabe lo que tú le avisas. Para cada tipo de evento hay una acción de Flow:

### Estado encendido/apagado

La acción se llama **Avisar estado de …: encendido / apagado**. Ejemplo Llegada:

| Cuando … | Entonces … |
|---|---|
| Se ha abierto la cerradura de la puerta de casa | Avisar estado de Llegada: **encendido** |
| Se ha cerrado con llave la puerta de casa | Avisar estado de Llegada: **apagado** |

El evento ocurre cuando el estado pasa a «encendido» después del tiempo mínimo apagado (por defecto 2 horas) y permanece así al menos el tiempo de confirmación (por defecto 5 minutos). Por eso no cuentan abrir un momento la puerta al salir ni las salidas cortas.

### Momento

La acción se llama **Avisar …**. Ejemplo Levantarse:

| Cuando … | Entonces … |
|---|---|
| Se ha encendido la lámpara del dormitorio | Avisar Levantarse |

Cada día cuenta el **primer** o el **último** aviso dentro de la franja horaria. Los avisos con menos de 10 minutos entre sí cuentan como uno solo. Un sensor de movimiento que avisa todo el tiempo no es, por tanto, un problema.

> 💡 Cuanto más fiable es el aviso, mejor es la previsión. Van bien una cerradura, un interruptor de la luz o un sensor de movimiento.

[↑ Índice](#contenido)

## 5. Cómo aprende la app

- **Previsión:** La app toma los últimos 4 días iguales, p. ej. los últimos 4 lunes, y calcula la mediana. Un solo valor atípico apenas la desplaza.
- **Días similares:** Si la hora habitual de otros días está dentro de la misma tolerancia, esos días cuentan la mitad, p. ej. de mar a vie para el lunes. Así, un solo día inusual pesa menos. En la tabla de la semana aparece entonces p. ej. «con mar, mié». Los días con hora propia, como el fin de semana, quedan aparte. Puedes desactivarlo en «Avanzado» ([capítulo 6](#6-ajustes-de-un-evento)).
- **Fiabilidad:** la parte de esos días en que el evento ocurrió a ±30 minutos de la hora prevista. Los días sin el evento (p. ej. teletrabajo en «Llegada») cuentan en contra.
- **Fase de aprendizaje:** Un día de la semana necesita 3 aciertos para tener previsión propia. Hasta entonces, la app usa juntos todos los días laborables (lun–vie) o el fin de semana y muestra «Provisional», con la mitad de fiabilidad. Después de unas 3 semanas, cada día tiene su propia previsión.
- **Sin patrón regular:** Si un evento no ocurre nunca o casi nunca en un día de la semana, la app no prevé nada para ese día.
- **Límite del día:** Para las estadísticas, el día empieza a las 4:00. Las 0:30 pertenecen, por tanto, todavía a la noche anterior.
- **Próxima ocurrencia:** Los disparadores miran siempre la próxima vez prevista. Si el evento de hoy ya ha ocurrido o no se ha producido, se aplica enseguida la previsión de mañana. Por eso una antelación funciona también más allá de la medianoche y de las 4:00.

### Periodo de silencio (solo con estado)

Si por la noche también cierras la puerta con llave desde dentro, activa en el evento «Llegada» la opción **«Apagado» en el periodo de silencio no es una pausa** y ajusta el periodo de silencio (por defecto 22:00–06:00).

- Cerrar con llave en el periodo de silencio cuenta entonces como descanso nocturno. Abrir por la mañana no es una llegada.
- Si llegas a casa en el periodo de silencio y cierras enseguida desde dentro, cuenta como llegada.
- Si sales temprano, p. ej. a las 5:30, la app muestra primero «descanso nocturno». Si «apagado» dura hasta 3 horas después del final del periodo de silencio, cuenta después como salida.

[↑ Índice](#contenido)

## 6. Ajustes de un evento

En la página de ajustes de la app, toca un evento, baja hasta **Ajustes**, cambia los valores y toca **Guardar**. Los cambios también valen hacia atrás: la app vuelve a evaluar todos los avisos guardados.

**Para todos los eventos**

- **Previsión en estos días** (por defecto: todos los días): botones de lun a dom. En los días no seleccionados no hay previsión ni disparadores, pero la app sigue aprendiendo. Tiene que haber al menos un día seleccionado.
- **Fiabilidad mínima para los disparadores** (50 %): por debajo, el disparador «antes / después de la hora prevista» no se activa.

**Solo con estado encendido/apagado**

- **Tiempo de confirmación** (5 min): «encendido» tiene que durar este tiempo.
- **Tiempo mínimo apagado** (2 h): antes tiene que haber estado «apagado» este tiempo.

**Solo con un momento**

- **Franja horaria desde / hasta** (según la plantilla): solo cuentan los avisos dentro de ella. De 4:00 a 4:00 es todo el día.
- **Qué aviso cuenta** (primero o último): el primero p. ej. para levantarse, el último para acostarse.

### Avanzado

Los campos que se necesitan menos están plegados. Junto a «Avanzado» ves «por defecto» o «cambiado (n)», y con un botón los devuelves a los valores de la plantilla.

- **Días iguales usados** (4): de 3 a 8, ver [capítulo 5](#5-cómo-aprende-la-app).
- **Número mínimo de aciertos** (3): a partir de cuándo un día de la semana tiene previsión propia.
- **Tolerancia** (30 min): ± alrededor de la hora prevista. Durante ese tiempo un disparador «antes» sigue contando como puntual.
- **Incluir días similares** (encendido): ver [capítulo 5](#5-cómo-aprende-la-app).

Solo con estado:

- **«Apagado» en el periodo de silencio no es una pausa** (apagado) y **Periodo de silencio desde / hasta** (22:00 / 06:00): ver [capítulo 5](#5-cómo-aprende-la-app).
- **Un «apagado» largo son vacaciones para todos los eventos** (activado en Llegada) y **Vacaciones tras** (36 h): ver [capítulo 9](#9-vacaciones-días-libres-y-excepciones).

[↑ Índice](#contenido)

## 7. Tarjetas de Flow

En todas las tarjetas con «…» eliges el evento de la lista.

### Cuando …

- **…: … minutos antes de la hora prevista / después de la hora prevista, solo si aún no ha ocurrido / siempre:**
  - Se activa una vez por evento a esta distancia de la hora prevista, de 0 a 1440 minutos, también más allá de la medianoche y de las 4:00.
  - **antes + solo si aún no ha ocurrido:** la antelación, p. ej. para precalentar. En los eventos con estado, solo mientras el estado sea «apagado». Si en ese momento aún estabas en casa y sales más tarde, la tarjeta se activa al salir.
  - **después + solo si aún no ha ocurrido:** «no ha ocurrido hasta entonces», p. ej. para detener el precalentamiento si 45 minutos después de la hora habitual aún no estás en casa.
  - **después + siempre:** X minutos después de la hora prevista, haya ocurrido o no el evento.
  - No se activa por debajo de la fiabilidad mínima del evento, en pausa, en vacaciones, con «suspender hoy» ni en un día excepcional sin disparadores.
  - Los momentos perdidos (p. ej. tras un reinicio) se recuperan: «antes» hasta el final de la tolerancia, «después» con un máximo de 60 minutos de retraso.
  - Tags: hora prevista, fiabilidad, desviación típica, ya ha ocurrido (sí/no).
- **… detectado:** La app ha contado el evento. Tags: hora, desviación de la previsión en minutos.
- **Estado de … avisado:** se activa con cada aviso «encendido» o «apagado», al momento y aunque el estado no haya cambiado. A diferencia de «… detectado», también al salir. Tags: estado (encendido/apagado), «Estado es encendido» (sí/no), hora. Solo para eventos con estado.
- **Nueva previsión para …:** cuando cambia la previsión de la próxima vez: a las 4:00, con datos nuevos y justo después de que el evento de hoy haya ocurrido o no se haya producido (entonces para mañana).
- **Vacaciones detectadas automáticamente** (a partir de la versión 2.1.0): cuando una llegada lleva «apagado» más tiempo del ajustado en «Vacaciones tras» y por eso todas las previsiones descansan. No se activa con una pausa por Flow o interruptor. Tag: «Desde», el inicio de la ausencia.
- **Vacaciones terminadas** (a partir de la versión 2.1.0): cuando las vacaciones detectadas terminan tras la llegada confirmada. Tag: «Desde».

### Y …

- **… está / no está previsto en los próximos … minutos:** verdadero mientras la próxima vez no haya ocurrido y falten como máximo estos minutos, también más allá de las 4:00.
- **… ha / no ha ocurrido hoy**
- **La fiabilidad de … es al menos / inferior a … %:** fiabilidad de la próxima vez, el mismo valor que en el tag «Fiabilidad».
- **Las previsiones están / no están en pausa:** en pausa por un Flow o por vacaciones.
- **Hoy es / no es un día excepcional**
- **Los días se tratan / no se tratan como …** (a partir de la versión 2.1.0): verdadero mientras esté activo «A partir de hoy, tratar los días como …» con este día de la semana. «Tratar hoy como …» para un solo día no cuenta.

### Entonces …

- **Avisar …** (para momentos)
- **Avisar estado de …: encendido / apagado** (para estados)
- **Suspender la previsión de … hoy:** sin disparadores para la próxima vez, el día no se aprende. Si el evento ya ha ocurrido hoy, vale para mañana.
- **Tratar hoy como …:** para los festivos, vale para todos los eventos. Entre las 0:00 y las 4:00 vale para el nuevo día natural. Con el día real lo anulas.
- **Marcar hoy como …:** día excepcional en el que los disparadores siguen activos, día excepcional sin más disparadores o día normal ([capítulo 9](#9-vacaciones-días-libres-y-excepciones)). Entre las 0:00 y las 4:00 vale para el nuevo día natural.
- **Pausar todas las previsiones durante … días:** desde hoy, p. ej. antes de unas vacaciones. Tras más de 90 días de pausa, el aprendizaje empieza de nuevo, porque la app solo guarda los avisos 90 días.
- **Pausar todas las previsiones hasta reanudarlas** (a partir de la versión 2.1.0): desde hoy, sin fecha de fin, hasta «Terminar pausa».
- **A partir de hoy, tratar los días como …** (a partir de la versión 2.1.0): cada día cuenta para todos los eventos como el día de la semana elegido, p. ej. para días libres en casa ([capítulo 9](#9-vacaciones-días-libres-y-excepciones)).
- **Restablecer los días de la semana normales** (a partir de la versión 2.1.0): termina «A partir de hoy, tratar los días como …» y anula también «Tratar hoy como …».
- **Terminar pausa:** termina la pausa y anula «suspender hoy» para todos los eventos.

### Tags para cualquier Flow

Para cada evento hay tres tags globales: «Llegada: hora prevista», «Llegada: fiabilidad» y «Llegada: día siguiente» (día de la semana), cada uno con el nombre del evento. Valen para la **próxima** vez, es decir, después de levantarte ya para mañana. Puedes usarlas en cualquier Flow, p. ej. en una notificación.

[↑ Índice](#contenido)

## 8. Ejemplos

### Precalentar antes de tu llegada

Crea una variable de Lógica **Precalentar** (sí/no) y estos Flows:

| Cuando … | Entonces … |
|---|---|
| Llegada: **120** minutos **antes** de la hora prevista, solo si aún no ha ocurrido | Precalentar = sí |
| Llegada: **45** minutos **después** de la hora prevista, solo si aún no ha ocurrido | Precalentar = no |
| Se ha abierto la cerradura de la puerta de casa | Precalentar = no |

En tus Flows de calefacción, trata «Precalentar = sí» como «hay alguien en casa». Cuando llegas, se encarga la presencia normal.

### Más ideas

- *Levantarse: 120 minutos antes de la hora prevista* → encender el suelo radiante del baño (si te levantas a las 5:00, a las 3:00).
- *Levantarse: 60 minutos después de la hora prevista, siempre* → bajar de nuevo la calefacción del baño.
- *Acostarse: 15 minutos antes de la hora prevista* → atenuar la luz del salón.
- *Llegada: 30 minutos después de la hora prevista, solo si aún no ha ocurrido* → notificación «¿Hoy más tarde?».

> 💡 Durante las primeras semanas, limítate a observar. En la página de ajustes ves lo bien que la previsión se ajusta a tus costumbres.

[↑ Índice](#contenido)

## 9. Vacaciones, días libres y excepciones

**¿Qué encaja con tu situación?**

| Situación | Qué usar |
|---|---|
| Estás de viaje | nada, con un evento «Llegada» la app lo detecta sola, o el interruptor **Vacaciones** |
| Estás libre y en casa | el interruptor **Días libres en casa** |
| Hoy es festivo | **Tratar hoy como domingo** |
| Un evento no encaja hoy, p. ej. teletrabajo | **Suspender la previsión de … hoy** |
| Todo el día es distinto, p. ej. porque alguien está enfermo | **Día excepcional** |
| Un evento solo ocurre ciertos días | **Previsión en estos días** |

### Vacaciones

**Automáticas:** En los eventos con «Un «apagado» largo son vacaciones para todos los eventos» (plantilla Llegada), la app detecta las vacaciones por sí sola en cuanto el estado lleva más de 36 horas «apagado». Entonces descansan todas las previsiones y esos días no se aprenden para ningún evento. Con la siguiente llegada terminan las vacaciones.

**Pausar a mano:** Si quieres que todo descanse ya desde tu salida, hay tres formas. En los días en pausa no se activa nada y normalmente no se aprenden.

- Encender el interruptor **Vacaciones** (a partir de la versión 2.1.0, ver abajo)
- Tarjeta **Pausar todas las previsiones hasta reanudarlas** (a partir de la versión 2.1.0), terminada con **Terminar pausa**
- Tarjeta **Pausar todas las previsiones durante … días**, termina sola

### Días libres en casa

A partir de la versión 2.1.0, **A partir de hoy, tratar los días como sábado** convierte cada día en un sábado, sin un Flow diario. Vale para todos los eventos, y los disparadores siguen con las horas del sábado. **Restablecer los días de la semana normales** lo termina. Aún más fácil es el interruptor **Días libres en casa**.

Si en un evento has quitado el sábado en «Previsión en estos días», no activa nada en este periodo.

### Dos interruptores: «Vacaciones» y «Días libres en casa» (a partir de la versión 2.1.0)

<img src="bilder/device-vacation.png" alt="Dispositivo Vacaciones: interruptor con una maleta" width="110"> <img src="bilder/device-home.png" alt="Dispositivo Días libres en casa: interruptor con casa y taza" width="110">

La app ofrece dos dispositivos que puedes tocar como cualquier interruptor, poner en el panel o controlar en Flows. Los añades así: **Dispositivos → + → Ritmo diario**, después **Interruptor Vacaciones** o **Interruptor Días libres en casa**.

- **Vacaciones:** encendido = pausa sin fecha de fin, apagado = terminar la pausa.
- **Días libres en casa:** encendido = cada día como sábado, apagado = días normales. Otro día de la semana lo eliges en los ajustes del dispositivo, en **Tratar los días como**.

Los interruptores muestran siempre el estado real, aunque lo haya cambiado un Flow. El interruptor «Vacaciones» no muestra las vacaciones detectadas automáticamente, porque no son una pausa.

### Modo: ¿qué se aplica ahora? (a partir de la versión 2.1.0)

<img src="bilder/es/mode.png" alt="Sección Modo: cada día como sábado, con las dos opciones de aprendizaje" width="320">

La sección **Modo** en los ajustes de la app y el widget «Rutinas de hoy» muestran qué se aplica ahora y desde cuándo, p. ej. «Cada día como sábado desde el 12/10».

<img src="bilder/es/widget-mode.png" alt="Widget Rutinas de hoy con la línea Cada día como sábado desde el 12/10" width="320">

Ahí decides también si la app sigue aprendiendo durante este tiempo. Las dos opciones están desactivadas al principio:

- **Aprender los días «tratados como …»:** activado significa que los días libres cuentan para el día de la semana elegido.
- **Aprender los días en pausa:** activado significa que no se activa nada, pero los avisos siguen contando. Déjalo desactivado si durante la pausa estás de viaje.

> ⚠️ **Más de 90 días:** La app guarda los avisos 90 días. Si una pausa dura más, el aprendizaje empieza después de nuevo. Lo mismo vale para «A partir de hoy, tratar los días como …» sin aprendizaje. A partir del día 30, la sección «Modo» te indica la fecha.

### Festivos

En un festivo, inicia **Tratar hoy como domingo**, p. ej. con una app de calendario. Vale para todos los eventos y solo para hoy.

### Un evento no encaja

- **Solo hoy:** **Suspender la previsión de … hoy**, p. ej. la llegada cuando teletrabajas. Así el día no falsea las estadísticas de ese evento.
- **Días libres fijos:** Si, por ejemplo, solo necesitas la llegada entre semana, selecciona en el evento, en **Previsión en estos días**, solo de lun a vie. Entonces no se activa nada el fin de semana, y el viernes por la noche la próxima vez es el lunes. Un festivo con «Tratar hoy como domingo» cuenta entonces también como día libre.

### Días excepcionales

<img src="bilder/es/exceptions.png" alt="Sección Días excepcionales con un día propuesto" width="320">

- **Día excepcional:** Si todo el día es distinto, p. ej. porque alguien está enfermo, márcalo como día excepcional. Entonces no se aprende para **ningún** evento. Puedes hacerlo en los ajustes de la app, en el widget «Día excepcional» o con un Flow. Tú eliges si hoy los disparadores siguen o no.
- **Días llamativos:** Si en un día se desvían al menos dos eventos, la app lo propone. **No contar** lo convierte después en un día excepcional, **Está bien** oculta la propuesta. Sin ti no ocurre nada.
- **Después, para un solo evento:** En «Historial de las últimas 8 semanas» quitas un día con **no contar** y lo recuperas con **volver a contar** ([capítulo 10](#10-página-de-ajustes-de-la-app)).

[↑ Índice](#contenido)

## 10. Página de ajustes de la app

La abres en **Más → Apps → Ritmo diario → Ajustes**. Tiene tres niveles: resumen, evento y subpáginas. Las imágenes muestran datos de ejemplo.

### Resumen

<img src="bilder/es/settings-overview.png" alt="Resumen con eventos, modo, días excepcionales y registro" width="320">

- **Eventos:** una tarjeta por evento con hora prevista, cuenta atrás y fiabilidad, «hecho» o el progreso del aprendizaje. Tócala para abrir la página del evento.
- **Modo** y **Días excepcionales:** ver [capítulo 9](#9-vacaciones-días-libres-y-excepciones).
- **Registro:** escribe detalles en el registro de la app, solo para buscar errores. Por defecto está desactivado.
- **«?»** arriba a la derecha abre la **Ayuda** con once capítulos desplegables.

### Página de un evento

<img src="bilder/es/settings-event.png" alt="Página del evento Llegada con el próximo evento, la semana y el historial del lunes" width="320">

- **Próxima ocurrencia:** hora, hoy o mañana, cuenta atrás, fiabilidad y estado
- **Previsión por día de la semana:** una barra por día. La altura muestra la fiabilidad, encima está la hora prevista. Las barritas grises significan: sin previsión («···» sigue aprendiendo, «–» sin patrón, «libre» en los días no seleccionados).
- **Historial de [día]:** los últimos días iguales como puntos. La línea es la hora prevista, la franja la tolerancia, un círculo un valor atípico.
- **Ajustes:** ver [capítulo 6](#6-ajustes-de-un-evento)
- **Borrar datos aprendidos:** borra los avisos y lo aprendido, el evento se queda.
- **Eliminar evento:** elimina el evento con todos los datos. Los Flows con este evento avisan después «Evento no encontrado».

### Subpáginas

<img src="bilder/es/settings-history.png" alt="Historial de las últimas 8 semanas en modo oscuro, con la valoración de cada día" width="320">

- **Previsión por día de la semana:** hora, fiabilidad, aciertos y nota de cada día de la semana
- **Historial de las últimas 8 semanas:** una fila por día con la hora real, la previsión de entonces, la desviación y la valoración
- **Últimos avisos:** los últimos 30 avisos con la hora

Claro y oscuro siguen a tu teléfono. En el iPhone, en modo oscuro queda abajo una franja blanca. Pertenece a la app de Homey.

### Valoración en el historial

En cada día ves qué papel tiene en la previsión actual de su día de la semana:

| Valoración | Significado |
|---|---|
| ✓ contado | cuenta y está dentro de la tolerancia alrededor de la previsión |
| ⚠ valor atípico (amarillo) | cuenta, pero está más lejos. Apenas desplaza la mediana, pero baja la fiabilidad. |
| ✗ sin ocurrencia | cuenta, el evento no ocurrió ese día. Baja la fiabilidad. |
| · demasiado antiguo | ya no pertenece a los últimos días iguales |
| ⊘ no contado (gris) | suspendido, en pausa, vacaciones, día excepcional, «como otro día» o quitado por ti |
| · hoy | el día todavía no ha terminado |

En la subpágina «Historial de las últimas 8 semanas», cada día tiene **no contar**. Con ello lo quitas del todo de las estadísticas, p. ej. un día con una cita médica. En su lugar entra el día igual anterior. Con **volver a contar** lo recuperas; también funciona con los días en que usaste «suspender hoy». La pausa y las vacaciones solo se anulan con la pausa o con la llegada, un día excepcional lo anulas en el resumen con **volver a contar**.

### Estado de un evento

- *Esperando el primer aviso*
- *Aprendiendo (2 de 3)*
- *Provisional: días laborables juntos* o *fin de semana junto*
- *Previsión activa*
- *Demasiado incierto para los disparadores*
- *Sin patrón regular*
- *Sin previsión hoy (día libre)*
- *Suspendido hoy*, *En pausa hasta el …*, *En pausa hasta reanudar*, *Vacaciones detectadas*, *Día excepcional, hoy sin disparadores*, *Hoy no ha ocurrido*

Si hoy se aplica otro día de la semana, detrás aparece p. ej. «· como domingo».

[↑ Índice](#contenido)

## 11. Widgets para el panel

Hay cuatro widgets. Tres solo muestran información, el widget «Día excepcional» tiene botones.

1. Añade un widget en el panel de la app de Homey y elige **Ritmo diario** entre las apps.
2. Elige uno de los widgets. En «Evento» y «Mosaico de evento», elige el evento en los ajustes del widget. Si no eliges, muestran el primer evento de los ajustes de la app.

Las imágenes muestran datos de ejemplo.

### Rutinas de hoy

Todos los eventos con hora prevista, cuenta atrás y fiabilidad. El orden lo ajustas tú: por hora prevista o como en los ajustes de la app.

<img src="bilder/es/widget-overview.png" alt="Widget Rutinas de hoy con cuatro eventos" width="320">

### Evento

Un evento en grande, con la fiabilidad en % y la previsión de cada día de la semana. En la fase de aprendizaje muestra el progreso.

<img src="bilder/es/widget-event.png" alt="Widget Evento: Llegada a las 17:20 con la previsión de la semana" width="320">

<img src="bilder/es/widget-event-learning.png" alt="Widget Evento en la fase de aprendizaje: 0 de 3 días" width="320">

### Mosaico de evento

Un evento en pequeño.

<img src="bilder/es/widget-tile.png" alt="Dos mosaicos de evento: Llegada y Levantarse" width="320">

### Día excepcional

Muestra si hoy es un día normal o excepcional, además de los días llamativos propuestos. Con los botones marcas un día y lo anulas de nuevo. En los ajustes del widget eliges si en un día excepcional los disparadores siguen o se detienen el resto del día.

<img src="bilder/es/widget-exception.png" alt="Widget Día excepcional con un día propuesto" width="320">

### Qué significan las indicaciones

| Indicación | Significado |
|---|---|
| **17:20**, «en 2 h 42 min» | hora prevista hoy y tiempo que falta. Cuando llega el momento, aparece «previsto ahora». |
| Barra | Fiabilidad. Amarillo significa: por debajo de la fiabilidad mínima, entonces los disparadores no se activan. |
| marca verde con la hora | ya ha ocurrido hoy, debajo la hora prevista y «mañana …» |
| hora tachada | hoy no se ha producido |
| ● **aprendiendo**, «lunes: 1 de 3 días» | fase de aprendizaje: cuántas de las aciertos necesarias tiene ya el día de la semana de hoy |
| «Primera previsión como pronto el jue 1/10» | el primer día posible con previsión si el evento ocurre cada día desde hoy |
| gris, «en descanso hoy» | pausa o vacaciones, el motivo está arriba en el widget. Con «suspendido hoy» aparece directamente junto al evento. |
| «Cada día como sábado desde el 12/10» o «En pausa desde el …» | el modo en curso, arriba en «Rutinas de hoy» (a partir de la versión 2.1.0, [capítulo 9](#9-vacaciones-días-libres-y-excepciones)) |
| «provisional» | la previsión sale de los laborables o del fin de semana juntos |
| gris, «Sin previsión hoy (día libre) · lun 17:00» | el día no está seleccionado en el evento, detrás aparece la próxima vez. En la semana pone «libre». |
| «Esperando el primer aviso» | todavía no ha llegado ningún aviso para el evento |

**Símbolos:** puerta para la llegada, sol para levantarse, luna para acostarse, reloj para tus propios eventos. El símbolo depende de la plantilla con la que se creó el evento.

Los widgets se actualizan con cada aviso y cada minuto. Claro y oscuro siguen al panel.

[↑ Índice](#contenido)

## 12. Mudanza desde la app antigua

Desde la versión 2.0, Ritmo diario es una app nueva en la App Store. La app antigua se llama ahora **«Ritmo diario Legacy»** y tiene un icono gris. Sigue funcionando hasta que te hayas cambiado, pero ya no se desarrolla. La antigua y la nueva pueden funcionar a la vez.

**Esto lo toma la nueva app por sí sola:** eventos con todos los ajustes, todo lo aprendido, días excepcionales, festivos y pausas.

**Esto no es automático:** Los Flows y los widgets los cambias a mano, porque Homey no permite a las apps modificarlos.

### Así te mudas

1. **Actualizar la app antigua.** Necesita al menos la versión 1.2.2, si no, no puede entregar sus datos.
2. **Instalar la nueva app** y abrir sus ajustes. Si aún no tiene eventos propios, en el primer inicio lo toma todo de la app antigua. Arriba aparece la sección **«Mudanza desde la app antigua»** con la fecha en que tomó los datos.
3. **Cambiar los Flows:** En cada Flow, sustituye las tarjetas de la app antigua por las del mismo nombre de la nueva, también los tags. Para las tarjetas antiguas «… previsto en … minutos» y «… no ha ocurrido», usa la tarjeta «… minutos antes de la hora prevista / después de la hora prevista, solo si aún no ha ocurrido».
4. **Cambiar los widgets:** Añade al panel los widgets de la nueva app y quita los antiguos.
5. **Tomar el último estado:** Mientras tus Flows sigan avisando a la app antigua, solo ella sigue aprendiendo. Después del cambio, toca una vez **Volver a tomar**. Esto sustituye todos los eventos de la nueva app por los de la antigua. La nueva app conserva un modo «A partir de hoy, tratar los días como …» en curso, una pausa sin fin y tu elección de aprendizaje (a partir de la versión 2.1.0).
6. **Eliminar la app antigua.**

<img src="bilder/es/move.png" alt="Sección Mudanza desde la app antigua en los ajustes de la app" width="320">

> ⚠️ Si ya has creado eventos propios en la nueva app, no toma nada por sí sola. Toca entonces **Tomar datos**. Tus nuevos eventos se sustituyen.

### Si te quedas con la app antigua

La app antigua (versión 1.2.3) aprende y calcula igual, así que la mayor parte de esta guía vale también para ella. Esto solo existe en la nueva app:

- todo lo que lleva la indicación «a partir de la versión 2.1.0»: los interruptores «Vacaciones» y «Días libres en casa», la pausa sin fin, «A partir de hoy, tratar los días como …» y los disparadores para vacaciones
- **Correcciones de la 2.0.3:** En la app antigua, «Suspender la previsión de … hoy» puede afectar también al día siguiente en la fase de aprendizaje o al usarlo por segunda vez. Tras una llegada tardía, allí también se queda «Hoy no ha ocurrido».

[↑ Índice](#contenido)

## 13. Preguntas frecuentes

Toca una pregunta para ver la respuesta.

<details>
<summary><b>Después de unos días todavía no hay previsión</b></summary>

Para los laborables juntos la app necesita 3 aciertos, para cada día de la semana unas 3 semanas. Comprueba en «Últimos avisos» si llegan los avisos.

</details>

<details>
<summary><b>En la tarjeta pone «Aún no hay eventos»</b></summary>

Añade primero un evento en los ajustes de la app.

</details>

<details>
<summary><b>En «Avisar estado» falta mi evento</b></summary>

Se creó como momento. Usa «Avisar …» o añade un evento con estado encendido/apagado.

</details>

<details>
<summary><b>Por la mañana se detecta una llegada, aunque solo he abierto la cerradura</b></summary>

La puerta se cierra con llave por la noche. Activa el periodo de silencio en el evento ([capítulo 5](#5-cómo-aprende-la-app)).

</details>

<details>
<summary><b>Después de levantarme, el tag «hora prevista» ya muestra la hora de mañana</b></summary>

Es así a propósito: los tags valen para la próxima vez. Si hoy ya ha ocurrido, lo compruebas con «… ha ocurrido hoy».

</details>

<details>
<summary><b>«… antes de la hora prevista» no se activa</b></summary>

- El evento ya ha ocurrido hoy, o el estado era «encendido» en ese momento. Entonces la tarjeta se activa en cuanto pasa a «apagado».
- La fiabilidad está por debajo de la fiabilidad mínima (estado «Demasiado incierto para los disparadores»).
- Hay una pausa, vacaciones o un día excepcional sin disparadores, el evento está suspendido hoy, o el día no está seleccionado en «Previsión en estos días». Lo que se aplica ahora lo muestra la sección «Modo» (a partir de la versión 2.1.0).

</details>

<details>
<summary><b>El interruptor «Vacaciones» está apagado, aunque la app ha detectado vacaciones</b></summary>

Es así a propósito. El interruptor solo muestra una pausa que has iniciado tú. Las vacaciones detectadas las ves en el widget y en los ajustes de la app, y con «Vacaciones detectadas automáticamente» puedes iniciar un Flow (a partir de la versión 2.1.0).

</details>

<details>
<summary><b>El widget «Evento» muestra otro evento distinto del que quiero</b></summary>

Elige el evento en los ajustes del widget. Si no eliges, muestra el primer evento de los ajustes de la app.

</details>

<details>
<summary><b>En el widget pone «Evento no encontrado»</b></summary>

El evento se ha eliminado. Elige otro en los ajustes del widget.

</details>

<details>
<summary><b>La primera previsión llega más tarde de lo que indica el widget</b></summary>

El widget indica el primer día posible si el evento ocurre cada día desde hoy. Los días sin aviso, las pausas o las vacaciones lo retrasan.

</details>

<details>
<summary><b>He cambiado el nombre de un evento, la tarjeta muestra todavía el antiguo</b></summary>

La tarjeta sigue funcionando. Vuelve a elegir el evento para ver el nombre nuevo.

</details>

<details>
<summary><b>Un solo día no encaja en absoluto (valor atípico)</b></summary>

En el historial está marcado en amarillo. Apenas desplaza la mediana, pero baja la fiabilidad. Si el día fue una excepción, quítalo con «no contar».

</details>

<details>
<summary><b>Quiero iniciar un Flow también al salir</b></summary>

Usa el disparador «Estado de … avisado» y comprueba en el Flow el tag «Estado es encendido». «… detectado» solo se activa con la llegada.

</details>

<details>
<summary><b>«Actualiza primero la app antigua a la versión 1.2.2 o posterior.»</b></summary>

La app antigua es demasiado antigua para la mudanza. Actualízala en la app de Homey y vuelve a abrir los ajustes de la nueva app.

</details>

<details>
<summary><b>«La app antigua no responde. ¿Está en marcha?»</b></summary>

La app antigua está instalada, pero parada o arrancando. Iníciala y toca «Tomar datos».

</details>

<details>
<summary><b>«La app antigua no tiene eventos, no hay nada que tomar.»</b></summary>

En la app antigua no se ha creado ningún evento. Añade tus eventos directamente en la nueva app ([capítulo 3](#3-añadir-un-evento)).

</details>

<details>
<summary><b>¿Qué pasa con el cambio de hora?</b></summary>

Nada especial. La app calcula con la hora local, las 17:00 siguen siendo las 17:00.

</details>

<details>
<summary><b>¿Qué datos guarda la app?</b></summary>

Las horas de tus avisos de los últimos 90 días y tus excepciones, localmente en Homey. La app no envía nada a una nube.

</details>

### Obtener ayuda

Pregunta en el foro de Homey: [alemán](https://community.homey.app/t/161783) o [inglés](https://community.homey.app/t/161782).

Si hay un error, ayuda un informe de diagnóstico:

1. Al final de los ajustes de la app, activa **Activar registro** y espera a que el error vuelva a aparecer.
2. En la app de Homey abre **Más → Apps → Ritmo diario** y envía un **informe de diagnóstico**.
3. Publica en el foro el ID de registro que aparece.

[↑ Índice](#contenido)

## 14. Novedades de las últimas versiones

- **2.1.0** (versión de prueba): Vacaciones y días libres sin un Flow diario, con pausa sin fin, «A partir de hoy, tratar los días como …» y los interruptores «Vacaciones» y «Días libres en casa». Nuevos disparadores «Vacaciones detectadas automáticamente» y «Vacaciones terminadas». Los ajustes y el widget muestran el modo y desde cuándo se aplica ([capítulo 9](#9-vacaciones-días-libres-y-excepciones)).
- **2.0.3:** «Suspender la previsión de … hoy» acierta siempre con el día correcto. «Tomar datos» ya no borra tus eventos si la app antigua no tiene ninguno. Tras una llegada tardía, el estado vuelve a ser correcto.
- **2.0.1:** «Pausar todas las previsiones durante … días» admite más de 60 días.
- **2.0.0:** App nueva en la App Store con mudanza desde la antigua ([capítulo 12](#12-mudanza-desde-la-app-antigua)).

[↑ Índice](#contenido)

[‹ Todas las guías](../README.es.md)
