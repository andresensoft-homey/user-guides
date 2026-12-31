<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Todas las guías](../README.es.md)

# Zendure Classic para Homey – Guía

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · [Italiano](README.it.md) · **Español**

<img src="bilder/icon-app.png" alt="Icono de la app Zendure Classic: hub blanco sobre verde" width="96">

**Versión 2.0.4** · Actualizado en diciembre de 2026 · [App en la Homey App Store](https://homey.app/a/com.andresensoft.zendureclassic/) · [Preguntas en el foro](https://community.homey.app/t/160523)

Con la app **Zendure Classic** conectas a Homey Pro dispositivos Zendure más antiguos: sobre todo el **SolarFlow Hub 1200** y el **Hub 2000**, y también el **AIO 2400** y el **Ace 1500**. Ves la potencia solar, la batería y la salida a casa, puedes crear Flows y, si quieres, cambiar algunos ajustes del hub desde Homey.

> 🔁 **¿Sigues usando la app antigua «Zendure Classic Legacy»** (icono gris)? Sigue funcionando, la mudanza es recomendable, pero no obligatoria. Cómo se hace y en qué se diferencian las apps está en el [capítulo 11](#11-mudanza-desde-la-app-antigua).

> ℹ️ **Aviso:** la app no es oficial ni es de Zendure. Se ha probado con el SolarFlow Hub 2000 y la batería AB2000. El Hub 1200, el AIO 2400 y el Ace 1500 son compatibles, pero no se han probado. Para dispositivos más nuevos (Hyper 2000, SolarFlow 800 a 4000) está la app oficial **«Zendure»** en la Homey App Store.

## Contenido

1. [Requisitos](#1-requisitos)
2. [Instalación](#2-instalación)
3. [Introducir la Cloud Key](#3-introducir-la-cloud-key)
4. [Añadir dispositivos](#4-añadir-dispositivos)
5. [Qué muestran los dispositivos](#5-qué-muestran-los-dispositivos)
6. [«Solo visualización» y control](#6-solo-visualización-y-control)
7. [Tarjetas de Flow](#7-tarjetas-de-flow)
8. [Widgets para el panel](#8-widgets-para-el-panel)
9. [Homey Energy](#9-homey-energy)
10. [Ajustes de la app y diagnóstico](#10-ajustes-de-la-app-y-diagnóstico)
11. [Mudanza desde la app antigua](#11-mudanza-desde-la-app-antigua)
12. [Preguntas frecuentes y errores](#12-preguntas-frecuentes-y-errores)
13. [Novedades de las últimas versiones](#13-novedades-de-las-últimas-versiones)

**Ayuda rápida:** [Encontrar la Cloud Key](#3-introducir-la-cloud-key) · [Mudarse desde la app antigua](#11-mudanza-desde-la-app-antigua) · [Activar el control](#6-solo-visualización-y-control) · [Buscar un mensaje de error](#12-preguntas-frecuentes-y-errores)

Toca las imágenes para verlas más grandes.

## 1. Requisitos

- **Homey Pro** con la versión 12.3.0 de Homey o posterior.
- Tu dispositivo Zendure está configurado en la **app Zendure** y en línea.
- La **Authorization Cloud Key** de la app Zendure ([capítulo 3](#3-introducir-la-cloud-key)).
- La app se conecta a través de **Zendure Cloud**. Por eso Homey necesita Internet, no la misma red que el hub.

> ⚠️ **Importante:** Zendure solo permite **una** conexión de este tipo por cuenta a la vez. Si ya usas la Cloud Key en Home Assistant, ioBroker u otra app de Homey, las conexiones se cortan entre sí. Usa la clave en un solo sitio.

[↑ Índice](#contenido)

## 2. Instalación

1. Abre la página en la Homey App Store: https://homey.app/a/com.andresensoft.zendureclassic/
2. Toca **Instalar** y elige tu Homey.

> 🔁 **¿Sigues usando la app antigua «Zendure Classic Legacy»?** Entonces lee el [capítulo 11](#11-mudanza-desde-la-app-antigua) antes de añadir los dispositivos. En ese caso no tienes que volver a introducir la Cloud Key.

Reconoces la app por el icono verde de la parte superior de esta página. El gris es el de la app antigua.

La app está disponible en alemán, inglés, neerlandés, francés, italiano y español. Usa el idioma de tu Homey.

[↑ Índice](#contenido)

## 3. Introducir la Cloud Key

1. Abre la **app Zendure** en el móvil e inicia sesión con la cuenta en la que están configurados tus dispositivos.
2. Ve a **Perfil** y toca **Authorization Cloud Key**.
3. Copia **completa** la clave que se muestra.
4. En la app de Homey: **Apps → Zendure Classic → Ajustes**. Mientras no haya ninguna clave guardada, allí están las instrucciones y el campo **«Authorization Cloud Key»**.
5. Pega la clave en el campo y toca **Guardar**.

Tras unos 15 segundos, arriba en la tarjeta **«Zendure Cloud»** aparece **«Conectado a través de Zendure Cloud»** con una marca verde. Debajo, en **«Dispositivos de la cuenta Zendure»**, ves los dispositivos encontrados. Más adelante cambias la clave en la fila **«Zendure Cloud Key»**.

<img src="bilder/es/settings.png" alt="Página de ajustes: conexión con Zendure Cloud y dispositivos de la cuenta" width="320">

> ⚠️ Trata la Cloud Key como una contraseña. Permite consultar los datos de tus dispositivos. La app solo la envía cifrada y solo a servidores de Zendure.

La app solo muestra dispositivos compatibles. Oculta los contadores, los enchufes y los dispositivos SolarFlow más nuevos de la misma cuenta.

[↑ Índice](#contenido)

## 4. Añadir dispositivos

1. En la app de Homey, toca **Dispositivos → +** y elige **Zendure Classic**.
2. Elige el tipo de dispositivo y añade el dispositivo:
    - **Zendure Solar** para los valores solares
    - **Zendure Batería** para la batería
3. Añade **los dos** por cada dispositivo Zendure. El orden no importa.

Si tienes varios dispositivos Zendure o tu dispositivo tiene un nombre propio en la app Zendure, los dispositivos de Homey llevan ese nombre, p. ej. «Balcón Solar» y «Balcón Batería». El nombre propuesto aparece en el idioma configurado en Homey.

| Icono | Dispositivo |
|---|---|
| <img src="bilder/icon-solar.png" alt="Icono del dispositivo Zendure Solar" width="48"> | **Zendure Solar** |
| <img src="bilder/icon-battery.png" alt="Icono del dispositivo Zendure Batería" width="48"> | **Zendure Batería** |

[↑ Índice](#contenido)

## 5. Qué muestran los dispositivos

**Zendure Solar:**

- **Potencia solar** total
- **Entrada solar 1 y 2.** Si tu dispositivo informa de más entradas, aparecen automáticamente.
- **Producción solar hoy** (a medianoche empieza en 0) y **producción solar total**
- **Salida a casa:** lo que el hub entrega en este momento al inversor o a la casa

**Zendure Batería:**

- **Nivel de carga** en porcentaje
- **Potencia de la batería:** positiva al cargar, negativa al descargar
- **Estado de la batería:** cargando, descargando o en espera
- **Temperatura de la batería** (celda más caliente)
- **Tensión máxima y mínima de celda** y **diferencia de tensión de celdas.** Una diferencia pequeña significa que las celdas están bien equilibradas.
- **Salud de la batería** (si el dispositivo la comunica). Con varias baterías cuenta la más débil.
- **En el límite de descarga:** lo que hace el hub cuando la batería está vacía (espera o apagado)
- **Energía cargada** y **energía descargada**
- **Plan energético:** el plan configurado en la app Zendure, p. ej. Smart CT, Ajuste o Programación
- **Límite de carga, límite de descarga, bypass, restablecer bypass, pitido:** los ajustes actuales del hub. Aparecen en cuanto el hub los comunica.
- **Carga desde la red** y **toma de emergencia,** si tu dispositivo las tiene

**Ambos dispositivos:**

- **Alarma de conectividad** (desde la versión 2.0.3): se activa si no han llegado datos durante 15 minutos y se desactiva con el siguiente mensaje. Si el hub se apaga por la noche porque la batería está vacía, la alarma también salta.

Los valores vienen de Zendure Cloud. El hub suele comunicar los cambios en pocos segundos. Además, la app pide todos los valores cada minuto.

### Iconos en el dispositivo

Además de los iconos de Homey para potencia, energía, nivel de carga, temperatura y tensión, la app usa estos iconos:

| Icono | Valor |
|---|---|
| <img src="bilder/symbol-state.png" alt="Icono Estado" width="32"> | Estado de la batería, En el límite de descarga |
| <img src="bilder/symbol-cells.png" alt="Icono Celdas" width="32"> | Diferencia de tensión de celdas, Salud de la batería |
| <img src="bilder/symbol-limit.png" alt="Icono Límite" width="32"> | Límite de carga, Límite de descarga |
| <img src="bilder/symbol-bypass.png" alt="Icono Bypass" width="32"> | Bypass, Restablecer bypass |
| <img src="bilder/symbol-bell.png" alt="Icono Campana" width="32"> | Pitido |
| <img src="bilder/symbol-mode.png" alt="Icono Plan energético" width="32"> | Plan energético |

[↑ Índice](#contenido)

## 6. «Solo visualización» y control

Por ahora solo se pueden controlar el **SolarFlow Hub 1200** y el **Hub 2000**. Del AIO 2400 y el Ace 1500 la app solo muestra valores.

Cada dispositivo de batería empieza en el modo **«Solo visualización»**. Homey solo muestra valores y no cambia nada. Así no se puede modificar nada por error.

**Activar el control:**

1. Abre el dispositivo **Zendure Batería** y luego la **rueda dentada (ajustes)**.
2. En **«Control»**, desactiva la opción **«Solo visualización»**.
3. Si quieres, bloquea ajustes concretos: quita la marca, p. ej., de **«Controlar bypass»**.

En el dispositivo aparecen entonces reguladores, selectores e interruptores para los ajustes permitidos. Las acciones de Flow también funcionan.

- **Límite de carga** (70–100 %): el hub carga la batería hasta este nivel.
- **Límite de descarga** (0–50 %): el hub descarga la batería hasta este nivel.
- **Bypass** (automático / siempre desactivado / siempre activado): el bypass envía la energía solar directamente al inversor, sin pasar por la batería.
- **Restablecer bypass** (activado / desactivado): vuelve a poner el bypass en automático al día siguiente de cambiarlo manualmente.
- **Pitido** (activado / desactivado): pitido del hub

**Conviene saber:**

- El hub guarda estos ajustes **de forma permanente**. Cámbialos solo de vez en cuando, no cada minuto. La app permite como máximo un cambio por minuto en cada ajuste.
- Después de cada cambio, la app espera a que el hub lo confirme (hasta 20 segundos). Solo entonces Homey muestra el nuevo valor.
- Si un dispositivo está en «Solo visualización» o un ajuste está bloqueado, la app rechaza cualquier orden, venga del dispositivo o de un Flow.

> ℹ️ **La potencia fija y el plan energético** **no** se pueden ajustar desde Homey a propósito. Con Smart CT, Zendure Cloud envía al hub una potencia nueva cada pocos segundos y sobrescribiría enseguida cualquier valor de Homey. El plan energético se configura en la app Zendure. Homey lo muestra y puede reaccionar a él en los Flows.

[↑ Índice](#contenido)

## 7. Tarjetas de Flow

Todas las tarjetas de la app pertenecen al dispositivo **Zendure Batería**. Para medidas como la potencia o la temperatura y para la alarma de conectividad están las **tarjetas estándar** de Homey, p. ej. «La potencia ha cambiado». Existen para ambos dispositivos.

**Cuando …**

- El estado de la batería ha cambiado (con el estado)
- El plan energético ha cambiado (con el plan energético)

**Y …**

- La batería está / no está cargando, descargando o en espera
- El plan energético es / no es Smart CT, Ajuste, Programación, Prioridad batería, Precio de la electricidad o Sin plan

**Entonces …**

- Establecer el límite de carga en X %
- Establecer el límite de descarga en X %
- Poner el bypass en automático / siempre desactivado / siempre activado
- Restablecer bypass a automático: activado/desactivado
- Pitido: activado/desactivado

Las tarjetas Entonces solo funcionan si «Solo visualización» está desactivado y el ajuste está permitido ([capítulo 6](#6-solo-visualización-y-control)).

**Ejemplo «Reserva para tormentas»:** Cuando llega un aviso de tormenta (p. ej. de una app del tiempo) → Entonces *Establecer el límite de descarga en 40 %*. Más tarde vuelve a tu valor normal con un segundo Flow.

**Ejemplo «Aviso al cambiar de plan»:** Cuando *El plan energético ha cambiado* → Entonces *Enviar una notificación* con la etiqueta *Plan energético*.

**Ejemplo «Ya no llegan datos»:** Cuando se activa la *alarma de conectividad* de Zendure Batería (tarjeta estándar de Homey) → Entonces *Enviar una notificación*.

[↑ Índice](#contenido)

## 8. Widgets para el panel

En cada widget eliges el **dispositivo** en sus ajustes. Vacío o **«Todos los dispositivos (total)»** suma todos los dispositivos Zendure. Las imágenes muestran datos de ejemplo.

**Zendure Flujo de energía**: solar, batería y casa con la dirección del flujo. Con la opción «Mostrar entradas solares y detalles de la batería» ves también las entradas, la temperatura y la salud de la batería.

<img src="bilder/es/widget-energieflow.png" alt="Widget Flujo de energía" width="320">

**Zendure Batería**: nivel de carga en forma de anillo, carga o descarga con potencia, salud de la batería y temperatura.

<img src="bilder/es/widget-akku.png" alt="Widget Batería" width="320">

**Zendure Curva del día**: solar, casa y batería a lo largo del día en intervalos de 5 minutos, con el nivel de carga debajo. Toca o pasa el cursor para ver los valores a una hora concreta.

<img src="bilder/es/widget-verlauf.png" alt="Widget Curva del día" width="320">

**Zendure Balance del día**: energía de hoy en kWh: solar, a la casa, batería cargada y descargada, además de la parte de la batería en la energía de la casa.

<img src="bilder/es/widget-bilanz.png" alt="Widget Balance del día" width="320">

**Zendure Entradas solares**: potencia por entrada con la producción del día y su parte, por dispositivo si tienes varios.

<img src="bilder/es/widget-solar.png" alt="Widget Entradas solares" width="320">

Los valores del día vuelven a empezar a medianoche (zona horaria de tu Homey). La app los calcula ella misma a partir de la potencia. Por eso pueden diferir un poco de los de la app Zendure. Mientras Homey se reinicia o no llegan datos, la app no cuenta.

[↑ Índice](#contenido)

## 9. Homey Energy

- **Zendure Solar** aparece en Homey Energy como **instalación solar** con potencia y producción.
- **Zendure Batería** aparece como **batería doméstica** con nivel de carga, potencia de carga y descarga, y energía cargada y descargada.

[↑ Índice](#contenido)

## 10. Ajustes de la app y diagnóstico

En **Apps → Zendure Classic → Ajustes** encuentras un resumen:

- **Zendure Cloud:** conexión con Zendure Cloud, último mensaje y número de mensajes. Una marca verde significa conectado, un signo de exclamación rojo indica un error con el motivo.
- **Dispositivos de la cuenta Zendure:** una tarjeta por dispositivo con nombre, modelo y, a la derecha, la hora del último mensaje. «Datos desactualizados» significa que no llega nada desde hace más de una hora. Toca una tarjeta para abrir la página del dispositivo con número de serie, número de mensajes y de informes completos, además de los comandos y el último mensaje solo de este dispositivo.
- **Zendure Cloud Key:** instrucciones y campo para la clave
- **Comandos:** ajustes que Homey envió a tus dispositivos y cambios hechos en la app Zendure, con hora y origen
- **Último mensaje:** los últimos valores recibidos del hub
- **Mudanza desde Zendure Classic Legacy:** aparece arriba del todo mientras la app antigua siga instalada ([capítulo 11](#11-mudanza-desde-la-app-antigua))

Con el botón de arriba a la izquierda o el gesto de volver retrocedes un nivel. La página sigue el modo claro u oscuro del móvil.

**Si tienes problemas:**

1. Reproduce el problema.
2. Envía un **informe de diagnóstico** desde la página de la app y describe brevemente lo que ha pasado.
3. Las preguntas y comentarios también son bienvenidos en el **foro de Homey**: alemán https://community.homey.app/t/160740, inglés https://community.homey.app/t/160523

[↑ Índice](#contenido)

## 11. Mudanza desde la app antigua

Desde la versión 2.0, Zendure Classic es una app nueva en la App Store. La app antigua se llama **«Zendure Classic Legacy»** y tiene un icono gris. Sigue funcionando mientras se use, pero ya no recibe funciones nuevas. Por eso la mudanza es **recomendable, pero no obligatoria**.

**La app nueva hereda:** la Cloud Key, los nombres de los dispositivos, «Solo visualización» y los ajustes permitidos, los contadores y los valores del día.

**Esto no se hace solo:** los Flows y los widgets del panel los cambias a mano, porque Homey no permite que las apps los modifiquen. El historial (Insights) y los valores de Homey Energy empiezan de nuevo con el dispositivo nuevo.

### Cómo mudarse

1. **Actualiza la app antigua.** Necesita al menos la versión 1.1.9, de lo contrario no puede ceder la conexión.
2. **Instala la app nueva.** Espera mientras la app antigua siga conectada a Zendure Cloud.
3. **Cambia el nombre de los dispositivos antiguos** (consejo), p. ej. a «Zendure Batería antiguo». Así distingues fácilmente lo antiguo de lo nuevo en los Flows.
4. **Vuelve a añadir los dispositivos:** **Dispositivos → + → Zendure Classic**, luego Zendure Batería o Zendure Solar. Los dispositivos de la app antigua están al principio de la lista. Con el primer dispositivo, la app nueva toma la conexión. A partir de ahí la app antigua ya no muestra valores.
5. **Cambia los Flows:** abre cada Flow con un dispositivo Zendure antiguo y elige la tarjeta del dispositivo nuevo. Vuelve a insertar también etiquetas como la potencia.
6. **Cambia los paneles:** vuelve a añadir el widget, elige el dispositivo y borra el widget antiguo.
7. **Elimina la app antigua** cuando todo funcione. Después, Homey muestra como averiados los Flows que todavía usan dispositivos antiguos.

Ves el progreso en los ajustes de la app en **«Mudanza desde Zendure Classic Legacy»**, p. ej. «Transferidos: 3 de 4 dispositivos».

<img src="bilder/es/move.png" alt="Página de mudanza en los ajustes de la app con los tres pasos" width="320">

> ⚠️ Los Flows con los dispositivos antiguos dejan de funcionar a partir del paso 4. Reserva algo de tiempo para cambiarlos y haz a ser posible los pasos 4 a 6 seguidos.

### Si te quedas con la app antigua

La app antigua (versión 1.1.9) tiene los mismos dispositivos, tarjetas de Flow y widgets, así que esta guía también sirve para ella. En los ajustes de la app se llama «Zendure Classic Legacy» y es gris. Estas mejoras solo están en la app nueva:

- Alarma de conectividad tras 15 minutos sin datos
- Los contadores y los valores del día se detienen cuando no llegan datos
- reconexión más fiable, sobre todo con varios hubs
- comprobación más estricta de la Cloud Key

Los usuarios nuevos ya no encuentran la app antigua en la App Store.

[↑ Índice](#contenido)

## 12. Preguntas frecuentes y errores

Toca una pregunta o un mensaje para ver la respuesta.

<details>
<summary><b><i>Falta la Cloud Key …</i></b></summary>

Introduce la clave de la app Zendure ([capítulo 3](#3-introducir-la-cloud-key)).

</details>

<details>
<summary><b><i>Cloud Key no válida …</i></b></summary>

Copia y pega de nuevo la clave **completa**.

</details>

<details>
<summary><b><i>La Cloud Key apunta a un servidor desconocido … y no se ha enviado.</i></b></summary>

Copia de nuevo la clave **completa** de la app Zendure. Si el mensaje sigue apareciendo, indica en el [foro](https://community.homey.app/t/160523) el nombre del servidor que se muestra, pero nunca la clave.

</details>

<details>
<summary><b><i>No se ha encontrado ningún dispositivo compatible con esta Cloud Key …</i></b></summary>

Usa la clave de la cuenta en la que está configurado el dispositivo. Los dispositivos Zendure más nuevos funcionan con la app Zendure oficial.

</details>

<details>
<summary><b><i>Acceso denegado (Not authorized) · nuevo intento a las …</i></b></summary>

Normalmente otro sistema usa la misma clave, p. ej. Home Assistant, ioBroker o una segunda app de Homey. Corta allí la conexión. La app lo vuelve a intentar a los 10 minutos. Si guardas otra vez la clave en los ajustes de la app, lo intenta al momento.

</details>

<details>
<summary><b><i>Esperando la mudanza: Zendure Classic Legacy sigue conectada.</i></b></summary>

La app antigua todavía tiene la conexión. Añade tus dispositivos en la app nueva y esta la tomará ([capítulo 11](#11-mudanza-desde-la-app-antigua)).

</details>

<details>
<summary><b><i>La app antigua Zendure Classic … pero no puede ceder la conexión</i></b></summary>

Actualiza la app antigua a la versión 1.1.9 o posterior o elimínala.

</details>

<details>
<summary><b><i>La app antigua no ha cedido la conexión. Nuevo intento en un minuto.</i></b></summary>

Espera un momento, la app lo intenta cada minuto. Si no, toca **«Tomar la conexión ahora»** en los ajustes de la app en «Mudanza desde Zendure Classic Legacy».

</details>

<details>
<summary><b>Los dispositivos antiguos ya no muestran valores</b></summary>

La app nueva ha tomado la conexión. Es lo previsto. Si has eliminado la app nueva, puedes tocar **«Recuperar la conexión»** en la app antigua.

</details>

<details>
<summary><b><i>Servidor de Zendure no accesible …</i></b></summary>

Comprueba la conexión a Internet de Homey. La app lo vuelve a intentar automáticamente.

</details>

<details>
<summary><b><i>No se han encontrado dispositivos Zendure …</i> al añadir</b></summary>

Introduce primero la Cloud Key y espera a que aparezca «Conectado».

</details>

<details>
<summary><b>Dispositivo «no disponible»: <i>Esperando datos del dispositivo Zendure …</i></b></summary>

¿Está el hub en línea en la app Zendure? Tras conectarse puede tardar hasta un minuto.

</details>

<details>
<summary><b>Aviso <i>Sin conexión con Zendure Cloud …</i></b></summary>

Los valores mostrados pueden estar desactualizados. Mira el error en los ajustes de la app.

</details>

<details>
<summary><b>Aviso <i>Ningún mensaje de este dispositivo desde hace más de una hora.</i></b></summary>

El hub está desconectado, p. ej. sin wifi. Compruébalo en la app Zendure.

</details>

<details>
<summary><b><i>Control bloqueado: desactiva «Solo visualización» en los ajustes del dispositivo.</i></b></summary>

Consulta el [capítulo 6](#6-solo-visualización-y-control).

</details>

<details>
<summary><b><i>«…» está bloqueado en los ajustes del dispositivo.</i></b></summary>

Marca este ajuste en los ajustes del dispositivo.

</details>

<details>
<summary><b><i>El control solo está disponible por ahora para el SolarFlow Hub 1200/2000 …</i></b></summary>

El AIO 2400 y el Ace 1500 solo se pueden visualizar.

</details>

<details>
<summary><b><i>Demasiados cambios seguidos: vuelve a intentarlo en … s.</i></b></summary>

En cada ajuste es posible un cambio por minuto.

</details>

<details>
<summary><b><i>El hub no ha confirmado el cambio.</i></b></summary>

Comprueba en la app Zendure si el cambio ha llegado. ¿Está el hub en línea?

</details>

<details>
<summary><b>Quiero una potencia fija o vertido cero</b></summary>

De eso se encarga el propio hub: configura en la app Zendure el plan energético Smart CT con un contador, p. ej. un Shelly. Desde Homey no se puede ajustar ([capítulo 6](#6-solo-visualización-y-control)).

</details>

<details>
<summary><b>La alarma de conectividad se activa por la noche</b></summary>

El hub se apaga cuando la batería está vacía y deja de enviar datos. En el dispositivo, en «En el límite de descarga», ves si tu hub se apaga o pasa a espera con la batería vacía.

</details>

<details>
<summary><b>Los valores del día difieren de la app Zendure</b></summary>

La app los calcula ella misma a partir de la potencia. Las pequeñas diferencias son normales. Si falta un periodo, Homey no estaba conectado en ese tiempo.

</details>

<details>
<summary><b>Dos dispositivos iguales en la cuenta Zendure</b></summary>

En los ajustes de la app, en «Dispositivos de la cuenta Zendure», ves el nombre y el modelo. Elige el dispositivo correcto al añadirlo.

</details>

¿No encuentras la respuesta? Así envías un informe de diagnóstico: [capítulo 10](#10-ajustes-de-la-app-y-diagnóstico).

[↑ Índice](#contenido)

## 13. Novedades de las últimas versiones

- **2.0.4:** La Cloud Key se envía siempre cifrada y solo a servidores de Zendure. Si una clave apunta a un servidor desconocido, la app te lo indica.
- **2.0.3:** Alarma de conectividad tras 15 minutos sin datos. Los contadores y los valores del día ya no siguen corriendo sin datos. Reconexión más fiable y, con varios hubs, un dispositivo ya no muestra los valores de otro.
- **2.0.2:** Los dispositivos nuevos reciben un nombre en el idioma de tu Homey.
- **2.0.0:** App nueva en la App Store con mudanza desde la antigua ([capítulo 11](#11-mudanza-desde-la-app-antigua)).

[↑ Índice](#contenido)

[‹ Todas las guías](../README.es.md)
