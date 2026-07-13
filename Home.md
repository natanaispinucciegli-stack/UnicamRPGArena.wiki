# 🏛️ Analisi Architetturale e Guida Tecnica - Unicam RPG Arena

Questa Wiki documenta in modo approfondito le scelte di progettazione del software, la mappatura delle responsabilità tra i moduli del codice sorgente e le strategie adottate per garantire l'estensibilità del gioco.

---

## 🧩 1. Responsabilità delle Classi e delle Interfacce

Il progetto è suddiviso in quattro pacchetti principali per garantire la separazione degli scopi e l'indipendenza strutturale.

### Pacchetto `controller`
*   **`GameController`**: Gestisce l'intero ciclo di vita della sessione di gioco. Inizializza il flusso tramite `initGame()`, cattura gli input della View (pulsanti di azione) e delega le modifiche al Model. Coordina l'avanzamento dei tre livelli di difficoltà, il reset dei cooldown delle mosse speciali e gestisce le interazioni con i repository di salvataggio.

### Pacchetto `model` (Entità logiche e Regole del Gioco)
*   **`GameCharacter` (Classe Astratta)**: Modella lo scheletro comune di ogni entità combattente. Incapsula lo stato di salute (`health`, `maxHealth`) e fornisce i metodi immutabili di gestione del danno come `takeDamage(int)` e `heal(int)`. Evita volutamente l'esposizione di setter pubblici sulla salute per preservare l'invariante di stato del personaggio.
*   **`Warrior`, `Rogue`, `Wizard`, `Golem`**: Sottoclassi concrete che estendono `GameCharacter`. Definiscono i parametri statici iniziali di ciascuna classe (es. difesa o moltiplicatori di attacco) e implementano i dialoghi testuali caratteristici evocati da `DialogueManager`.
*   **`Potion`**: Rappresenta l'oggetto consumabile dell'inventario dell'eroe. Gestisce internamente la logica di decremento delle scorte e il valore fisso di ripristino salute.
*   **`DiceRoller`**: Fornisce un'astrazione utilitaria sulla generazione causale dei danni basata su algoritmi pseudo-casuali nativi di Java, isolando la variabilità algoritmica dal Controller.

### Sotto-pacchetto `model.factory` e `model.strategies`
*   **`CharacterFactory`**: Centralizza la logica creazionale del gioco. Tramite l'uso di identificativi di tipo stringa (`"warrior"`, `"golem"`, ecc.), istanzia gli oggetti concreti corretti senza esporre i costruttori interni al resto dell'applicazione.
*   **`AttackStrategy` (Interfaccia)**: Dichiara il contratto comportamentale comune per tutti i tipi di offensiva (`executeAttack`).
*   **`MeleeAttack`, `MagicAttack`, `SpecialAttack`**: Classi concrete che implementano `AttackStrategy`. Separano l'algoritmo di calcolo del danno (es. applicazione dei modificatori del ladro rispetto al guerriero) dal corpo della classe `GameCharacter`.

### Pacchetto `persistence` (Storage e DTO)
*   **`GameSaveData`**: Oggetto DTO (Data Transfer Object) privo di logica, configurato con un costruttore esplicito a 10 parametri. Serve a strutturare in memoria la rappresentazione esatta dello stato da salvare (HP eroe, HP nemico, tipo di nemico, cooldown, livello corrente, pozioni) prima della conversione.
*   **`GameSaveRepository` (Interfaccia)**: Astrae le operazioni di persistenza isolando la logica di memorizzazione del software dal tipo di supporto fisico.
*   **`JsonGameSaveRepository`**: Sottoclasse concreta che implementa l'interfaccia. Gestisce la traduzione dell'oggetto `GameSaveData` da e verso file piatti JSON tramite la libreria Gson, implementando sistemi di fall-back per la lettura di file malformati.

### Pacchetto `view` (Componenti Grafici Java Swing)
*   **`GameWindow`**: Estende l'interfaccia grafica definendo il posizionamento geometrico (tramite `BorderLayout` e `GridLayout`) dei pannelli e delle barre di salute. Include controlli condizionali di tipo *early-exit* nei metodi di aggiornamento per intercettare chiamate asincrone del controller ed evitare eccezioni di tipo `NullPointerException` all'avvio.
*   **`BattleLogPanel`**: Pannello customizzato che si comporta come un terminale grafico isolato, impedendo la sovrapposizione visiva delle stringhe testuali di log con i componenti grafici adiacenti.
*   **`ViewFonts`**: Classe di utilità finalizzata al recupero dinamico dei font di sistema. Esegue una scansione dei vettori tipografici della macchina ospite e seleziona la famiglia corretta in grado di effettuare il rendering delle emoji ad alta risoluzione senza produrre glifi mancanti o errori visivi.

---

## 💾 2. Organizzazione dei Dati e Logica di Persistenza

La persistenza del gioco si basa sulla serializzazione di un'istantanea dello stato di gioco su file locali chiamati `save_slot_1.json`, `save_slot_2.json` e `save_slot_3.json`.

### Struttura e Integrità dei Dati
A differenza di un approccio che salva unicamente l'eroe, il sistema congela lo stato dell'intero scontro memorizzando dinamicamente anche i dati del nemico attivo al momento del salvataggio (`enemyType`, `enemyName`, `enemyHealth`).

### Caricamento a Ripristino Differenziale (Invariante del Modello)
Per non violare l'incapsulamento del Model (data l'assenza del metodo `setHealth()` in `GameCharacter`), il ripristino della salute al momento del caricamento della partita avviene applicando il principio del **danno differenziale Pregresso**:
$$\text{Danno da infliggere} = \text{Salute Massima del Personaggio} - \text{Salute Salvata nel JSON}$$

Una volta che la `CharacterFactory` genera un'istanza standard con vita al massimo, il `GameController` calcola questa differenza e applica immediatamente il metodo `takeDamage(danno)` sia all'eroe che al nemico. Questo approccio garantisce il ripristino esatto degli HP salvati rispettando rigorosamente le regole del modello ad oggetti del dominio.

---

## 🔮 3. Meccanismi di Estensione per Nuove Funzionalità

L'applicazione segue i principi dell'architettura estensibile, permettendo modifiche additive senza dover riscrivere le classi core:

1.  **Inserimento di Nuovi Nemici o Eroi:** Per aggiungere un nuovo personaggio (es. *Clerico*), basta estendere `GameCharacter` e mappare la nuova classe nella `CharacterFactory`. Il `GameController` interagirà con la nuova istanza in modalità totalmente polimorfica.
2.  **Integrazione di Nuovi Comportamenti di Combattimento:** Per implementare una nuova mossa (es. un attacco vampirico che cura chi lo usa), è sufficiente creare una classe che implementi `AttackStrategy`. Questa strategia può essere iniettata a runtime a qualsiasi personaggio senza toccare la logica interna del loop dei turni.
3.  **Sostituzione del Sistema di Salvataggio:** Se in futuro si volesse salvare su un database SQL invece che su file JSON, basterà sviluppare una classe `SqlGameSaveRepository` che implementi l'interfaccia `GameSaveRepository`. Sostituendo l'istanza nel controller, l'intero sistema passerà al nuovo database senza modificare una singola riga di codice logico o grafico.

---

## 🤖 4. Dichiarazione Tecnica sull'Uso di Strumenti di AI

Si dichiara l'utilizzo del modello di linguaggio **Gemini / ChatGPT** in veste di assistente tecnico alla programmazione. L'utilizzo dello strumento si è focalizzato sulla risoluzione di vincoli grafici e anomalie di runtime specifiche della tecnologia Java Swing e della libreria Gson.

### Interventi e debugging mirati:
*   **Isolamento Grafico dei Componenti Swing:** L'AI ha fornito supporto nell'analisi del ciclo di disegno (`paintComponent`) e nella gestione delle opacità dei contenitori. Questo ha permesso di risolvere un bug critico di sovrapposizione visiva, in cui le stringhe testuali renderizzate dal `BattleLogPanel` si sdoppiavano graficamente invadendo i pixel occupati dalle `JProgressBar` superiori. Il problema è stato risolto strutturando pannelli contenitori a sfondo solido opaco per fare da schermo protettivo. 

*   **Gestione dell'Asincronia di Inizializzazione:** Supporto nell'identificazione di un'eccezione `NullPointerException` causata dalla chiamata prematura del metodo `aggiornaStatoView()` dal controller prima che il thread grafico avesse istanziato le barre della salute, risolta introducendo blocchi di verifica condizionale di sicurezza.

* **Risoluzione anomalie di rendering cross-platform:** Durante i test su macchine diverse, le emoji dei personaggi risultavano corrotte o invisibili a causa di glifi mancanti nei sistemi operativi. Su consiglio dell'AI, il problema è stato risolto introducendo la classe `ViewFonts`, che rileva a runtime e applica i font emoji nativi del sistema (es. Segoe UI Emoji o Apple Color Emoji), garantendo la totale portabilità visiva dell'interfaccia.

Tutto il codice derivato da queste sessioni di debugging è stato **esaminato, compreso e validato personalmente** dall'autore, che ne detiene la totale responsabilità didattica e applicativa.

---

**Sviluppatore:** Natanaiel Armin Spinucci Egli  
**Matricola:** 126322  
*Progetto per l'esame di Metodologie della Programmazione*
