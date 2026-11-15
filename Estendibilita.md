# Meccanismi per integrare nuove funzionalità

Ogni punto di estensione aggiunge codice nuovo senza modificare le classi esistenti, salvo la riga di assemblaggio in `MainApp` o la registrazione di default.

## 1. Nuova classe di personaggio

```java
public final class Paladin extends GameCharacter {
    public static final String TYPE_ID = "paladin";
    private static final CharacterStats STATS = new CharacterStats(110, 11, 10);
    private static final CharacterDialogue DIALOGUE = new CharacterDialogue("...", "...", "...", "...");

    public Paladin(String name, Dice dice) {
        super(name, STATS, new MeleeAttack(dice), new HolySmite(dice));
    }
    @Override public String getTypeId() { return TYPE_ID; }
    @Override public String getIcon() { return "✝️"; }
    @Override public CharacterDialogue getDialogue() { return DIALOGUE; }
}

factory.register(new CharacterType(Paladin.TYPE_ID, "Paladino", true), Paladin::new);
```

La nuova classe compare da sola nel menu di scelta dell'eroe (se `playable` è `true`) e funziona subito con i salvataggi, perché il tipo viene salvato tramite il suo identificativo. Un esempio funzionante è `TestCharacters` nei test, che registra due personaggi senza modificare `CharacterFactory`.

## 2. Nuovo tipo di attacco

Si implementa `AttackStrategy` (per esempio un attacco con veleno o un furto di vita) e lo si assegna come attacco base o speciale di una classe. `GameSession` e la view non cambiano. I colpi critici si segnalano con `AttackResult.critical()`.

## 3. Nuovi livelli o campagne

```java
new Campaign(List.of(
    new Level(1, "rogue", "Bandito"),
    new Level(2, "wizard", "Malekith"),
    new Level(3, "golem", "Roccia"),
    new Level(4, "paladin", "Cavaliere Nero")));
```

La campagna viene passata al controller in `MainApp`. Uno sviluppo naturale è caricarla da un file JSON tra le risorse, così da cambiare i livelli senza ricompilare.

## 4. Bilanciamento

Pozioni, cura, ricarica della speciale, bonus di livello e soglia di salute bassa stanno tutti in `GameRules`: per un livello di difficoltà basta passare un'istanza diversa.

## 5. Nuovi oggetti

Si implementa `Consumable` (per esempio una pozione di forza o una bomba). L'evoluzione prevista è un `Inventory` di `Consumable` in `GameSession`, con un'azione generica "usa oggetto".

## 6. Nuove piattaforme (desktop, web, mobile, console)

È l'estensione più importante richiesta dalla specifica. Il modello (`GameSession`) e il controller non usano Swing. Per una nuova interfaccia servono solo:

1. un'implementazione di `GameView` (per esempio `ConsoleGameView`, una view JavaFX, oppure un adattatore che invia lo stato a un client web via WebSocket);
2. un'implementazione di `TurnScheduler` adatta al thread model della piattaforma (`TurnScheduler.immediate()` va già bene per la console);
3. un punto di ingresso alternativo a `MainApp`.

Per un backend web o mobile si può usare direttamente `GameSession`: le azioni sono metodi (`playerAttack`, `enemyTurn`…), lo stato si legge tramite getter o `BattleViewModel.of(session)`, e gli eventi arrivano a qualunque `GameEventListener`, per esempio serializzati in JSON verso il client. `GameControllerTest` dimostra già che il controller funziona con una view diversa da Swing (`ScriptedGameView`).

## 7. Nuova persistenza

Si implementa `GameSaveRepository` (database, cloud, preferenze Android…). Se il formato del salvataggio cambia, si incrementa `GameSnapshot.CURRENT_VERSION` e si aggiunge la migrazione in fase di caricamento.

## 8. Reazioni agli eventi

Si registra un `GameEventListener` sulla sessione per aggiungere comportamenti trasversali senza toccare il modello: effetti sonori, statistiche, achievement, log su file.

## 9. Intelligenza del nemico

Oggi il nemico usa sempre l'attacco base. Il punto di estensione naturale è un'interfaccia `EnemyBehavior` (pattern Strategy), interrogata da `GameSession.enemyTurn()` per scegliere l'azione, per esempio usare la speciale quando l'eroe è in difficoltà.
