# Persistenza e Salvataggi

Il sistema di salvataggio e caricamento delle partite viene gestito passando sempre attraverso un'unica interfaccia, mai da una classe concreta. Questo approccio consente l'accesso ai dati tramite un livello di astrazione che evita ai componenti del gioco di dipendere direttamente da implementazioni specifiche.
```
   public interface GameRepository {
   void save(GameState state, Path file) throws IOException;
   GameState load(Path file) throws IOException;
 }
```
L'unica implementazione realeè GameJsonStorage che utilizza la libreria Gson per serializzare e deserializzare l'oggetto GameState in formato JSON. Non sono stati utilizzati DTO intermedi: la struttura del file JSON rispecchia direttamente i campi delle classi del gioco, che vengono così scritti e letti direttamente.

## Cosa viene memorizzato

L'intero stato della partita viene centralizzato e memorizzato all'interno di un unico oggetto `GameState`, che include:
* fase corrente del turno (Turn);
* posizione del Killer e del Poliziotto;
* nascondiglio e luogo del primo omicidio del Killer;
* numero di indizi e indizi falsi rimasti;
* caselle escluse dal Poliziotto come possibile nascondiglio;
* caselle già perlustrate (arresto fallito);
* indizi falsi posizionati sulla mappa;
* numero di turni già trascorsi;
* esito della partita (se già terminata).


### Esempio di file di salvataggio (.json)

```text
{
  "killer": { "role": "KILLER", "currentLocationId": "n18" },
  "police": { "role": "POLICE", "currentLocationId": "n20" },
  "humanRole": "KILLER",
  "phase": "GAME_OVER",
  "killerHomeLocationId": "n18",
  "homeChosen": true,
  "killerHasLeftHome": true,
  "roundsElapsed": 1,
  "maxRounds": 8,
  "policeCluesRemaining": 2,
  "killerFakeCluesRemaining": 2,
  "eliminatedHomeCandidates": ["n1"],
  "failedArrestLocations": [],
  "fakeClues": [],
  "finished": true,
  "winner": "KILLER",
  "endReason": "Il killer è rientrato a casa senza essere scoperto."
}

```
---

## Vantaggi del Disaccoppiamento (DIP)

I controller dell'interfaccia grafica (`GameController`, `RoleSelectController`) interagiscono esclusivamente con l'interfaccia `GameRepository`. Questo approccio basato sulla *Dependency Inversion* offre due vantaggi principali:

1. **Incapsulamento della tecnologia:** Nessuna classe esterna al package `persistence` è a conoscenza del fatto che il salvataggio avvenga su file JSON, né dell'utilizzo della libreria Gson.
2. **Estendibilità futura:** Se in futuro si volesse sostituire il file JSON con un database locale (es. SQLite) o un servizio cloud per il supporto multi-dispositivo, basterà sviluppare una nuova classe concreta che implementi `GameRepository`, senza dover modificare una singola riga di codice nel `GameEngine` o nei controller.

---

## Flusso d'Uso

* **Salvataggio:** Può essere avviato manualmente dall'utente attraverso il pulsante *"Salva partita"* presente nella schermata di gioco.
* **Caricamento:** Accessibile dal menù principale attraverso il pulsante *"Carica partita salvata"*. Il sistema include una gestione delle eccezioni: se il file risulta corrotto, assente o non valido, l'applicazione intercetta l'errore e mostra un messaggio di avviso.

