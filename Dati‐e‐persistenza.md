# Organizzazione dei dati e persistenza

## Dati in memoria

- Le **definizioni statiche** (statistiche e dialoghi di ogni classe) sono costanti immutabili delle sottoclassi di `GameCharacter` (`CharacterStats`, `CharacterDialogue`).
- I **parametri di bilanciamento** stanno in `GameRules`, la **sequenza dei livelli** in `Campaign`.
- Lo **stato variabile** della partita è tutto in `GameSession`: eroe, nemico corrente, livello, fase del turno, pozioni, ricarica della speciale e avvisi di salute bassa già mostrati.

## Cosa viene salvato

Il salvataggio non serializza gli oggetti del modello: salva un `GameSnapshot`, un record di soli valori primitivi.

| Campo | Significato |
|---|---|
| `version` | Versione del formato (oggi `1`) |
| `heroType` | Identificativo della classe dell'eroe (`warrior`, `rogue`, `wizard`…) |
| `heroName` | Nome dell'eroe |
| `heroHealth` | Vita attuale dell'eroe |
| `level` | Livello in corso |
| `enemyHealth` | Vita attuale del nemico del livello |
| `potions` | Pozioni rimaste |
| `specialCooldown` | Turni di ricarica rimanenti |

Esempio (`save_slot_1.json`):

```json
{
  "version": 1,
  "heroType": "rogue",
  "heroName": "Shadow",
  "heroHealth": 42,
  "level": 2,
  "enemyHealth": 77,
  "potions": 1,
  "specialCooldown": 2
}
```

Perché questa scelta:
- il file non dipende dalla struttura interna delle classi, quindi si può fare refactoring del modello senza rompere i salvataggi;
- il tipo dell'eroe è salvato esplicitamente e ricostruito tramite `CharacterFactory`, che conosce le classi concrete;
- nome, statistiche e strategie vengono dalla definizione della classe, quindi un salvataggio non può "barare" sulle statistiche;
- il campo `version` permette di migrare in futuro i salvataggi vecchi.

## Ciclo di salvataggio e caricamento

1. **Salvataggio** (`GameController.onSave`): permesso solo durante il turno del giocatore, così non si salva a metà di un'azione. `GameSession.snapshot()` produce il record e `GameSaveRepository.save(slot, snapshot)` lo scrive.
2. **Caricamento**: `GameSaveRepository.load(slot)` restituisce un `Optional<GameSnapshot>`. `GameSession.restore(...)` ricostruisce eroe e nemico con la factory e la campagna, e valida i dati (livello esistente, vita tra 1 e il massimo, tipo registrato, valori non negativi).
3. **Errori**: un file illeggibile, incompleto o di versione non supportata genera una `SaveException`, mostrata all'utente come messaggio d'errore. Il gioco non va in crash.

## Implementazione JSON

`JsonGameSaveRepository`:
- usa **Gson**, che serializza direttamente i record Java;
- scrive un file per slot (`save_slot_<n>.json`) nella cartella `~/.rpg126322/saves/`, configurabile dal costruttore (i test usano una cartella temporanea);
- scrive prima su un file temporaneo e poi lo rinomina in modo atomico: un'interruzione durante il salvataggio non corrompe lo slot esistente;
- usa sempre la codifica UTF-8.

## Sostituire la persistenza

Il resto dell'applicazione dipende solo da `GameSaveRepository`. Per salvare su un database, su un servizio cloud o nello storage di un dispositivo mobile basta una nuova implementazione, passata al `GameController` in `MainApp`. Nei test se ne usa già una alternativa, `InMemorySaveRepository`.
