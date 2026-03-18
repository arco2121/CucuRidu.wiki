Roba per chi vuole capire come funziona il gioco sotto il cofano — contribuire, fare un fork, o semplicemente soddisfare la propria curiosità morbosa.
Nota che cambierà sicuramente con il tempo

---

## Stack

| Layer | Tecnologia |
|-------|-----------|
| Runtime | Node.js ≥18 |
| HTTP Server | Express 5 |
| WebSocket | Socket.IO 4 |
| Template Engine | EJS (server-side + client-side) |
| Sessioni | express-session + JWT (jsonwebtoken) |
| CSS | Custom, CSS variables — zero framework, zero dipietà |
| Deploy | Docker → Render / HuggingFace Spaces |

---

## Struttura delle directory

```
CucuRidu/
├── app.js                        # Entry point — sceglie single/cluster mode
├── application/
│   ├── single.js                 # Crea Express app, Socket.IO server, sessione
│   └── configurations.js         # Tutte le route HTTP e gli handler Socket.IO
├── include/
│   ├── cards/
│   │   ├── standard/             # frasi.json, completamenti.json
│   │   ├── melanie_martinez/
│   │   └── cinesi_xxx/
│   ├── names/
│   │   └── names.json            # Lista nomi e aggettivi per username casuali
│   └── script/
│       ├── Stanza.js             # Classe Stanza — stato e logica della partita
│       ├── Giocatore.js          # Classe Giocatore — dati e mazzo del giocatore
│       ├── Mazzo.js              # Classe Mazzo — gestione carte, shuffle, cache
│       ├── Session.js            # Classe Session — JWT + express-session
│       └── generazione.js        # Utility: generateId, generateName, generatePfp
├── public/
│   ├── assets/                   # Immagini, audio, font, pfp
│   ├── fragments/                # Template EJS parziali per il client
│   ├── script/                   # JS client
│   └── style/                    # CSS per pagina
├── views/                        # Template EJS full-page (server-side)
└── ignore/                       # Script di sviluppo, file raw (non deployati)
```

---

## Logica di stato (`Stanza.js`)

Ogni partita è gestita da un'istanza della classe `Stanza`. Lo stato avanza così:

```
WAIT → CHOOSING_CARDS → CHOOSING_WINNER → WAIT → ... → END
```

| Stato | Quando |
|-------|--------|
| `WAIT` | Lobby o attesa tra round |
| `CHOOSING_CARDS` | I giocatori stanno scegliendo le carte |
| `CHOOSING_WINNER` | L'interrogante sceglie la risposta migliore |
| `END` | Partita terminata, stanza in dismissione |

---

## Gestione sessioni

Il sistema usa una doppia strategia per mantenere la sessione durante i refresh — perché la connessione cade sempre nel momento peggiore e lo sappiamo:

1. **express-session** — cookie HTTP standard, funziona se il browser mantiene i cookie
2. **JWT fallback** — token salvato in `localStorage` come `cucuRiduSettings.savingToken`, aggiunto automaticamente come query param `?token=...` nelle redirect

Il token viene invalidato dal server quando il giocatore lascia volontariamente la stanza tramite `/deleteGameReference`.

---

## Route HTTP

| Metodo | Path | Descrizione |
|--------|------|-------------|
| GET | `/` | Home page |
| GET | `/partecipaStanza` | Join flow — form o redirect con dati già compilati |
| GET | `/partecipaStanza/:codice` | Link diretto con codice stanza pre-compilato |
| GET | `/creaStanza` | Crea stanza flow |
| GET | `/game` | Pagina di gioco (lobby) |
| GET | `/creaMazzo` | Tool per convertire TXT in JSON |
| GET | `/error` | Pagina di errore |
| POST | `/generateInfo` | Genera nome + pfp casuali |
| POST | `/doRoomExists` | Verifica se una stanza esiste ed è ancora attiva |
| POST | `/saveGameReference` | Salva userId + stanzaId in sessione |
| POST | `/deleteGameReference` | Invalida la sessione di gioco |
| POST | `/createPack` | Converte array di testo in JSON mazzo validato |

---

## Eventi Socket.IO

### Client → Server

| Evento | Payload | Descrizione |
|--------|---------|-------------|
| `creaStanza` | `{ username, pfp }` | Crea una nuova stanza |
| `partecipaStanza` | `{ id, username, pfp }` | Entra in una stanza esistente |
| `iniziaTurno` | `{ id }` | Avvia il round — solo l'interrogante |
| `inviaRisposta` | `{ id, indexCarte[] }` | Invia gli indici delle carte scelte dalla mano |
| `scegliVincitore` | `{ id, vincitore }` | L'interrogante sceglie chi ha vinto |
| `terminaPartita` | `{ id }` | Forza la fine della partita — solo il Master |
| `lasciaStanza` | `{ id, giocatore? }` | Esce dalla stanza, opzionalmente espelle un altro giocatore |
| `aggiungiMazzo` | `{ id, packs[] }` | Aggiunge mazzi alla partita prima del primo round |
| `aggiornaAttesa` | `{ stanzaId }` | Richiede aggiornamento lista giocatori in lobby |
| `listaGiocatori` | `{ stanzaId }` | Richiede lista per il menu di pausa |
| `aggiornaAttesaRisposta` | `{ stanzaId }` | Richiede progressi delle risposte nel round corrente |

### Server → Client

| Evento | Payload | Descrizione |
|--------|---------|-------------|
| `confermaStanza` | `{ reference, stanzaId, primoRound, interroghi }` | Conferm dell'ingresso in stanza |
| `aggiornamentoAttesa` | `{ numeroGiocatori, minimoGiocatori, giocatori[] }` | Update lista in lobby |
| `roundIniziato` | `{ chiStaInterrogando, domanda, reference }` | Inizio round — distribuisce domanda e carte |
| `rispostaRegistrata` | — | Conferma che la risposta è stata registrata correttamente |
| `aggiornamentoAttesaRisposta` | `{ numeroGiocatori, giocatori[] }` | Progressi risposte nel round corrente |
| `sceltaVincitore` | `{ risposte[], domanda, chiInterroga, reference }` | Invia le risposte anonime all'interrogante |
| `fineTurno` | `{ vincitore, domanda, risposte, reference }` | Mostra il risultato del round a tutti |
| `partitaTerminata` | `{ classifica[] }` | Classifica finale — momento di gloria o vergogna |
| `stanzaChiusa` | — | La stanza non esiste più |
| `stanzaLasciata` | — | Il giocatore corrente è stato rimosso dalla stanza |
| `mazzoAggiunto` | — | Conferma aggiunta mazzo riuscita |
| `mazzoErrore` | `{ message }` | Errore nella validazione del mazzo |
| `aspettaAltri` | `{ message }` | Non ci sono abbastanza giocatori per avviare |
| `impossibileAggiungersi` | `{ message }` | La stanza è piena o la partita è già iniziata |

---

## Rendering lato client (Fragment System)

Il gioco usa un sistema di **rendering dinamico** basato su EJS client-side. Ogni schermata di gioco è un **fragment** — un template `.ejs` in `public/fragments/`. Quando cambia lo stato della partita, viene rimpiazzato solo il fragment dentro `#landpoint`, non tutta la pagina.

La funzione `renderFragment(container, pageName, params)` in `globalConfig.js`:

1. Scarica il template `.ejs` via fetch (con cache in memoria, quindi solo la prima volta costa)
2. Lo processa con `ejs.render()` client-side tramite `ejs.js` bundlato
3. Estrae e valuta gli `<script>` contenuti nel template
4. Inietta l'HTML risultante nel container target

Questo permette di aggiornare l'interfaccia senza interrompere la connessione WebSocket — che sarebbe un bel problema.

---

## Cache dei mazzi

La classe `Mazzo` mantiene una cache in memoria (`packsCache`) di tutti i mazzi letti da disco. Al primo utilizzo di un mazzo i file JSON vengono letti dal filesystem e messi in cache. Le partite successive servono il mazzo dalla memoria senza toccare il disco.

---

## Pulizia automatica delle stanze

Il server esegue un `setInterval` periodico che chiama `Stanza.pulisciStanza()`. Questa funzione rimuove le stanze in stato `END` o quelle rimaste completamente vuote, libera dalla memoria i dati dei giocatori passati e notifica via Socket.IO i client ancora connessi.

Previene memory leak nel caso di disconnessioni anomale, partite abbandonate e tutte le altre cose brutte che succedono in produzione.