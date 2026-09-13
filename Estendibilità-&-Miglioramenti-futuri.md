# Estendibilità e sviluppi futuri
Uno degli obiettivi seguiti durante la progettazione di **VictoryRoad** è stato evitare che l'implementazione delle funzionalità attualmente disponibili rendesse eccessivamente complessa l'aggiunta di nuove funzionalità in futuro. 

Non si è cercato di predisporre anticipatamente ogni possibile evoluzione del gioco, ma di individuare alcuni punti dell'architettura nei quali introdurre opportune **astrazioni**, mantenere separate le responsabilità e rendere sostituibili determinate componenti. Diciamo che rispettando i prinici SOLID, questo è venuto abbastanza in automatico.

Di seguito sono descritti i principali meccanismi già presenti nell'architettura che potrebbero essere sfruttati per future estensioni.

---

## Interfacce grafiche alternative

La separazione dell'applicazione secondo il pattern **MVC** costituisce uno dei principali meccanismi di estendibilità del progetto.

Il Model contiene la logica di dominio e i controller applicativi, come `ControllerGioco` e `ControllerPartita`, sono stati sviluppati senza dipendenze da JavaFX. La View desktop attualmente realizzata comunica quindi con queste componenti, ma la logica dell'applicazione non dipende dalla particolare tecnologia utilizzata per rappresentarla.

Questa separazione rende possibile, in prospettiva, realizzare una differente interfaccia mantenendo gran parte del Model e della logica applicativa esistenti.

Ad esempio, potrebbero essere introdotte:

- una nuova interfaccia desktop;
- un'interfaccia destinata a dispositivi mobili;
- un'interfaccia web.

Naturalmente una versione mobile o web richiederebbe tecnologie differenti da JavaFX e quindi una nuova implementazione della View, ma la separazione architetturale evita che questa modifica comporti necessariamente una riscrittura anche delle regole del gioco.

---

## Sistemi di persistenza alternativi
La gestione della persistenza è stata progettata facendo dipendere il resto dell'applicazione dall'interfaccia `Persistenza` e non direttamente dall'attuale implementazione `PersistenzaXML`.

L'interfaccia definisce le operazioni necessarie all'applicazione:

- caricamento delle tecniche;
- caricamento dei protagonisti;
- caricamento dei livelli;
- caricamento di una partita;
- salvataggio di una partita;
- verifica della presenza di un salvataggio.

Il modo concreto in cui queste informazioni vengono memorizzate rimane invece responsabilità dell'implementazione.

Attualmente viene utilizzata `PersistenzaXML` basata su documenti XML, DOM e XPath. In futuro potrebbe quindi essere introdotta, ad esempio `PersistenzaJSON` oppure: `PersistenzaSQL` implementando lo stesso contratto.

`ControllerGioco` continuerebbe a lavorare con un oggetto di tipo `Persistenza` senza dover conoscere il formato effettivamente utilizzato.

L'implementazione concreta viene scelta nel punto di ingresso dell'applicazione, `VictoryRoadApp`, che si occupa della costruzione e del collegamento delle dipendenze.

Questo meccanismo permette quindi di sostituire il sistema di memorizzazione limitando le modifiche necessarie al resto dell'applicazione.

> [!NOTE]
> La suddivisione interna del package `persistence` e il processo che ha portato alla separazione delle sue responsabilità sono descritti più dettagliatamente nelle pagine [Persistenza dei Dati](https://github.com/nicoloandreola/VictoryRoad/wiki/Persistenza-dei-Dati) e [Problemi & Soluzioni](https://github.com/nicoloandreola/VictoryRoad/wiki/Problemi-&-Soluzioni).

---

## Logiche di match e strategie dell'avversario alternative

Anche alcune componenti legate allo svolgimento dei match sono state isolate attraverso apposite interfacce.

### `LogicaMatch`

`LogicaMatch` rappresenta il contratto utilizzato per risolvere i confronti tra le azioni eseguite durante un turno.

L'implementazione attualmente utilizzata è `LogicaStandard`; la classe `Match` non dipende però direttamente da questa implementazione, ma solamente dall'interfaccia `LogicaMatch`.

Sarebbe quindi possibile introdurre in futuro una logica alternativa con formule differenti, per esempio per modificare il bilanciamento o introdurre una diversa modalità di gioco, senza cambiare la classe che mantiene lo stato del match.

### `StrategiaAvversario`

Un meccanismo analogo è stato utilizzato per la scelta automatica delle azioni degli avversari.

Il controller dipende dall'interfaccia `StrategiaAvversario` mentre attualmente viene utilizzata l'implementazione `StrategiaCasuale`

In futuro potrebbero quindi essere realizzate strategie differenti molto facilmente: una nuova strategia dovrebbe solamente rispettare il contratto previsto da `StrategiaAvversario`, lasciando invariata la gestione generale della partita.

Anche perché StrategiaCasuale é volutamente parecchio "stupida": è una strategia completamente random come suggerisce il nome, non una IA ottimale. Si è valutato però che inserire qui percentuali, priorità, valutazione della resistenza, confronto delle statistiche, ecc. andrebbe contro l'obiettivo del progetto di non costruire un videogioco commerciale e aggiungerebbe complessità che la specifica non richiede. 

Scegliere la tecnica offensiva più potente quando l'avversario ha poca resistenza, percentuali diverse tra tiro e dribbling, scegliere una difesa in funzione della potenza dell'attacco sono tutte idee valide per una futura StrategiaIntelligente, ma per StrategiaCasuale sarebbe già più del necessario:
quest'ultima si limita ad applicare un semplice criterio di opportunità per evitare l'utilizzo delle tecniche di recupero quando la stamina è ancora elevata.

---

## Estensione dei contenuti tramite configurazione XML

Non tutte le estensioni del gioco richiedono necessariamente l'introduzione di nuovo codice Java.

I principali dati statici che contengono tecniche, personaggi e livelli disponibili nel gioco sono infatti esterni al codice sorgente e memorizzati nella cartella `src/main/resources/persistence/`: di conseguenza è possibile ampliare i contenuti appartenenti alle tipologie già supportate modificando principalmente i file di configurazione.

Ad esempio, una futura versione potrebbe contenere:

- ulteriori avversari;
- nuovi protagonisti;
- nuove tecniche delle tipologie già previste;
- nuovi campi;
- ulteriori livelli.

I riferimenti tra gli oggetti vengono inoltre mantenuti tramite identificativi, ad esempio `tecnicaRef` e riferimenti agli avversari, evitando di duplicare all'interno dei diversi documenti tutte le informazioni relative allo stesso elemento.

Questa scelta mantiene quindi separata la **configurazione del gioco** dalla relativa **logica di funzionamento**.

> [!NOTE]
> Questa estendibilità riguarda soprattutto l'aggiunta di nuovi contenuti appartenenti alle categorie già supportate. L'introduzione di una tipologia completamente nuova, con un comportamento non previsto dal Model attuale, richiederebbe naturalmente anche l'estensione del relativo codice Java.

---

## Aggiunta di nuove schermate

Anche la struttura della View mette a disposizione un meccanismo comune per integrare nuove schermate JavaFX. Le schermate principali utilizzano infatti esclusivamente:

- un file FXML;
- un relativo controller;
- l'interfaccia comune `ControllerSchermata`;
- `GestoreSchermate` per il caricamento e la navigazione.

Per aggiungere una nuova schermata è quindi possibile creare il relativo file FXML e un controller che implementi `ControllerSchermata`; `GestoreSchermate` può successivamente caricarla con lo stesso meccanismo già utilizzato per quelle esistenti.

Questo permetterebbe, ad esempio, di introdurre in futuro una schermata dedicata alle tecniche apprese o una sezione con le statistiche complessive della partita.