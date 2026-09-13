# Principi SOLID e Clean Code

Durante la progettazione e lo sviluppo di **VictoryRoad** si è cercato di mantenere il codice semplice, comprensibile ed estendibile, applicando i principi **SOLID** e diverse pratiche di **Clean Code** affrontate durante il corso.

---

## Principi SOLID

### Single Responsibility Principle (SRP)

Il **Single Responsibility Principle** stabilisce che una classe dovrebbe avere una responsabilità ben definita e, di conseguenza, un unico motivo principale per essere modificata. Durante lo sviluppo di VictoryRoad questo principio ha portato in diversi casi a separare responsabilità inizialmente concentrate nella stessa componente.

Un esempio significativo riguarda i controller applicativi. `ControllerGioco` gestisce il ciclo di vita generale dell'applicazione: inizializzazione dei dati, creazione e caricamento delle partite, salvataggio e stato rispetto all'ultimo salvataggio. La gestione di una partita già avviata è invece delegata a `ControllerPartita`, che coordina livelli, avversari, match e ricompense.

Allo stesso modo, `Match` è responsabile dello stato di uno scontro, come punteggio, possesso, turni e determinazione del vincitore, mentre le formule utilizzate per risolvere concretamente le azioni sono state separate nell'interfaccia `LogicaMatch` e nella relativa implementazione `LogicaStandard`.

Altri esempi dello stesso principio sono:

- `Persistenza`, dedicata esclusivamente al caricamento e salvataggio dei dati;
- `GestoreStatistiche`, dedicato alla gestione delle statistiche permanenti e temporanee di un personaggio;
- `StrategiaAvversario`, responsabile esclusivamente della scelta automatica delle azioni dell'avversario;
- `GestoreSchermate`, responsabile della navigazione e di alcuni comportamenti comuni della View;
- `CaricatoreImmagini`, estratto per centralizzare il caricamento delle risorse grafiche.

La separazione delle responsabilità evita quindi che classi appartenenti, ad esempio, al Model debbano conoscere JavaFX o la persistenza e riduce il numero di motivi per cui una singola classe deve essere modificata.

---

### Open/Closed Principle (OCP)
L'**Open/Closed Principle** suggerisce di progettare le componenti in modo che siano aperte all'estensione ma, per quanto possibile, chiuse alla modifica.
Nel progetto questo principio è stato applicato soprattutto introducendo astrazioni nei punti in cui possono essere previste implementazioni alternative.

`Persistenza`, ad esempio, definisce solamente le operazioni necessarie per caricare e salvare i dati. L'attuale implementazione utilizza `PersistenzaXML`, ma sarebbe possibile introdurre una nuova implementazione basata su un diverso formato di memorizzazione senza modificare `ControllerGioco`, che dipende solamente dall'interfaccia.

Lo stesso approccio è stato utilizzato per:

- `LogicaMatch`, attualmente implementata da `LogicaStandard`;
- `StrategiaAvversario`, attualmente implementata da `StrategiaCasuale`;
- `ModificatoreStatistiche`, implementata da `BonusStatistiche` e `MalusStatistiche`.

Una nuova strategia per l'avversario, una diversa logica di risoluzione dei match o un nuovo tipo di modificatore possono quindi essere introdotti implementando il relativo contratto, senza riscrivere le classi che li utilizzano.

Anche la gerarchia delle tecniche speciali è stata progettata con questa idea: `TecnicaSpeciale` contiene il comportamento comune, mentre le sottoclassi definiscono il proprio tipo e il proprio effetto specifico. Attualmente sono presenti `TecnicaOffensiva`, `TecnicaDifensiva` e `TecnicaSupporto`.

---

### Liskov Substitution Principle (LSP)
Il **Liskov Substitution Principle** richiede che gli oggetti di una sottoclasse possano essere utilizzati al posto degli oggetti del tipo padre senza alterare il corretto comportamento del programma. Un esempio è rappresentato sicuramente dalla gerarchia dei personaggi.

`Personaggio` contiene tutte le caratteristiche e i comportamenti comuni ai soggetti coinvolti nei match, mentre `Protagonista` e `Avversario` ne rappresentano le specializzazioni.

Le operazioni che non hanno bisogno di conoscere il ruolo specifico del personaggio lavorano quindi direttamente con il tipo `Personaggio`. Le azioni del match, ad esempio, ricevono oggetti di questo tipo per utilizzare statistiche, stamina, resistenza e tecniche, indipendentemente dal fatto che l'oggetto concreto sia un `Protagonista` o un `Avversario`.

Le sottoclassi aggiungono solamente i comportamenti specifici necessari: `Protagonista`, ad esempio, può apprendere nuove tecniche e migliorare permanentemente le proprie statistiche.

Un principio analogo viene seguito dalla gerarchia di `TecnicaSpeciale`: le diverse tecniche condividono il contratto definito dalla classe astratta e possono essere conservate e gestite attraverso il tipo comune `TecnicaSpeciale`, lasciando alle singole sottoclassi la definizione del proprio effetto.

---

### Interface Segregation Principle (ISP)
L'**Interface Segregation Principle** suggerisce di preferire interfacce piccole e specifiche, evitando di obbligare una classe a implementare operazioni che non le appartengono.

Questo principio è particolarmente visibile nella modellazione delle azioni utilizzabili durante un match: invece di definire un'unica grande interfaccia contenente tutte le possibili operazioni, sono stati introdotti contratti distinti:

- `AzioneAttaccante`, per le azioni eseguibili quando un personaggio possiede la palla;
- `AzioneDifensore`, per le azioni utilizzabili in risposta a un attacco;
- `DifesaAttaccoDiretto`, per le difese compatibili con un tiro o una tecnica offensiva;
- `DifesaDribbling`, per le risposte compatibili con un dribbling.

In questo modo ciascuna classe implementa solamente le capacità che possiede realmente.

Ad esempio, `Parata` implementa `DifesaAttaccoDiretto`, mentre `Contrasto` implementa `DifesaDribbling`. Una `TecnicaDifensiva`, potendo essere utilizzata in entrambe le situazioni, implementa invece entrambi i contratti.

Questo permette inoltre di rappresentare la compatibilità tra le azioni direttamente attraverso il sistema dei tipi Java, evitando di concentrare tutte le possibili azioni all'interno di un'unica struttura.

---

### Dependency Inversion Principle (DIP)
Il **Dependency Inversion Principle** stabilisce che le componenti di più alto livello non dovrebbero dipendere direttamente dalle implementazioni concrete, ma da opportune astrazioni.

Un esempio centrale è `ControllerGioco`, che non crea direttamente le componenti necessarie al proprio funzionamento e mantiene riferimenti ai tipi:

- `Persistenza`;
- `LogicaMatch`;
- `StrategiaAvversario`.

Le implementazioni concrete vengono invece scelte nel punto di ingresso dell'applicazione, `VictoryRoadApp`. Lo stesso principio prosegue nelle componenti successive: ControllerPartita riceve LogicaMatch e StrategiaAvversario, mentre Match dipende da LogicaMatch per la risoluzione delle azioni.

## Clean Code

### Nomi significativi

Classi, metodi e variabili sono stati nominati cercando di esprimere direttamente il relativo significato all'interno del dominio dell'applicazione, evitando abbreviazioni e ambiguità.

In questo modo il codice può essere letto seguendo il significato delle operazioni senza richiedere continuamente commenti che ne spieghino il funzionamento.

### Piccole funzioni
I metodi più complessi sono stati progressivamente suddivisi in operazioni più piccole e specifiche: un metodo pubblico descrive generalmente l'operazione principale, mentre parte dei dettagli viene delegata a metodi privati con nomi esplicativi.

Ad esempio, il ripristino di una partita in ControllerGioco viene suddiviso in operazioni dedicate al ripristino delle statistiche, delle tecniche apprese e degli avversari sconfitti.

Analogamente, il metodo start() di VictoryRoadApp mantiene solamente le operazioni principali necessarie all'avvio e delega a metodi specifici la costruzione del controller, la configurazione dello Stage e la gestione della chiusura.

Questa suddivisione rende i metodi più semplici da leggere e permette di comprendere inizialmente il flusso generale senza dover analizzare immediatamente tutti i dettagli implementativi.

### Organizzazione verticale del codice e "Code as prose"
Particolare attenzione è stata dedicata anche all'organizzazione verticale delle classi: secondo questi principi il codice correlato deve stare vicino e seguire un flusso logico lineare, dall'alto verso il basso, e le funzioni che chiamano devono star sopra a quelle chiamate.

Non è stata dunque applicata rigidamente una separazione del tipo "prima tutti i metodi pubblici e poi tutti quelli privati": si è cercato invece di mantenere vicini i metodi logicamente correlati e di organizzare il codice secondo un flusso di lettura dall'alto verso il basso. Quando un metodo delega parte del proprio comportamento a uno o più metodi privati, questi vengono quindi posizionati, quando possibile, nelle sue vicinanze.

### DRY (Don't Repeate YourSelf)
Durante lo sviluppo sono state estratte diverse operazioni comuni per evitare di ripetere la stessa logica in più punti.

Un esempio è CaricatoreImmagini, introdotto dopo aver individuato nei diversi controller FXML lo stesso procedimento necessario per recuperare una risorsa grafica.

Nella View sono stati inoltre utilizzati array di componenti JavaFX equivalenti quando più elementi della stessa schermata dovevano essere gestiti con la stessa logica, evitando metodi quasi identici per ciascun componente.

### Gestione degli errori
Tutte le classi controllano i propri vincoli nel momento in cui ricevono dati non validi, all'inizio dell'operazione, prima di eseguire la logica principale, lanciando eventualmente eccezioni appropriate. Sono stati utilizzate, ad esempio:

NullPointerException per parametri che non possono essere null, anche attraverso @NonNull;
IllegalArgumentException quando un valore non rispetta i vincoli previsti;
IllegalStateException quando un'operazione non può essere eseguita nello stato corrente dell'applicazione.

Questo approccio permette di individuare immediatamente utilizzi non validi delle classi, evitando di lasciare l'applicazione in uno stato incoerente.

### Commenti utili

Il codice è stato documentato principalmente tramite Javadoc, utilizzata per descrivere le responsabilità delle classi e il contratto dei metodi pubblici.

All'interno dei metodi si è cercato invece di limitare i commenti ai casi in cui fosse necessario spiegare una scelta o un comportamento non immediatamente evidente, preferendo negli altri casi utilizzare nomi di metodi e variabili sufficientemente esplicativi.

I commenti non sono quindi utilizzati per ripetere ciò che il codice esprime già chiaramente, ma soprattutto per fornire informazioni aggiuntive sul motivo di determinate scelte implementative.

### KISS (Keep It Simple, Stupid)
Durante lo sviluppo sono state privilegiate soluzioni proporzionate agli obiettivi del progetto.

Quando erano disponibili più alternative, si è cercato di scegliere quella che garantisse una buona separazione delle responsabilità e una sufficiente possibilità di estensione senza introdurre strutture eccessivamente complesse rispetto alle funzionalità effettivamente richieste.

L'obiettivo non è stato quindi applicare pattern o astrazioni in ogni punto del programma anche quando erano forzati, ma introdurli solamente quando contribuivano concretamente a rendere il codice più chiaro, meno accoppiato o più facilmente estendibile.
