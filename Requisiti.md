### Gestione Nuova Partita
* Cliccando sul pulsante "Nuova partita", l’utente può iniziare una nuova avventura
* All’inizio della nuova partita, l’utente può scegliere uno tra tre personaggi principali disponibili
* Nella schermata di selezione, per ognuno di essi, vengono mostrati: nome, descrizione, statistiche di base e tecnica speciale iniziale
* L’utente può selezionare uno dei tre personaggi e confermare la scelta
* Dopo aver confermato la scelta, l’applicazione crea una nuova partita associata a quel personaggio 
---

### Gestione Protagonista
* Ogni protagonista è descritto da nome, livello, esperienza, statistiche base e tecniche speciali
* Le statistiche base di ogni protagonista sono: attacco, difesa, salute e stamina
* Quando il protagonista ottiene abbastanza esperienza, aumenta di livello
* A ogni aumento di livello le sue statistiche di base migliorano
* Il protagonista può possedere più tecniche speciali
* Il protagonista non può apprendere una tecnica speciale finchè non sconfigge un avversario che la usa
* Le tecniche speciali possono essere sia offensive che difensive

---

### Gestione Avversari
* L’applicazione contiene una lista di avversari affrontabili
* Ogni avversario ha nome, livello, statistiche e almeno una tecnica speciale
* L’utente può selezionare un avversario da affrontare
* Gli avversari più forti forniscono più esperienza in caso di vittoria
* Alcuni avversari possono essere bloccati finché il personaggio non raggiunge un livello minimo

---

### Gestione Duello 1vs1
* Il duello si svolge a turni tra il protagonista e l’avversario
* Durante il proprio turno il giocatore può scegliere un’azione tra TIRO, PARATA e TECNICA SPECIALE
* L'azione TIRO infligge danno in base alle statistiche di attacco dell’protagonista e difesa dell'avversario
* L’azione PARATA riduce il danno subito nel turno successivo in base alle statistiche di difesa del protagonista e attacco dell'avversario
* L'azione TECNICA SPECIALE apre un menu con tutte le tecniche sbloccate, sia quelle difensive che quelle offensive
* Il giocatore non può usare una tecnica speciale se non ha abbastanza stamina
* Il turno dell’avversario viene gestito automaticamente dall’applicazione
* Ogni volta che la salute dell'avversario arriva a zero si segna un gol
* Il duello termina quando il primo personaggio arriva a 3 gol

---

### Gestione Fine Duello
* Se il giocatore vince, ottiene esperienza e apprende automaticamente tutte le tecniche speciali dell’avversario sconfitto
* Se il giocatore perde, non ottiene nuove tecniche e perde un po' della sua esperienza
* Al termine del duello viene mostrato un riepilogo con esito, esperienza ottenuta ed eventuali tecniche apprese

---

### Salvataggio e Caricamento (Persistenza)
* L’utente può salvare lo stato della partita prima di chiudere il gioco
* Alla riapertura dell’applicazione, l’utente può continuare da un salvataggio precedente schiacciando sul pulsante "Carica partita"
* Caricando una partita salvata, l’applicazione ripristina il personaggio scelto, le statistiche, il livello, l’esperienza e le tecniche apprese

---

### Estendibilità
Il progetto deve permettere l’aggiunta di nuovi personaggi e/o tecniche speciali senza modificare la logica del combattimento
Il sistema deve poter essere adattato in futuro ad altre interfacce, per esempio web o mobile

---