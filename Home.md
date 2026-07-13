# Il gioco
Shadowplay è un gioco di ruolo investigativo ispirato al celebre gioco da tavolo "Lettere da Whitechapel". La partita contrappone i due ruoli giocabili, il Poliziotto e il Killer, in una sfida strategica in cui astuzia, intuito e tempo sono fattori fondamentali.

## I Ruoli
La partita ha inizio con la scelta effettuata dall'utente del personaggio da interpretare. Il ruolo opposto non selezionato viene gestito in maniera automatica dalla logica interna del gioco attraverso istruzioni, comandi e regole implementate nel codice, in modo da garantire comportamenti coerenti al personaggio.

* Il Killer: All'inizio del primo turno sceglie segretamente il proprio punto di partenza e il rifugio in cui dover rientrare. Il suo obiettivo è muoversi sulla mappa e riuscire a raggiungere il nascondiglio entro un limite di turni, senza farsi catturare.

* Il Poliziotto: Inizia la partita senza sapere dove si trovi il suo rivale. Può utilizzare indizi, procedere per esclusione e tentare l'arresto per stringere il campo dei possibili luoghi in cui possa trovarsi il suo avversario.

## Il GamePlay- Come si Gioca
Ad ogni turno si possono eseguire una serie di azioni specifiche per il ruolo scelto, capaci di alterare direttamente gli equilibri e la sorte della partita:
* Movimento: Spostamenti lungo i nodi della mappa (sono consentiti 1 o 2 passi per turno);
* Despistaggio (azione del Killer): Scegliere nodi in cui lasciare indizi falsi per confondere il Poliziotto, oscurando così delle caselle false;
* Investigazione (azione del Poliziotto): Usufruire di indizi utili a escludere le possibili caselle in cui il Killer potrebbe trovarsi;
* Arresto (azione del Poliziotto): Tentare l'arresto diretto su una casella adiacente nella quale si sospetta la presenza del Killer.

