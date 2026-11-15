# Unicam RPG Arena

Gioco di ruolo a turni in Java (package `it.unicam.cs.mpgc.rpg126322`), con interfaccia grafica Swing e salvataggi in JSON.

L'eroe scelto dal giocatore affronta in sequenza i nemici di una **campagna** di livelli. Lo scontro è a turni: dopo ogni azione del giocatore il nemico risponde. Gli esiti degli attacchi dipendono dalle statistiche dei personaggi e dal lancio di un dado.

## Pagine

| Pagina | Contenuto |
|---|---|
| [Funzionalità](Funzionalita) | Cosa si può fare nel gioco e le regole |
| [Responsabilità e architettura](Responsabilita-e-architettura) | Responsabilità individuate, livelli, pattern, principi SOLID |
| [Classi e interfacce](Classi-e-interfacce) | Ogni classe e interfaccia con la sua responsabilità |
| [Dati e persistenza](Dati-e-persistenza) | Organizzazione dei dati e salvataggi |
| [Estendibilità](Estendibilita) | Come aggiungere classi, nemici, attacchi, oggetti, piattaforme |
| [Dichiarazione uso AI](Dichiarazione-uso-AI) | Uso di strumenti di intelligenza artificiale |

## Avvio rapido

```bash
./gradlew build   # compila ed esegue i test
./gradlew run     # avvia il gioco
```

**Sviluppatore:** Natanaiel Armin Spinucci Egli – matricola 126322 – Metodologie di Programmazione, A.A. 2025/26
