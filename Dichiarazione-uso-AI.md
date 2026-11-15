# Dichiarazione di uso di strumenti di AI

Nello sviluppo del progetto sono stati usati strumenti di intelligenza artificiale in due fasi distinte, descritte di seguito.

## Strumenti utilizzati

| Strumento | Fornitore | Fase | Modalità d'uso |
|---|---|---|---|
| Gemini / ChatGPT | Google / OpenAI | Prima versione | Assistente conversazionale per il debugging |
| Claude | Anthropic | Refactoring finale | Assistente con accesso ai file del progetto |

## Fase 1 – Debugging della prima versione (Gemini / ChatGPT)

Nella prima versione l'AI è stata usata come assistente tecnico per risolvere problemi specifici di Java Swing e della libreria Gson:

- **Isolamento grafico dei componenti Swing**: analisi del ciclo di disegno (`paintComponent`) e dell'opacità dei contenitori, per risolvere un bug in cui il testo del log si sovrapponeva alle barre della vita.
- **Inizializzazione asincrona**: individuazione di una `NullPointerException` causata dall'aggiornamento della view prima che le barre della vita fossero create.
- **Rendering delle emoji su sistemi diversi**: scelta a runtime di un font emoji installato sul sistema (Segoe UI Emoji, Apple Color Emoji…). L'idea è stata mantenuta nella versione finale, nella classe `Theme`.

## Fase 2 – Revisione e refactoring (Claude)

Nella fase finale è stato chiesto a Claude di confrontare il progetto con la specifica d'esame e con i principi SOLID e di correggere i problemi trovati.

### Revisione
Sono stati individuati:
- requisiti di consegna mancanti o incompleti (`gradlew` non eseguibile, file di salvataggio nel repository, Wiki da aggiornare);
- difetti funzionali (salvataggio parziale, tipo dell'eroe dedotto dal nome, mossa speciale che sostituiva in modo permanente l'attacco base, colpi critici dedotti da una soglia di danno);
- problemi di progettazione (finestre di dialogo Swing nel controller, dipendenze da classi concrete, factory con `switch`, cura implementata come danno negativo, generatore casuale statico non testabile, codice non usato).

### Refactoring
L'AI ha proposto e scritto la nuova struttura:
- modello indipendente dall'interfaccia (`GameSession`, `GameEvent`, `GameRules`, `Campaign`);
- contratto `GameView` / `GameActions` / `TurnScheduler` per separare il controller da Swing;
- `AttackResult` e `Dice` iniettabile nelle strategie;
- `CharacterFactory` a registro;
- salvataggio completo tramite `GameSnapshot` versionato e scrittura atomica;
- interfaccia Swing riorganizzata in componenti (`SwingGameView`, `FighterPanel`, `BattleLogPanel`, `Theme`).

Sono state mantenute le idee di gioco originali dell'autore: classi, statistiche, formule di danno, dialoghi, livelli, slot di salvataggio, tema grafico.

### Test e documentazione
L'AI ha scritto i test JUnit 5 (48 casi) con le classi di supporto deterministiche (`FixedDice`, `ScriptedGameView`, `InMemorySaveRepository`, `TestCharacters`) e ha redatto il README e queste pagine Wiki.

## Parti realizzate dall'autore
- Idea del gioco, scelta delle classi di personaggio, dei nemici e dei livelli.
- Prima implementazione completa (modello, strategie di attacco, factory, persistenza JSON, interfaccia Swing).
- Dialoghi dei personaggi, bilanciamento delle statistiche e tema grafico.

## Verifica
Tutto il codice prodotto con il supporto dell'AI è stato letto, compreso e provato dall'autore, compilandolo ed eseguendolo con `./gradlew build` e `./gradlew run`. L'autore ne detiene la piena responsabilità didattica e applicativa.

**Sviluppatore:** Natanaiel Armin Spinucci Egli – matricola 126322
