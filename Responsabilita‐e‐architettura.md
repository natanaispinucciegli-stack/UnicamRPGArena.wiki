# Responsabilità e architettura

## Responsabilità individuate

| Responsabilità | Dove |
|---|---|
| Rappresentare un personaggio e garantirne gli invarianti (0 ≤ vita ≤ max) | `GameCharacter` e sottoclassi |
| Calcolare i danni di un attacco | implementazioni di `AttackStrategy` |
| Generare casualità | `Dice` / `RandomDice` |
| Creare personaggi a partire da un identificativo | `CharacterFactory` |
| Gestire oggetti consumabili | `Consumable` / `HealingPotion` |
| Applicare le regole della partita: turni, livelli, ricariche, vittoria/sconfitta | `GameSession` |
| Descrivere i parametri di bilanciamento | `GameRules` |
| Descrivere la sequenza dei livelli | `Campaign`, `Level` |
| Notificare cosa accade nella partita | `GameEvent`, `GameEventListener` |
| Rappresentare lo stato salvabile | `GameSnapshot` |
| Salvare e caricare le partite | `GameSaveRepository` / `JsonGameSaveRepository` |
| Coordinare input dell'utente, modello e persistenza | `GameController` |
| Preparare i dati da mostrare | `BattleViewModel` |
| Mostrare l'interfaccia e raccogliere l'input | `GameView` / `SwingGameView` |
| Temporizzare il turno nemico | `TurnScheduler` / `SwingTurnScheduler` |
| Assemblare l'applicazione | `MainApp` |

## Livelli

```mermaid
flowchart TB
    MainApp["MainApp<br/>(composition root)"]
    subgraph view.swing
        SwingGameView
        SwingTurnScheduler
    end
    subgraph controller
        GameController
        GameView(["«interface» GameView"])
        GameActions(["«interface» GameActions"])
        TurnScheduler(["«interface» TurnScheduler"])
        BattleViewModel
    end
    subgraph model
        GameSession
        GameCharacter
        AttackStrategy(["«interface» AttackStrategy"])
        CharacterFactory
    end
    subgraph persistence
        GameSaveRepository(["«interface» GameSaveRepository"])
        JsonGameSaveRepository
    end
    MainApp --> GameController
    MainApp --> SwingGameView
    MainApp --> JsonGameSaveRepository
    SwingGameView -. implementa .-> GameView
    SwingGameView --> GameActions
    SwingTurnScheduler -. implementa .-> TurnScheduler
    GameController -. implementa .-> GameActions
    GameController --> GameView
    GameController --> TurnScheduler
    GameController --> GameSession
    GameController --> GameSaveRepository
    JsonGameSaveRepository -. implementa .-> GameSaveRepository
    GameSession --> GameCharacter
    GameSession --> CharacterFactory
    GameCharacter --> AttackStrategy
```

Le dipendenze vanno in una sola direzione: **view → controller → model**. Il **model** non dipende da nessun altro package. Il package `persistence` dipende solo da `model.game.GameSnapshot`. Le classi Swing compaiono solo in `view.swing`, e `MainApp` è l'unico punto che conosce tutte le implementazioni concrete.

## Pattern utilizzati

| Pattern | Applicazione |
|---|---|
| **MVC** | `GameSession` (modello), `GameController` (controller), `GameView` / `SwingGameView` (view) |
| **Strategy** | `AttackStrategy`: ogni personaggio ha un attacco base e uno speciale intercambiabili |
| **Factory + Registry** | `CharacterFactory` associa identificativi a `CharacterCreator` |
| **Observer** | `GameSession` notifica `GameEvent` ai `GameEventListener` |
| **Repository** | `GameSaveRepository` nasconde il formato di memorizzazione |
| **Memento / Snapshot** | `GameSnapshot` cattura e ripristina lo stato della partita |
| **Presentation Model** | `BattleViewModel` contiene i dati già pronti e le azioni abilitate |
| **Template Method (leggero)** | `GameCharacter` implementa la logica comune, le sottoclassi forniscono identità, statistiche e dialoghi |

## Principi SOLID

- **S – Single Responsibility**: ogni classe ha un solo motivo di cambiare. Il calcolo dei danni sta nelle strategie, le regole della partita nella sessione, il formato dei file nel repository, il disegno nella view.
- **O – Open/Closed**: nuove classi di personaggio, attacchi, livelli, oggetti, formati di salvataggio e interfacce grafiche si aggiungono con nuove classi o registrazioni, senza modificare quelle esistenti (vedi [Estendibilità](Estendibilita)).
- **L – Liskov Substitution**: tutte le sottoclassi di `GameCharacter` sono usabili ovunque serva un personaggio. Le implementazioni di `GameView`, `GameSaveRepository`, `Dice` e `TurnScheduler` sono intercambiabili: i test usano `ScriptedGameView`, `InMemorySaveRepository`, `FixedDice` e `TurnScheduler.immediate()`.
- **I – Interface Segregation**: interfacce piccole e mirate (`Dice`, `AttackStrategy`, `TurnScheduler`, `GameEventListener`, `GameActions`). La view riceve solo `GameActions`, non l'intero controller.
- **D – Dependency Inversion**: `GameController` riceve tutte le dipendenze come astrazioni dal costruttore. Le strategie ricevono il `Dice` invece di usare un generatore statico.

## Flusso di un turno

```mermaid
sequenceDiagram
    actor U as Utente
    participant V as SwingGameView
    participant C as GameController
    participant S as GameSession
    participant T as TurnScheduler
    U->>V: click "Attacca"
    V->>C: onAttack()
    C->>S: playerAttack()
    S-->>C: GameEvent.Message(...)
    C->>V: appendLog / render
    C->>T: schedule(1000 ms, enemyTurn)
    T-->>C: (dopo il ritardo)
    C->>S: enemyTurn()
    S-->>C: GameEvent.Message(...)
    C->>V: appendLog / render
```
