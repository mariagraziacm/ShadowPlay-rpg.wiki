# Il gioco
Shadowplay è un gioco di ruolo investigativo ispirato al celebre gioco da tavolo "Lettere da Whitechapel". La partita contrappone i due ruoli giocabili, il Poliziotto e il Killer, in una sfida strategica in cui astuzia, intuito e tempo sono fattori fondamentali.
Il gioco si struttura in una campagna **Best of 3**: infatti, si gioca una serie di massimo 3 match, ciascuno con un bilanciamento diverso (oggetti a disposizione, penalità), e vince la serie il primo ruolo che arriva a 2 vittorie. Ad ogni match vinto o perso si accumulano punti esperienza XP, se il giocatore vince un match sale di livello e sblocca nuovi tratti del personaggio.

## I Ruoli
La partita ha inizio con la scelta effettuata dall'utente del personaggio da interpretare. Il ruolo opposto non selezionato viene gestito in maniera automatica dalla logica interna del gioco attraverso istruzioni, comandi e regole implementate nel codice, in modo da garantire comportamenti coerenti al personaggio.
Prima di accedere alla partita, l'utente visualizza una scheda del personaggio (aspetto fisico, profilo mentale, abilità, inventario, tratti) e può scegliere il proprio tratto iniziale che influenzerà la startegia da usare e il modo di accumolare punti XP.

* Il Killer: All'inizio del primo turno sceglie segretamente il proprio punto di partenza e il rifugio in cui dover rientrare. Il suo obiettivo è muoversi sulla mappa e riuscire a raggiungere il nascondiglio entro un limite di turni, senza farsi catturare. Dispone di un inventario di oggetti per depistare e sfuggire alla polizia.

* Il Poliziotto: Inizia la partita senza sapere dove si trovi il suo rivale. Può utilizzare indizi, procedere per esclusione e tentare l'arresto per stringere il campo dei possibili luoghi in cui possa trovarsi il suo avversario. Dispone di un inventario di oggetti per controllare il territorio e scovare il Killer.

## Le Schede dei Personaggi
**IL KILLER**
* Aspetto Fisico: presenza distinta e curata, portamento composto e sguardo acuto: l'immagine del cittadino modello che si mimetizza alla perfezione.
* Profilo Mentale: intelletto superiore, lucido narcisista e stratega impeccabile, anticipa le mosse altrui mantenendo un controllo totale.
* Abilità: depistaggio con falsi indizi, coperture e alibi di ferro, creazione di tranelli strategici ed evasione rapida dai controlli.
* Inventario: Indizio Falso, Smoke Bomb, Trap Kit e Shortcut Map.
* Tratti iniziali: Manipolatore o Calcolatore; al livello 3 sblocca Sangue Freddo o Ombra Urbana; al livello 2 sblocca Sangue Freddo o Ombra Urbana.

**IL POLIZIOTTO**
* Aspetto Fisico: postura eccentrica, sguardo fisso e occhio cinico, nota immediatamente ogni minimo dettaglio fuori posto sulla scena.
* Profilo Mentale: mente logica e spietatamente deduttiva, analizza ogni indizio senza farsi ingannare e anticipa le mosse della preda.
* Abilità: analisi degli indizi, controllo del territorio tramite blocchi stradali e checkpoint mobili, letture rapide dell'area con lo Scanner.
* Inventario: Indizio, Roadblock, Checkpoint e Scanner.
* Tratti iniziali: Deduttivo o Pressione Tattica; al livello 3 sblocca Metodico o Comando Operativo; al livello 2 sblocca Metodico o Comando Operativo.

## Il GamePlay- Come si Gioca
Ad ogni turno si possono eseguire una serie di azioni specifiche per il ruolo scelto, capaci di alterare direttamente gli equilibri e la sorte della partita:

**Azioni comuni**
* Movimento: Spostamenti lungo i nodi della mappa (sono consentiti 1 o 2 passi per turno);

**Azioni del Killer**
* Despistaggio (Indizio Falso): Scegliere nodi in cui lasciare indizi falsi per confondere il Poliziotto, oscurando così delle caselle false;
* Smoke Bomb: copertura per un turno, annulla il prossimo tentativo di Scanner della Polizia;
* Trap Kit: piazza una Trappola che, se il poliziotto attiva nel turno immediatamente successivo, subirà un rallentamento (round extra);
* Shortcut Map: utilizzabile una sola volta a match, permette di ignorare distanza massima, Roadblock e Checkpoint.

**Azioni del Poliziotto**
* Investigazione (Indizio): Usufruire di indizi utili a escludere le possibili caselle in cui il Killer potrebbe trovarsi;
* Arresto: Tentare l'arresto su una casella entro un raggio massimo di distanza dalla propria posizione;
* Roadblock: blocca un intero nodo della mappa per il turno successivo del Killer;
* Checkpoint Token (Checkpoint Mobile): blocca un singolo collegamento adiacente alla propria posizione per un turno;
* Scanner: lettura rapida dell'area, rivela se il Killer si trova entro 2 caselle dal punto scelto.

Ogni azione (movimento tattico, arresto riuscito o fallito, uso dello Scanner, uso di indizi) genera o consuma **Xp**: alla fine di ogni match l'Xp guadagnato si somma a quello totale della campagna.