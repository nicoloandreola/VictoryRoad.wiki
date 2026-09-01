è un esempio molto pulito di DIP + OCP senza complicare inutilmente il progetto: l'interfaccia Persistence astrae il meccanismo concreto di memorizzazione, mentre XMLPersistence implementa effettivamente lettura e scrittura tramite DOM. in questo modo il resto dell'applicazione conosce l'interfaccia Persistence e non il formato XML, quindi in futuro sarebbe possibile introdurre JSON o SQL mediante un'altra implementazione

Primi tre metodi dell'interfaccia riguardano la configurazione statica iniziale del gioco, cioè leggono file che descrivono il gioco e non cambiano durante l'esecuzione, gli altri 3 riguardano invece dati dinamici di un salvataggio. il salvataggio avviene tra un match e l'altro, non durante un match. Altrimenti dovresti salvare anche gol, stamina, resistenza, possesso ecc., complicando inutilmente il progetto

DOMUtils deriva da materiale fornito a lezione ed è stata leggermente estesa e modificata, appositamente costruita anche per eseguire query XPath restituendo un NodeList, e PersistenzaXML preso spunto da quelle viste a tutorato (allega)

SAX avrebbe più senso con XML molto grandi perché legge il documento sequenzialmente senza caricarlo interamente in memoria, per un salvataggio di poche decine di righe sarebbe solamente più complicato, DOM scelta migliore per il nostro progetto che contiene file relativamente piccoli

il salvataggio dell'utente non dentro src/main/resources: resources contiene risorse distribuite insieme all'applicazione, come le immagini dei campi che hai già inserito. Il salvataggio invece viene creato/modificato durante l'esecuzione. Il file contenente la progressione non può essere collocato nelle resources perché deve essere modificabile durante l’esecuzione. Il percorso viene quindi costruito relativamente alla home dell’utente tramite user.home, evitando path assoluti dipendenti dalla macchina su cui l’applicazione è sviluppata

**VALUTA SE QUI O SU PROBLEMI E SOLUZIONI**
PersistenzaXML: implementa Persistenza e coordina le altre classi; non conosce più i dettagli di come si costruiscono TecnicaOffensiva, Protagonista, Campo, ecc.
DeserializzatoreTecnicheXML: conosce esclusivamente la struttura di tecniche.xml e converte i nodi in TecnicaSpeciale.
DeserializzatorePersonaggiXML: conosce personaggi.xml, costruisce Protagonista e Avversario e risolve i tecnicaRef.
DeserializzatoreLivelliXML: conosce livelli.xml, costruisce Livello e Campo e risolve gli avversarioRef.
GestoreSalvataggioXML: in seguito avrà esclusivamente caricaPartita(), salvaPartita() e verificaEsistenzaSalvataggio().

Questa divisione secondo me è molto migliore di creare semplicemente una classe gigantesca PersistenzaXML
In particolare, separerei decisamente salvataggio.xml: i tre file statici sono letti dalle resources, mentre il salvataggio sarà letto e scritto fuori dalle resources. Sono proprio due meccanismi diversi, quindi metterli nella stessa classe sarebbe difficile da giustificare con SRP