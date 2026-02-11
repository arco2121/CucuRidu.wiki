# Logica di Gioco

## Stati della Stanza

```
WAIT (1) → CHOOSING_CARDS (2) → CHOOSING_WINNER (3) → WAIT (1) → ...
                                                              └→ END (4)
```

| Stato | Valore | Significato |
|---|---|---|
| `WAIT` | 1 | Lobby / in attesa tra round |
| `CHOOSING_CARDS` | 2 | I giocatori scelgono le carte risposta |
| `CHOOSING_WINNER` | 3 | L'interrogante sceglie la risposta vincente |
| `END` | 4 | Partita terminata |

## Flusso di una partita

1. **Creazione stanza** — il master crea la stanza, gli altri si uniscono
2. **Avvio round** — il master (o l'interrogante corrente) chiama `iniziaTurno`
3. **Raccolta risposte** — tutti i non-interroganti inviano le proprie carte
4. **Scelta vincitore** — quando tutti hanno risposto, l'interrogante sceglie
5. **Fine turno** — i punti vengono aggiornati, si riparte dal punto 2
6. **Fine partita** — quando i round si esauriscono (o il master forza la fine)

## Moduli principali

### Stanza.js

La classe centrale. Gestisce l'intero ciclo di vita di una partita.

| Metodo | Ritorna | Descrizione |
|---|---|---|
| `aggiungiGiocatore(username, memory)` | `Giocatore \| false` | Aggiunge un giocatore in fase WAIT |
| `iniziaTurno(chiStaChiedendo)` | `round \| classifica \| false` | Avvia un round (o termina la partita se è l'ultimo) |
| `aggiungiRisposta(id, ...indexCarte)` | `[domanda, risposte, chi] \| true \| false` | Registra la risposta; quando tutti hanno risposto restituisce i dati per la scelta |
| `scegliVincitore(chiStaChiedendo, indice)` | `[id, username, domanda, risposte] \| false` | Assegna il punto e prepara il round successivo |
| `terminaPartita()` | `Giocatore[]` | Forza la fine e restituisce la classifica |

### Giocatore.js

| Proprietà / Metodo | Descrizione |
|---|---|
| `id` | ID univoco a 32 caratteri |
| `username` | Nome visualizzato |
| `punti` | Punti accumulati |
| `aggiungiMano(...carte)` | Aggiunge carte alla mano |
| `prendiMano(...indexCarte)` | Rimuove e restituisce le carte agli indici dati |

### Mazzo.js

| Metodo | Descrizione |
|---|---|
| `aggiungiCarte(...carte)` | Appende carte all'array interno |
| `shuffle()` | Mescola le carte |
| `prendiCarte(n)` | Rimuove e restituisce le prime `n` carte |
| `prendiCarteByIndex(...idx)` | Rimuove e restituisce le carte agli indici dati |
| `Mazzo.unisciMazzi(...mazzi)` | *(static)* Unisce più mazzi in uno nuovo |
