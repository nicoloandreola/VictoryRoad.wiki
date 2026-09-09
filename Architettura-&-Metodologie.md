Il gioco è stato sviluppato utilizzando e seguendo le metodologie e gli strumenti di programmazione viste a lezione, a partire dallo scheletro architetturale che segue il pattern MVC, passando per il rispetto dei principi SOLID e Clean Code e la persistenza in XML, fino ad arrivare all'interfaccia grafica generata con JavaFX e SceneBuilder.

***


## Pattern MVC
ControllerGioco riceve sia Persistenza sia LogicaMatch nel costruttore però non sa che stiamo usando XML o LogicaStandard. Se in futuro sostituiamo uno dei due, il controller non cambia. È una scelta molto pulita rispetto ai principi SOLID e alla richiesta esplicita della specifica di facilitare future estensioni.

Il fatto che nel nome abbiano comunque Controller non è un problema, perché svolgono effettivamente il ruolo che JavaFX chiama controller. È il package a rendere evidente quale dei due significati stiamo usando e gli import: nella classe ControllerGioco infatti non compare alcun import a javaFX, mentre nelle altre si

StrategiaCasuale volutamente stupida. Per esempio, può scegliere una tecnica di supporto anche quando l'avversario ha molta stamina. È una strategia casuale, non una IA ottimale. Inserire adesso percentuali, priorità, valutazione della resistenza, confronto delle statistiche, ecc. andrebbe contro l'obiettivo del progetto di non costruire un videogioco commerciale e aggiungerebbe complessità che la specifica non richiede
comportamento più "stupido": l'avversario ha 100 stamina e può comunque scegliere casualmente una TecnicaSupporto, perciò ho deciso che le tecniche di supporto entrano tra le possibili scelte solo quando la stamina dell'avversario è inferiore o uguale a metà del massimo, nient'altro:
scegliere la tecnica offensiva più potente quando l'avversario ha poca resistenza;
confrontare attacco e difesa dei personaggi;
percentuali diverse tra tiro e dribbling;
conservare stamina in base al costo delle tecniche;
scegliere una difesa in funzione della potenza dell'attacco.
Sono tutte idee valide per una futura StrategiaIntelligente, ma per StrategiaCasuale sarebbe già più del necessario.
la strategia rimane prevalentemente casuale, ma applica un semplice criterio di opportunità per evitare l'utilizzo delle tecniche di recupero quando la stamina è ancora elevata.

> [!NOTE]
> Questa Wiki non contiene una pagina dedicata alle responsabilità delle singole classi perchè basta rifarsi alla documentazione dal codice sorgente o dal seguente link

***

## Documentazione
Ogni classe e interfaccia è stata documentata mediante Javadoc, standard ufficiale per documentare il codice di applicazioni e librerie Java, contenenti il tag ``@author`` che ne dimostra l'originalità. All'interno delle classi/interfacce, anche tutti i metodi pubblici hanno il rispettivo commento in formato Javadoc, mentre per quelli privati si è scelto di usare commenti normali visto che rappresentano dettagli implementativi nascosti all'esterno della classe: lo scopo del Javadoc è infatti creare documentazione pubblica (API) per chi usa la classe, non per chi ne legge il codice sorgente, per questo si è scelto di utilizzarli solo per metodi pubblici o protected, ma non privati.

> [!NOTE]
> Spesso i metodi privati non sono nemmeno accompagnati da commenti standard visto che il loro nome è già **AUTOESPLICATIVO**: in accordo con i principi del _Clean Code_, aggiungere un commento in questi casi è praticamente inutile, quindi sono stati usati soprattutto dove era necessario spiegare una regola di dominio o una scelta non immediatamente deducibile dal codice


***

## Git & GitHub

***

## Librerie utilizzate

***

