## Design e Progettazione
Uno dei primi problemi riscontrati è stato quello di capire come unire il calcio alle meccaniche di un GDR: per renderlo il più possibile tale ho subito abbandonato l'idea di gestire un'intera squadra e organizzare tutto il gioco in vere partite da calcio 11v11, preferendo la strada di match 1v1 con il proprio protagonista. 

Inoltre, inizialmente, dopo ogni vittoria il protagonista acquisiva automaticamente **TUTTE** le tecniche speciali dell'avversario sconfitto: in questo modo però dopo pochi livelli il protagonista diventava troppo forte e pieno di abilità. Potendone apprendere solo **UNA** invece, questo non accade più e soprattutto il gioco risulta essere più “di ruolo”, in quanto il personaggio si specializza e impone una decisione significativa. 

Sempre con lo stesso scopo ho scelto che per passare al livello successivo, al giocatore basta sconfiggere **UN SOLO** avversario e non tutti in modo che i due avversari rappresentano una sorta di "percorsi alternativi" tra cui il protagonista deve scegliere, sapendo che ognuno offre ricompense (tecniche) diverse. L'altro avversario resta comunque affrontabile, diventando una sfida opzionale per ottenere un’altra ricompensa e per completare il livello al 100%

***

## Architettura ed Estendibilità
In seguito, mentre sviluppavo il MODEL, inizialmente avevo rappresentato le possibili azioni di un match tramite delle **ENUMERAZIONI**, in quanto risultava ovviamente la soluzione più semplice; tuttavia mi sono subito reso conto che risultava limitante dal punto di vista dell’**ESTENDIBILITÀ** del codice rispetto ad una gerarchia di classi.

Infatti, per aggiungere una nuova azione non sarebbe bastato aggiunge un valore all’enum, ma bisognava andare dentro LogicaStandard e modificare i vari controlli e i vari switch: quindi in poche parole l'aggiunta di una nuova azione comportava la modifica di codice esistente, andando contro l'**Open/Closed Principle**

Per questo motivo ho sostituito le enumerazioni relative alle azioni con una gerarchia basata su interfacce e implementazioni concrete, in modo che l'aggiunta futura di una nuova azione con un comportamento differente può essere realizzata semplicemente attraverso una nuova implementazione, senza dover modificare continuamente il codice già esistente.

Questa soluzione ha inoltre permesso di "modellare" come azioni anche le tecniche speciali, che partecipano direttamente alla stessa gerarchia: ad esempio TecnicaOffensiva implementa AzioneAttaccante, mentre TecnicaDifensiva implementa altre due interfacce che estendono AzioneDifensore. Per rendere più chiara la struttura, di seguito è riportato il diagramma UML della gerarchia generato tramite IntelliJ
<p align="center">
  <img width="850" height="450" alt="immagine" src="https://github.com/user-attachments/assets/fb242d4b-6f2a-4067-87c6-9e865be70ae2"/>
</p>


***

## Persistenza dei dati
(la trasformazione tra elementi XML e oggetti Java è stata dunque separata dalle operazioni di accesso ai file)
inizialmente PersistenzaXML stava diventando gigantesca, l'ho suddivisa per rispettare SRP"
PersistenzaXML: implementa Persistenza e coordina le altre classi; non conosce più i dettagli di come si costruiscono TecnicaOffensiva, Protagonista, Campo, ecc.
DeserializzatoreTecnicheXML: conosce esclusivamente la struttura di tecniche.xml e converte i nodi in TecnicaSpeciale.
DeserializzatorePersonaggiXML: conosce personaggi.xml, costruisce Protagonista e Avversario e risolve i tecnicaRef.
DeserializzatoreLivelliXML: conosce livelli.xml, costruisce Livello e Campo e risolve gli avversarioRef.
GestoreSalvataggioXML: in seguito avrà esclusivamente caricaPartita(), salvaPartita() e verificaEsistenzaSalvataggio().

Questa divisione secondo me è molto migliore di creare semplicemente una classe gigantesca PersistenzaXML
In particolare, separerei decisamente salvataggio.xml: i tre file statici sono letti dalle resources, mentre il salvataggio sarà letto e scritto fuori dalle resources. Sono proprio due meccanismi diversi, quindi metterli nella stessa classe sarebbe difficile da giustificare con SRP