La persistenza di VictoryRoad è stata realizzata attraverso il **formato XML** ed è stata progettata con l'idea di essere facilmente modificabile ed estendibile in futuro. In particolare, per la lettura e la scrittura dei documenti XML sono state utilizzate le **API DOM** del framework JAXP, affiancate ad **XPath** per eseguire query sulll'albero. <br>

L'approccio del _modello_ (DOM) è stato preferito a quello _ad eventi_ (SAX) in quanto i file utilizzati dall'applicazione hanno dimensioni ridotte e una struttura gerarchica sulla quale è spesso necessario effettuare accessi non necessariamente sequenziali: SAX risulterebbe più vantaggioso con documenti XML molto grandi, poiché non richiede di mantenere l'intero albero in memoria, ma in questo caso si è scelta la flessibilità e la comodità fornite da DOM.

***

## Organizzazione dei dati
Il sistema distingue due categorie di informazioni: **dati statici** che rappresentano la configurazione iniziale del gioco e **dati dinamici** relativi alla progressione del giocatore, cioè al salvataggio/caricamento di una partita in corso. <br>

Questa distinzione si riflette anche lato codice, sia nell'organizzazione in sotto-pacchetti, sia nel contratto definito dall'interfaccia <Persistenza> che richiede l'implementazione prima di tre metodi riguardanti la configurazione statica iniziale del gioco e poi di altri tre riguardanti invece i dati dinamici di un salvataggio. <br>

### DATI STATICI
I dati statici descrivono gli elementi che compongono il gioco e non vengono modificati durante l'esecuzione. Sono suddivisi in tre file XML situati nella directory `src/main/resources/persistence/`
* `tecniche.xml` contenente le tecniche speciali disponibili
* `personaggi.xml` contenente protagonisti e avversari con le rispettive statistiche e i riferimenti alle tecniche possedute
* `livelli.xml` contenente i livelli, i relativi campi e i riferimenti agli avversari affrontabili

### DATI DINAMICI
A differenza della configurazione iniziale, la progressione dell'utente viene creata o modificata durante l'esecuzione e per questo il file `salvataggio.xml` non è salvato dentro `src/main/resources`: la cartella **resources** contiene infatti risorse distribuite insieme all'applicazione e non è il posto dove salvare i dati che cambiano durante l’esecuzione poiché diventano read only a runtime, cioè non modificabili. <br>

Per questo motivo, il file non viene collocato nelle resources, ma nella directory VictoryRoad creata all'interno della home dell'utente e il percorso viene costruito relativamente alla home dell’utente tramite la proprietà di sistema `user.home`, evitando path assoluti dipendenti dalla macchina su cui l’applicazione è sviluppata. <br>

Nel file di salvataggio vengono memorizzate esclusivamente le informazioni necessarie a ricostruire lo stato permanente della partita, in accordo con `SalvataggioDati`:

* identificativo del protagonista scelto
* statistiche permanenti raggiunte
* identificativi delle tecniche imparate
* identificativi degli avversari sconfitti

> [!NOTE] 
> 1. Il salvataggio non può essere effetuato durante lo svolgimento di un match, ma solo tra uno e l'altro. Non è quindi necessario rendere persistenti informazioni temporanee quali stamina, resistenza, punteggio o altro <br>
> 1. I dati statici già presenti nei file di configurazione non vengono duplicati: protagonista, tecniche e avversari vengono quindi identificati attraverso i rispettivi ID
 
***

## Architettura package `persistence`
Il codice che si occupa di garantire la persistenza è situato all'interno del package `persistence` ed è facilmente estendibile in quanto sviluppato cercando di rispettare i **principi SOLID SRP, DIP e OCP**: la classe principale `PersistenzaXML` infatti implementa l'interfaccia `Persistenza`, la quale astrae il meccanismo concreto di memorizzazione definendo il contratto generale per la lettura e la scrittura dei dati. <br>

In questo modo il resto dell'applicazione conosce l'interfaccia `Persistenza` e non `PersistenzaXML` che rappresenta l'implementazione concreta basata su XML e DOM; quindi in futuro sarebbe possibile cambiare il meccanismo di memorizzazione introducendo una nuova implementazione dell'interfaccia (ad esempio `PersistenzaJSON` o `PersistenzaSQL`) e riducendo al minimo le modifiche necessarie al resto dell'applicazione. <br>

Inoltre, `PersistenzaXML` non conosce i dettagli per salvare o ricostruire ogni oggetto del model, bensì si limita ad "orchestrare" queste operazioni che sono delegate alle rispettive classi di deserializzazione e serializzazione, organizzate in **sotto-pacchetti**:

|`configurazione` | `salvataggio` | `utils` |
| --------------- | ------------- | ------- |
| Ricostruisce tecniche, personaggi e livelli dai file statici | Serializza e deserializza il salvataggio di una partita | Fornisce operazioni comuni basate su DOM e XPath |

> [!NOTE]
> La classe `DOMUtils`, l'unica presente nel package `persistence.utils`, deriva dal materiale fornito durante il corso ed è stata soltanto leggermente estesa con l'aggiunta di qualche metodo. Per i vari `deserializzatori` invece si è preso spunto soprattuto da alcune classi viste a tutorato.

***
