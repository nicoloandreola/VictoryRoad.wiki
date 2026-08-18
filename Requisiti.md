### Gestione Nuova Partita
* Cliccando sul pulsante "Nuova partita", l’utente può iniziare una nuova avventura
* All’inizio della nuova partita, l’utente può scegliere uno tra tre personaggi principali disponibili
* Nella schermata di selezione, per ognuno di essi, vengono mostrati: nome, descrizione, statistiche di base e tecnica speciale iniziale
* L’utente può selezionare uno dei tre personaggi e confermare la scelta
* Dopo aver confermato la scelta, l’applicazione crea una nuova partita associata a quel personaggio
* Il gioco è costituito da **7 LIVELLI** e ad ognuno di essi sono associati un campo da gioco caratteristico e **2 AVVERSARI**
* Per completare il livello e passare al successivo, al protagonista basta sconfiggere uno degli avversari
* Ogni campo da gioco può applicare modificatori **TEMPORANEI** alle statistiche dei personaggi durante il duello 
---

### Gestione Protagonista
* Ogni protagonista è descritto da nome, overall, statistiche base e tecniche speciali
* L'overall rappresenta il suo "valore generale" ed è dato dalla media aritmetica delle sue statistiche di base
* Le statistiche base di ogni protagonista sono: attacco, difesa, agilità, resistenza e stamina
* Ad ogni vittoria le sue statistiche di base migliorano 
* Quando le statistiche base migliorano, anche l’overall viene ricalcolato e può migliorare
* Il protagonista può possedere più tecniche speciali
* Il protagonista non può apprendere una tecnica speciale finchè non sconfigge un avversario che la usa
* Il protagonista non può apprendere due volte la stessa tecnica speciale
* Le tecniche speciali possono essere **OFFENSIVE**, **DIFENSIVE**, o di **SUPPORTO**

---

### Gestione Avversari
* Anche ogni avversario ha nome, overall, statistiche di base e almeno una tecnica speciale 
* L’utente può selezionare un avversario da affrontare tra quelli sbloccati
* Una volta che un avversario è stato sconfitto non si potrà più giocare contro di lui 
* Gli avversari più forti aumentano maggiormente le statistiche del protagonista in caso di vittoria
* Gli avversari dei livelli successivi saranno bloccati finché il personaggio non ne sconfigge almeno uno del livello attuale 

---

### Gestione Duello 1vs1
* Il duello si svolge a turni tra il protagonista e l’avversario: a turno uno è l'attaccante e l'altro il difensore
* Quando attacca il giocatore può scegliere un’azione tra **TIRO**, **DRIBBLING** e **TECNICA SPECIALE**
* Quando difende invece può scegliere tra **PARATA**, **CONTRASTO** e **TECNICA SPECIALE**
* L'azione **TIRO** infligge danno in base alle statistiche di attacco del protagonista e difesa dell'avversario
* L’azione **PARATA** permette di limitare i danni in base alla statistica di difesa
* L'azione **DRIBBLING** permette di attaccare anche nel turno successivo se va a buon fine
* L'azione **CONTRASTO** prova a togliere il possesso all'avversario quando esegue un dribbling
* L'azione **TECNICA SPECIALE** apre un menu con tutte le tecniche sbloccate, che siano quelle difensive o quelle offensive
* Il giocatore non può usare una tecnica speciale se non ha abbastanza stamina
* La scelta dell'azione dell’avversario viene gestita automaticamente dall’applicazione
* Ogni volta che la resistenza dell'avversario arriva a zero si segna un gol
* Dopo ogni gol, la resistenza e la stamina di entrambi i personaggi viene ripristinata
* Il duello termina quando il primo personaggio arriva a 3 gol

---

### Gestione Fine Duello
* Se il giocatore vince, può scegliere di apprendere **UNA** tra tutte le tecniche speciali dell’avversario sconfitto
* Se il giocatore perde, non può effettuare questa scelta e non ottiene nuove tecniche
* Al termine del duello viene mostrato un riepilogo con esito, eventuali tecniche apprese e miglioramento statistiche
* Dopodichè si torna alla schermata principale dove sono mostrati tutti i livelli e gli avversari
* L'avversario appena sconfitto non sarà più disponibile e il giocatore potrà passare al prossimo
* Se il giocatore perde, l’avversario non viene considerato sconfitto e potrà essere affrontato nuovamente 

---

### Gestione GUI
* L’applicazione fornisce un’interfaccia grafica realizzata con JavaFX
* La schermata iniziale permette di creare una nuova partita o caricare una partita esistente
* La schermata principale mostra le informazioni del protagonista, il livello e tutti i vari avversari
* La schermata di duello mostra, stamina, punteggio, azioni disponibili e log degli eventi
* Dopo aver completato il settimo livello, la partita viene considerata completata e viene mostrata una schermata finale di vittoria

---

### Salvataggio e Caricamento (Persistenza)
* L’utente può salvare lo stato della partita prima di chiudere il gioco
* Alla riapertura dell’applicazione, l’utente può continuare da un salvataggio precedente schiacciando sul pulsante "Carica partita"
* Caricando una partita salvata, l’applicazione ripristina il personaggio scelto, le statistiche, l'overall e le tecniche apprese
* Il salvataggio mantiene anche l’elenco degli avversari già sconfitti e lo stato di avanzamento nei livelli

---

### Estendibilità
* Il progetto deve permettere l’aggiunta di nuovi personaggi, tecniche speciali e/o livelli senza modificare la logica del combattimento
* Il sistema deve poter essere adattato in futuro ad altre interfacce, per esempio web o mobile
* In una futura estensione, la selezione dei livelli potrebbe essere sostituita da una mappa esplorabile
---