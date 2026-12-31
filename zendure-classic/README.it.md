<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Tutte le guide](../README.it.md)

# Zendure Classic per Homey – Guida

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · **Italiano** · [Español](README.es.md)

<img src="bilder/icon-app.png" alt="Icona dell'app Zendure Classic: hub bianco su verde" width="96">

**Versione 2.0.4** · Aggiornata a dicembre 2026 · [App nell'Homey App Store](https://homey.app/a/com.andresensoft.zendureclassic/) · [Domande nel forum](https://community.homey.app/t/160523)

Con l'app **Zendure Classic** colleghi i dispositivi Zendure meno recenti a Homey Pro: soprattutto **SolarFlow Hub 1200** e **Hub 2000**, ma anche **AIO 2400** e **Ace 1500**. Vedi potenza solare, batteria e uscita verso casa, puoi creare Flow e, se vuoi, modificare alcune impostazioni dell'hub da Homey.

> 🔁 **Usi ancora la vecchia app «Zendure Classic Legacy»** (icona grigia)? Continua a funzionare, il trasloco è consigliato ma non obbligatorio. Come si fa e in cosa differiscono le app è spiegato nel [capitolo 11](#11-trasloco-dalla-vecchia-app).

> ℹ️ **Nota:** l'app non è ufficiale e non è di Zendure. È stata provata con il SolarFlow Hub 2000 e la batteria AB2000. Hub 1200, AIO 2400 e Ace 1500 sono supportati, ma non sono stati provati. Per i dispositivi più recenti (Hyper 2000, SolarFlow da 800 a 4000) c'è l'app ufficiale **«Zendure»** nell'Homey App Store.

## Indice

1. [Requisiti](#1-requisiti)
2. [Installazione](#2-installazione)
3. [Inserire la Cloud Key](#3-inserire-la-cloud-key)
4. [Aggiungere i dispositivi](#4-aggiungere-i-dispositivi)
5. [Cosa mostrano i dispositivi](#5-cosa-mostrano-i-dispositivi)
6. [«Solo visualizzazione» e controllo](#6-solo-visualizzazione-e-controllo)
7. [Schede Flow](#7-schede-flow)
8. [Widget per la dashboard](#8-widget-per-la-dashboard)
9. [Homey Energy](#9-homey-energy)
10. [Impostazioni dell'app e diagnosi](#10-impostazioni-dellapp-e-diagnosi)
11. [Trasloco dalla vecchia app](#11-trasloco-dalla-vecchia-app)
12. [Domande frequenti ed errori](#12-domande-frequenti-ed-errori)
13. [Novità delle ultime versioni](#13-novità-delle-ultime-versioni)

**Aiuto rapido:** [Trovare la Cloud Key](#3-inserire-la-cloud-key) · [Traslocare dalla vecchia app](#11-trasloco-dalla-vecchia-app) · [Attivare il controllo](#6-solo-visualizzazione-e-controllo) · [Cercare un messaggio di errore](#12-domande-frequenti-ed-errori)

Tocca le immagini per ingrandirle.

## 1. Requisiti

- **Homey Pro** con la versione 12.3.0 di Homey o successiva.
- Il tuo dispositivo Zendure è configurato nell'**app Zendure** ed è online.
- La **Authorization Cloud Key** dell'app Zendure ([capitolo 3](#3-inserire-la-cloud-key)).
- L'app si collega tramite lo **Zendure Cloud**. Homey ha quindi bisogno di Internet, non della stessa rete dell'hub.

> ⚠️ **Importante:** Zendure consente **una sola** connessione cloud di questo tipo per account alla volta. Se usi già la Cloud Key in Home Assistant, ioBroker o in un'altra app di Homey, le connessioni si interrompono a vicenda. Usa la chiave in un solo posto.

[↑ Indice](#indice)

## 2. Installazione

1. Apri la pagina nell'Homey App Store: https://homey.app/a/com.andresensoft.zendureclassic/
2. Tocca **Installa** e scegli il tuo Homey.

> 🔁 **Usi ancora la vecchia app «Zendure Classic Legacy»?** Allora leggi il [capitolo 11](#11-trasloco-dalla-vecchia-app) prima di aggiungere i dispositivi. In questo caso non devi inserire di nuovo la Cloud Key.

Riconosci l'app dall'icona verde in cima a questa pagina. Quella grigia è della vecchia app.

L'app è disponibile in tedesco, inglese, olandese, francese, italiano e spagnolo. Usa la lingua del tuo Homey.

[↑ Indice](#indice)

## 3. Inserire la Cloud Key

1. Apri l'**app Zendure** sul telefono e accedi con l'account in cui sono configurati i tuoi dispositivi.
2. Vai su **Profilo** e tocca **Authorization Cloud Key**.
3. Copia **per intero** la chiave mostrata.
4. Nell'app Homey: **App → Zendure Classic → Impostazioni**. Finché non è salvata nessuna chiave, trovi lì le istruzioni e il campo **«Authorization Cloud Key»**.
5. Incolla la chiave nel campo e tocca **Salva**.

Dopo circa 15 secondi, in alto nella scheda **«Zendure Cloud»** compare **«Connesso tramite Zendure Cloud»** con un segno di spunta verde. Sotto, in **«Dispositivi nell'account Zendure»**, vedi i dispositivi trovati. In seguito puoi cambiare la chiave dalla riga **«Zendure Cloud Key»**.

<img src="bilder/it/settings.png" alt="Pagina delle impostazioni: connessione allo Zendure Cloud e dispositivi nell'account" width="320">

> ⚠️ Tratta la Cloud Key come una password. Permette di leggere i dati dei tuoi dispositivi. L'app la invia solo cifrata e solo ai server di Zendure.

L'app mostra solo i dispositivi che supporta. Contatori, prese e dispositivi SolarFlow più recenti dello stesso account vengono nascosti.

[↑ Indice](#indice)

## 4. Aggiungere i dispositivi

1. Nell'app Homey tocca **Dispositivi → +** e scegli **Zendure Classic**.
2. Scegli il tipo di dispositivo e aggiungi il dispositivo:
    - **Zendure Solare** per i valori solari
    - **Zendure Batteria** per la batteria
3. Aggiungi **entrambi** per ogni dispositivo Zendure. L'ordine non conta.

Se hai più dispositivi Zendure o se il tuo dispositivo ha un nome proprio nell'app Zendure, i dispositivi in Homey prendono quel nome, ad es. «Balcone Solare» e «Balcone Batteria». Il nome proposto è nella lingua impostata in Homey.

| Icona | Dispositivo |
|---|---|
| <img src="bilder/icon-solar.png" alt="Icona del dispositivo Zendure Solare" width="48"> | **Zendure Solare** |
| <img src="bilder/icon-battery.png" alt="Icona del dispositivo Zendure Batteria" width="48"> | **Zendure Batteria** |

[↑ Indice](#indice)

## 5. Cosa mostrano i dispositivi

**Zendure Solare:**

- **Potenza solare** totale
- **Ingresso solare 1 e 2.** Se il tuo dispositivo segnala altri ingressi, compaiono automaticamente.
- **Produzione solare oggi** (a mezzanotte riparte da 0) e **produzione solare totale**
- **Uscita verso casa:** quanto l'hub sta fornendo all'inverter o alla casa

**Zendure Batteria:**

- **Livello di carica** in percentuale
- **Potenza batteria:** positiva in carica, negativa in scarica
- **Stato della batteria:** in carica, in scarica o standby
- **Temperatura batteria** (cella più calda)
- **Tensione massima e minima delle celle** e **differenza di tensione celle.** Una differenza piccola significa che le celle sono ben bilanciate.
- **Salute della batteria** (se il dispositivo la segnala). Con più batterie conta la più debole.
- **Al limite di scarica:** cosa fa l'hub quando la batteria è scarica (standby o spegnimento)
- **Energia caricata** ed **energia scaricata**
- **Piano energetico:** il piano impostato nell'app Zendure, ad es. Smart CT, Adattamento o Programmazione
- **Limite di carica, limite di scarica, bypass, ripristino bypass, segnale acustico:** le impostazioni attuali dell'hub. Compaiono appena l'hub le segnala.
- **Carica dalla rete** e **presa di emergenza,** se il tuo dispositivo le ha

**Entrambi i dispositivi:**

- **Allarme connessione** (dalla versione 2.0.3): si attiva se per 15 minuti non arrivano dati e si disattiva con il messaggio successivo. Se di notte l'hub si spegne perché la batteria è scarica, l'allarme scatta comunque.

I valori arrivano dallo Zendure Cloud. L'hub di solito segnala le variazioni entro pochi secondi. Inoltre l'app richiede tutti i valori ogni minuto.

### Icone nel dispositivo

Oltre alle icone di Homey per potenza, energia, livello di carica, temperatura e tensione, l'app usa queste icone:

| Icona | Valore |
|---|---|
| <img src="bilder/symbol-state.png" alt="Icona Stato" width="32"> | Stato della batteria, Al limite di scarica |
| <img src="bilder/symbol-cells.png" alt="Icona Celle" width="32"> | Differenza di tensione celle, Salute della batteria |
| <img src="bilder/symbol-limit.png" alt="Icona Limite" width="32"> | Limite di carica, Limite di scarica |
| <img src="bilder/symbol-bypass.png" alt="Icona Bypass" width="32"> | Bypass, Ripristino bypass |
| <img src="bilder/symbol-bell.png" alt="Icona Campanello" width="32"> | Segnale acustico |
| <img src="bilder/symbol-mode.png" alt="Icona Piano energetico" width="32"> | Piano energetico |

[↑ Indice](#indice)

## 6. «Solo visualizzazione» e controllo

Per ora si possono controllare solo **SolarFlow Hub 1200** e **Hub 2000**. Per AIO 2400 e Ace 1500 l'app mostra solo i valori.

Ogni dispositivo batteria parte in modalità **«Solo visualizzazione»**. Homey mostra allora solo i valori e non modifica nulla. Così non si può cambiare niente per sbaglio.

**Attivare il controllo:**

1. Apri il dispositivo **Zendure Batteria**, poi l'**ingranaggio (impostazioni)**.
2. In **«Controllo»** disattiva l'opzione **«Solo visualizzazione»**.
3. Se vuoi, blocca singole impostazioni: togli la spunta ad es. a **«Controlla bypass»**.

Nel dispositivo compaiono poi cursori, selettori e interruttori per le impostazioni consentite. Funzionano anche le azioni dei Flow.

- **Limite di carica** (70–100 %): l'hub carica la batteria fino a questo livello.
- **Limite di scarica** (0–50 %): l'hub scarica la batteria fino a questo livello.
- **Bypass** (automatico / sempre disattivato / sempre attivato): il bypass manda l'energia solare direttamente all'inverter, senza passare dalla batteria.
- **Ripristino bypass** (attivato / disattivato): riporta il bypass su automatico il giorno dopo una commutazione manuale.
- **Segnale acustico** (attivato / disattivato): segnale acustico dell'hub

**Buono a sapersi:**

- L'hub salva queste impostazioni **in modo permanente**. Cambiale quindi solo ogni tanto, non ogni minuto. L'app consente al massimo una modifica al minuto per ogni impostazione.
- Dopo ogni modifica l'app aspetta la conferma dell'hub (fino a 20 secondi). Solo allora Homey mostra il nuovo valore.
- Se un dispositivo è su «Solo visualizzazione» o se un'impostazione è bloccata, l'app rifiuta ogni comando, che arrivi dal dispositivo o da un Flow.

> ℹ️ **Potenza fissa e piano energetico** volutamente **non** si possono impostare da Homey. Con Smart CT lo Zendure Cloud invia da solo all'hub una nuova potenza ogni pochi secondi e sovrascriverebbe subito qualsiasi valore di Homey. Il piano energetico si imposta nell'app Zendure. Homey lo mostra e può reagire nei Flow.

[↑ Indice](#indice)

## 7. Schede Flow

Tutte le schede dell'app appartengono al dispositivo **Zendure Batteria**. Per le misure come potenza o temperatura e per l'allarme connessione ci sono le **schede standard** di Homey, ad es. «L'energia è cambiata». Valgono per entrambi i dispositivi.

**Quando …**

- Lo stato della batteria è cambiato (con lo stato)
- Il piano energetico è cambiato (con il piano energetico)

**E …**

- La batteria è / non è in carica, in scarica o in standby
- Il piano energetico è / non è Smart CT, Adattamento, Programmazione, Priorità batteria, Prezzo dell'elettricità o Nessun piano

**Allora …**

- Imposta il limite di carica a X %
- Imposta il limite di scarica a X %
- Imposta il bypass su automatico / sempre disattivato / sempre attivato
- Ripristino automatico del bypass: attivato/disattivato
- Segnale acustico: attivato/disattivato

Le schede Allora funzionano solo se «Solo visualizzazione» è disattivato e l'impostazione è consentita ([capitolo 6](#6-solo-visualizzazione-e-controllo)).

**Esempio «Riserva in caso di maltempo»:** Quando arriva un'allerta meteo (ad es. da un'app meteo) → Allora *Imposta il limite di scarica a 40 %*. Più tardi torna al tuo valore normale con un secondo Flow.

**Esempio «Avviso al cambio di piano»:** Quando *Il piano energetico è cambiato* → Allora *Invia una notifica* con il tag *Piano energetico*.

**Esempio «Niente più dati»:** Quando si attiva l'*allarme connessione* di Zendure Batteria (scheda standard di Homey) → Allora *Invia una notifica*.

[↑ Indice](#indice)

## 8. Widget per la dashboard

Per ogni widget scegli il **dispositivo** nelle impostazioni. Vuoto o **«Tutti i dispositivi (totale)»** somma tutti i dispositivi Zendure. Le immagini mostrano dati di esempio.

**Zendure Flusso di energia**: solare, batteria e casa con la direzione del flusso. Con l'opzione «Mostra ingressi solari e dettagli batteria» vedi anche ingressi, temperatura e salute della batteria.

<img src="bilder/it/widget-energieflow.png" alt="Widget Flusso di energia" width="320">

**Zendure Batteria**: livello di carica ad anello, carica o scarica con potenza, salute della batteria e temperatura.

<img src="bilder/it/widget-akku.png" alt="Widget Batteria" width="320">

**Zendure Andamento giornaliero**: solare, casa e batteria nel corso della giornata a intervalli di 5 minuti, sotto il livello di carica. Tocca o passa sopra per vedere i valori a un'ora precisa.

<img src="bilder/it/widget-verlauf.png" alt="Widget Andamento giornaliero" width="320">

**Zendure Bilancio del giorno**: energia di oggi in kWh: solare, verso la casa, batteria caricata e scaricata, più la quota della batteria nell'energia per la casa.

<img src="bilder/it/widget-bilanz.png" alt="Widget Bilancio del giorno" width="320">

**Zendure Ingressi solari**: potenza per ingresso con produzione del giorno e quota, per ogni dispositivo se ne hai più di uno.

<img src="bilder/it/widget-solar.png" alt="Widget Ingressi solari" width="320">

I valori del giorno ripartono a mezzanotte (fuso orario del tuo Homey). L'app li calcola da sola dalla potenza. Possono quindi differire leggermente da quelli dell'app Zendure. Mentre Homey si riavvia o se non arrivano dati, l'app non conta.

[↑ Indice](#indice)

## 9. Homey Energy

- **Zendure Solare** compare in Homey Energy come **impianto solare** con potenza e produzione.
- **Zendure Batteria** compare come **batteria domestica** con livello di carica, potenza di carica e di scarica ed energia caricata e scaricata.

[↑ Indice](#indice)

## 10. Impostazioni dell'app e diagnosi

In **App → Zendure Classic → Impostazioni** trovi una panoramica:

- **Zendure Cloud:** connessione allo Zendure Cloud, ultimo messaggio e numero di messaggi. Un segno di spunta verde significa connesso, un punto esclamativo rosso indica un errore con il motivo.
- **Dispositivi nell'account Zendure:** una scheda per dispositivo con nome, modello e, a destra, l'ora dell'ultimo messaggio. «Dati non aggiornati» significa che da più di un'ora non arriva nulla. Tocca una scheda per aprire la pagina del dispositivo con numero di serie, numero di messaggi e di rapporti completi, più i comandi e l'ultimo messaggio solo di questo dispositivo.
- **Zendure Cloud Key:** istruzioni e campo per la chiave
- **Comandi:** impostazioni inviate da Homey ai tuoi dispositivi e modifiche fatte nell'app Zendure, con ora e origine
- **Ultimo messaggio:** gli ultimi valori ricevuti dall'hub
- **Trasloco da Zendure Classic Legacy:** compare in cima finché la vecchia app è ancora installata ([capitolo 11](#11-trasloco-dalla-vecchia-app))

Con il pulsante in alto a sinistra o con il gesto indietro torni al livello precedente. La pagina segue la modalità chiara o scura del telefono.

**In caso di problemi:**

1. Riproduci il problema.
2. Invia un **rapporto diagnostico** dalla pagina dell'app e descrivi brevemente cosa è successo.
3. Domande e commenti sono benvenuti anche nel **forum di Homey**: tedesco https://community.homey.app/t/160740, inglese https://community.homey.app/t/160523

[↑ Indice](#indice)

## 11. Trasloco dalla vecchia app

Dalla versione 2.0 Zendure Classic è una nuova app nell'App Store. La vecchia app si chiama **«Zendure Classic Legacy»** e ha un'icona grigia. Continua a funzionare finché viene usata, ma non riceve più nuove funzioni. Il trasloco è quindi **consigliato ma non obbligatorio**.

**La nuova app riprende:** Cloud Key, nomi dei dispositivi, «Solo visualizzazione» e impostazioni consentite, contatori e valori del giorno.

**Questo non avviene da solo:** Flow e widget della dashboard vanno cambiati a mano, perché Homey non permette alle app di modificarli. La cronologia (Insights) e i valori in Homey Energy ripartono con il nuovo dispositivo.

### Come traslocare

1. **Aggiorna la vecchia app.** Serve almeno la versione 1.1.9, altrimenti non può cedere la connessione.
2. **Installa la nuova app.** Aspetta finché la vecchia app è ancora connessa allo Zendure Cloud.
3. **Rinomina i vecchi dispositivi** (consiglio), ad es. in «Zendure Batteria vecchio». Così distingui facilmente vecchio e nuovo nei Flow.
4. **Aggiungi di nuovo i dispositivi:** **Dispositivi → + → Zendure Classic**, poi Zendure Batteria o Zendure Solare. I dispositivi della vecchia app sono in cima all'elenco. Con il primo dispositivo la nuova app prende la connessione. Da quel momento la vecchia app non mostra più valori.
5. **Cambia i Flow:** apri ogni Flow con un vecchio dispositivo Zendure e scegli la scheda del nuovo dispositivo. Inserisci di nuovo anche i tag, ad es. la potenza.
6. **Cambia le dashboard:** aggiungi di nuovo il widget, scegli il dispositivo ed elimina il vecchio widget.
7. **Rimuovi la vecchia app** quando tutto funziona. Dopo, Homey mostra come non funzionanti i Flow che usano ancora vecchi dispositivi.

Vedi i progressi nelle impostazioni dell'app in **«Trasloco da Zendure Classic Legacy»**, ad es. «Trasferiti: 3 di 4 dispositivi».

<img src="bilder/it/move.png" alt="Pagina del trasloco nelle impostazioni dell'app con i tre passaggi" width="320">

> ⚠️ I Flow con i vecchi dispositivi non funzionano più dal passaggio 4. Prenditi un po' di tempo per cambiarli e fai preferibilmente i passaggi da 4 a 6 uno dopo l'altro.

### Se resti con la vecchia app

La vecchia app (versione 1.1.9) ha gli stessi dispositivi, le stesse schede Flow e gli stessi widget, quindi questa guida vale anche per lei. Nelle impostazioni dell'app si chiama «Zendure Classic Legacy» ed è grigia. Questi miglioramenti ci sono solo nella nuova app:

- Allarme connessione dopo 15 minuti senza dati
- Contatori e valori del giorno si fermano quando non arrivano dati
- riconnessione più affidabile, soprattutto con più hub
- controllo più severo della Cloud Key

I nuovi utenti non trovano più la vecchia app nell'App Store.

[↑ Indice](#indice)

## 12. Domande frequenti ed errori

Tocca una domanda o un messaggio per vedere la risposta.

<details>
<summary><b><i>Cloud Key mancante …</i></b></summary>

Inserisci la chiave dell'app Zendure ([capitolo 3](#3-inserire-la-cloud-key)).

</details>

<details>
<summary><b><i>Cloud Key non valida …</i></b></summary>

Copia e incolla di nuovo la chiave **per intero**.

</details>

<details>
<summary><b><i>La Cloud Key rimanda a un server sconosciuto … e non è stata inviata.</i></b></summary>

Copia di nuovo la chiave **per intero** dall'app Zendure. Se il messaggio resta, scrivi nel [forum](https://community.homey.app/t/160523) il nome del server mostrato, ma mai la chiave.

</details>

<details>
<summary><b><i>Nessun dispositivo compatibile trovato per questa Cloud Key …</i></b></summary>

Usa la chiave dell'account in cui è configurato il dispositivo. I dispositivi Zendure più recenti sono supportati dall'app Zendure ufficiale.

</details>

<details>
<summary><b><i>Accesso negato (Not authorized) · nuovo tentativo alle …</i></b></summary>

Di solito un altro sistema usa la stessa chiave, ad es. Home Assistant, ioBroker o una seconda app di Homey. Interrompi lì la connessione. L'app riprova dopo 10 minuti. Se salvi di nuovo la chiave nelle impostazioni dell'app, prova subito.

</details>

<details>
<summary><b><i>In attesa del trasloco: Zendure Classic Legacy è ancora connessa.</i></b></summary>

La vecchia app tiene ancora la connessione. Aggiungi i tuoi dispositivi nella nuova app, che poi la prenderà in carico ([capitolo 11](#11-trasloco-dalla-vecchia-app)).

</details>

<details>
<summary><b><i>La vecchia app Zendure Classic … ma non può cedere la connessione</i></b></summary>

Aggiorna la vecchia app alla versione 1.1.9 o successiva oppure rimuovila.

</details>

<details>
<summary><b><i>La vecchia app non ha ceduto la connessione. Nuovo tentativo tra un minuto.</i></b></summary>

Aspetta un momento, l'app riprova ogni minuto. Altrimenti tocca **«Prendi ora la connessione»** nelle impostazioni dell'app in «Trasloco da Zendure Classic Legacy».

</details>

<details>
<summary><b>I vecchi dispositivi non mostrano più valori</b></summary>

La nuova app ha preso la connessione. È previsto così. Se hai rimosso la nuova app, puoi toccare **«Riprendi la connessione»** nella vecchia app.

</details>

<details>
<summary><b><i>Server Zendure non raggiungibile …</i></b></summary>

Controlla la connessione a Internet di Homey. L'app riprova automaticamente.

</details>

<details>
<summary><b><i>Nessun dispositivo Zendure trovato …</i> durante l'aggiunta</b></summary>

Inserisci prima la Cloud Key e aspetta che compaia «Connesso».

</details>

<details>
<summary><b>Dispositivo «non disponibile»: <i>In attesa dei dati dal dispositivo Zendure …</i></b></summary>

L'hub è online nell'app Zendure? Dopo la connessione può volerci fino a un minuto.

</details>

<details>
<summary><b>Avviso <i>Nessuna connessione allo Zendure Cloud …</i></b></summary>

I valori mostrati potrebbero non essere aggiornati. Guarda l'errore nelle impostazioni dell'app.

</details>

<details>
<summary><b>Avviso <i>Nessun messaggio da questo dispositivo da più di un'ora.</i></b></summary>

L'hub è offline, ad es. senza Wi-Fi. Controlla nell'app Zendure.

</details>

<details>
<summary><b><i>Controllo bloccato: disattiva «Solo visualizzazione» nelle impostazioni del dispositivo.</i></b></summary>

Vedi [capitolo 6](#6-solo-visualizzazione-e-controllo).

</details>

<details>
<summary><b><i>«…» è bloccato nelle impostazioni del dispositivo.</i></b></summary>

Metti la spunta a questa impostazione nelle impostazioni del dispositivo.

</details>

<details>
<summary><b><i>Il controllo è per ora disponibile solo per SolarFlow Hub 1200/2000 …</i></b></summary>

AIO 2400 e Ace 1500 si possono solo visualizzare.

</details>

<details>
<summary><b><i>Troppe modifiche ravvicinate – riprova tra … s.</i></b></summary>

È possibile una modifica al minuto per ogni impostazione.

</details>

<details>
<summary><b><i>L'hub non ha confermato la modifica.</i></b></summary>

Controlla nell'app Zendure se la modifica è arrivata. L'hub è online?

</details>

<details>
<summary><b>Vorrei una potenza fissa o zero immissione in rete</b></summary>

Se ne occupa l'hub: configura nell'app Zendure il piano energetico Smart CT con un contatore, ad es. uno Shelly. Da Homey non è possibile ([capitolo 6](#6-solo-visualizzazione-e-controllo)).

</details>

<details>
<summary><b>L'allarme connessione si attiva di notte</b></summary>

Quando la batteria è scarica l'hub si spegne e non invia più nulla. Se il tuo hub si spegne o va in standby con la batteria scarica lo vedi nel dispositivo alla voce «Al limite di scarica».

</details>

<details>
<summary><b>I valori del giorno sono diversi dall'app Zendure</b></summary>

L'app li calcola da sola dalla potenza. Piccole differenze sono normali. Se manca un periodo, in quel momento Homey non era connesso.

</details>

<details>
<summary><b>Due dispositivi uguali nell'account Zendure</b></summary>

Nelle impostazioni dell'app, in «Dispositivi nell'account Zendure», vedi nome e modello. Scegli il dispositivo giusto quando lo aggiungi.

</details>

Non trovi la risposta? Ecco come inviare un rapporto diagnostico: [capitolo 10](#10-impostazioni-dellapp-e-diagnosi).

[↑ Indice](#indice)

## 13. Novità delle ultime versioni

- **2.0.4:** La Cloud Key viene inviata sempre cifrata e solo ai server di Zendure. Se una chiave rimanda a un server sconosciuto, l'app te lo dice.
- **2.0.3:** Allarme connessione dopo 15 minuti senza dati. Contatori e valori del giorno non continuano più senza dati. Riconnessione più affidabile e, con più hub, un dispositivo non mostra più i valori di un altro.
- **2.0.2:** I nuovi dispositivi ricevono un nome nella lingua del tuo Homey.
- **2.0.0:** Nuova app nell'App Store con trasloco da quella vecchia ([capitolo 11](#11-trasloco-dalla-vecchia-app)).

[↑ Indice](#indice)

[‹ Tutte le guide](../README.it.md)
