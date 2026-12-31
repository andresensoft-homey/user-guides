<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Tutte le guide](../README.it.md)

# Ritmo quotidiano per Homey – Guida

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · **Italiano** · [Español](README.es.md) · [Svenska](README.sv.md) · [Norsk](README.no.md) · [Dansk](README.da.md)

<img src="bilder/icon-app.png" alt="Icona dell'app Ritmo quotidiano: barre e orologio su sfondo arancione" width="96">

**Versione 2.1.0** · Aggiornata a dicembre 2026 · [App nell'Homey App Store](https://homey.app/a/com.andresensoft.dailyrhythm/) · [Domande nel forum](https://community.homey.app/t/161782)

**Ritmo quotidiano** impara quando ogni giorno succede qualcosa a casa tua, ad esempio quando rientri o quando ti alzi, e avvia i tuoi Flow con il giusto anticipo.

> ℹ️ Nell'App Store c'è la versione 2.0.3. Tutto ciò che porta l'indicazione **«dalla versione 2.1.0»** è già nella [versione di prova](https://homey.app/a/com.andresensoft.dailyrhythm/test/) e arriverà nello store più avanti.

> 🔁 **Usi ancora la vecchia app «Ritmo quotidiano Legacy»** (icona grigia)? La nuova prende i tuoi eventi e tutto ciò che è stato imparato. Come fare è spiegato in [capitolo 12](#12-trasloco-dalla-vecchia-app).

## Indice

1. [A cosa serve l'app](#1-a-cosa-serve-lapp)
2. [Installazione](#2-installazione)
3. [Aggiungere un evento](#3-aggiungere-un-evento)
4. [Segnalare gli eventi](#4-segnalare-gli-eventi)
5. [Come impara l'app](#5-come-impara-lapp)
6. [Impostazioni di un evento](#6-impostazioni-di-un-evento)
7. [Schede Flow](#7-schede-flow)
8. [Esempi](#8-esempi)
9. [Vacanza, giorni liberi ed eccezioni](#9-vacanza-giorni-liberi-ed-eccezioni)
10. [Pagina delle impostazioni dell'app](#10-pagina-delle-impostazioni-dellapp)
11. [Widget per la dashboard](#11-widget-per-la-dashboard)
12. [Trasloco dalla vecchia app](#12-trasloco-dalla-vecchia-app)
13. [Domande frequenti](#13-domande-frequenti)
14. [Novità delle ultime versioni](#14-novità-delle-ultime-versioni)

**Aiuto rapido:** [Aggiungere un evento](#3-aggiungere-un-evento) · [Preriscaldare](#8-esempi) · [Vacanza e giorni liberi](#9-vacanza-giorni-liberi-ed-eccezioni) · [Traslocare dalla vecchia app](#12-trasloco-dalla-vecchia-app) · [Domande frequenti](#13-domande-frequenti)

Tocca le immagini per ingrandirle.

## 1. A cosa serve l'app

Molte cose succedono ogni giorno più o meno alla stessa ora: rientri, ti alzi, vai a letto. Ritmo quotidiano impara quando questi eventi avvengono di solito in ogni giorno della settimana e avvia i tuoi Flow con il giusto anticipo. Se un evento non avviene, può avviare un Flow anche per questo.

Esempi:

- **Arrivo:** Il riscaldamento a pavimento inizia a preriscaldare due ore prima.
- **Sveglia:** L'acqua calda o lo scaldasalviette è pronto in tempo.
- **Andare a letto:** La luce si abbassa, la camera viene arieggiata.

L'app non comanda nessun dispositivo. Fornisce solo la previsione. Cosa succede poi lo decidi nei tuoi Flow. Sulla dashboard i widget mostrano cosa è previsto oggi ([capitolo 11](#11-widget-per-la-dashboard)). Tutti i dati restano sul tuo Homey.

[↑ Indice](#indice)

## 2. Installazione

Ti serve un **Homey Pro** con Homey 12.4.5 o più recente.

1. Apri la pagina nell'Homey App Store: https://homey.app/a/com.andresensoft.dailyrhythm/
2. Tocca **Installa** e scegli il tuo Homey.

Durante l'installazione Homey mostra un'autorizzazione per la vecchia app Ritmo quotidiano. La nuova app la usa per prendere i tuoi dati durante il trasloco. Non può fare altro.

Non ti serve nessun dispositivo. Dalla versione 2.1.0, se vuoi, puoi aggiungere due interruttori per la vacanza e i giorni liberi ([capitolo 9](#9-vacanza-giorni-liberi-ed-eccezioni)).

L'app è disponibile in tedesco, inglese, olandese, francese, italiano, spagnolo, svedese, norvegese e danese. Usa la lingua del tuo Homey, e l'inglese per le altre lingue.

[↑ Indice](#indice)

## 3. Aggiungere un evento

1. Nell'app Homey apri **Altro → App → Ritmo quotidiano → Impostazioni** e tocca **Aggiungi evento**.
2. Scegli un **modello** (vedi sotto).
3. Inserisci un **nome**, ad es. «Arrivo» o «Arrivo Alex», e tocca **Crea**.

Puoi aggiungere tutti gli eventi che vuoi, ad es. uno per persona.

| Modello | Impostazione predefinita |
|---|---|
| **Arrivo** | Stato: acceso = in casa, spento = fuori. Un lungo «spento» vale come vacanza. |
| **Sveglia** | Momento: prima segnalazione tra le 4:00 e le 12:00 |
| **Andare a letto** | Momento: ultima segnalazione tra le 19:00 e le 4:00 |
| **Evento proprio come momento** | prima segnalazione della giornata |
| **Evento proprio con stato acceso/spento** | come Arrivo, ma senza vacanza |

La differenza tra stato e momento è spiegata in [capitolo 4](#4-segnalare-gli-eventi).

[↑ Indice](#indice)

## 4. Segnalare gli eventi

L'app sa solo ciò che le segnali. Per ogni tipo di evento c'è un'azione Flow:

### Stato acceso/spento

L'azione si chiama **Segnala stato di …: acceso / spento**. Esempio Arrivo:

| Quando … | Allora … |
|---|---|
| La porta di casa è stata aperta con la chiave | Segnala stato di Arrivo: **acceso** |
| La porta di casa è stata chiusa a chiave | Segnala stato di Arrivo: **spento** |

L'evento avviene quando lo stato passa ad «acceso» dopo il tempo minimo di spegnimento (di base 2 ore) e resta così almeno per il tempo di conferma (di base 5 minuti). Aprire un attimo la porta quando esci e le uscite brevi quindi non contano.

### Momento

L'azione si chiama **Segnala …**. Esempio Sveglia:

| Quando … | Allora … |
|---|---|
| La lampada della camera è stata accesa | Segnala Sveglia |

Ogni giorno conta la **prima** o l'**ultima** segnalazione nella fascia oraria. Le segnalazioni a meno di 10 minuti l'una dall'altra contano come una sola. Un sensore di movimento che segnala di continuo quindi non è un problema.

> 💡 Più la segnalazione è affidabile, migliore è la previsione. Vanno bene una serratura, un interruttore della luce o un sensore di movimento.

[↑ Indice](#indice)

## 5. Come impara l'app

- **Previsione:** L'app prende gli ultimi 4 giorni uguali, ad es. gli ultimi 4 lunedì, e calcola la mediana. Un singolo valore anomalo la sposta appena.
- **Giorni simili:** Se l'orario abituale di altri giorni rientra nella stessa tolleranza, quei giorni contano per metà, ad es. mar–ven per il lunedì. Una singola giornata insolita pesa così di meno. Nella tabella della settimana trovi allora ad es. «con mar, mer». I giorni con un orario proprio, come il fine settimana, restano separati. Puoi disattivarlo in «Avanzate» ([capitolo 6](#6-impostazioni-di-un-evento)).
- **Affidabilità:** la parte di questi giorni in cui l'evento è avvenuto entro ±30 minuti dall'ora prevista. I giorni senza l'evento (ad es. lavoro da casa per «Arrivo») contano contro.
- **Fase di apprendimento:** Un giorno della settimana ha bisogno di 3 occorrenze per una previsione propria. Fino ad allora l'app usa insieme tutti i giorni feriali (lun–ven) o il fine settimana e mostra «Provvisorio», con metà affidabilità. Dopo circa 3 settimane ogni giorno ha la sua previsione.
- **Nessuno schema regolare:** Se un evento non avviene mai o raramente in un giorno della settimana, l'app non prevede nulla per quel giorno.
- **Cambio di giorno:** Per le statistiche il giorno inizia alle 4:00. Le 0:30 appartengono quindi ancora alla sera prima.
- **Prossima occorrenza:** I trigger guardano sempre alla prossima volta prevista. Se l'evento di oggi è già avvenuto o è mancato, vale subito la previsione per domani. Per questo un anticipo funziona anche oltre la mezzanotte e le 4:00.

### Periodo di quiete (solo con stato)

Se di notte chiudi la porta a chiave anche dall'interno, attiva per l'evento «Arrivo» l'opzione **«Spento» durante il periodo di quiete non è un'interruzione** e imposta il periodo di quiete (di base 22:00–06:00).

- Chiudere a chiave nel periodo di quiete vale allora come riposo notturno. Aprire al mattino non è un arrivo.
- Se rientri nel periodo di quiete e chiudi subito dall'interno, conta come arrivo.
- Se esci presto, ad es. alle 5:30, l'app mostra prima «riposo notturno». Se «spento» dura fino a 3 ore dopo la fine del periodo di quiete, vale a posteriori come uscita.

[↑ Indice](#indice)

## 6. Impostazioni di un evento

Nella pagina delle impostazioni dell'app tocca un evento, scorri fino a **Impostazioni**, modifica i valori e tocca **Salva**. Le modifiche valgono anche per il passato: l'app rivaluta tutte le segnalazioni salvate.

**Per tutti gli eventi**

- **Previsione in questi giorni** (di base: tutti i giorni): pulsanti da lun a dom. Nei giorni deselezionati non ci sono previsioni né trigger, ma l'app continua a imparare. Deve essere selezionato almeno un giorno.
- **Affidabilità minima per i trigger** (50 %): sotto questo valore il trigger «prima / dopo l'ora prevista» non scatta.

**Solo con stato acceso/spento**

- **Tempo di conferma** (5 min): «acceso» deve durare almeno così.
- **Tempo minimo di spegnimento** (2 h): prima deve essere stato «spento» almeno così a lungo.

**Solo con un momento**

- **Fascia oraria dalle / fino alle** (secondo il modello): contano solo le segnalazioni in questa fascia. Dalle 4:00 alle 4:00 è l'intera giornata.
- **Quale segnalazione conta** (prima o ultima): la prima ad es. per la sveglia, l'ultima per andare a letto.

### Avanzate

I campi che servono più di rado sono chiusi. Accanto ad «Avanzate» vedi «predefinito» o «modificato (n)», e con un pulsante li riporti ai valori del modello.

- **Giorni uguali utilizzati** (4): da 3 a 8, vedi [capitolo 5](#5-come-impara-lapp).
- **Numero minimo di occorrenze** (3): da quando un giorno della settimana ha una previsione propria.
- **Tolleranza** (30 min): ± intorno all'ora prevista. Per questo tempo un trigger «prima» vale ancora come puntuale.
- **Includi giorni simili** (acceso): vedi [capitolo 5](#5-come-impara-lapp).

Solo con stato:

- **«Spento» durante il periodo di quiete non è un'interruzione** (spento) e **Periodo di quiete dalle / fino alle** (22:00 / 06:00): vedi [capitolo 5](#5-come-impara-lapp).
- **Un lungo «spento» è una vacanza per tutti gli eventi** (attivo per Arrivo) e **Vacanza dopo** (36 h): vedi [capitolo 9](#9-vacanza-giorni-liberi-ed-eccezioni).

[↑ Indice](#indice)

## 7. Schede Flow

In tutte le schede con «…» scegli l'evento dall'elenco.

### Quando …

- **…: … minuti prima dell'ora prevista / dopo l'ora prevista, solo se non ancora avvenuto / sempre:**
  - Scatta una volta per ogni evento a questa distanza dall'ora prevista, da 0 a 1440 minuti, anche oltre la mezzanotte e le 4:00.
  - **prima + solo se non ancora avvenuto:** l'anticipo, ad es. per preriscaldare. Per gli eventi con stato solo finché lo stato è «spento». Se in quel momento eri ancora in casa ed esci più tardi, la scheda scatta quando esci.
  - **dopo + solo se non ancora avvenuto:** «non è avvenuto fino ad allora», ad es. per interrompere il preriscaldamento se 45 minuti dopo l'ora abituale non sei ancora in casa.
  - **dopo + sempre:** X minuti dopo l'ora prevista, che l'evento sia avvenuto o no.
  - Non scatta sotto l'affidabilità minima dell'evento, in pausa, in vacanza, con «sospendi oggi» o in un giorno eccezionale senza trigger.
  - I momenti persi (ad es. dopo un riavvio) vengono recuperati: «prima» fino alla fine della tolleranza, «dopo» con al massimo 60 minuti di ritardo.
  - Tag: ora prevista, affidabilità, scostamento tipico, già avvenuto (sì/no).
- **… rilevato:** L'app ha contato l'evento. Tag: ora, scostamento dalla previsione in minuti.
- **Stato di … segnalato:** scatta a ogni segnalazione «acceso» o «spento», subito e anche se lo stato non è cambiato. A differenza di «… rilevato», quindi anche quando esci. Tag: stato (acceso/spento), «Stato è acceso» (sì/no), ora. Solo per eventi con stato.
- **Nuova previsione per …:** quando cambia la previsione per la prossima volta: alle 4:00, con nuovi dati e subito dopo che l'evento di oggi è avvenuto o è mancato (allora per domani).
- **Vacanza rilevata automaticamente** (dalla versione 2.1.0): quando un arrivo è «spento» da più tempo di quanto impostato in «Vacanza dopo» e quindi tutte le previsioni sono ferme. Non scatta con una pausa avviata da Flow o interruttore. Tag: «Dal», l'inizio dell'assenza.
- **Vacanza terminata** (dalla versione 2.1.0): quando la vacanza rilevata è finita dopo l'arrivo confermato. Tag: «Dal».

### E …

- **… è / non è previsto entro … minuti:** vero finché la prossima volta non è ancora avvenuta e mancano al massimo questi minuti, anche oltre le 4:00.
- **… è / non è avvenuto oggi**
- **L'affidabilità per … è almeno / inferiore a … %:** affidabilità della prossima volta, lo stesso valore del tag «Affidabilità».
- **Le previsioni sono / non sono in pausa:** in pausa per un Flow o per una vacanza.
- **Oggi è / non è un giorno eccezionale**
- **I giorni sono / non sono trattati come …** (dalla versione 2.1.0): vero finché è attivo «Da oggi in poi tratta i giorni come …» con questo giorno della settimana. «Tratta oggi come …» per un solo giorno non conta.

### Allora …

- **Segnala …** (per i momenti)
- **Segnala stato di …: acceso / spento** (per gli stati)
- **Sospendi la previsione per … oggi:** nessun trigger per la prossima volta, il giorno non viene appreso. Se l'evento di oggi è già avvenuto, vale per domani.
- **Tratta oggi come …:** per i giorni festivi, vale per tutti gli eventi. Tra le 0:00 e le 4:00 vale per il nuovo giorno del calendario. Con il giorno reale annulli la scelta.
- **Segna oggi come …:** giorno eccezionale con i trigger che continuano, giorno eccezionale senza altri trigger o giorno normale ([capitolo 9](#9-vacanza-giorni-liberi-ed-eccezioni)). Tra le 0:00 e le 4:00 vale per il nuovo giorno del calendario.
- **Metti in pausa tutte le previsioni per … giorni:** da oggi, ad es. prima di una vacanza. Dopo più di 90 giorni di pausa l'apprendimento ricomincia da capo, perché l'app conserva le segnalazioni solo per 90 giorni.
- **Metti in pausa tutte le previsioni fino alla ripresa** (dalla versione 2.1.0): da oggi, senza data di fine, fino a «Termina pausa».
- **Da oggi in poi tratta i giorni come …** (dalla versione 2.1.0): ogni giorno vale per tutti gli eventi come il giorno della settimana scelto, ad es. per i giorni liberi a casa ([capitolo 9](#9-vacanza-giorni-liberi-ed-eccezioni)).
- **Ripristina i normali giorni della settimana** (dalla versione 2.1.0): termina «Da oggi in poi tratta i giorni come …» e annulla anche «Tratta oggi come …».
- **Termina pausa:** termina la pausa e annulla «sospendi oggi» per tutti gli eventi.

### Tag per ogni Flow

Per ogni evento ci sono tre tag globali: «Arrivo: ora prevista», «Arrivo: affidabilità» e «Arrivo: giorno successivo» (giorno della settimana), ognuno con il nome dell'evento. Valgono per la **prossima** volta, quindi dopo la sveglia già per domani. Puoi usarli in qualsiasi Flow, ad es. in una notifica.

[↑ Indice](#indice)

## 8. Esempi

### Preriscaldare prima del tuo arrivo

Crea una variabile Logica **Preriscaldare** (sì/no) e questi Flow:

| Quando … | Allora … |
|---|---|
| Arrivo: **120** minuti **prima** dell'ora prevista, solo se non ancora avvenuto | Preriscaldare = sì |
| Arrivo: **45** minuti **dopo** l'ora prevista, solo se non ancora avvenuto | Preriscaldare = no |
| La porta di casa è stata aperta con la chiave | Preriscaldare = no |

Nei tuoi Flow del riscaldamento tratta «Preriscaldare = sì» come «c'è qualcuno in casa». Quando rientri, ci pensa la normale presenza.

### Altre idee

- *Sveglia: 120 minuti prima dell'ora prevista* → riscaldamento a pavimento del bagno acceso (con la sveglia alle 5:00, quindi alle 3:00).
- *Sveglia: 60 minuti dopo l'ora prevista, sempre* → abbassare di nuovo il riscaldamento del bagno.
- *Andare a letto: 15 minuti prima dell'ora prevista* → abbassare la luce del soggiorno.
- *Arrivo: 30 minuti dopo l'ora prevista, solo se non ancora avvenuto* → notifica «Oggi più tardi?».

> 💡 Nelle prime settimane limitati a osservare. Nella pagina delle impostazioni vedi quanto la previsione corrisponde alle tue abitudini.

[↑ Indice](#indice)

## 9. Vacanza, giorni liberi ed eccezioni

**Cosa va bene per la tua situazione?**

| Situazione | Cosa usare |
|---|---|
| Sei in viaggio | niente, con un evento «Arrivo» l'app lo riconosce da sola, oppure l'interruttore **Vacanza** |
| Sei libero e a casa | l'interruttore **Giorni liberi a casa** |
| Oggi è festa | **Tratta oggi come domenica** |
| Un singolo evento oggi non va bene, ad es. lavoro da casa | **Sospendi la previsione per … oggi** |
| Tutta la giornata è diversa, ad es. qualcuno è malato | **Giorno eccezionale** |
| Un evento avviene solo in certi giorni | **Previsione in questi giorni** |

### Vacanza

**Automatica:** Per gli eventi con «Un lungo «spento» è una vacanza per tutti gli eventi» (modello Arrivo) l'app riconosce la vacanza da sola, appena lo stato è «spento» da più di 36 ore. Allora tutte le previsioni sono ferme e questi giorni non vengono appresi per nessun evento. Con il prossimo arrivo la vacanza finisce.

**Pausa manuale:** Se vuoi che tutto sia fermo già dalla partenza, ci sono tre modi. Nei giorni in pausa non scatta nulla e normalmente non vengono appresi.

- Accendere l'interruttore **Vacanza** (dalla versione 2.1.0, vedi sotto)
- Scheda **Metti in pausa tutte le previsioni fino alla ripresa** (dalla versione 2.1.0), terminata con **Termina pausa**
- Scheda **Metti in pausa tutte le previsioni per … giorni**, finisce da sola

### Giorni liberi a casa

Dalla versione 2.1.0 **Da oggi in poi tratta i giorni come sabato** trasforma ogni giorno in un sabato, senza un Flow quotidiano. Vale per tutti gli eventi, e i trigger continuano con gli orari del sabato. **Ripristina i normali giorni della settimana** lo termina. Ancora più semplice è l'interruttore **Giorni liberi a casa**.

Se per un evento hai deselezionato il sabato in «Previsione in questi giorni», in questo periodo non fa scattare nulla.

### Due interruttori: «Vacanza» e «Giorni liberi a casa» (dalla versione 2.1.0)

<img src="bilder/device-vacation.png" alt="Dispositivo Vacanza: interruttore con una valigia" width="110"> <img src="bilder/device-home.png" alt="Dispositivo Giorni liberi a casa: interruttore con casa e tazza" width="110">

L'app offre due dispositivi che puoi toccare come qualsiasi interruttore, mettere sulla dashboard o comandare nei Flow. Li aggiungi così: **Dispositivi → + → Ritmo quotidiano**, poi **Interruttore Vacanza** o **Interruttore Giorni liberi a casa**.

- **Vacanza:** acceso = pausa senza data di fine, spento = termina la pausa.
- **Giorni liberi a casa:** acceso = ogni giorno come sabato, spento = giorni normali. Un altro giorno della settimana lo scegli nelle impostazioni del dispositivo in **Tratta i giorni come**.

Gli interruttori mostrano sempre lo stato reale, anche se lo ha cambiato un Flow. L'interruttore «Vacanza» non mostra la vacanza rilevata automaticamente, perché non è una pausa.

### Modalità: cosa vale adesso? (dalla versione 2.1.0)

<img src="bilder/it/mode.png" alt="Sezione Modalità: ogni giorno come sabato, con le due opzioni per l'apprendimento" width="320">

La sezione **Modalità** nelle impostazioni dell'app e il widget «Routine di oggi» mostrano cosa vale adesso e da quando, ad es. «Ogni giorno come sabato dal 12/10».

<img src="bilder/it/widget-mode.png" alt="Widget Routine di oggi con la riga Ogni giorno come sabato dal 12/10" width="320">

Lì decidi anche se in questo periodo l'app continua a imparare. Entrambe le opzioni all'inizio sono disattivate:

- **Apprendi i giorni «trattati come …»:** attiva significa che i giorni liberi contano per il giorno della settimana scelto.
- **Apprendi i giorni in pausa:** attiva significa che non scatta nulla, ma le segnalazioni continuano a contare. Lasciala disattivata se durante la pausa sei in viaggio.

> ⚠️ **Oltre 90 giorni:** L'app conserva le segnalazioni per 90 giorni. Se una pausa dura di più, l'apprendimento poi ricomincia da capo. Lo stesso vale per «Da oggi in poi tratta i giorni come …» senza apprendimento. Dal giorno 30 la sezione «Modalità» ti indica la data.

### Giorni festivi

In un giorno festivo avvia **Tratta oggi come domenica**, ad es. con un'app calendario. Vale per tutti gli eventi e solo per oggi.

### Un singolo evento non va bene

- **Solo oggi:** **Sospendi la previsione per … oggi**, ad es. l'arrivo quando lavori da casa. Così il giorno non falsa le statistiche di questo evento.
- **Giorni liberi fissi:** Se ad es. ti serve l'arrivo solo nei giorni feriali, per l'evento seleziona in **Previsione in questi giorni** solo da lun a ven. Allora nel fine settimana non scatta nulla, e il venerdì sera la prossima volta è lunedì. Anche un giorno festivo con «Tratta oggi come domenica» vale allora come giorno libero.

### Giorni eccezionali

<img src="bilder/it/exceptions.png" alt="Sezione Giorni eccezionali con un giorno proposto" width="320">

- **Giorno eccezionale:** Se tutta la giornata è diversa, ad es. perché qualcuno è malato, segnalo come giorno eccezionale. Non viene allora appresa per **nessun** evento. Puoi farlo nelle impostazioni dell'app, nel widget «Giorno eccezionale» o con un Flow. Scegli tu se oggi i trigger continuano o no.
- **Giorni insoliti:** Se in un giorno almeno due eventi si discostano, l'app lo propone. **Non contare** lo rende a posteriori un giorno eccezionale, **Va bene** nasconde la proposta. Senza di te non succede nulla.
- **A posteriori per un singolo evento:** In «Cronologia delle ultime 8 settimane» togli un giorno con **non contare** e lo rimetti con **conta di nuovo** ([capitolo 10](#10-pagina-delle-impostazioni-dellapp)).

[↑ Indice](#indice)

## 10. Pagina delle impostazioni dell'app

La apri con **Altro → App → Ritmo quotidiano → Impostazioni**. Ha tre livelli: panoramica, evento e pagine secondarie. Le immagini mostrano dati di esempio.

### Panoramica

<img src="bilder/it/settings-overview.png" alt="Panoramica con eventi, modalità, giorni eccezionali e registro" width="320">

- **Eventi:** per ogni evento una scheda con ora prevista, conto alla rovescia e affidabilità, «fatto» o l'avanzamento dell'apprendimento. Toccala per aprire la pagina dell'evento.
- **Modalità** e **Giorni eccezionali:** vedi [capitolo 9](#9-vacanza-giorni-liberi-ed-eccezioni).
- **Registro:** scrive dettagli nel registro dell'app, solo per cercare errori. Di base è disattivato.
- **«?»** in alto a destra apre la sezione **Aiuto** con undici capitoli da espandere.

### Pagina di un evento

<img src="bilder/it/settings-event.png" alt="Pagina dell'evento Arrivo con prossimo evento, settimana e cronologia per il lunedì" width="320">

- **Prossima occorrenza:** ora, oggi o domani, conto alla rovescia, affidabilità e stato
- **Previsione per giorno della settimana:** una barra per giorno. L'altezza mostra l'affidabilità, sopra c'è l'ora prevista. I trattini grigi significano: nessuna previsione («···» sta ancora imparando, «–» nessuno schema, «libero» nei giorni deselezionati).
- **Cronologia per [giorno]:** gli ultimi giorni uguali come punti. La linea è l'ora prevista, la fascia la tolleranza, un cerchio vuoto un valore anomalo.
- **Impostazioni:** vedi [capitolo 6](#6-impostazioni-di-un-evento)
- **Elimina i dati appresi:** cancella segnalazioni e apprendimento, l'evento resta.
- **Elimina evento:** elimina l'evento con tutti i dati. I Flow con questo evento segnalano poi «Evento non trovato».

### Pagine secondarie

<img src="bilder/it/settings-history.png" alt="Cronologia delle ultime 8 settimane in modalità scura, con la valutazione di ogni giorno" width="320">

- **Previsione per giorno della settimana:** ora, affidabilità, occorrenze e nota per ogni giorno della settimana
- **Cronologia delle ultime 8 settimane:** una riga per giorno con l'ora reale, la previsione di allora, lo scostamento e la valutazione
- **Ultime segnalazioni:** le ultime 30 segnalazioni con l'ora

Chiaro e scuro seguono il tuo telefono. Su iPhone in modalità scura in basso resta una striscia bianca. Fa parte dell'app Homey.

### Valutazione nella cronologia

Per ogni giorno vedi che ruolo ha nella previsione attuale per il suo giorno della settimana:

| Valutazione | Significato |
|---|---|
| ✓ contato | conta e rientra nella tolleranza intorno alla previsione |
| ⚠ valore anomalo (giallo) | conta, ma è più lontano. Sposta appena la mediana, ma abbassa l'affidabilità. |
| ✗ nessuna occorrenza | conta, quel giorno l'evento non è avvenuto. Abbassa l'affidabilità. |
| · troppo vecchio | non fa più parte degli ultimi giorni uguali |
| ⊘ non contato (grigio) | sospeso, in pausa, vacanza, giorno eccezionale, «come un altro giorno» o tolto da te |
| · oggi | la giornata è ancora in corso |

Nella pagina «Cronologia delle ultime 8 settimane» ogni giorno ha **non contare**. Così lo togli del tutto dalle statistiche, ad es. un giorno con una visita medica. Al suo posto entra il giorno uguale precedente. Con **conta di nuovo** lo riprendi; funziona anche per i giorni in cui hai usato «sospendi oggi». Pausa e vacanza si annullano solo con la pausa o con l'arrivo, un giorno eccezionale lo annulli nella panoramica con **conta di nuovo**.

### Stato di un evento

- *In attesa della prima segnalazione*
- *In apprendimento (2 di 3)*
- *Provvisorio: giorni feriali insieme* o *fine settimana insieme*
- *Previsione attiva*
- *Troppo incerto per i trigger*
- *Nessuno schema regolare*
- *Nessuna previsione oggi (giorno libero)*
- *Sospeso oggi*, *In pausa fino al …*, *In pausa fino alla ripresa*, *Vacanza rilevata*, *Giorno eccezionale, oggi nessun trigger*, *Oggi non è avvenuto*

Se oggi vale un altro giorno della settimana, dopo trovi ad es. «· come domenica».

[↑ Indice](#indice)

## 11. Widget per la dashboard

Ci sono quattro widget. Tre mostrano soltanto, il widget «Giorno eccezionale» ha dei pulsanti.

1. Aggiungi un widget alla dashboard dell'app Homey e tra le app scegli **Ritmo quotidiano**.
2. Scegli uno dei widget. Per «Evento» e «Riquadro evento» scegli l'evento nelle impostazioni del widget. Senza scelta mostrano il primo evento delle impostazioni dell'app.

Le immagini mostrano dati di esempio.

### Routine di oggi

Tutti gli eventi con ora prevista, conto alla rovescia e affidabilità. L'ordine lo imposti tu: per ora prevista o come nelle impostazioni dell'app.

<img src="bilder/it/widget-overview.png" alt="Widget Routine di oggi con quattro eventi" width="320">

### Evento

Un evento in grande, con l'affidabilità in % e la previsione per ogni giorno della settimana. Durante l'apprendimento mostra l'avanzamento.

<img src="bilder/it/widget-event.png" alt="Widget Evento: Arrivo alle 17:20 con la previsione della settimana" width="320">

<img src="bilder/it/widget-event-learning.png" alt="Widget Evento durante l'apprendimento: 0 di 3 giorni" width="320">

### Riquadro evento

Un evento in piccolo.

<img src="bilder/it/widget-tile.png" alt="Due riquadri evento: Arrivo e Sveglia" width="320">

### Giorno eccezionale

Mostra se oggi è un giorno normale o eccezionale, più i giorni insoliti proposti. Con i pulsanti segni un giorno e lo annulli di nuovo. Nelle impostazioni del widget scegli se in un giorno eccezionale i trigger continuano o si fermano per il resto della giornata.

<img src="bilder/it/widget-exception.png" alt="Widget Giorno eccezionale con un giorno proposto" width="320">

### Cosa significano le indicazioni

| Indicazione | Significato |
|---|---|
| **17:20**, «tra 2 h 42 min» | ora prevista oggi e tempo mancante. Quando arriva il momento, trovi «ora previsto». |
| Barra | Affidabilità. Giallo significa: sotto l'affidabilità minima, i trigger allora non scattano. |
| spunta verde con l'ora | oggi già avvenuto, sotto l'ora prevista e «domani …» |
| ora barrata | oggi non è avvenuto |
| ● **in apprendimento**, «lunedì: 1 di 3 giorni» | fase di apprendimento: quanti dei occorrenze necessari ha già il giorno della settimana di oggi |
| «Prima previsione al più presto il gio 1/10» | il primo giorno possibile con una previsione, se da oggi l'evento avviene ogni giorno |
| grigio, «a riposo oggi» | pausa o vacanza, il motivo è in alto nel widget. Con «sospeso oggi» lo trovi direttamente accanto all'evento. |
| «Ogni giorno come sabato dal 12/10» o «In pausa dal …» | la modalità in corso, in alto in «Routine di oggi» (dalla versione 2.1.0, [capitolo 9](#9-vacanza-giorni-liberi-ed-eccezioni)) |
| «provvisorio» | la previsione viene dai giorni feriali o dal fine settimana insieme |
| grigio, «Nessuna previsione oggi (giorno libero) · lun 17:00» | il giorno è deselezionato per l'evento, seguito dalla prossima volta. Nella settimana trovi «libero». |
| «In attesa della prima segnalazione» | per l'evento non è ancora arrivata nessuna segnalazione |

**Simboli:** porta per l'arrivo, sole per la sveglia, luna per andare a letto, orologio per i tuoi eventi. Il simbolo dipende dal modello con cui è stato creato l'evento.

I widget si aggiornano a ogni segnalazione e ogni minuto. Chiaro e scuro seguono la dashboard.

[↑ Indice](#indice)

## 12. Trasloco dalla vecchia app

Dalla versione 2.0 Ritmo quotidiano è una nuova app nell'App Store. La vecchia app ora si chiama **«Ritmo quotidiano Legacy»** e ha un'icona grigia. Continua a funzionare finché non sei passato alla nuova, ma non viene più sviluppata. Vecchia e nuova possono funzionare insieme.

**Questo lo prende la nuova app da sola:** eventi con tutte le impostazioni, tutto ciò che è stato imparato, giorni eccezionali, giorni festivi e pause.

**Questo non è automatico:** Flow e widget li cambi a mano, perché Homey non permette alle app di modificarli.

### Come traslocare

1. **Aggiorna la vecchia app.** Le serve almeno la versione 1.2.2, altrimenti non può passare i suoi dati.
2. **Installa la nuova app** e apri le sue impostazioni. Se non ha ancora eventi propri, al primo avvio prende tutto dalla vecchia app. In alto appare la sezione **«Trasloco dalla vecchia app»** con la data della ripresa.
3. **Cambia i Flow:** In ogni Flow sostituisci le schede della vecchia app con le schede dello stesso nome della nuova, anche i tag. Al posto delle vecchie schede «… previsto tra … minuti» e «… non è avvenuto» usa la scheda «… minuti prima dell'ora prevista / dopo l'ora prevista, solo se non ancora avvenuto».
4. **Sostituisci i widget:** Aggiungi alla dashboard i widget della nuova app e togli i vecchi.
5. **Prendi l'ultimo stato:** Finché i tuoi Flow segnalano ancora alla vecchia app, solo quella continua a imparare. Dopo il cambio tocca una volta **Riprendi di nuovo**. Questo sostituisce tutti gli eventi della nuova app con quelli della vecchia. La nuova app mantiene una modalità «Da oggi in poi tratta i giorni come …» in corso, una pausa senza fine e le tue scelte per l'apprendimento (dalla versione 2.1.0).
6. **Elimina la vecchia app.**

<img src="bilder/it/move.png" alt="Sezione Trasloco dalla vecchia app nelle impostazioni dell'app" width="320">

> ⚠️ Se nella nuova app hai già creato eventi tuoi, non prende nulla da sola. Tocca allora **Riprendi i dati**. I tuoi nuovi eventi vengono sostituiti.

### Se resti con la vecchia app

La vecchia app (versione 1.2.3) impara e calcola allo stesso modo, quindi la maggior parte di questa guida vale anche per lei. Questo c'è solo nella nuova app:

- tutto ciò che porta l'indicazione «dalla versione 2.1.0»: gli interruttori «Vacanza» e «Giorni liberi a casa», la pausa senza fine, «Da oggi in poi tratta i giorni come …» e i trigger per la vacanza
- **Correzioni della 2.0.3:** Nella vecchia app «Sospendi la previsione per … oggi» può colpire anche il giorno dopo, durante l'apprendimento o se lo avvii una seconda volta. Dopo un arrivo in ritardo lì resta anche «Oggi non è avvenuto».

[↑ Indice](#indice)

## 13. Domande frequenti

Tocca una domanda per vedere la risposta.

<details>
<summary><b>Dopo qualche giorno non c'è ancora una previsione</b></summary>

Per i giorni feriali insieme l'app ha bisogno di 3 occorrenze, per ogni singolo giorno della settimana di circa 3 settimane. Controlla in «Ultime segnalazioni» se le segnalazioni arrivano.

</details>

<details>
<summary><b>Sulla scheda c'è scritto «Ancora nessun evento»</b></summary>

Aggiungi prima un evento nelle impostazioni dell'app.

</details>

<details>
<summary><b>In «Segnala stato» manca il mio evento</b></summary>

È stato creato come momento. Usa «Segnala …» o aggiungi un evento con stato acceso/spento.

</details>

<details>
<summary><b>Al mattino viene rilevato un arrivo, anche se ho solo aperto la porta con la chiave</b></summary>

Di notte la porta viene chiusa a chiave. Attiva per l'evento il periodo di quiete ([capitolo 5](#5-come-impara-lapp)).

</details>

<details>
<summary><b>Dopo la sveglia il tag «ora prevista» mostra già l'ora di domani</b></summary>

È voluto: i tag valgono per la prossima volta. Se oggi è già avvenuto lo controlli con «… è avvenuto oggi».

</details>

<details>
<summary><b>«… prima dell'ora prevista» non scatta</b></summary>

- L'evento oggi è già avvenuto, oppure in quel momento lo stato era «acceso». Allora la scheda scatta appena passa a «spento».
- L'affidabilità è sotto l'affidabilità minima (stato «Troppo incerto per i trigger»).
- C'è una pausa, una vacanza o un giorno eccezionale senza trigger, l'evento è sospeso oggi, oppure il giorno è deselezionato in «Previsione in questi giorni». Cosa vale adesso lo mostra la sezione «Modalità» (dalla versione 2.1.0).

</details>

<details>
<summary><b>L'interruttore «Vacanza» è spento, anche se l'app ha rilevato una vacanza</b></summary>

È voluto. L'interruttore mostra solo una pausa che hai avviato tu. La vacanza rilevata la vedi nel widget e nelle impostazioni dell'app, e con «Vacanza rilevata automaticamente» puoi avviare un Flow (dalla versione 2.1.0).

</details>

<details>
<summary><b>Il widget «Evento» mostra un evento diverso da quello che voglio</b></summary>

Scegli l'evento nelle impostazioni del widget. Senza scelta mostra il primo evento delle impostazioni dell'app.

</details>

<details>
<summary><b>Nel widget c'è scritto «Evento non trovato»</b></summary>

L'evento è stato eliminato. Scegline un altro nelle impostazioni del widget.

</details>

<details>
<summary><b>La prima previsione arriva più tardi di quanto indicato nel widget</b></summary>

Il widget indica il primo giorno possibile se da oggi l'evento avviene ogni giorno. I giorni senza segnalazione, le pause o la vacanza lo spostano in avanti.

</details>

<details>
<summary><b>Ho rinominato un evento, la scheda mostra ancora il vecchio nome</b></summary>

La scheda continua a funzionare. Scegli di nuovo l'evento per vedere il nuovo nome.

</details>

<details>
<summary><b>Un singolo giorno non corrisponde per niente (valore anomalo)</b></summary>

Nella cronologia è segnato in giallo. Sposta appena la mediana, ma abbassa l'affidabilità. Se quel giorno è stato un'eccezione, toglilo con «non contare».

</details>

<details>
<summary><b>Voglio avviare un Flow anche quando esco</b></summary>

Usa il trigger «Stato di … segnalato» e controlla nel Flow il tag «Stato è acceso». «… rilevato» scatta solo all'arrivo.

</details>

<details>
<summary><b>«Aggiorna prima la vecchia app alla versione 1.2.2 o successiva.»</b></summary>

La vecchia app è troppo vecchia per il trasloco. Aggiornala nell'app Homey e apri di nuovo le impostazioni della nuova app.

</details>

<details>
<summary><b>«La vecchia app non risponde. È in esecuzione?»</b></summary>

La vecchia app è installata, ma ferma o in fase di avvio. Avviala e tocca «Riprendi i dati».

</details>

<details>
<summary><b>«La vecchia app non ha eventi, non c'è nulla da riprendere.»</b></summary>

Nella vecchia app non è stato creato nessun evento. Aggiungi i tuoi eventi direttamente nella nuova app ([capitolo 3](#3-aggiungere-un-evento)).

</details>

<details>
<summary><b>Cosa succede con il passaggio all'ora legale o solare?</b></summary>

Niente di particolare. L'app calcola con l'ora locale, le 17:00 restano le 17:00.

</details>

<details>
<summary><b>Quali dati salva l'app?</b></summary>

Gli orari delle tue segnalazioni degli ultimi 90 giorni e le tue eccezioni, in locale su Homey. L'app non invia nulla a un cloud.

</details>

### Ricevere aiuto

Chiedi nel forum Homey: [tedesco](https://community.homey.app/t/161783) o [inglese](https://community.homey.app/t/161782).

In caso di errore aiuta un rapporto diagnostico:

1. In fondo alle impostazioni dell'app attiva **Attiva registro** e aspetta che l'errore si ripresenti.
2. Nell'app Homey apri **Altro → App → Ritmo quotidiano** e invia un **rapporto diagnostico**.
3. Pubblica nel forum l'ID del registro mostrato.

[↑ Indice](#indice)

## 14. Novità delle ultime versioni

- **2.1.0** (versione di prova): Vacanza e giorni liberi senza un Flow quotidiano, con pausa senza fine, «Da oggi in poi tratta i giorni come …» e gli interruttori «Vacanza» e «Giorni liberi a casa». Nuovi trigger «Vacanza rilevata automaticamente» e «Vacanza terminata». Impostazioni e widget mostrano la modalità e da quando vale ([capitolo 9](#9-vacanza-giorni-liberi-ed-eccezioni)).
- **2.0.3:** «Sospendi la previsione per … oggi» colpisce sempre il giorno giusto. «Riprendi i dati» non cancella più i tuoi eventi se la vecchia app non ne ha. Dopo un arrivo in ritardo lo stato è di nuovo corretto.
- **2.0.1:** «Metti in pausa tutte le previsioni per … giorni» accetta più di 60 giorni.
- **2.0.0:** Nuova app nell'App Store con trasloco dalla vecchia ([capitolo 12](#12-trasloco-dalla-vecchia-app)).

[↑ Indice](#indice)

[‹ Tutte le guide](../README.it.md)
