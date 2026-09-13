# Interfaccia grafica

L'interfaccia grafica di **VictoryRoad** è stata realizzata utilizzando **JavaFX** e mantenendo la View separata dalla logica applicativa secondo il pattern **MVC** adottato nel progetto. Le schermate sono state progettate principalmente tramite **Scene Builder** e descritte attraverso file **FXML**: l'editor grafico ha permesso di costruire graficamente la gerarchia dei componenti JavaFX e di definirne proprietà, dimensioni e disposizione in maniera più facile e più rapida, semplificando la scrittura del codice relativa alla view.  

L'applicazione utilizza un unico `Stage` principale, configurato con dimensioni fisse di **1000 × 800 pixel** e non ridimensionabile. Le diverse schermate vengono caricate sullo stesso Stage durante la navigazione, mantenendo quindi una finestra principale unica per tutta l'esecuzione dell'applicazione.
Le principali schermate dell'applicazione sono le seguenti e ad ognuna di esse è associata una classe controller:

- `menu.fxml`
- `sceltaProtagonista.fxml`
- `mappa.fxml`
- `match.fxml`
- `esitoMatch.fxml`

A queste si aggiunge tutorial.fxml, utilizzato come contenuto di un Dialog accessibile dal menù principale e, per questo motivo, unico file FXML non gestito da un controller dedicato, ma direttamente da ControllerMenu.

---

## Pipeline di sviluppo
Per la realizzazione delle diverse schermate è stata seguito sostanzialmente lo stesso procedimento, basato sull'utilizzo combinato di **Scene Builder**, file **FXML** e controller JavaFX.

In una prima fase veniva realizzata tramite **Scene Builder** la struttura grafica della schermata, inserendo e disponendo i componenti JavaFX necessari, come bottoni, etichette, immagini e contenitori di layout. In questa fase l'attenzione era rivolta principalmente alla struttura e alla disposizione degli elementi e non venivano necessariamente assegnati fin da subito tutti gli `fx:id` o gli handler degli eventi.

Una volta definita la struttura della schermata veniva sviluppata la relativa classe **Controller FXML**, individuando quali elementi dell'interfaccia dovessero essere modificati dinamicamente e quali azioni dell'utente dovessero essere gestite dal codice (cioé ogni elemento/azione da cui può generarsi un evento che si vuole controllare).

Terminata questa fase si tornava quindi su Scene Builder per realizzare il collegamento tra FXML e controller, in particolare:

- tramite `fx:controller` viene indicata la classe controller associata al file FXML;
- tramite `fx:id` vengono identificati solamente i componenti che devono essere recuperati e manipolati dal controller;
- tramite `onAction` vengono collegati gli eventi dell'interfaccia ai relativi metodi del controller.

Nel controller, i campi e i metodi collegati al file FXML vengono annotati con l'apposita annotazione `@FXML`, in modo che FXMLLoader possa correttamente mapparli con gli omonimi elementi del file.

> [!NOTE]
> I file FXML sono stati inseriti nella cartella `src/main/resources` replicando il percorso del package contenente i relativi controller. Questa organizzazione permette a `GestoreSchermate` di recuperarli tramite `getClass().getResource(...)`, utilizzando un percorso relativo al package della classe.

---

## Stile dell'interfaccia (CSS)

Lo stile grafico dell'applicazione è stato separato dalla struttura delle schermate attraverso un unico foglio di stile CSS, anch'esso contenuto nella cartella `src/main/resources` al percorso `css/stile.css`. Il foglio di stile definisce sia proprietà comuni dell'interfaccia sia classi specifiche delle singole schermate.

La palette principale utilizzata è composta prevalentemente da:

- **Vanilla** `#F3E5AB`
- **Burnt Orange** `#CC5500`
- **Mocha** `#6D3B07`

Sono inoltre presenti classi CSS che rappresentano anche stati dinamici dell'interfaccia, in modo tale che quando lo stato rappresentato cambia, il controller FXML aggiunge o rimuove semplicemente la relativa classe CSS dal nodo JavaFX. Questo permette di evitare di definire direttamente nel codice Java colori, bordi e altre proprietà grafiche, mantenendo separati comportamento e presentazione.

---

## Organizzazione del package View

Oltre ai controller associati alle singole schermate, il package `view` contiene alcune classi utilizzate per gestire aspetti comuni dell'interfaccia.

### `GestoreSchermate`
GestoreSchermate centralizza la navigazione tra le diverse schermate dell'applicazione: Mantiene i riferimenti allo Stage principale della GUI e al ControllerGioco condiviso e offre il metodo `mostraSchermata(String nomeFxml)` utilizzato dai vari controller proprio per cambiare schermata.

In questo modo la logica necessaria al cambio di schermata non viene duplicata nei singoli controller: questi ultimi devono solamente richiedere, ad esempio,
``` java
gestoreSchermate.mostraSchermata("mappa");
```
senza conoscere le modalità con cui il file viene caricato o mostrato.

È stata utilizzata intenzionalmente un'istanza di FXMLLoader anziché il solo metodo statico di caricamento, perché dopo load() è necessario recuperare il controller creato dall'FXML tramite getController().

GestoreSchermate centralizza inoltre il caricamento del foglio CSS e la costruzione dell'Alert di conferma comune a varie schermate, così da applicare a questi componenti lo stesso stile utilizzato dal resto dell'applicazione.

### `ControllerSchermata`

`ControllerSchermata` è l'interfaccia comune implementata da tutti i controller FXML presenti nel package.

Definisce il metodo `configura(ControllerGioco controllerGioco, GestoreSchermate gestoreSchermate)` attraverso il quale ogni controller riceve le due dipendenze necessarie per svolgere il proprio compito: `ControllerGioco`, utilizzato per accedere alle operazioni applicative e `GestoreSchermate`, utilizzato per richiedere la navigazione verso un'altra schermata.

In questo modo i controller FXML non devono quindi creare autonomamente queste dipendenze e utilizzano tutti la stessa istanza di ControllerGioco durante l'esecuzione dell'applicazione.

I vari controller delle schermate implementano però anche l'interfaccia JavaFX Initializable, per il loro corretto funzionamento. Per questo, durante il caricamento di una schermata, si verificano due momenti distinti: FXMLLoader.load() costruisce la struttura descritta dall'FXML, inietta i campi annotati con @FXML e successivamente richiama `initialize()`; terminato il caricamento, GestoreSchermate recupera il controller tramite FXMLLoader.getController() e invoca `configura()`. L'ordine di questa sequenza è stato determinante per assegnare le rispettive responsabilità ai due metodi di ogni controller:

1. `initialize()` → inizializzazione della View JavaFX
Viene utilizzato per tutte le operazioni che dipendono solamente dagli elementi già caricati dal file FXML e non richiedono informazioni sullo stato dell'applicazione, come ad esempio la costruzione di array contenenti componenti @FXML o l'impostazione di valori grafici iniziali.

2. `configura()` → configurazione applicativa della schermata e caricamento dei dati
Viene invece utilizzato dopo il caricamento per ricevere ControllerGioco e GestoreSchermate, leggere lo stato corrente dell'applicazione e utilizzare tali dati per aggiornare la schermata.

La separazione evita quindi di mescolare l'inizializzazione puramente grafica della View con il caricamento dei dati applicativi.

> [!NOTE]
> In alcune schermate, come il menu o l'esito del match, initialize() rimane intenzionalmente vuoto perché non sono necessarie operazioni indipendenti dalle dipendenze (ControllerGioco e GestoreSchermate) ricevute successivamente.

### CaricatoreImmagini
CaricatoreImmagini è una classe di utilità dedicata esclusivamente al caricamento delle immagini utilizzate dall'interfaccia. Il comportamento era necessario in più controller FXML ed è stato quindi estratto in una classe specifica per evitare duplicazione e mantenere ben definite le responsabilità delle diverse componenti della View.

La classe non mantiene stato e fornisce un unico metodo statico `Image carica(String percorso)` che recupera la risorsa dal classpath e restituisce l'oggetto Image corrispondente.

Questa responsabilità non è stata assegnata né a GestoreSchermate, che ne ha una già abbastanza chiara, né a ControllerSchermata, che rappresenta solamente il contratto condiviso dai controller FXML: una schermata può infatti implementare ControllerSchermata senza utilizzare alcuna immagine.

***

## Alert di chiusura dell'applicazione
Quando la chiusura dell'applicazione potrebbe provocare la perdita di uno stato non ancora salvato, compare un Alert di conferma gestita durante l'evento di chiusura dello Stage: se il giocatore annulla l'operazione, l'evento di chiusura viene consumato e l'applicazione rimane aperta.

Affinchè compaia solo quando necessario, `ControllerGioco` mantiene nel suo stato l'informazione relativa alla presenza di modifiche non salvate tramite un flag booleano.

La logica distingue quattro situazioni principali:

| Stato dell'applicazione | Comportamento |
| --- | --- |
| Menu senza partita attiva | Chiusura immediata |
| Partita salvata e nessun match in corso | Chiusura immediata |
| Progressi della partita non ancora salvati | Richiesta di conferma |
| Match attualmente presente | Richiesta di conferma |

Inoltre, anche premendo direttamente la X dopo una vittoria viene mostrato l'Alert: questo comportamento evita che il giocatore possa chiudere silenziosamente l'applicazione dopo aver terminato un match ma prima che la vittoria, l'eventuale ricompensa e la progressione vengano definitivamente registrate.