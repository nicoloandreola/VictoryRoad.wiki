Il gioco è stato sviluppato utilizzando e seguendo le metodologie e gli strumenti di programmazione viste a lezione, a partire dallo scheletro architetturale che segue il pattern MVC, passando per il rispetto dei principi SOLID e Clean Code e la persistenza in XML, fino ad arrivare all'interfaccia grafica generata con JavaFX e SceneBuilder.

***


## Pattern MVC
ControllerGioco riceve sia Persistenza sia LogicaMatch nel costruttore però non sa che stiamo usando XML o LogicaStandard. Se in futuro sostituiamo uno dei due, il controller non cambia. È una scelta molto pulita rispetto ai principi SOLID e alla richiesta esplicita della specifica di facilitare future estensioni.

Il fatto che nel nome abbiano comunque Controller non è un problema, perché svolgono effettivamente il ruolo che JavaFX chiama controller. È il package a rendere evidente quale dei due significati stiamo usando e gli import: nella classe ControllerGioco infatti non compare alcun import a javaFX, mentre nelle altre si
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

