Il gioco è stato sviluppato utilizzando e seguendo le metodologie e gli strumenti di programmazione viste a lezione, a partire dallo scheletro architetturale che segue il pattern MVC, passando per il rispetto dei principi SOLID e Clean Code e la persistenza in XML, fino ad arrivare all'interfaccia grafica generata con JavaFX e SceneBuilder.

Sono state sempre privilegiate soluzioni semplici ed estendibili rispetto alla complessità tipica di un videogiococommerciale.

***


## Pattern MVC
L'applicazione è stata progettata seguendo il pattern architetturale Model-View-Controller (MVC), con l'obiettivo di mantenere separate la logica di dominio, la gestione del flusso applicativo e l'interfaccia grafica. La suddivisione è resa esplicita anche dall'organizzazione in package del codice.

### MODEL
Il package `model` contiene le entità e la logica di dominio del gioco. Non dipende da JavaFX e non si occupa né della visualizzazione dei dati né della loro persistenza. In altre parole non dipende né dalla view né dal controller: tuttavia mette a disposizione, per la prima metodi che espongano i dati in sola lettura, per il secondo metodi che permettano di modificare i dati in risposta a delle richieste dell'utente.

È suddiviso nei seguenti sottopackage:
* `azioni`: contiene le astrazioni e le implementazioni delle azioni utilizzabili durante i match, distinguendole tra offensive e difensive.
* `livello`: contiene gli elementi relativi alla struttura e alla progressione dei livelli, come i campi di gioco e lo stato degli avversari.
* `match`: contiene lo stato e la logica necessaria allo svolgimento dei match e alla risoluzione dei singoli turni.
* `personaggio`: contiene la gerarchia dei personaggi del gioco e le risorse utilizzate durante gli incontri.
* `statistiche`: gestisce le statistiche dei personaggi e i relativi modificatori temporanei o permanenti.
* `tecniche`: contiene la gerarchia delle tecniche speciali e la loro classificazione in offensive, difensive e di supporto.

### CONTROLLER
Il package `controller` costituisce il livello di coordinamento dell'applicazione. Riceve le richieste provenienti dalla View e coordina gli oggetti del Model necessari a realizzare le diverse operazioni di gioco.

I principali controller dell'applicazione sono 2 (`ControllerGioco` e `ControllerPartita`) e sono entrambi completamente indipendenti sia da JavaFX che dalle implementazioni concrete usate nel model. Quest'ultima cosa si nota già solo guardando gli attributi di queste 2 classi: `persistenza`, `logicaMatch` e `strategiaAvversario` sono tutti di tipo **Interface** e quindi il costruttore che li inizializza non sa se stiamo usando XML o LogicaStandard o StrategiaCasuale. Questa dipendenza dalle astrazioni si sposa bene sia con i principi SOLID che con la richiesta esplicita della specifica di facilitare future estensioni.

Si sono utilizzati 2 controller per separare la gestione di una partita già avviata dalla gestione generale dell'applicazione e mantiene più chiare le diverse responsabilità, evitando di concentrate tutto in un'unica classe enorme: `ControllerGioco` coordina quindi inizializzazione, caricamento e salvataggio, mentre la gestione della progressione, dei livelli e dei match viene mantenuta da `ControllerPartita`.

Nel package sono infine presenti `StrategiaAvversario` e `StrategiaCasuale`: la prima definisce l'astrazione utilizzata per determinare le azioni automatiche degli avversari durante un match, mentre la seconda rappresenta l'implementazione concreta attualmente utilizzata dal gioco.

### VIEW
Il package view contiene tutto il necessario per la realizzazione dell'interfaccia grafica mediante JavaFX e FXML: si occupa in primis della navigazione tra le schermate e del caricamento delle risorse grafiche, poi ogni Controller è associato ad una particolare schermata dell'applicazione.

I controller presenti in questo package rappresentano i controller associati ai file FXML delle singole schermate JavaFX. Sebbene siano indicati con lo stesso termine, non sono da confondere con i controller applicativi che coordinano l'intero flusso dell'applicazione: i loro compiti sono ricevere gli eventi dell'utente, aggiornare gli elementi grafici e poi delegare le operazioni applicative proprio ai controller del package controller.
La separazione tra i package e i vari import delle classi rendono esplicita questa distinzione: in `ControllerGioco` e `ControllerPartita` infatti non compare alcun import a javaFX, mentre in quelli presenti in questo package ovviamente sì.

> [!TIP]
> Per maggiori dettagli sulla realizzazione e sul funzionamento dell'interfaccia grafica, fare riferimento all'apposita pagina di questa wiki

### MAIN CLASS
Infine, la classe principale VictoryRoadApp, collocata nella root directory, svolge il ruolo di punto di composizione dell'applicazione: crea le implementazioni concrete necessarie all'esecuzione dell'applicazione, le collega ai controller e avvia JavaFX.

***

## Documentazione
Ogni classe e interfaccia è stata documentata mediante Javadoc, standard ufficiale per documentare il codice di applicazioni e librerie Java, contenenti il tag ``@author`` che ne dimostra l'originalità. All'interno delle classi/interfacce, anche tutti i metodi pubblici hanno il rispettivo commento in formato Javadoc, mentre per quelli privati si è scelto di usare commenti normali visto che rappresentano dettagli implementativi nascosti all'esterno della classe: lo scopo del Javadoc è infatti creare documentazione pubblica (API) per chi usa la classe, non per chi ne legge il codice sorgente, per questo si è scelto di utilizzarli solo per metodi pubblici o protected, ma non privati.

In realtà spesso i metodi privati non sono accompagnati nemmeno da commenti standard visto che il loro nome è già **AUTOESPLICATIVO**: in accordo con i principi del _Clean Code_, aggiungere un commento in questi casi è praticamente inutile, quindi sono stati usati soprattutto dove era necessario spiegare una regola di dominio o una scelta non immediatamente deducibile dal codice

> [!NOTE]
> Questa Wiki non contiene una pagina dedicata alle responsabilità delle singole classi perchè basta rifarsi alla documentazione dal codice sorgente o dal seguente link


***

## Git & GitHub

***

## Librerie utilizzate

***

