# Architettura del progetto
Shadowplay è organizzato in quattro package, ciascuno con una responsabilità precisa, secondo uno schema Model-View-Controller:

### **model**
Questo pacchetto contiene tutte le classi che rappresentano i dati fondamentali del gioco: la mappa (Board), i rispettivi nodi (Location), i giocatori (Player), lo stato della partita (GameState), gli indizi falsi (Clue), gli inventari dei due ruoli (KillerInventory, PoliceInventory), gli effetti tattici attivi sulla mappa (TacticalEffects), la progressione di campagna (CampaignProgress), il registro dell'Xp (XpLedger), il bilanciamento dei match (MatchDifficulty), i tratti dei personaggi (Trait), le regole fisse di gioco (GameRules) e le enumerazioni di ruoli, fasi e oggetti (RoleType, Turn, KillerItemType, PoliceItemType). Presenta la struttura dei dati e operazioni dirette su di essi. 
GameState è stata modificata per non contenere più direttamente i dati: ma è una classe che delega il lavoro a TurnState, KillerInventory, PoliceInventory, TacticalEffects, CampaignProgress e XpLedger.

***

### **core**
Questo pacchetto contiene GameEngine, il motore che applica tutte le regole della partita; a seguito dell'introduzione della campagna e degli oggetti tattici, GameEngine non fa più tutto da solo affida il lavoro a classi specializzate:
* ActionValidator: verifica le precondizioni di un'azione (fase corretta, ruolo giusto, distanze, blocchi attivi) e lancia eccezioni se non sono rispettate;
* MatchActions: applica l'effetto di ogni azione sullo stato (muove i giocatori, consuma oggetti, assegna Xp), sia per le azioni umane che per quelle automatiche;
* TurnPhaseManager: fa avanzare lo stato della partita (chiusura turno, controllo del limite di round) e capisce quando tocca al ruolo automatico agire;
* KillerAI e PoliceAI: decidono le mosse del ruolo non scelto dall'utente, con il supporto di NavigationHelper per trovare il punto vicino più vicino/più lontano su cui spostarsi;
* XpCalculator: riassume tutte le formule di ricompensa/penalità Xp del match;
* CampaignManager: gestisce la progressione della campagna Best of 3 (avvio/ripresa, vittorie, Xp accumulato, tratti sbloccati, avvio del match successivo).

***

### **controller**
Questo pacchetto contiene i controller JavaFX per il collegamento tra l'utente e il motore di gioco.

* RoleSelectController: scelta ruolo iniziale o caricamento partita salvata;
* CharacterDescriptionController: mostra la scheda del personaggio (killer.fxml / police.fxml) prima della scelta del tratto;
* TraitSelectController: gestisce la scelta del tratto iniziale (livello 1) e di quello sbloccato al terzo match;
* GameController: gestisce il gioco, i pulsanti, le fasi di turno, i salvataggi e l'apertura della schermata di fine match; si appoggia a GameActionPanelView per il pannello comandi/inventario;
* MapController: gestisce la mappa, i nodi, i colori e i click. Non contiene nessuna regola di gioco;
* MatchResultController: schermata di fine match, mostra il vincitore, gli Xp guadagnati e permette di passare al prossimo match, lo sblocco tratto o il menu, a seconda dello stato della campagna;
* NavigationService: gestisce il caricamento degli FXML e il cambio di scena per non ripetere la stessa logica in ogni controller e gestendo correttamente il dimensionamento della finestra.

### **persistence**
Questo pacchetto contiene tutto ciò che riguarda il salvataggio e il caricamento della partita. L'interfaccia GameRepository si occupa di definire solo le due operazioni necessarie (save, load), l'implementazione è GameJsonStorage che scrive e legge lo stato della partita (comprensivo di progressione di campagna, inventari e tratti) su file JSON tramite Gson.
***

### **resources**
Questo pacchetto contiene tutto ciò che il progetto usa ma non è codice Java; sono presenti le viste dell'interfaccia grafica, i fogli di stile, le immagini e i dati della mappa.

### **fxml**: file con le schermate dell'applicazione
* roleselect.fxml (menù principale);
* killer.fxml / police.fxml (scheda del personaggio, usano CharacterDescriptionController);
* traitselect.fxml (scelta del tratto);
* gameview.fxml (schermata di gioco, include map.fxml);
* map.fxml (la mappa vera e propria, con i 26 nodi disegnati sopra l'immagine di sfondo);
* matchresult.fxml (schermata di fine match, con immagine del vincitore ed Xp).


### **style**: fogli di stile CSS che impostano l'aspetto grafico di ciascuna schermata
* start.css per il menù;
* killer.css e police.css per le schede dei personaggi;
* traitselect.css per la scelta del tratto;
* game.css per la schermata di gioco;
* map.css per i nodi della mappa;
* matchresult.css per la schermata di fine match.


### **images**: le immagini di sfondo
*  mappashadow.png per la mappa di gioco;
*  shadowplaystart.png per il menù principale.
*  killer.png e police.png per le schede dei personaggi e la schermata di fine match.

### **rounds**: file che descrive la topologia della mappa, caricato a runtime da BoardLoader e usato da GameEngine per i calcoli di gioco.

***


## Struttura del progetto

```
it.unicam.cs.mpgc.rpg126599
│
├── App.java                          Punto di ingresso dell'applicazione
│
├── model
│   ├── Board.java                    Grafo della mappa: nodi, distanze, vicini
│   ├── BoardLoader.java              Carica mappa da file JSON
│   ├── Location.java                 Singolo nodo della mappa (id, coordinate, collegamenti)
│   ├── Player.java                   Ruolo e posizione di un giocatore
│   ├── GameState.java                Facciata dello stato partita: delega a TurnState, inventari, effetti, campagna e Xp
│   ├── TurnState.java                Fase corrente, round trascorsi, casa del Killer, caselle visitate/escluse
│   ├── KillerInventory.java          Scorte e regole di consumo degli oggetti del Killer
│   ├── PoliceInventory.java          Scorte e regole di consumo degli oggetti del Poliziotto
│   ├── TacticalEffects.java          Effetti attivi per un turno (Trap Zone, Roadblock, Checkpoint, esito Scanner)
│   ├── CampaignProgress.java         Progressione della campagna: match corrente, vittorie, Xp, tratti scelti
│   ├── XpLedger.java                 Registro dell'Xp del match corrente e del punteggio
│   ├── MatchDifficulty.java          Bilanciamento dei 3 match della campagna Best of 3
│   ├── Trait.java                    Tratti RPG dei due ruoli e relativo bonus Xp
│   ├── Clue.java                     Indizio (reale o falso)
│   ├── KillerItemType.java           Catalogo oggetti dell'inventario Killer
│   ├── PoliceItemType.java           Catalogo oggetti dell'inventario Poliziotto
│   ├── GameRules.java                Regole fisse di gioco, indipendenti dal bilanciamento del match
│   ├── Turn.java                     Enum per le fasi della partita
│   └── RoleType.java                 Enum per i ruoli dei giocatori
│
├── core
│   ├── GameEngine.java                Facciata: espone le azioni di gioco, delega validazione/esecuzione/avanzamento turno
│   ├── ActionValidator.java           Verifica le precondizioni di un'azione e lancia eccezioni descrittive
│   ├── MatchActions.java              Applica l'effetto di ogni azione sullo stato (unico punto che muta GameState in gioco)
│   ├── TurnPhaseManager.java          Avanza turno/round e coordina il ruolo automatico tramite KillerAI/PoliceAI
│   ├── KillerAI.java                  Decide le mosse del Killer quando è il ruolo automatico
│   ├── PoliceAI.java                  Decide le mosse del Poliziotto quando è il ruolo automatico
│   ├── NavigationHelper.java          Trova il vicino più vicino/più lontano su cui muoversi (usato dalle IA)
│   ├── XpCalculator.java              Tutte le formule di ricompensa/penalità Xp del match
│   └── CampaignManager.java           Gestisce l'avvio/la ripresa della campagna Best of 3 e i suoi match
│
├── controller
│   ├── RoleSelectController.java       Menù di avvio: scelta ruolo / caricamento partita salvata
│   ├── CharacterDescriptionController.java  Scheda del personaggio (killer.fxml / police.fxml)
│   ├── TraitSelectController.java      Scelta del tratto (iniziale e sblocco al livello 3)
│   ├── GameController.java             Gestione del gioco, pulsanti, fasi di turno e salvataggi
│   ├── GameActionPanelView.java        Riflette lo stato di gioco sul pannello comandi/inventario
│   ├── MapController.java              Gestione della mappa: nodi, colori, click
│   ├── MatchResultController.java      Schermata di fine match: vincitore, Xp, prossimo passo di campagna
│   └── NavigationService.java          Caricamento degli FXML e cambio di scena centralizzato
│
└── persistence
    ├── GameRepository.java             Interfaccia di persistenza (save/load)
    └── GameJsonStorage.java            Implementazione JSON tramite Gson

resources
├── fxml
│   ├── roleselect.fxml                Vista del menù principale di avvio
│   ├── killer.fxml / police.fxml      Vista della scheda del personaggio
│   ├── traitselect.fxml               Vista della scelta del tratto
│   ├── gameview.fxml                  Vista della schermata principale (include mappa)
│   ├── map.fxml                       Vista della mappa di gioco con i 26 nodi
│   └── matchresult.fxml               Vista della schermata di fine match
├── style
│   ├── start.css                      Foglio di stile del menù principale
│   ├── killer.css / police.css        Fogli di stile delle schede dei personaggi
│   ├── traitselect.css                Foglio di stile della scelta del tratto
│   ├── game.css                       Foglio di stile della schermata di gioco
│   ├── map.css                        Foglio di stile dei nodi della mappa
│   └── matchresult.css                Foglio di stile della schermata di fine match
├── images
│   ├── mappashadow.png                Immagine di sfondo della mappa di gioco
│   ├── shadowplaystart.png            Immagine di sfondo del menù principale
│   └── killer.png / police.png        Immagini delle schede personaggio e di fine match
└── rounds
    └── maps.json                      Topologia della mappa con nodi e collegamenti

```
```
# Scelte Progettuali
Il progetto è stato realizzato e strutturato cercando di rispettare i principi SOLID e le pratiche di Clean Code con lo scopo di garantire la massima manutenibilità, leggibilità ed estendibilità del codice.

Ogni componente, infatti, ha un unico scopo ben definito e i compiti sono divisi in componenti specializzati(SRP): Board si occupa solo di interrogare il grafo, BoardLoader ne gestisce il caricamento, GameJsonStorage gestisce la persistenza dei dati.

L'estendibilità della mappa (OCP) è interamente affidata al file maps.json, permettendo di modificare e aggiungere nodi e collegamenti senza dover cambiare o ricompilare il codice dell'applicazione.

I controller interagiscono solo con l'interfaccia GameRepository invece di legarsi direttamente a GameJsonStorage (DIP), così da proteggere la logica di business dalle specifiche tecnologiche della persistenza; questo permette, nel caso si voglia, di cambiare il sistema di salvataggio senza impatti sul resto del codice.

Infine, per quanto riguarda il Clean Code, Killer e Poliziotto, avendo dinamiche molto diverse tra loro, non condividono un'interfaccia in modo da evitare metodi vuoti, ma espongono metodi distinti in GameEngine, lo stesso vale per KillerInventory/PoliceInventory e KillerAI/PoliceAI, tenute simmetriche ma separate.