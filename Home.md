# Welcome to the VictoryRoad wiki!

> [!NOTE]
> Questa Wiki, oltre a contenere una breve descrizione del gioco, descrive:
> * le scelte progettuali e l’organizzazione del codice
> * i requisiti e le responsabilità individuate
> * classi ed interfacce sviluppate, con le relative funzionalità implementate
> * come è stata garantita la persistenza
> * meccanismi messi a disposizione per poter integrare nuove funzionalità
> * l’uso degli strumenti AI nello sviluppo del progetto


## Descrizione 

VictoryRoad è un GDR a tema calcio (fantasy) ispirato alla serie anime Inazuma Eleven. Gli alieni hanno invaso il pianeta Terra con l'obbiettivo di ###  eliminare il calcio per sempre: l'unico modo per fermarli è sconfiggerli sul campo! <br> 
Il giocatore potrà scegliere tra 3 protagonisti diversi per iniziare l'avventura e provare a raggiungere l'obbiettivo, affrontando avversari in duelli  1 contro 1, guadagnando esperienza e migliorando le sue statistiche. <br> 
Ciascun protagonista all'inizio ha una sola tecnica speciale, ma, sconfiggendo i nemici, può apprenderne delle nuove dopo ogni vittoria. 

***

## Indice della Wiki

* [Requisiti e Traccia](https://github.com/nicoloandreola/VictoryRoad/wiki/Requisiti)
* [Funzionalità](Funzionalita)
* [Architettura](Architettura)
* [Responsabilità delle Classi](Responsabilita-delle-Classi)
* [Interfacce e Astrazioni](Interfacce-e-Astrazioni)
* [Principi SOLID](Principi-SOLID)
* [Persistenza dei Dati](Persistenza-dei-Dati)
* [Interfaccia Grafica](Interfaccia-Grafica)
* [Estendibilità](Estendibilita)
* [Problemi e Soluzioni](Problemi-e-Soluzioni)
* [Uso dell'AI](Uso-dell-AI)
* [Miglioramenti Futuri](Miglioramenti-Futuri)
* [Strumenti e Metodologie](Strumenti-e-Metodologie)

---

## Informazioni sul progetto

* Linguaggio: Java 25
* Build tool: Gradle
* GUI: JavaFX
* IDE utilizzato: IntelliJ IDEA
* Package richiesto: `it.unicam.cs.mpgc.rpg<129542>`
---

## Avvio rapido
Grazie all'alta portabilità di gradle, fornita tramite il gradle Wrapped, è possibile avviare il progetto semplicemente con i seguenti comandi, anche se non si hanno tutti gli strumenti necessari installati sulla propria macchina.
```bash
git clone <url>
cd <repo>
./gradlew build
./gradlew run
```
> [!TIP]
> Per i dettagli sull’utilizzo del gioco, fare riferimento al README dove è presente un breve tutorial. 
---
