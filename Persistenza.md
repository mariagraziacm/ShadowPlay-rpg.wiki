# Persistenza e Salvataggi

Il sistema di salvataggio e caricamento delle partite viene gestito passando sempre attraverso un'unica interfaccia, mai da una classe concreta. Questo approccio consente l'accesso ai dati tramite un livello di astrazione che evita ai componenti del gioco di dipendere direttamente da implementazioni specifiche.
```
   public interface GameRepository {
   void save(GameState state, Path file) throws IOException;
   GameState load(Path file) throws IOException;
 }
```
L'unica implementazione reale è GameJsonStorage che utilizza la libreria Gson per serializzare e deserializzare l'oggetto GameState in formato JSON. Non sono stati utilizzati DTO intermedi: la struttura del file JSON rispecchia direttamente i campi delle classi del gioco, che vengono così scritti e letti direttamente.

## Cosa viene memorizzato

L'intero stato della partita viene centralizzato e memorizzato all'interno di un unico oggetto `GameState`, che ora aggrega anche la campagna, gli inventari e gli effetti tattici:
* fase corrente del turno (Turn);
* posizione del Killer e del Poliziotto;
* nascondiglio del Killer e stato del primo omicidio;
* bilanciamento del match corrente (MatchDifficulty);
* scorte residue di indizi falsi, Smoke Bomb, Trap Kit e utilizzo della Shortcut Map (Killer);
* scorte residue di indizi, Roadblock, Checkpoint Token e Scanner (Poliziotto);
* effetti tattici attivi (Trap Zone, Roadblock, Checkpoint, ultimo esito dello Scanner);
* caselle escluse dal Poliziotto come possibile nascondiglio;
* caselle già perlustrate (arresto fallito);
* indizi falsi posizionati sulla mappa;
* numero di turni già trascorsi;
* progressione della campagna: match corrente, vittorie per ruolo, Xp accumulato, tratti scelti da ciascun ruolo;
* esito della partita (se già terminata).


### Esempio di file di salvataggio (.json)

```text
{
  "killer": { "role": "KILLER", "currentLocationId": "n18" },
  "police": { "role": "POLICE", "currentLocationId": "n20" },
  "humanRole": "KILLER",
  "turn": {
    "phase": "GAME_OVER",
    "killerHomeLocationId": "n18",
    "homeChosen": true,
    "killerHasLeftHome": true,
    "roundsElapsed": 1,
    "maxRounds": 8,
    "eliminatedHomeCandidates": ["n1"],
    "failedArrestLocations": [],
    "fakeClues": [],
    "finished": true,
    "winner": "KILLER",
    "endReason": "Il killer è rientrato a casa senza essere scoperto."
  },
  "killerInventory": { "fakeCluesRemaining": 1, "smokeBombsRemaining": 1, "trapKitsRemaining": 1, "shortcutMapUsed": false },
  "policeInventory": { "cluesRemaining": 2, "roadblocksRemaining": 1, "checkpointTokensRemaining": 1, "scannerRemaining": 1 },
  "campaign": {
    "difficulty": "MATCH_1",
    "inProgress": true,
    "currentMatchNumber": 2,
    "killerWins": 1,
    "policeWins": 0,
    "killerXp": 42,
    "policeXp": 30,
    "killerTraits": ["MANIPOLATORE"],
    "policeTraits": []
  }
}

```
---

## Vantaggi del Disaccoppiamento (DIP)

I controller dell'interfaccia grafica interagiscono esclusivamente con l'interfaccia `GameRepository`. Questo approccio basato sulla *Dependency Inversion* offre due vantaggi principali:

1. **Incapsulamento della tecnologia:** Nessuna classe esterna al package `persistence` è a conoscenza del fatto che il salvataggio avvenga su file JSON, né dell'utilizzo della libreria Gson.
2. **Estendibilità futura:** Se in futuro si volesse sostituire il file JSON con un database locale (es. SQLite) o un servizio cloud per il supporto multi-dispositivo, basterà sviluppare una nuova classe concreta che implementi `GameRepository`, senza dover modificare una singola riga di codice nel `GameEngine` o nei controller.

---

## Flusso d'Uso

* **Salvataggio:** Può essere avviato manualmente dall'utente attraverso il pulsante *"Salva partita"* presente nella schermata di gioco.
* **Caricamento:** Accessibile dal menù principale attraverso il pulsante *"Carica partita salvata"*. Il sistema include una gestione delle eccezioni: se il file risulta corrotto, assente o non valido, l'applicazione intercetta l'errore e mostra un messaggio di avviso. Se il salvataggio contiene una campagna in corso, il caricamento riprende direttamente la campagna (CampaignManager.resume); altrimenti riprende come partita singola.

