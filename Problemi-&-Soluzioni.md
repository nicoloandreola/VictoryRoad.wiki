## Design e Progettazione
Uno dei primi problemi riscontrati è stato quello di capire come unire il calcio alle meccaniche di un GDR: per renderlo il più possibile tale ho subito abbandonato l'idea di gestire un'intera squadra e organizzare tutto il gioco in vere partite da calcio 11v11, preferendo la strada di match 1v1 con il proprio protagonista. 

Inoltre, inizialmente, dopo ogni vittoria il protagonista acquisiva automaticamente **TUTTE** le tecniche speciali dell'avversario sconfitto: in questo modo però dopo pochi livelli il protagonista diventava troppo forte e pieno di abilità. Potendone apprendere solo **UNA** invece, questo non accade più e soprattutto il gioco risulta essere più “di ruolo”, in quanto il personaggio si specializza e impone una decisione significativa. 

Sempre con lo stesso scopo ho scelto che per passare al livello successivo, al giocatore basta sconfiggere **UN SOLO** avversario e non tutti in modo che i due avversari rappresentano una sorta di "percorsi alternativi" tra cui il protagonista deve scegliere, sapendo che ognuno offre ricompense (tecniche) diverse. L'altro avversario resta comunque affrontabile, diventando una sfida opzionale per ottenere un’altra ricompensa e per completare il livello al 100%

***

## Architettura ed Estendibilità
### Gerarchia Azioni
In seguito, mentre sviluppavo il MODEL, inizialmente avevo rappresentato le possibili azioni di un match tramite delle **ENUMERAZIONI**, in quanto risultava ovviamente la soluzione più semplice; tuttavia mi sono subito reso conto che risultava limitante dal punto di vista dell’**ESTENDIBILITÀ** del codice rispetto ad una gerarchia di classi.

Infatti, per aggiungere una nuova azione non sarebbe bastato aggiunge un valore all’enum, ma bisognava andare dentro LogicaStandard e modificare i vari controlli e i vari switch: quindi in poche parole l'aggiunta di una nuova azione comportava la modifica di codice esistente, andando contro l'**Open/Closed Principle**

Per questo motivo ho sostituito le enumerazioni relative alle azioni con una gerarchia basata su interfacce e implementazioni concrete, cosicché l'aggiunta futura di una nuova azione con un comportamento differente può essere realizzata semplicemente attraverso una nuova implementazione, senza dover modificare continuamente il codice già esistente. <br>

In questo modo non solo viene rispettato l'**Open/Closed Principle** ma anche l'**Interface Segregation Principle**, visto che ogni interfaccia presente nella gerarchia si focalizza su una singola operazione. <br>

Questa soluzione ha inoltre permesso di "modellare" come azioni anche le tecniche speciali, che partecipano direttamente alla stessa gerarchia: ad esempio `TecnicaOffensiva` implementa `AzioneAttaccante`, mentre `TecnicaDifensiva` implementa altre due interfacce che estendono `AzioneDifensore`. Per rendere più chiara la struttura, di seguito è riportato il diagramma UML della gerarchia generato tramite IntelliJ
<p align="center">
  <img width="900" height="500" alt="immagine" src="https://github.com/user-attachments/assets/fb242d4b-6f2a-4067-87c6-9e865be70ae2"/>
</p>

### Suddivisione Responsabilità Persistenza
Un problema abbastanza simile è stato riscontrato anche nello sviluppo della PERSISTENZA: inizialmente la gestione dei dati era concentrata interamente in un'unica classe (`PersistenzaXML`), la quale oltre a leggere i documenti XML conosceva anche i dettagli necessari alla costruzione di tecniche, personaggi e livelli. Con l’aggiunta progressiva delle diverse operazioni, la classe ha quindi iniziato ad accumulare numerosi metodi e responsabilità differenti, diventando poco coerente con il `Single Responsibility Principle`. <br>

Per questo la logica di conversione tra elementi XML e oggetti Java è stata separata dalle operazioni di accesso ai file in **deserializzatori specializzati**, lasciando a `PersistenzaXML` esclusivamente il coordinamento delle operazioni. <br>

Inoltre questa divisione si è rivelata migliore anche dal punto di vista dell'estendibilità in accordo con il  come giustificato in [Persistenza dei Dati](https://github.com/nicoloandreola/VictoryRoad/wiki/Persistenza-dei-Dati)
***

## Ottimizzazione ed Efficienza
Durante l’implementazione dei metodi di caricamento della configurazione è emersa una dipendenza tra i diversi file XML, come è mostrato dalle catene sottostanti: sia il flusso di caricamento di personaggi.xml che quello di livelli.xml, finisce per richiamare il metodo `caricaTecniche()` che rilegge `tecniche.xml`. Per costruire un personaggio infatti (protagonista o avversario che sia), non è sufficiente leggere `personaggi.xml`, poiché le tecniche possedute sono rappresentate tramite riferimenti (`tecnicaRef`) e devono quindi essere risolte confrontandole con le tecniche precedentemente deserializzate da `tecniche.xml`. <br>

```
caricaProtagonisti()          caricaLivelli()
        │                           │
        ▼                           ▼
  personaggi.xml               livelli.xml
        │                           │
        ▼                           ▼
 caricaTecniche()            caricaAvversari()
        │                           │
        ▼                           ▼
   tecniche.xml               personaggi.xml
                                    │
                                    ▼
                             caricaTecniche()
                                    │
                                    ▼
                               tecniche.xml
```

Per evitare di effettuare più volte il parsing e la deserializzazione di `tecniche.xml`, ho deciso di aggiungere una variabile d'istanza in `PersistenzaXML` che funge sostanzialmente da **CACHE**: salva il risultato del primo caricamento in modo che le chiamate successive a `caricaTecniche()` possano riutilizzare direttamente l’insieme già costruito, evitando un nuovo parsing dello stesso documento. <br>

Vista la dimensione del file, ripeterne il caricamento non avrebbe comunque rappresentato un problema significativo in termini di prestazioni; tuttavia la cache mi è sembrata una semplice ottimizzazione che evitava operazioni ridondanti e rimaneva utile anche nel caso in cui in futuro aumentasse il numero di tecniche disponibili e il file diventasse più grande <br>

Guardando le catene potrebbe sorgere spontaneo chiedersi perchè la stessa soluzione non è stata adottata per il file `personaggi.xml`, visto che anche quello non è letto un'unica volta. In questo caso, però, le due letture hanno finalità differenti: la prima seleziona e deserializza i protagonisti, mentre la seconda recupera gli avversari necessari alla costruzione dei livelli: non esiste quindi un unico risultato già costruito e immediatamente riutilizzabile come accade invece con l’insieme di tecniche speciali. <br> 

Sarebbe comunque possibile introdurre un'ulteriore cache per personaggi.xml, gestendo separatamente i diversi oggetti ricostruiti dal file, ma considerando le ridotte dimensioni del file e il numero limitato di letture ho preferito evitare di aggiungere complessità non necessaria.