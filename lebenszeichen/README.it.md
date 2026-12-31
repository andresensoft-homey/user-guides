<!-- Diese Seite wird automatisch übernommen, bitte nicht hier ändern. -->

[‹ Tutte le guide](../README.it.md)

# Segno di vita per Homey – Guida

🌐 [Deutsch](README.md) · [English](README.en.md) · [Nederlands](README.nl.md) · [Français](README.fr.md) · **Italiano** · [Español](README.es.md) · [Svenska](README.sv.md) · [Norsk](README.no.md) · [Dansk](README.da.md)


<img src="bilder/large.png" alt="Mani che sostituiscono la batteria di un contatto finestra" width="500">

**Versione 0.6.2** · Aggiornata a dicembre 2026 · [App nell'Homey App Store](https://homey.app/a/com.andresensoft.signoflife/) · [Domande nel forum](https://community.homey.app/t/164267)

**Segno di vita** ti avvisa quando un dispositivo diventa silenzioso, non è più raggiungibile o ha la batteria quasi scarica. Un contatto finestra con la batteria scarica non saluta, semplicemente tace. L'app impara per ogni dispositivo quanto a lungo resta silenzioso nell'uso quotidiano e si fa viva solo quando dura insolitamente a lungo.

L'app legge soltanto. Non comanda nulla, non cambia le impostazioni dei tuoi dispositivi e non aggiunge dispositivi propri. Tutti i dati restano sul tuo Homey.

> ℹ️ Nell'App Store c'è la versione 0.5.1. La modalità vacanza e tutto ciò che nel [capitolo 14](#14-novità-delle-ultime-versioni) è indicato dalla 0.5.2 in poi sono già nella [versione di prova](https://homey.app/a/com.andresensoft.signoflife/test/) e arriveranno più avanti nello store.

## Indice

1. [Requisiti](#1-requisiti)
2. [Installazione](#2-installazione)
3. [Primi passi](#3-primi-passi)
4. [Cosa viene segnalato](#4-cosa-viene-segnalato)
5. [Messaggi](#5-messaggi)
6. [Panoramica e dispositivi](#6-panoramica-e-dispositivi)
7. [Batterie](#7-batterie)
8. [Modalità vacanza](#8-modalità-vacanza)
9. [Registro](#9-registro)
10. [Schede Flow](#10-schede-flow)
11. [Widget per la dashboard](#11-widget-per-la-dashboard)
12. [Tutte le impostazioni](#12-tutte-le-impostazioni)
13. [Domande frequenti ed errori](#13-domande-frequenti-ed-errori)
14. [Novità delle ultime versioni](#14-novità-delle-ultime-versioni)

**Aiuto rapido:** [Non arriva nessun push](#push-sul-telefono) · [Falso allarme per un dispositivo](#13-domande-frequenti-ed-errori) · [Cosa fare prima delle vacanze?](#8-modalità-vacanza) · [Inserire il tipo di batteria](#7-batterie)

Tocca le immagini per ingrandirle.

## 1. Requisiti

- **Homey Pro** con la versione 12.4.5 di Homey o successiva.
- Internet solo per i suggerimenti sui tipi di batteria ([capitolo 7](#7-batterie)).

[↑ Indice](#indice)

## 2. Installazione

1. Apri la pagina nell'Homey App Store: https://homey.app/a/com.andresensoft.signoflife/
2. Tocca **Installa** e scegli il tuo Homey.

Riconosci l'app da questo simbolo:

<img src="bilder/icon-app.png" alt="Icona dell'app Segno di vita: una casa con una linea del battito" width="72">

Homey chiede il permesso di accedere a tutti i dispositivi. Senza di esso l'app non può vedere quando un dispositivo si è fatto sentire l'ultima volta.

L'app è disponibile in tedesco, inglese, olandese, francese, italiano, spagnolo, svedese, norvegese e danese. Usa la lingua del tuo Homey.

[↑ Indice](#indice)

## 3. Primi passi

Imposti tutto nella pagina delle impostazioni: **Altro → App → Segno di vita → Impostazioni**.

1. **Scegli dispositivi:** Nella panoramica tocca **Scegli dispositivi** e spunta i dispositivi. Con **Tutti** prendi un'intera stanza. Tutto viene salvato subito.
2. **Invia messaggio di prova:** Nella panoramica c'è la domanda «I messaggi arrivano sul tuo telefono?». Tocca **Invia messaggio di prova** e poi rispondi con **Uno dei due**, **Entrambi** o **Nessuno** ([capitolo 5](#5-messaggi)).
3. **Aspetta due settimane:** Durante la fase di apprendimento «non si fa sentire» può essere un falso allarme. L'app te lo segnala con un riquadro giallo.

<img src="bilder/it/auswaehlen.png" alt="Scegliere i dispositivi: elenco per stanza con caselle" width="320">

> 💡 **Adatti** sono i dispositivi a batteria e quelli che a volte diventano silenziosi. I dispositivi che aggiungi in seguito a Homey vengono inclusi automaticamente se hanno una batteria. Puoi cambiarlo in **Impostazioni → Scelta dei dispositivi**.

[↑ Indice](#indice)

## 4. Cosa viene segnalato

| Caso | Significato |
|---|---|
| **Non si fa sentire** | Il dispositivo non ha inviato nulla per più tempo del solito. |
| **Non raggiungibile** | Homey o l'app del dispositivo lo segnala come non raggiungibile, da più di 30 minuti. |
| **Batteria scarica** | Il livello è sotto il 20 %. Il messaggio termina solo 10 punti sopra la soglia. |
| **Batteria probabilmente esaurita** | Il dispositivo non si fa più sentire o non è raggiungibile, e la batteria era già debole (30 % o meno). Quindi cambia prima la batteria. |
| **Problema risolto** | Il dispositivo funziona di nuovo. |
| **Batteria sostituita** | Il livello è salito di almeno 30 punti ed è rimasto così per 3 ore, oppure hai registrato la sostituzione (vale subito). Le due cose insieme danno un solo messaggio. |

### Come impara l'app

- Il limite è la **pausa più lunga degli ultimi 30 giorni per 2**. Esempio: se un sensore è rimasto silenzioso al massimo 5 ore, l'app lo segnala dopo 10 ore.
- **Una singola pausa insolitamente lunga** conta al massimo il doppio della seconda più lunga. Conta per intero solo se si ripete.
- **I sensori che si fanno sentire regolarmente** imparano per 7 giorni. Fino ad allora l'app li segnala dopo 24 ore di silenzio. Il limite appreso è tra 1 ora e 7 giorni.
- **I dispositivi che si fanno sentire solo quando usati** (luci, prese, pulsanti, tapparelle, videocamere, contatti finestra e porta, semplici sensori di movimento) imparano per 14 giorni. Fino ad allora l'app li segnala al più presto dopo 7 giorni, contati dall'inizio del monitoraggio. Il limite appreso è tra 2 e 30 giorni. Se un dispositivo del genere si fa sentire regolarmente, ad es. una presa con un valore al minuto, basta un limite da 12 ore.
- **I rilevatori di fumo, acqua e gas** e altri rilevatori senza valori misurati imparano per 7 giorni. Fino ad allora anche per loro valgono 7 giorni dall'inizio del monitoraggio. Il limite appreso è al massimo di 30 giorni.
- **L'app non impara le interruzioni come pausa normale:** una batteria scarica, un dispositivo non raggiungibile o in pausa e il tempo in cui Homey o l'app erano spenti. Se Homey è rimasto spento a lungo, l'app quindi non segnala subito tutti i dispositivi come silenziosi. Al contrario, una breve interruzione dopo un riavvio non conta come segno di vita.
- Se la cronologia di Homey (Insights) contiene già valori di almeno 7 giorni, l'app li usa come riferimento fino alla fine della fase di apprendimento, per sicurezza moltiplicati per 3.
- **Dispositivi uguali:** Se hai già dispositivi uguali appresi, quello nuovo riprende da loro il suo primo limite.
- **Riconosci le vacanze:** Se per più di 24 ore non c'è nessuno in casa, questo tempo non conta per i dispositivi che si fanno sentire solo quando usati. I messaggi su di loro aspettano il tuo ritorno. Per questo in Homey deve essere configurata la presenza delle persone. Senza presenza usa la **modalità vacanza** ([capitolo 8](#8-modalità-vacanza)).
- **Zigbee:** Qui conta come segno di vita anche «visto l'ultima volta» nella rete Zigbee.
- Alcuni dispositivi non inviano mai valori a Homey, ad es. alcuni rilevatori di fumo via cloud. Per loro compare «senza valori» e l'app controlla solo se sono raggiungibili.

### Interruzioni comuni

Se salta un fusibile, un router o il cloud di un produttore, più dispositivi diventano silenziosi tutti insieme. L'app lo riconosce da sola, non c'è nulla da impostare.

- **Segnalato prima:** Se almeno tre dispositivi che di solito si fanno sentire regolarmente diventano silenziosi nello stesso momento e appartengono alla stessa app o alla stessa stanza, il messaggio arriva dopo circa 2 ore e non solo al limite di ogni dispositivo.
- **Un messaggio invece di tanti,** con tutti i nomi e la causa probabile.
- **Non appreso:** Il tempo dell'interruzione non conta come pausa normale.
- **Raggruppati anche in altri casi:** lo stesso caso su più dispositivi più o meno nello stesso momento, i promemoria, i messaggi dopo le ore di quiete e «Problema risolto». Per «Problema risolto» l'app aspetta fino a 10 minuti gli altri dispositivi.

**Ecco come appare un messaggio comune:**

> 🔕 4 dispositivi non si fanno sentire  
> Presa banco da lavoro, Presa caricatore, Presa luce, Presa pompa  
> Probabilmente una causa comune: Garage · Shelly. Silenziosi da 2 ore.

[↑ Indice](#indice)

## 5. Messaggi

Nella scheda **Messaggi** spunti per ogni caso quali vie usare.

<img src="bilder/it/meldungen.png" alt="Scheda Messaggi: tabella con spunte per caso e via" width="320">

- **Cronologia**: voce nella cronologia di Homey, con push se vuoi. *Di fabbrica: attiva, tranne per «Problema risolto».*
- **Flow**: avvia i tuoi Flow con le schede dell'app. *Di fabbrica: attivo.*
- **Riepilogo**: il caso viene contato nel riepilogo. *Di fabbrica: spuntato, il riepilogo stesso è disattivato.*
- **Promemoria**: il caso viene segnalato ripetutamente. *Di fabbrica: spuntato, il promemoria stesso è disattivato.*

### Push sul telefono

Homey non consente alle app di inviare direttamente notifiche push. Ci sono due vie.

> ⚠️ **Importante:** Usa solo **una** via per caso, altrimenti il messaggio arriva due volte.

**Via A: cronologia con push (senza Flow)**

1. Nella tabella spunta la colonna **«Cron.»** per i casi desiderati.
2. Nell'app Homey attiva **Altro → Impostazioni → Cronologia → Segno di vita → Notifica push**. Ogni utente decide per sé.

**Via B: Flow (destinatari a scelta)**

1. Nella tabella spunta la colonna **«Flow»** per i casi desiderati.
2. Crea un Flow: **Quando** Segno di vita *Un messaggio push è pronto*, **Allora** Homey *Invia una notifica push*.
3. Scegli i destinatari e come testo inserisci solo il tag **Testo**. Indica già dispositivo, tipo e stanza.

Un Flow basta per tutti i casi. Poi tocca **Invia messaggio di prova**. L'app invia un messaggio tramite la cronologia e uno tramite il Flow e chiede che cosa è arrivato:

<p>
<img src="bilder/it/test-1.png" alt="Avviso con il pulsante Invia messaggio di prova" width="320">
<img src="bilder/it/test-2.png" alt="Domanda dopo la prova: Uno dei due, Entrambi o Nessuno" width="320">
</p>

### Riepilogo, promemoria e ore di quiete

Tutti e tre sono disattivati di fabbrica. Tocca la riga per impostarli.

- **Riepilogo:** ogni giorno o ogni settimana un messaggio con tutti i problemi aperti e una **lista della spesa per le batterie**. Arriva solo se c'è qualcosa da fare. **Crea ora** lo invia subito.
- **Promemoria:** ripete un messaggio finché il problema esiste, ad es. ogni 3 giorni e al massimo 5 volte. I problemi confermati e i dispositivi in pausa non vengono ripetuti.
- **Ore di quiete:** Push e cronologia aspettano fino alla fine, ad es. dalle 22:00 alle 7:00. Poi arriva un messaggio per caso con tutti i dispositivi. Se nel frattempo un problema è scomparso, non arriva nulla. I messaggi come «Problema risolto» vengono omessi in questo periodo. Gli altri tuoi Flow partono comunque subito.

Se la modalità vacanza è attiva, anche questo compare nel riepilogo, con i dispositivi di cui non viene controllato il silenzio.

[↑ Indice](#indice)

## 6. Panoramica e dispositivi

<p>
<img src="bilder/it/uebersicht.png" alt="Scheda Panoramica: problemi aperti, statistiche e batterie" width="320">
<img src="bilder/it/geraete.png" alt="Scheda Dispositivi: dispositivi monitorati per stanza" width="320">
</p>

La **panoramica** mostra in alto che cosa richiede attenzione. Sotto ci sono statistiche e batterie: problemi, durata media fino alla soluzione, «Più problematici» e le batterie necessarie nei prossimi 30 giorni. **Controlla ora** avvia subito un controllo.

Nella scheda **Dispositivi** cerchi, filtri, ordini e raggruppi i dispositivi monitorati, ad es. per stanza o livello della batteria. Le indicazioni a destra significano: **Silenzioso** (non si fa sentire), **Offline** (non raggiungibile), **Esaurita?** (batteria probabilmente esaurita), una percentuale (livello della batteria).

### Pagina di un dispositivo

<img src="bilder/it/geraet.png" alt="Pagina di un dispositivo con segno di vita, batteria e comandi" width="320">

- **Segno di vita:** quando il dispositivo si è fatto sentire l'ultima volta, quanto del tempo consentito è trascorso, entro quando deve farsi sentire e perché.
- **Batteria:** livello, andamento, tipo e previsione di quanto durerà ancora.
- **Comandi:**
    - **Conferma:** Ne sei al corrente. Il problema non viene più ricordato e non compare nel riepilogo. Nell'app resta visibile finché non è risolto.
    - **Pausa:** per 1 giorno, 1 settimana, 1 mese o 3 mesi, ad es. se il dispositivo è spento di proposito.
    - **Batteria sostituita:** nel caso l'app non abbia notato da sola la sostituzione.
    - **Monitora:** attiva o disattiva il monitoraggio.
- **Valori propri per questo dispositivo:** limite proprio per «non si fa sentire», soglia propria della batteria, comportamento in vacanza e altro. Un campo vuoto usa il valore generale.

[↑ Indice](#indice)

## 7. Batterie

- **Livello:** viene dal dispositivo. Alcuni dispositivi non inviano una percentuale, ma solo un allarme. In quel caso conta l'allarme.
- **Previsione:** All'inizio del monitoraggio l'app legge l'andamento della batteria da Homey Insights (fino a 6 mesi). Se manca, le servono circa due settimane.
- **Sostituzione:** Se il livello sale di colpo, l'app aspetta 3 ore. Solo se resta alto la batteria vale come sostituita. Un breve calo, ad es. per il freddo, non è quindi una sostituzione.
- **Tipo:** Quasi nessun dispositivo indica da solo il tipo di batteria. L'app usa in quest'ordine: il tuo valore sul dispositivo, il tuo valore per il modello, una corrispondenza nell'elenco della community **Battery Notes** (caricato ogni settimana) e l'indicazione dell'app del dispositivo.
- **Impostare il tipo:** **Impostazioni → Tipi di batteria**. Una voce vale per tutti i dispositivi uguali. Il tipo compare poi nei messaggi e nella lista della spesa.
- **App che raccolgono molti dispositivi diversi** (ad es. Zigbee2MQTT): L'app li distingue per modello. Se l'app del dispositivo non indica un modello, una voce vale per tutti i dispositivi dello stesso genere, ad es. per tutti i suoi contatti finestra. Nella pagina di un dispositivo **Per tutti i dispositivi uguali** è allora inizialmente disattivato.
- **Batterie domestiche, auto, robot aspirapolvere e dispositivi simili** vengono caricati di continuo. Per loro l'app non segnala né «Batteria scarica» né «Batteria sostituita». Se vuoi comunque essere avvisato, inserisci nella pagina del dispositivo, in **Valori propri**, un valore per «Batteria scarica sotto».

[↑ Indice](#indice)

## 8. Modalità vacanza

Durante le vacanze pulsanti, contatti finestra e porta o sensori di movimento restano spesso silenziosi per settimane, perché nessuno li usa. La modalità vacanza evita messaggi falsi su di loro. È disponibile dalla versione 0.6.0.

<img src="bilder/it/urlaub.png" alt="Modalità vacanza nelle impostazioni con interruttore e dispositivo che la comanda" width="360">

- **Dispositivi che si fanno sentire solo quando usati** (ad es. pulsanti, contatti finestra e porta, semplici sensori di movimento, luci): «Non si fa sentire» è sospeso.
- **Dispositivi che si fanno sentire regolarmente** (ad es. termostati, sensori di temperatura) e rilevatori di fumo, acqua e gas: restano completamente monitorati.
- **«Batteria scarica» e «Non raggiungibile»**: restano attivi per tutti i dispositivi.
- **«Batteria probabilmente esaurita»**: per i dispositivi esclusi arriva solo se non sono raggiungibili.

### Attivare e disattivare

Ci sono tre vie. Vale l'ultimo comando dato.

- **A mano:** **Impostazioni → Modalità vacanza**.
- **Con un Flow:** scheda Allora *Modalità vacanza: attiva* o *disattiva*.
- **Con un dispositivo, senza Flow:** In **Dispositivo che comanda la modalità vacanza** scegli ad esempio il tuo interruttore virtuale delle vacanze. Se lo accendi, la modalità vacanza inizia, se lo spegni, finisce. L'app legge soltanto l'interruttore e non lo cambia mai.

Quando viene attivata o disattivata, l'app scrive una voce nella cronologia, anche durante le ore di quiete. Da quando è attiva la modalità e quali dispositivi sono esclusi lo mostrano la panoramica, il riepilogo e il widget **Stato di Segno di vita**.

### Dopo le vacanze

- Per i dispositivi esclusi il tempo ricomincia da capo. Quindi non sono considerati subito silenziosi.
- Dal periodo di vacanza l'app non impara nulla su di loro. Quello che ha imparato prima resta.
- Se un dispositivo era già segnalato come silenzioso prima delle vacanze, il problema resta finché non si fa sentire di nuovo.

### Impostare per dispositivo

Nella pagina di un dispositivo, in **Valori propri**, c'è **Continua il monitoraggio in vacanza**: *automatico*, *sì* o *no*. Tra parentesi vedi che cosa risulta in automatico per questo dispositivo. Scegli *sì*, ad esempio, per un sensore di movimento davanti al quale passa qualcuno anche durante le vacanze. La scelta vale anche per «Riconosci le vacanze».

> ℹ️ **Differenza da «Riconosci le vacanze»:** Quello funziona da solo tramite la presenza in Homey e interviene solo dopo 24 ore. La modalità vacanza la attivi tu e vale subito. Le due cose funzionano insieme.

[↑ Indice](#indice)

## 9. Registro

<img src="bilder/it/verlauf.png" alt="Scheda Registro: elenco dei messaggi con ora e lettere" width="320">

Il **registro** è un elenco di messaggi come in un impianto industriale. Ogni voce ha una lettera:

| Segno | Significato |
|---|---|
| **A** | arriva: è stato rilevato un problema. «attivo» significa che esiste ancora. |
| **F** | finisce: il problema è scomparso, con la durata. |
| **C** | confermato |
| **M** | messaggio inviato, trattenuto (ore di quiete) o non riuscito |
| **O** | operazione: messo in pausa, ripreso, «Batteria sostituita» o modalità vacanza attivata e disattivata |
| **I** | info: breve interruzione o lunga assenza, non segnalata. Le interruzioni di molti dispositivi, ad es. dopo un riavvio, sono in una sola voce. |

Le voci vengono conservate per 30 giorni, al massimo 500.

[↑ Indice](#indice)

## 10. Schede Flow

**Quando …**

- Problema rilevato: [Causa] per [Dispositivo]
- Problema risolto: [Causa] per [Dispositivo]
- Batteria sostituita per [Dispositivo]
- La batteria di [Dispositivo] si esaurisce entro [Numero] giorni
- Il riepilogo è pronto
- Un messaggio push è pronto

**E …**

- [Dispositivo] ha un problema: [Causa]
- Almeno [Numero] dispositivi hanno un problema: [Causa]
- Il monitoraggio di [Dispositivo] è in pausa
- La modalità vacanza è attiva

**Allora …**

- Conferma il problema di [Dispositivo]
- Registra la sostituzione della batteria per [Dispositivo]
- Crea ora il riepilogo
- Metti in pausa [Dispositivo] per [Numero] giorni
- Riprendi il monitoraggio di [Dispositivo]
- Controlla ora i dispositivi
- Modalità vacanza: [attiva/disattiva]

Come dispositivo, nelle schede Quando puoi scegliere anche **Qualsiasi dispositivo monitorato**. Le schede forniscono tag come dispositivo, stanza, problema, livello della batteria e tipo di batteria.

«La batteria di [Dispositivo] si esaurisce entro [Numero] giorni» parte una sola volta per batteria, anche se la previsione oscilla.

Se più dispositivi si interrompono insieme, «Problema rilevato» e «Problema risolto» partono per ogni dispositivo. «Un messaggio push è pronto» parte una volta per messaggio. «Batteria sostituita» parte appena la sostituzione è certa, quindi dopo 3 ore o subito dopo la tua registrazione.

> ⚠️ **Importante:** «Problema rilevato», «Problema risolto», «Batteria sostituita» e «Un messaggio push è pronto» partono solo per i casi che in **Messaggi** hanno la spunta su **Flow**. «Il riepilogo è pronto» richiede l'interruttore **Attiva il Flow** nel riepilogo.

**Esempio «Sensore perdite d'acqua»:** Quando *Problema rilevato: qualsiasi problema per Sensore acqua cantina* → Allora altoparlante: *«Il sensore dell'acqua in cantina ha bisogno di aiuto»*.

**Esempio «Spesa»:** Quando *Il riepilogo è pronto* → Allora nota o e-mail con il tag *Lista della spesa*.

**Esempio «Ristrutturazione»:** Quando un interruttore è acceso → Allora *Metti in pausa Sensore movimento corridoio per 14 giorni*.

**Esempio «Avvisare i vicini durante le vacanze»:** Quando *Problema rilevato: qualsiasi problema per Sensore acqua cantina*, E *La modalità vacanza è attiva* → Allora e-mail ai vicini.

[↑ Indice](#indice)

## 11. Widget per la dashboard

Ci sono cinque widget. Non c'è nulla da impostare. Le immagini mostrano dati di esempio.

**Dispositivi con problemi**: tutti i problemi aperti con causa e stanza.

<img src="bilder/it/widget-problems.png" alt="Widget Dispositivi con problemi" width="320">

**Stato di Segno di vita**: numero di problemi, a posto, in pausa, confermati, più la modalità vacanza finché è attiva.

<img src="bilder/it/widget-status.png" alt="Widget Stato di Segno di vita" width="320">

**Batterie presto scariche**: dispositivi in base alla previsione, prima i più urgenti.

<img src="bilder/it/widget-forecast.png" alt="Widget Batterie presto scariche" width="320">

**Ultimo segnale**: da quanto tempo i dispositivi sono silenziosi e quanto del limite è trascorso.

<img src="bilder/it/widget-silence.png" alt="Widget Ultimo segnale" width="320">

**Stanze**: per ogni stanza, se è tutto a posto.

<img src="bilder/it/widget-rooms.png" alt="Widget Stanze" width="320">

[↑ Indice](#indice)

## 12. Tutte le impostazioni

Dopo i due punti c'è il valore di fabbrica.

### Nuovi dispositivi

- **Monitora automaticamente i nuovi dispositivi:** attivo. Dispositivi che aggiungi in seguito a Homey.
- **Solo dispositivi a batteria:** attivo. Vale per i dispositivi inclusi automaticamente.
- **Monitora automaticamente i nuovi dispositivi nelle stanze scelte:** disattivato. Solo le stanze che hai attivato per intero.

### Rilevamento

- **Predefinito: silenzioso dopo:** 24 ore. Vale per i sensori con valori misurati finché non sono appresi.
- **Impara l'intervallo abituale:** attivo. Limite proprio per ogni dispositivo.
- **Batteria scarica sotto:** 20 %. Soglia per l'avviso.
- **Non raggiungibile conta dopo:** 30 minuti. Evita messaggi per brevi interruzioni.

### Vacanze

- **Riconosci le vacanze:** attivo. Vedi [capitolo 4](#4-cosa-viene-segnalato).
- **Modalità vacanza:** disattivata. Vedi [capitolo 8](#8-modalità-vacanza).
- **Dispositivo che comanda la modalità vacanza:** nessuno. Un dispositivo con acceso/spento, ad es. un interruttore virtuale.

### Avanzate

- **Fattore del limite appreso:** 2. Più grande = più tardi, ma meno falsi allarmi.
- **Limite appreso almeno / al massimo:** 1 ora / 7 giorni. Per i sensori. Il massimo vale anche per luci, pulsanti e simili finché non sono appresi.
- **Fase di apprendimento dei sensori:** 7 giorni. I dispositivi che si fanno sentire solo quando usati imparano sempre per 14 giorni.
- **Silenzioso e batteria sotto:** 30 %. Da qui in giù compare «Batteria probabilmente esaurita».
- **L'assenza è lunga da:** 24 ore. Per «Riconosci le vacanze».
- **Attesa dopo l'avvio:** 5 minuti. Nessun messaggio mentre Homey si avvia.
- **Scrivi registro:** disattivato. Solo per la ricerca guasti.

<details>
<summary>Mostra l'immagine della pagina delle impostazioni</summary>

<img src="bilder/it/einstellungen.png" alt="Scheda Impostazioni con scelta dei dispositivi, rilevamento e modalità vacanza" width="320">

</details>

Il pulsante rotondo **«?»** in alto a destra apre l'**Aiuto** con tutte le spiegazioni da espandere.

[↑ Indice](#indice)

## 13. Domande frequenti ed errori

Tocca una domanda per vedere la risposta.

<details>
<summary><b>Non arriva nessun push</b></summary>

In **Messaggi → Push sul telefono** configura una delle due vie e invia un messaggio di prova ([capitolo 5](#5-messaggi)).

</details>

<details>
<summary><b>I messaggi arrivano due volte</b></summary>

Per questo caso sono spuntati sia la cronologia con push sia Flow. Togli una delle due spunte.

</details>

<details>
<summary><b>«Segno di vita» manca nelle impostazioni della cronologia di Homey</b></summary>

Compare solo dopo il primo messaggio. Tocca una volta **Invia messaggio di prova**.

</details>

<details>
<summary><b>Un dispositivo risulta «non si fa sentire», ma funziona</b></summary>

Cambia di rado. Nella pagina del dispositivo, in **Valori propri**, inserisci un tempo più lungo oppure mettilo in pausa.

</details>

<details>
<summary><b>In vacanza pulsanti o contatti finestra risultano silenziosi</b></summary>

Attiva la **modalità vacanza** ([capitolo 8](#8-modalità-vacanza)).

</details>

<details>
<summary><b>Un dispositivo viene segnalato come silenzioso nonostante la modalità vacanza</b></summary>

Di solito si fa sentire regolarmente, perciò resta monitorato. Nella pagina del dispositivo, in **Valori propri**, scegli *no* per **Continua il monitoraggio in vacanza**.

</details>

<details>
<summary><b>Messaggio con «Sto ancora imparando questo dispositivo fino al …, possibile falso allarme»</b></summary>

Il dispositivo è nuovo. Nei prossimi giorni il limite diventa più preciso.

</details>

<details>
<summary><b>Un dispositivo non mostra una percentuale</b></summary>

Invia solo un allarme batteria. In quel caso conta solo quello.

</details>

<details>
<summary><b>Una batteria domestica o un robot aspirapolvere scarico non viene segnalato</b></summary>

È voluto, perché questi dispositivi vengono caricati di continuo. Con un valore proprio sul dispositivo l'app li segnala comunque ([capitolo 7](#7-batterie)).

</details>

<details>
<summary><b>«Batteria sostituita» non arriva subito</b></summary>

L'app aspetta 3 ore per vedere se il nuovo livello resta. Nella pagina del dispositivo puoi anche registrare subito la sostituzione.

</details>

<details>
<summary><b>Nessuna previsione</b></summary>

Non c'è ancora abbastanza storico, oppure il dispositivo indica il livello solo a grandi passi.

</details>

<details>
<summary><b>Nella lista della spesa compare «tipo sconosciuto»</b></summary>

In **Impostazioni → Tipi di batteria** imposta il tipo per il modello.

</details>

<details>
<summary><b>Subito dopo un riavvio non arriva nulla</b></summary>

Nei primi 5 minuti l'app non segnala nuovi problemi.

</details>

<details>
<summary><b>Un Flow con «Problema rilevato» non parte</b></summary>

In **Messaggi** metti la spunta su **Flow** per questo caso e controlla che il dispositivo sia monitorato.

</details>

<details>
<summary><b><i>Segno di vita si sta ancora avviando …</i></b></summary>

Aspetta qualche minuto e riprova.

</details>

**In caso di problemi:** in **Impostazioni → Avanzate** attiva il registro (contiene i nomi dei dispositivi), riproduci il problema e invia un **rapporto diagnostico** dalla pagina dell'app. Domande e commenti sono benvenuti nel forum di Homey: https://community.homey.app/t/164267

[↑ Indice](#indice)

## 14. Novità delle ultime versioni

- **0.6.2:** Corretto un blocco della 0.6.1 circa dieci minuti dopo l'avvio.
- **0.6.1:** L'app usa meno memoria. L'uso e i messaggi restano uguali.
- **0.6.0:** La [modalità vacanza](#8-modalità-vacanza) è nuova. I dispositivi di app come Zigbee2MQTT vengono distinti per modello.
- **0.5.3:** Se più dispositivi si interrompono insieme, arriva un messaggio invece di tanti. Un riavvio di Homey non conta più come segno di vita.
- **0.5.2:** Le interruzioni non vengono più apprese come pausa normale.

[↑ Indice](#indice)

[‹ Tutte le guide](../README.it.md)
