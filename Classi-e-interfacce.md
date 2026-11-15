# Classi e interfacce

Tutti i tipi stanno nel package `it.unicam.cs.mpgc.rpg126322`.

## `model.character`

| Tipo | Responsabilità |
|---|---|
| `GameCharacter` *(abstract)* | Stato vitale del personaggio. `takeDamage` e `heal` restituiscono la quantità effettivamente applicata e non escono mai dall'intervallo [0, max]. `attack` e `specialAttack` delegano alle strategie |
| `Warrior`, `Rogue`, `Wizard`, `Golem` | Classi concrete: identificativo (`TYPE_ID`), icona, statistiche, strategie e dialoghi |
| `CharacterStats` *(record)* | Statistiche base immutabili e validate |
| `CharacterDialogue` *(record)* | Battute di ingresso, critico, salute bassa e vittoria |
| `CharacterFactory` | Registro delle classi di personaggio: crea un personaggio dato il suo identificativo e indica quali classi sono giocabili |
| `CharacterCreator` *(interface)* | Funzione di costruzione di una classe (di solito `Warrior::new`) |
| `CharacterType` *(record)* | Descrizione di una classe registrata (id, nome visualizzato, giocabile) |

## `model.combat`

| Tipo | Responsabilità |
|---|---|
| `AttackStrategy` *(interface)* | Calcola e applica i danni di un attacco |
| `MeleeAttack` | Corpo a corpo: forza + d6 − difesa, critico con 6 |
| `MagicAttack` | Magia: 2×forza + d12 − difesa/2, critico con 12 |
| `PowerStrike` | Mossa speciale: forza + 15 + d20, ignora la difesa |
| `AttackResult` *(record)* | Esito di un attacco: danni inflitti e se è stato critico |
| `Dice` *(interface)* | Sorgente di casualità iniettabile |
| `RandomDice` | Implementazione basata su `java.util.Random` |

## `model.item`

| Tipo | Responsabilità |
|---|---|
| `Consumable` *(interface)* | Oggetto a quantità limitata da usare su un personaggio |
| `HealingPotion` | Scorta di pozioni curative |

## `model.game`

| Tipo | Responsabilità |
|---|---|
| `GameSession` | Regole della partita: fasi del turno, azioni del giocatore e del nemico, ricarica della speciale, inventario, avanzamento dei livelli, vittoria e sconfitta, snapshot e ripristino. Non conosce l'interfaccia grafica |
| `GamePhase` *(enum)* | `PLAYER_TURN`, `ENEMY_TURN`, `WON`, `LOST` |
| `GameRules` *(record)* | Parametri di bilanciamento (pozioni, cura, ricarica, bonus di livello, soglia di salute bassa) |
| `Campaign` | Sequenza validata dei livelli |
| `Level` *(record)* | Nemico di un livello (tipo e nome) |
| `GameEvent` *(sealed interface)* | Eventi del modello: `Message`, `LevelCompleted`, `GameWon`, `GameOver` |
| `GameEventListener` *(interface)* | Osservatore degli eventi |
| `GameSnapshot` *(record)* | Stato serializzabile della partita, con versione del formato |

## `persistence`

| Tipo | Responsabilità |
|---|---|
| `GameSaveRepository` *(interface)* | Salvataggio, caricamento, verifica ed eliminazione per slot |
| `JsonGameSaveRepository` | Un file JSON per slot in una cartella dedicata, scrittura atomica, validazione della versione |
| `SaveException` | Errore di lettura o scrittura dei salvataggi |

## `controller`

| Tipo | Responsabilità |
|---|---|
| `GameController` | Traduce i comandi dell'utente in azioni sulla sessione, gestisce nuova partita, caricamento e salvataggio, inoltra gli eventi del modello alla view, programma il turno nemico |
| `GameController.Settings` *(record)* | Numero di slot e ritardo del turno nemico |
| `GameView` *(interface)* | Contratto che ogni interfaccia utente deve implementare |
| `GameActions` *(interface)* | Comandi che la view può inviare |
| `TurnScheduler` *(interface)* | Esecuzione ritardata indipendente dalla piattaforma (`immediate()` per test e console) |
| `BattleViewModel` *(record)* | Dati da visualizzare e azioni abilitate |
| `HeroSelection`, `SlotInfo` *(record)* | Dati scambiati con la view nei dialoghi |
| `StartChoice` *(enum)* | Scelte del menu iniziale |

## `view.swing`

| Tipo | Responsabilità |
|---|---|
| `SwingGameView` | Finestra principale e dialoghi Swing. Disegna il `BattleViewModel` e inoltra i click a `GameActions` |
| `FighterPanel` | Icona, nome e barra della vita di un combattente |
| `BattleLogPanel` | Cronologia testuale con scorrimento automatico |
| `SwingTurnScheduler` | Ritardo tramite `javax.swing.Timer` sull'Event Dispatch Thread |
| `Theme` | Colori e font centralizzati; sceglie a runtime un font emoji installato (Segoe UI Emoji, Apple Color Emoji, Noto Color Emoji) per le icone dei personaggi |

## Radice

| Tipo | Responsabilità |
|---|---|
| `MainApp` | Punto di ingresso e composition root: assembla le implementazioni concrete |

## Test (`src/test`)

| Classe | Cosa verifica |
|---|---|
| `GameCharacterTest` | Invarianti della vita, cura, validazione |
| `CharacterFactoryTest` | Creazione, registrazione, classi giocabili, estendibilità |
| `AttackStrategyTest` | Formule di danno e critici, con dado deterministico |
| `GameSessionTest` | Turni, ricarica, pozioni, livelli, vittoria, sconfitta, snapshot e ripristino |
| `JsonGameSaveRepositoryTest` | Salvataggio e caricamento su file, slot, file corrotti, versioni |
| `GameControllerTest` | Flusso del menu, azioni, salvataggio e caricamento con una view finta |

Classi di supporto: `FixedDice`, `TestCharacters` (registra personaggi di prova senza modificare la factory), `InMemorySaveRepository`, `ScriptedGameView`.
