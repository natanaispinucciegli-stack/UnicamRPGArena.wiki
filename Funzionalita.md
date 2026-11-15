# Funzionalità implementate

## Menu iniziale
- **Nuova partita**: si sceglie la classe dell'eroe (Guerriero, Ladro, Mago) e il suo nome.
- **Carica partita**: si sceglie uno dei 3 slot. Ogni slot mostra il contenuto (eroe, livello, vita) oppure "vuoto".
- **Esci**.

## Combattimento a turni
Durante il proprio turno il giocatore può:

| Azione | Effetto |
|---|---|
| ⚔️ **Attacca** | Attacco base della classe (corpo a corpo o magia) |
| 🔥 **Speciale** | Colpo potente che ignora la difesa. Dopo l'uso va in ricarica per 3 turni |
| 🧪 **Cura** | Beve una pozione (+30 HP, mai oltre il massimo). Disponibile solo se ferito e con pozioni rimaste |
| 💾 **Salva** | Salva la partita in uno slot |
| 🔄 **Nuova partita** | Ricomincia scegliendo un nuovo eroe |

Dopo ogni azione offensiva o di cura il nemico risponde (con un breve ritardo per la leggibilità). I pulsanti si abilitano e disabilitano in base allo stato: per esempio la cura è disattivata a vita piena o senza pozioni, la speciale mostra i turni di ricarica rimanenti.

## Regole di combattimento

| Attacco | Formula | Critico |
|---|---|---|
| Corpo a corpo | forza + d6 − difesa (minimo 5) | 6 sul dado: danno base raddoppiato |
| Magia | 2×forza + d12 − difesa/2 (minimo 10) | 12 sul dado: +50% |
| Mossa speciale | forza + 15 + d20, ignora la difesa | sempre |

## Classi

| Classe | Vita | Forza | Difesa | Attacco base | Giocabile |
|---|---|---|---|---|---|
| Guerriero | 100 | 12 | 8 | Corpo a corpo | sì |
| Ladro | 85 | 14 | 5 | Corpo a corpo | sì |
| Mago | 90 | 10 | 3 | Magia | sì |
| Golem | 130 | 11 | 12 | Corpo a corpo | no (solo nemico) |

## Progressione
La campagna standard ha 3 livelli: **Malekith** (mago), **Roccia** (golem) e **Arthur Oscuro** (guerriero). Superando un livello l'eroe recupera 25 HP e la mossa speciale si ricarica. Vincendo l'ultimo livello si vince la partita; se la vita dell'eroe arriva a zero è Game Over.

## Narrazione
Ogni personaggio ha battute proprie per l'ingresso nell'arena, per i colpi critici, per la salute bassa (sotto il 30%, annunciata una volta sola) e per la vittoria. Tutto compare nella cronologia della battaglia.

## Salvataggio
La partita si può salvare in 3 slot durante il proprio turno. Vengono salvati eroe, livello, vita del nemico, pozioni e ricarica della speciale: caricando si riprende esattamente dal punto in cui si era.
