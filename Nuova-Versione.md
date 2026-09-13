# Aggiornamenti al progetto

Rispetto alla prima versione consegnata, il progetto è stato rivisto per rafforzare la componente da gioco di ruolo e per alleggerire le classi cariche di troppe responsabilità.

***

## Nuove regole di gioco

* **Distanza minima del primo omicidio:** il luogo dell'omicidio scelto dal Killer all'inizio della partita deve trovarsi ad **almeno 3 caselle** dal proprio nascondiglio, non solo essere diverso da esso. In questo modo il Killer non può facilitare la propria vittoria scegliendo un punto di partenza troppo vicino a casa.
* **Nascondiglio presidiato:** se il Poliziotto si trova fisicamente sulla casella del nascondiglio del Killer, quest'ultimo non può rientrarvi in quel momento (né con il movimento normale né con la Shortcut Map). Deve aspettare che la Polizia si allontani.

***

## Sistema RPG

Per rendere il progetto più aderente a un vero gioco di ruolo, sono stati introdotti:

* **Tratti:** all'inizio della campagna il giocatore sceglie un tratto per il proprio ruolo, che ne caratterizza lo stile di gioco; un secondo tratto si sblocca al secondo match.
* **Strumenti tattici:** oltre alle azioni base, ogni ruolo dispone di strumenti limitati e diversi per match:
  * Killer: **Smoke Bomb** (neutralizza il prossimo Scanner), **Trap Kit** (rallenta la Polizia se ci entra), **Shortcut Map** (una sola volta a match, ignora distanza, Roadblock e Checkpoint);
  * Poliziotto: **Roadblock** (blocca un nodo per un turno), **Checkpoint** (blocca un collegamento), **Scanner** (rivela se il Killer si trova entro 2 caselle).
* **Campagna Best of 3:** le partite non sono isolate ma fanno parte di una campagna al meglio di 3 match, con bilanciamento (indizi, strumenti, penalità) crescente da un match al successivo.
* **Esperienza (XP):** ogni azione assegna punti esperienza in base al suo effetto tattico (es. la Polizia guadagna XP avvicinandosi al Killer, il Killer guadagnandone allontanandosi); l'XP si accumula match dopo match e chi vince la campagna riceve un bonus finale.

***

## Refactoring dell'architettura

**CORE** - `GameEngine` non contiene più tutta la logica al suo interno. Ora è un coordinatore che valida le azioni e delega l'esecuzione a classi dedicate:

* `ActionValidator` - verifica le precondizioni di ogni azione (fase, ruolo, distanze, blocchi attivi, nuove regole);
* `MatchActions` - unico punto che modifica realmente lo stato della partita;
* `KillerAI` / `PoliceAI` - decidono le mosse del ruolo non controllato dall'utente;
* `TurnPhaseManager` - gestisce l'avanzamento dei round e delle fasi;
* `XpCalculator` - gestisce le formule legate ai punti esperienza;
* `CampaignManager` - gestisce la progressione tra i match della campagna.

**MODEL** - `GameState` non contiene più tutti i campi al proprio interno, ma sono state introdotte classi dedicate, ciascuna con una sola responsabilità:

* `TurnState` - fase corrente, round, nascondiglio, caselle visitate;
* `KillerInventory` / `PoliceInventory` - oggetti e risorse dei due ruoli;
* `TacticalEffects` - effetti attivi temporanei (Roadblock, Checkpoint, Trap Zone, Smoke Bomb);
* `CampaignProgress` - avanzamento della campagna;
* `XpLedger` - punti esperienza e punteggio della partita corrente.

Sono state inoltre introdotte due classi per separare le regole dallo stato:

* `GameRules` - tiene conto dei valori sempre uguali in ogni match (numero massimo di round, distanza minima omicidio-nascondiglio, distanza massima di arresto, raggio dello Scanner, bonus XP di fine campagna);
* `MatchDifficulty` - valori che cambiano da un match all'altro della campagna (indizi, strumenti disponibili, penalità).

***