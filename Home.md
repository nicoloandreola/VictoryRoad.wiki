# Welcome to the VictoryRoad wiki!

## Descrizione 

VictoryRoad è un GDR a tema calcio (fantasy) ispirato alla serie anime Inazuma Eleven. Gli alieni hanno invaso il pianeta Terra con l'obbiettivo di eliminare il calcio per sempre: l'unico modo per fermarli è sconfiggerli sul campo! <br> 
Il giocatore potrà scegliere tra 3 protagonisti diversi per iniziare l'avventura e provare a raggiungere l'obbiettivo, affrontando avversari in duelli  1 contro 1, salendo di livello e migliorando le sue statistiche. <br> 
Il fulcro del gioco sono le tecniche speciali. Ciascun protagonista all'inizio ha una sola tecnica speciale, ma, sconfiggendo i nemici, può apprenderne delle nuove: il giocatore sarà chiamato a sceglierne una dopo ogni vittoria e dovrà valutare la migliore per rendere il proprio personaggio più forte!    


> [!NOTE]
> Questa Wiki, oltre a contenere una breve descrizione del gioco, descrive:
> * le scelte progettuali e l’organizzazione del codice
> * i requisiti e le responsabilità individuate
> * classi ed interfacce sviluppate, con le relative funzionalità implementate
> * come è stata garantita la persistenza
> * meccanismi messi a disposizione per poter integrare nuove funzionalità
> * l’uso degli strumenti AI nello sviluppo del progetto

***

## Indice della Wiki

* [Requisiti & Traccia](https://github.com/nicoloandreola/VictoryRoad/wiki/Requisiti)
* [Architettura & Metodologie](https://github.com/nicoloandreola/VictoryRoad/wiki/Architettura-&-Metodologie)
* [Responsabilità delle Classi](Responsabilita-delle-Classi)
* [Interfacce & Astrazioni](Interfacce-e-Astrazioni)
* [Principi SOLID](Principi-SOLID)
* [Persistenza dei Dati](https://github.com/nicoloandreola/VictoryRoad/wiki/Persistenza-dei-Dati)
* [Interfaccia Grafica](Interfaccia-Grafica)
* [Estendibilità & Miglioramenti Futuri](Estendibilita)
* [Problemi & Soluzioni](https://github.com/nicoloandreola/VictoryRoad/wiki/Problemi-&-Soluzioni)
* [Uso dell'AI](Uso-dell-AI)

---

## Informazioni sul progetto

* Linguaggio: Java 25
* Build tool: Gradle
* GUI: JavaFX
* IDE utilizzato: IntelliJ IDEA
* Package richiesto: `it.unicam.cs.mpgc.rpg<129542>`
---

## Avvio rapido
Grazie all'alta portabilità di Gradle, fornita tramite il **Gradle Wrapper**, è possibile avviare il progetto semplicemente con i seguenti comandi, anche se non si hanno tutti gli strumenti necessari installati sulla propria macchina (pensano a tutto gli script gradlew e gradlew.bat eventualmente).
```bash
git clone <url>
cd <repo>
./gradlew build
./gradlew run
```
> [!TIP]
> Per maggiori dettagli su come giocare, fare riferimento al TUTORIAL presente nel menù principale del gioco. 
---
