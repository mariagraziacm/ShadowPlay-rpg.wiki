# Architettura del progetto
Shadowplay è organizzato in quattro package, ciascuno con una responsabilità precisa, secondo uno schema Model-View-Controller:

### **model**
Questo pacchetto contiene tutte le classi che rappresentano i dati fondamentali del gioco: : la mappa (Board), i rispettivi nodi (Location), i giocatori (Player), lo stato della partita (GameState), gli indizi falsi (Clue) e le enumerazioni di ruoli e fasi (RoleType, Turn). Non è presente la logica ma solo la struttura dei dati e operazioni dirette su di essi

***

### **core**
Questo pacchetto contiene GameEngine, il motore che applica tutte le regole della partita: valida le azioni determinando anche gli esiti, fa un controllo per le condizioni di vittoria e gestisce il comportamento del ruolo non scelto dall'utente. Qui si concentra tutta la logica del gioco.

***

### **controller**
Questo pacchetto contiene i controller JavaFX (RoleSelectController, GameController, MapController) che servono per il collegamento tra l'utente e il motore di gioco. Grazie ai controller le interazioni su bottoni e sulla mappa vengono tradotte in chiamate a GameEngine, eseguono poi un aggiornamento di ciò che viene mostrato a schermo in base al nuovo stato della partita. 
Nota: MapController si occupa solo dei nodi presenti sulla mappa, non contiente nessuna regola

***

### **persistence**
Questo pacchetto contiene tutto ciò che riguarda il salvataggio e il caricamento della partita. L'interfaccia GameRepository si occupa di definrie solo le due operazioni necessarie (save, load), l'implementazione è GameJsonStorage che scrive e legge lo stato della partita su file JSON tramite Gson.

***

### **resources**
Questo pacchetto contiene tutto ciò che il progetto usa ma non è codice Java; sono presenti le viste dell'interfaccia grafica, i fogli di stile, le immagini e i dati della mappa.

### **fxml**: file con le tre schermate dell'applicazione
* roleselect.fxml (menù principale);
* gameview.fxml (schermata di gioco, include map.fxml),
* map.fxml (la mappa vera e propria, con i 26 nodi disegnati sopra l'immagine di sfondo).


### **style**: fogli di stile CSS che settano l'aspetto grafico di ciascuna schermata
* start.css per il menù;
* game.css per la schermata di gioco; 
* map.css per i nodi della mappa.


### **images**: le immagini di sfondo
*  mappashadow.png per la mappa di gioco;
*  shadowplaystart.png per il menù principale.


### **rounds**: file che descrive la topologia della mappa, caricato a runtime da BoardLoader e usato da GameEngine per i calcoli di gioco.

*  maps.json 
***


## Struttura del progetto

```
it.unicam.cs.mpgc.rpg126599
│
├── App.java                       Punto di ingresso dell'applicazione
│
├── model
│   ├── Board.java                 Grafo della mappa: nodi, distanze, vicini
│   ├── BoardLoader.java           Carica mappa da file JSON
│   ├── Location.java              Singolo nodo della mappa (id, coordinate, collegamenti)
│   ├── Player.java                Ruolo e posizione di un giocatore
│   ├── GameState.java             Stato completo partita
│   ├── Clue.java                  Indizio falso del Killer
│   ├── Turn.java                  Enum per le fasi della partita
│   └── RoleType.java              Enum per i ruoli dei giocatori
│
├── core
│   └── GameEngine.java            Regole di gioco: azioni, controlli,
│                                  condizioni di vittoria, gestione del ruolo "automatico"
│
├── controller
│   ├── RoleSelectController.java  Gestione menù di avvio del gioco: scelta ruolo/ caricamento partita salvata
│   ├── GameController.java        Gestione del gioco, pulsanti, fasi di turno e salvataggi
│   └── MapController.java         Gestione della mappa: nodi, colori, click
│
└── persistence
    ├── GameRepository.java        Interfaccia di persistenza (save/load)
    └── GameJsonStorage.java       Implementazione JSON tramite Gson

resources
├── fxml
│   ├── roleselect.fxml            Vista del menù principale di avvio
│   ├── gameview.fxml              Vista della schermata principale (include mappa)
│   └── map.fxml                   Vista della mappa di gioco con i 26 nodi
├── style
│   ├── start.css                  Foglio di stile del menù principale 
│   ├── game.css                   Foglio di stile della schemata di gioco
│   └── map.css                    Foglio di stile dei nodi della mappa
├── images
│   └── mappashadow.png            Immagine di sfondo della mappa di gioco
|   └── shadowplaystart.png        Immagine di sfondo del menù principale
└── rounds 
    └── maps.json                  Topologia della mappa con nodi e collegamenti

```
# Scelte Progettuali
Il progetto è stato realizzato e strutturato cercando di rispettare i principi SOLID e le pratiche di Clean Code con lo scopo di garantire la massima manutenibilità, leggibilità ed estendibilità del codice.

Ogni componente, infatti, ha un unico scopo ben definito e i compiti sono divisi in componenti specializzati: ad esempio, Board si occupa solo di interrogare il grafo, BoardLoader ne gestisce il caricamento, GameState memorizza lo stato della partita, GameEngine applica le regole logiche e GameJsonStorage gestisce la persistenza dei dati (SRP).

L'estendibilità della mappa (OCP) è interamente affidata al file maps.json, permettendo di modificare e aggiungere nodi e collegamenti senza dover cambiare o ricompilare il codice dell'applicazione.

I controller interagiscono solo con l'interfaccia GameRepository invece di legarsi direttamente a GameJsonStorage (DIP), così da proteggere la logica di business dalle specifiche tecnologiche della persistenza; questo permette, nel caso si voglia, di cambiare il sistema di salvataggio senza impatti sul resto del codice.

Infine, per quanto riguarda il Clean Code, Killer e Poliziotto, avendo dinamiche molto diverse tra loro, non condividono un'interfaccia in modo da evitare metodi vuoti, ma espongono metodi distinti in GameEngine.