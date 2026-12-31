<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Todas las guías](../README.es.md)

# Señal de vida para Homey – Guía de uso

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · **Español** · [Svenska](README.sv.md) · [Norsk](README.no.md) · [Dansk](README.da.md)


<img src="bilder/large.png" alt="Unas manos cambian la batería de un contacto de ventana" width="500">

**Versión 0.6.2** · Actualizado en diciembre de 2026 · [App en la Homey App Store](https://homey.app/a/com.andresensoft.signoflife/) · [Preguntas en el foro](https://community.homey.app/t/164267)

**Señal de vida** te avisa cuando un dispositivo se queda callado, deja de estar disponible o se queda sin batería. Un contacto de ventana con la batería agotada no se despide, simplemente calla. La app aprende para cada dispositivo cuánto tiempo pasa normalmente sin dar señales y solo avisa cuando tarda más de lo habitual.

La app solo lee. No controla nada, no cambia los ajustes de tus dispositivos y no añade dispositivos propios. Todos los datos se quedan en tu Homey.

> ℹ️ En la App Store está la versión 0.5.1. El modo vacaciones y todo lo que aparece desde la 0.5.2 en el [capítulo 14](#14-novedades-de-las-últimas-versiones) ya están en la [versión de prueba](https://homey.app/a/com.andresensoft.signoflife/test/) y llegarán más adelante a la tienda.

## Contenido

1. [Requisitos](#1-requisitos)
2. [Instalación](#2-instalación)
3. [Primeros pasos](#3-primeros-pasos)
4. [Qué se avisa](#4-qué-se-avisa)
5. [Mensajes](#5-mensajes)
6. [Resumen general y dispositivos](#6-resumen-general-y-dispositivos)
7. [Baterías](#7-baterías)
8. [Modo vacaciones](#8-modo-vacaciones)
9. [Registro](#9-registro)
10. [Tarjetas Flow](#10-tarjetas-flow)
11. [Widgets para el panel](#11-widgets-para-el-panel)
12. [Todos los ajustes](#12-todos-los-ajustes)
13. [Preguntas frecuentes y errores](#13-preguntas-frecuentes-y-errores)
14. [Novedades de las últimas versiones](#14-novedades-de-las-últimas-versiones)

**Ayuda rápida:** [No llega ningún push](#push-al-móvil) · [Falsa alarma en un dispositivo](#13-preguntas-frecuentes-y-errores) · [¿Qué hacer antes de las vacaciones?](#8-modo-vacaciones) · [Indicar el tipo de batería](#7-baterías)

Toca las imágenes para verlas más grandes.

## 1. Requisitos

- **Homey Pro** con la versión 12.4.5 de Homey o posterior.
- Internet solo para las sugerencias de tipos de batería ([capítulo 7](#7-baterías)).

[↑ Índice](#contenido)

## 2. Instalación

1. Abre la página en la Homey App Store: https://homey.app/a/com.andresensoft.signoflife/
2. Toca **Instalar** y elige tu Homey.

Reconocerás la app por este símbolo:

<img src="bilder/icon-app.png" alt="Icono de la app Señal de vida: una casa con una línea de pulso" width="72">

Homey pide permiso para acceder a todos los dispositivos. Sin él, la app no puede ver cuándo dio señales un dispositivo por última vez.

La app está disponible en alemán, inglés, neerlandés, francés, italiano, español, sueco, noruego y danés. Usa el idioma de tu Homey.

[↑ Índice](#contenido)

## 3. Primeros pasos

Todo se ajusta en la página de ajustes: **Más → Apps → Señal de vida → Ajustes**.

1. **Elegir dispositivos:** En el resumen general, toca **Elegir dispositivos** y marca los dispositivos. Con **Todos** tomas una habitación entera. Se guarda al momento.
2. **Enviar mensaje de prueba:** En el resumen general aparece la pregunta «¿Llegan los mensajes a tu móvil?». Toca **Enviar mensaje de prueba** y después responde con **Uno de ellos**, **Los dos** o **Ninguno** ([capítulo 5](#5-mensajes)).
3. **Esperar dos semanas:** Durante la fase de aprendizaje, «no da señales» puede ser una falsa alarma. La app te lo indica con un recuadro amarillo.

<img src="bilder/es/auswaehlen.png" alt="Elegir dispositivos: lista por habitaciones con casillas" width="320">

> 💡 **Muy adecuados** son los dispositivos con batería y los que a veces se quedan callados. Los dispositivos que añadas más tarde a Homey se incluyen automáticamente si tienen batería. Puedes cambiarlo en **Ajustes → Selección de dispositivos**.

[↑ Índice](#contenido)

## 4. Qué se avisa

| Caso | Significado |
|---|---|
| **No da señales** | El dispositivo no ha enviado nada durante más tiempo del habitual. |
| **No disponible** | Homey o la app del dispositivo lo indica como no disponible, y desde hace más de 30 minutos. |
| **Batería baja** | El nivel está por debajo del 20 %. El aviso termina solo 10 puntos por encima del umbral. |
| **Batería probablemente agotada** | El dispositivo ya no da señales o no está disponible, y la batería ya estaba débil (30 % o menos). Así que cambia primero la batería. |
| **Problema resuelto** | El dispositivo vuelve a funcionar. |
| **Batería cambiada** | El nivel ha subido al menos 30 puntos y se ha mantenido así 3 horas, o has registrado el cambio (cuenta al momento). Las dos cosas juntas dan un solo mensaje. |

### Cómo aprende la app

- El límite es la **pausa más larga de los últimos 30 días por 2**. Ejemplo: si un sensor estuvo callado 5 horas como máximo, la app avisa a las 10 horas.
- **Una sola pausa inusualmente larga** cuenta como máximo el doble de la segunda más larga. Solo cuenta por completo si se repite.
- **Los sensores que dan señales con regularidad** aprenden durante 7 días. Hasta entonces, la app avisa tras 24 horas sin señales. El límite aprendido está entre 1 hora y 7 días.
- **Los dispositivos que solo dan señales al usarse** (luces, enchufes, botones, persianas, cámaras, contactos de ventana y puerta, sensores de movimiento simples) aprenden durante 14 días. Hasta entonces, la app avisa como pronto a los 7 días, contados desde el inicio de la vigilancia. El límite aprendido está entre 2 y 30 días. Si un dispositivo así da señales con regularidad, p. ej. un enchufe con una medición por minuto, basta un límite desde 12 horas.
- **Los detectores de humo, agua y gas** y otros detectores sin valores medidos aprenden durante 7 días. Hasta entonces, también para ellos se aplican 7 días desde el inicio de la vigilancia. El límite aprendido es de 30 días como máximo.
- **La app no aprende las interrupciones como pausa normal:** una batería agotada, un dispositivo no disponible o en pausa y el tiempo en que Homey o la app estaban apagados. Por eso, si Homey estuvo apagado más tiempo, la app no avisa enseguida de todos los dispositivos. Y al revés, un corte breve tras un reinicio no cuenta como señal de vida.
- Si el historial de Homey (Insights) ya tiene valores de al menos 7 días, la app los usa como referencia hasta el final de la fase de aprendizaje, por precaución multiplicados por 3.
- **Dispositivos iguales:** Si ya tienes dispositivos iguales aprendidos, uno nuevo toma de ellos su primer límite.
- **Detectar vacaciones:** Si no hay nadie en casa durante más de 24 horas, ese tiempo no cuenta para los dispositivos que solo dan señales al usarse. Los mensajes sobre ellos esperan hasta la vuelta. Para ello, en Homey debe estar configurada la presencia de las personas. Sin presencia, usa el **modo vacaciones** ([capítulo 8](#8-modo-vacaciones)).
- **Zigbee:** Aquí también cuenta como señal de vida «visto por última vez» en la red Zigbee.
- Algunos dispositivos nunca envían valores a Homey, p. ej. algunos detectores de humo en la nube. En ellos aparece «sin valores» y la app solo comprueba si están disponibles.

### Fallos conjuntos

Si falla un fusible, un router o la nube de un fabricante, varios dispositivos dejan de dar señales a la vez. La app lo reconoce por sí sola, no hay nada que ajustar.

- **Aviso más temprano:** Si al menos tres dispositivos que normalmente dan señales con regularidad se quedan callados a la vez y pertenecen a la misma app o a la misma habitación, el mensaje llega tras unas 2 horas y no solo al alcanzar el límite de cada dispositivo.
- **Un mensaje en lugar de muchos,** con todos los nombres y la causa probable.
- **No se aprende:** El tiempo del fallo no cuenta como pausa normal.
- **También agrupados en otros casos:** el mismo caso en varios dispositivos más o menos a la vez, los recordatorios, los mensajes tras las horas de silencio y «Problema resuelto». Con «Problema resuelto», la app espera hasta 10 minutos a los demás dispositivos.

**Así es un mensaje conjunto:**

> 🔕 4 dispositivos no dan señales  
> Enchufe banco de trabajo, Enchufe cargador, Enchufe luz, Enchufe bomba  
> Probablemente una causa común: Garaje · Shelly. Sin señales desde hace 2 h.

[↑ Índice](#contenido)

## 5. Mensajes

En la pestaña **Mensajes** marcas para cada caso qué vías se usan.

<img src="bilder/es/meldungen.png" alt="Pestaña Mensajes: tabla con casillas por caso y vía" width="320">

- **Cronología**: entrada en la cronología de Homey, con push si quieres. *De fábrica: activado, salvo en «Problema resuelto».*
- **Flow**: inicia tus Flows con las tarjetas de la app. *De fábrica: activado.*
- **Resumen**: el caso cuenta en el resumen. *De fábrica: marcado, el resumen en sí está desactivado.*
- **Recordatorio**: el caso se avisa repetidamente. *De fábrica: marcado, el recordatorio en sí está desactivado.*

### Push al móvil

Homey no permite que las apps envíen notificaciones push por sí mismas. Hay dos vías.

> ⚠️ **Importante:** Usa solo **una** vía por caso; si no, el mensaje llega dos veces.

**Vía A: cronología con push (sin Flow)**

1. En la tabla, marca la columna **«Cron.»** para los casos que quieras.
2. En la app Homey, activa **Más → Ajustes → Cronología → Señal de vida → Notificación push**. Cada usuario lo decide por sí mismo.

**Vía B: Flow (destinatarios a elegir)**

1. En la tabla, marca la columna **«Flow»** para los casos que quieras.
2. Crea un Flow: **Cuando** Señal de vida *Un mensaje push está listo*, **Entonces** Homey *Enviar una notificación push*.
3. Elige los destinatarios e inserta como texto solo la etiqueta **Texto**. Ya indica el dispositivo, el tipo y la habitación.

Un Flow basta para todos los casos. Después toca **Enviar mensaje de prueba**. La app envía un mensaje por la cronología y otro por el Flow y pregunta qué ha llegado:

<p>
<img src="bilder/es/test-1.png" alt="Aviso con el botón Enviar mensaje de prueba" width="320">
<img src="bilder/es/test-2.png" alt="Pregunta tras la prueba: Uno de ellos, Los dos o Ninguno" width="320">
</p>

### Resumen, recordatorio y horas de silencio

Los tres están desactivados de fábrica. Toca la línea para ajustarlos.

- **Resumen:** cada día o cada semana, un mensaje con todos los problemas abiertos y una **lista de la compra de baterías**. Solo llega si hay algo pendiente. **Crear ahora** lo envía al momento.
- **Recordatorio:** repite un mensaje mientras exista el problema, p. ej. cada 3 días y 5 veces como máximo. Los problemas confirmados y los dispositivos en pausa no se repiten.
- **Horas de silencio:** El push y la cronología esperan hasta el final, p. ej. de 22:00 a 7:00. Después llega un mensaje por caso con todos los dispositivos. Si un problema ya ha desaparecido, no llega nada. Los mensajes como «Problema resuelto» se omiten durante ese tiempo. Tus demás Flows siguen iniciándose al momento.

Si el modo vacaciones está activado, el resumen también lo indica, con los dispositivos en los que no se comprueba el silencio.

[↑ Índice](#contenido)

## 6. Resumen general y dispositivos

<p>
<img src="bilder/es/uebersicht.png" alt="Pestaña Resumen general: problemas abiertos, estadísticas y baterías" width="320">
<img src="bilder/es/geraete.png" alt="Pestaña Dispositivos: dispositivos vigilados por habitaciones" width="320">
</p>

El **resumen general** muestra arriba lo que necesita atención. Debajo están las estadísticas y las baterías: problemas, duración media hasta la solución, «Los más problemáticos» y las baterías necesarias en los próximos 30 días. **Comprobar ahora** inicia una comprobación al momento.

En la pestaña **Dispositivos** buscas, filtras, ordenas y agrupas los dispositivos vigilados, p. ej. por habitación o nivel de batería. Las indicaciones de la derecha significan: **Sin señales** (no da señales), **Sin conexión** (no disponible), **¿Agotada?** (batería probablemente agotada), un porcentaje (nivel de batería).

### Página de un dispositivo

<img src="bilder/es/geraet.png" alt="Página de un dispositivo con señal de vida, batería y controles" width="320">

- **Señal de vida:** cuándo dio señales el dispositivo por última vez, cuánto del tiempo permitido ha transcurrido, hasta cuándo debe dar señales y por qué.
- **Batería:** nivel, historial, tipo y previsión de cuánto durará todavía.
- **Controles:**
    - **Confirmar:** Ya lo sabes. No habrá más recordatorios del problema y no aparece en el resumen. En la app sigue visible hasta que se resuelva.
    - **Pausar:** durante 1 día, 1 semana, 1 mes o 3 meses, p. ej. si el dispositivo está apagado a propósito.
    - **Batería cambiada:** por si la app no ha notado el cambio por sí sola.
    - **Vigilar:** activa o desactiva la vigilancia.
- **Valores propios para este dispositivo:** límite propio para «no da señales», umbral de batería propio, comportamiento en vacaciones y más. Un campo vacío toma el valor general.

[↑ Índice](#contenido)

## 7. Baterías

- **Nivel:** viene del dispositivo. Algunos dispositivos no envían un porcentaje, sino solo una alarma. Entonces cuenta la alarma.
- **Previsión:** Al empezar la vigilancia, la app lee el historial de la batería en Homey Insights (hasta 6 meses). Si no lo hay, necesita unas dos semanas.
- **Cambio:** Si el nivel sube de golpe, la app espera 3 horas. Solo si se mantiene alto se considera cambiada la batería. Así, una bajada breve, p. ej. por el frío, no es un cambio.
- **Tipo:** Casi ningún dispositivo indica por sí mismo su tipo de batería. La app usa en este orden: tu valor en el dispositivo, tu valor para el modelo, una coincidencia en la lista comunitaria **Battery Notes** (se carga cada semana) y el dato de la app del dispositivo.
- **Fijar el tipo:** **Ajustes → Tipos de batería**. Una entrada vale para todos los dispositivos iguales. El tipo aparece después en los mensajes y en la lista de la compra.
- **Apps que reúnen muchos dispositivos distintos** (p. ej. Zigbee2MQTT): La app los distingue por modelo. Si la app del dispositivo no indica un modelo, una entrada vale para todos los dispositivos del mismo tipo, p. ej. para todos sus contactos de ventana. En la página de un dispositivo, **Para todos los dispositivos iguales** está entonces desactivado al principio.
- **Las baterías domésticas, los coches, los robots aspiradores y dispositivos similares** se cargan continuamente. En ellos la app no avisa ni de «Batería baja» ni de «Batería cambiada». Si aun así quieres un aviso, introduce en la página del dispositivo, en **Valores propios**, un valor en «Batería baja por debajo de».

[↑ Índice](#contenido)

## 8. Modo vacaciones

Durante las vacaciones, los botones, los contactos de ventana y puerta o los sensores de movimiento suelen pasar semanas sin dar señales porque nadie los usa. El modo vacaciones evita avisos falsos por ello. Está disponible desde la versión 0.6.0.

<img src="bilder/es/urlaub.png" alt="Modo vacaciones en los ajustes con interruptor y dispositivo que lo controla" width="360">

- **Dispositivos que solo dan señales al usarse** (p. ej. botones, contactos de ventana y puerta, sensores de movimiento simples, luces): «No da señales» queda en suspenso.
- **Dispositivos que dan señales con regularidad** (p. ej. termostatos, sensores de temperatura) y detectores de humo, agua y gas: siguen totalmente vigilados.
- **«Batería baja» y «No disponible»**: siguen activos para todos los dispositivos.
- **«Batería probablemente agotada»**: en los dispositivos exentos solo llega si no están disponibles.

### Activar y desactivar

Hay tres vías. Vale lo último que se haya activado o desactivado.

- **A mano:** **Ajustes → Modo vacaciones**.
- **Con un Flow:** tarjeta Entonces *Modo vacaciones: activar* o *desactivar*.
- **Con un dispositivo, sin Flow:** En **Dispositivo que controla el modo vacaciones**, elige por ejemplo tu interruptor virtual de vacaciones. Si lo enciendes, empieza el modo vacaciones; si lo apagas, termina. La app solo lee el interruptor y nunca lo cambia.

Al activarlo y desactivarlo, la app escribe una entrada en la cronología, también durante las horas de silencio. El resumen general, el resumen y el widget **Estado de Señal de vida** muestran desde cuándo está activo el modo y qué dispositivos están exentos.

### Después de las vacaciones

- En los dispositivos exentos, el tiempo empieza de nuevo. Así no se consideran callados enseguida.
- La app no aprende nada de ellos durante las vacaciones. Lo que aprendió antes se mantiene.
- Si un dispositivo ya estaba avisado como callado antes de las vacaciones, el problema sigue abierto hasta que vuelva a dar señales.

### Ajustar por dispositivo

En la página de un dispositivo, en **Valores propios**, está **Seguir vigilando en vacaciones**: *automático*, *sí* o *no*. Entre paréntesis ves qué resulta en automático para este dispositivo. Elige *sí*, por ejemplo, para un sensor de movimiento por el que pasa alguien también en vacaciones. La elección vale también para «Detectar vacaciones».

> ℹ️ **Diferencia con «Detectar vacaciones»:** Eso funciona por sí solo mediante la presencia en Homey y solo actúa tras 24 horas. El modo vacaciones lo activas tú y vale al momento. Las dos cosas funcionan juntas.

[↑ Índice](#contenido)

## 9. Registro

<img src="bilder/es/verlauf.png" alt="Pestaña Registro: lista de mensajes con hora y letras" width="320">

El **registro** es una lista de mensajes como en una instalación industrial. Cada entrada lleva una letra:

| Signo | Significado |
|---|---|
| **A** | aparece: se ha detectado un problema. «activo» significa que todavía existe. |
| **D** | desaparece: el problema ya no está, con su duración. |
| **C** | confirmado |
| **M** | mensaje enviado, retenido (horas de silencio) o fallido |
| **O** | operación: en pausa, reanudado, «Batería cambiada» o modo vacaciones activado y desactivado |
| **I** | info: corte breve o ausencia larga, sin aviso. Los cortes de muchos dispositivos, p. ej. tras un reinicio, están en una sola entrada. |

Las entradas se conservan 30 días, 500 como máximo.

[↑ Índice](#contenido)

## 10. Tarjetas Flow

**Cuando …**

- Problema detectado: [Causa] en [Dispositivo]
- Problema resuelto: [Causa] en [Dispositivo]
- Batería cambiada en [Dispositivo]
- La batería de [Dispositivo] se agota en [Número] días o menos
- El resumen está listo
- Un mensaje push está listo

**Y …**

- [Dispositivo] tiene un problema: [Causa]
- Al menos [Número] dispositivos tienen un problema: [Causa]
- La vigilancia de [Dispositivo] está en pausa
- El modo vacaciones está activado

**Entonces …**

- Confirmar el problema de [Dispositivo]
- Registrar el cambio de batería de [Dispositivo]
- Crear el resumen ahora
- Pausar [Dispositivo] durante [Número] días
- Reanudar la vigilancia de [Dispositivo]
- Comprobar los dispositivos ahora
- Modo vacaciones: [activar/desactivar]

Como dispositivo, en las tarjetas Cuando también puedes elegir **Cualquier dispositivo vigilado**. Las tarjetas ofrecen etiquetas como dispositivo, habitación, problema, nivel de batería y tipo de batería.

«La batería de [Dispositivo] se agota en [Número] días o menos» se inicia solo una vez por batería, aunque la previsión oscile.

Si fallan varios dispositivos a la vez, «Problema detectado» y «Problema resuelto» se inician para cada dispositivo. «Un mensaje push está listo» se inicia una vez por mensaje. «Batería cambiada» se inicia en cuanto el cambio es seguro, es decir, tras 3 horas o justo después de registrarlo.

> ⚠️ **Importante:** «Problema detectado», «Problema resuelto», «Batería cambiada» y «Un mensaje push está listo» solo se inician en los casos que tienen marcado **Flow** en **Mensajes**. «El resumen está listo» necesita el interruptor **Activar el Flow** en el resumen.

**Ejemplo «Sensor de fugas de agua»:** Cuando *Problema detectado: cualquier problema en Sensor de agua sótano* → Entonces altavoz: *«El sensor de agua del sótano necesita ayuda»*.

**Ejemplo «Compras»:** Cuando *El resumen está listo* → Entonces nota o correo con la etiqueta *Lista de la compra*.

**Ejemplo «Obras»:** Cuando un interruptor está encendido → Entonces *Pausar Sensor de movimiento pasillo durante 14 días*.

**Ejemplo «Avisar a los vecinos en vacaciones»:** Cuando *Problema detectado: cualquier problema en Sensor de agua sótano*, Y *El modo vacaciones está activado* → Entonces correo a los vecinos.

[↑ Índice](#contenido)

## 11. Widgets para el panel

Hay cinco widgets. No hay nada que ajustar. Las imágenes muestran datos de ejemplo.

**Dispositivos con problemas**: todos los problemas abiertos con causa y habitación.

<img src="bilder/es/widget-problems.png" alt="Widget Dispositivos con problemas" width="320">

**Estado de Señal de vida**: número de problemas, bien, en pausa, confirmados, y el modo vacaciones mientras está activado.

<img src="bilder/es/widget-status.png" alt="Widget Estado de Señal de vida" width="320">

**Baterías pronto agotadas**: dispositivos según la previsión, primero los más urgentes.

<img src="bilder/es/widget-forecast.png" alt="Widget Baterías pronto agotadas" width="320">

**Última señal**: cuánto tiempo llevan los dispositivos sin dar señales y cuánto del límite ha transcurrido.

<img src="bilder/es/widget-silence.png" alt="Widget Última señal" width="320">

**Habitaciones**: para cada habitación, si todo está bien.

<img src="bilder/es/widget-rooms.png" alt="Widget Habitaciones" width="320">

[↑ Índice](#contenido)

## 12. Todos los ajustes

Después de los dos puntos está el valor de fábrica.

### Dispositivos nuevos

- **Vigilar automáticamente los dispositivos nuevos:** activado. Dispositivos que añadas más tarde a Homey.
- **Solo dispositivos con batería:** activado. Vale para los dispositivos incluidos automáticamente.
- **Vigilar automáticamente los nuevos dispositivos de las habitaciones elegidas:** desactivado. Solo habitaciones que hayas activado enteras.

### Detección

- **Predeterminado: sin señales tras:** 24 horas. Vale para sensores con valores medidos hasta que estén aprendidos.
- **Aprender el intervalo habitual:** activado. Límite propio para cada dispositivo.
- **Batería baja por debajo de:** 20 %. Umbral para el aviso.
- **No disponible cuenta tras:** 30 minutos. Evita mensajes por cortes breves.

### Vacaciones

- **Detectar vacaciones:** activado. Véase el [capítulo 4](#4-qué-se-avisa).
- **Modo vacaciones:** desactivado. Véase el [capítulo 8](#8-modo-vacaciones).
- **Dispositivo que controla el modo vacaciones:** ninguno. Un dispositivo con encendido/apagado, p. ej. un interruptor virtual.

### Avanzado

- **Factor del límite aprendido:** 2. Mayor = más tarde, pero menos falsas alarmas.
- **Límite aprendido como mínimo / como máximo:** 1 hora / 7 días. Para sensores. El máximo vale también para luces, botones y similares hasta que estén aprendidos.
- **Fase de aprendizaje de los sensores:** 7 días. Los dispositivos que solo dan señales al usarse aprenden siempre durante 14 días.
- **Sin señales y batería por debajo de:** 30 %. A partir de aquí aparece «Batería probablemente agotada».
- **La ausencia es larga a partir de:** 24 horas. Para «Detectar vacaciones».
- **Espera tras el inicio:** 5 minutos. Sin mensajes mientras Homey se inicia.
- **Escribir registro:** desactivado. Solo para buscar errores.

<details>
<summary>Mostrar la imagen de la página de ajustes</summary>

<img src="bilder/es/einstellungen.png" alt="Pestaña Ajustes con selección de dispositivos, detección y modo vacaciones" width="320">

</details>

El botón redondo **«?»** de arriba a la derecha abre la **Ayuda** con todas las explicaciones desplegables.

[↑ Índice](#contenido)

## 13. Preguntas frecuentes y errores

Toca una pregunta para ver la respuesta.

<details>
<summary><b>No llega ningún push</b></summary>

En **Mensajes → Push al móvil**, configura una de las dos vías y envía un mensaje de prueba ([capítulo 5](#5-mensajes)).

</details>

<details>
<summary><b>Los mensajes llegan dos veces</b></summary>

En este caso están marcadas la cronología con push y Flow. Quita una de las dos marcas.

</details>

<details>
<summary><b>«Señal de vida» falta en los ajustes de la cronología de Homey</b></summary>

Solo aparece tras el primer mensaje. Toca una vez **Enviar mensaje de prueba**.

</details>

<details>
<summary><b>Un dispositivo figura como «no da señales», pero funciona</b></summary>

Cambia pocas veces. En la página del dispositivo, en **Valores propios**, introduce un tiempo más largo o ponlo en pausa.

</details>

<details>
<summary><b>En vacaciones, los botones o contactos de ventana figuran como callados</b></summary>

Activa el **modo vacaciones** ([capítulo 8](#8-modo-vacaciones)).

</details>

<details>
<summary><b>Se avisa de un dispositivo callado a pesar del modo vacaciones</b></summary>

Normalmente da señales con regularidad, por eso sigue vigilado. En la página del dispositivo, en **Valores propios**, elige *no* en **Seguir vigilando en vacaciones**.

</details>

<details>
<summary><b>Mensaje con «Todavía aprendiendo este dispositivo hasta el …, posible falsa alarma»</b></summary>

El dispositivo es nuevo. El límite se vuelve más preciso en los próximos días.

</details>

<details>
<summary><b>Un dispositivo no muestra porcentaje</b></summary>

Solo envía una alarma de batería. Entonces solo cuenta esa.

</details>

<details>
<summary><b>No se avisa de una batería doméstica o un robot aspirador sin carga</b></summary>

Es intencionado, porque estos dispositivos se cargan continuamente. Con un valor propio en el dispositivo, la app sí avisa ([capítulo 7](#7-baterías)).

</details>

<details>
<summary><b>«Batería cambiada» no llega al momento</b></summary>

La app espera 3 horas para ver si el nuevo nivel se mantiene. En la página del dispositivo también puedes registrar el cambio al momento.

</details>

<details>
<summary><b>Sin previsión</b></summary>

Todavía hay poco historial, o el dispositivo solo indica el nivel en pasos grandes.

</details>

<details>
<summary><b>En la lista de la compra aparece «tipo desconocido»</b></summary>

En **Ajustes → Tipos de batería**, fija el tipo para el modelo.

</details>

<details>
<summary><b>Justo después de un reinicio no llega nada</b></summary>

Durante los primeros 5 minutos la app no avisa de problemas nuevos.

</details>

<details>
<summary><b>Un Flow con «Problema detectado» no se inicia</b></summary>

En **Mensajes**, marca **Flow** para este caso y comprueba que el dispositivo esté vigilado.

</details>

<details>
<summary><b><i>Señal de vida todavía se está iniciando …</i></b></summary>

Espera unos minutos y vuelve a intentarlo.

</details>

**Si tienes problemas:** en **Ajustes → Avanzado**, activa el registro (contiene nombres de dispositivos), reproduce el problema y envía un **informe de diagnóstico** desde la página de la app. Las preguntas y comentarios son bienvenidos en el foro de Homey: https://community.homey.app/t/164267

[↑ Índice](#contenido)

## 14. Novedades de las últimas versiones

- **0.6.2:** Corregido un cierre inesperado de la 0.6.1 unos diez minutos después del inicio.
- **0.6.1:** La app necesita menos memoria. El manejo y los mensajes siguen igual.
- **0.6.0:** El [modo vacaciones](#8-modo-vacaciones) es nuevo. Los dispositivos de apps como Zigbee2MQTT se distinguen por modelo.
- **0.5.3:** Si fallan varios dispositivos a la vez, llega un mensaje en lugar de muchos. Un reinicio de Homey ya no cuenta como señal de vida.
- **0.5.2:** Las interrupciones ya no se aprenden como pausa normal.

[↑ Índice](#contenido)

[‹ Todas las guías](../README.es.md)
