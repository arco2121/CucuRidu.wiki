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
├── app.js                               # Entry point — sceglie single/cluster mode
├── application/
│   ├── single.js                        # Crea Express app, Socket.IO server, sessione
│   ├── cluster.js                       # Variante cluster con Supabase + PostgreSQL
│   ├── configurations/
│   │   ├── appConfig.js                 # Tutte le route HTTP
│   │   ├── serverConfig.js              # Tutti gli handler Socket.IO
│   │   └── clusterExtensions.js        # Pulizia periodica stanze (cluster only)
│   ├── database/
│   │   └── dump.sql                     # Schema DB per deploy su Supabase
│   └── include/
│       ├── cards/
│       │   ├── standard/                # frasi.json, completamenti.json
│       │   ├── melanie_martinez/
│       │   └── cinesi_xxx/
│       ├── names/
│       │   └── names.json               # Lista nomi e aggettivi per username casuali
│       └── script/
│           ├── Stanza.js                # Classe Stanza — stato e logica della partita
│           ├── Giocatore.js             # Classe Giocatore — dati e mazzo del giocatore
│           ├── Mazzo.js                 # Classe Mazzo — gestione carte, shuffle, cache
│           ├── Session.js               # Classe Session — JWT + express-session
│           ├── generazione.js           # Utility: generateId, generateName, generatePfp
│           ├── ClusterStanze.js         # Map asincrona delle stanze su Supabase
│           ├── ClusterMap.js            # Map generica su Supabase
│           └── ClusterSet.js           # Set generico su Supabase
├── public/
│   ├── assets/                          # Immagini, audio, font, pfp
│   ├── fragments/                       # Template EJS parziali per il client
│   │   ├── wait.ejs
│   │   ├── choosingCards.ejs
│   │   ├── waitWinner.ejs
│   │   ├── chooseWinner.ejs
│   │   ├── showWinner.ejs
│   │   ├── endGame.ejs
│   │   ├── header.ejs                   # Wrapper client-side per i fragment
│   │   └── components/
│   │       ├── giocatoreRow.ejs
│   │       └── giocatorePauseRow.ejs
│   ├── script/
# Socket.IO client + gestione eventi
│   │   ├── lobbyController.js
│   │   ├── lobbyEvents.js
│   │   ├── GiocatoreInterface.js        # Classe client-side del giocatore
│   │   ├── index.js
│   │   ├── join.js
│   │   ├── profile.js
│   │   ├── lobby.js
│   │   ├── createPacks.js
│   │   └── config/
│   │       ├── globalConfig.js          # renderFragment, fillBlanks, utilities
│   │       ├── colorConfig.js           # Tema colori randomico a ogni partita
│   │       ├── eventsConfig.js          # Custom events (pannelli, loading, ecc.)
│   │       ├── midleChecks.js           # Controllo token JWT da localStorage
│   │       ├── serviceWorker.js         # PWA offline support
│   │       └── ejs.js                   # EJS bundlato per uso client-side
│   └── style/                           # CSS per pagina
├── views/
│   ├── header.ejs                       # Layout base HTML
│   ├── index.ejs
│   ├── join.ejs
│   ├── profile.ejs
│   ├── lobby.ejs
│   ├── createPacks.ejs
│   ├── error.ejs
│   ├── offline.ejs
│   └── components/
│       ├── loadScreen.ejs
│       ├── audioManager.ejs
│       ├── optionsPanel.ejs
│       ├── packsPanel.ejs
│       ├── pauseMenu.ejs
│       ├── connectionManager.ejs
│       ├── manageBack.ejs
│       └── clearDom.ejs
└── ignore/                              # Script di sviluppo, file raw (non deployati)
    ├── scratch/
    │   ├── generateCards.js
    │   ├── generateAllCards.js
    │   ├── generateNames.js
    │   └── raw/                         # File .txt sorgente per carte e nomi
    └── hosting/cucuridu.web.app/        # Landing page Firebase (redirect verso i server)
```

---

## Modalità di avvio: Single vs Cluster

Il progetto supporta due modalità di esecuzione, controllate dalla variabile d'ambiente `USE_CLUSTER`.

### Single (`USE_CLUSTER=false`, default)

Tutto vive in memoria locale del processo Node. Le stanze sono una semplice `Map`, le sessioni usano `memorystore`. È la modalità usata in sviluppo locale e nei deploy su istanza singola (Render, HuggingFace).

### Cluster (`USE_CLUSTER=true`)

Pensata per deploy multi-istanza dove più processi Node devono condividere lo stato. Le differenze principali rispetto alla modalità single sono:

- **Stanze** — gestite da `ClusterStanze`, che estende `ClusterMap` e persiste tutto su una tabella Supabase. Ogni operazione di lettura/scrittura passa per il database.
- **Sessioni** — `connect-pg-simple` sostituisce `memorystore`, così le sessioni sopravvivono al riavvio del processo.
- **Socket.IO adapter** — viene usato `@socket.io/postgres-adapter` per sincronizzare gli eventi tra le istanze tramite PostgreSQL NOTIFY/LISTEN.
- **Generazione ID** — `ClusterSet` su Supabase sostituisce il `Set` locale per garantire unicità degli ID tra istanze diverse.
- **Pulizia stanze** — oltre al `setInterval` locale, viene chiamata periodicamente la funzione SQL `delete_old_stanze()` che rimuove dal database le stanze non aggiornate da più di un'ora.

Se il cluster fallisce l'inizializzazione (es. variabili d'ambiente mancanti), `app.js` fa fallback automatico alla modalità single.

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

Il numero totale di round è calcolato dinamicamente: si sommano le occorrenze (`_`) di tutte le frasi del mazzo e si divide per il numero di giocatori. Cambia ogni volta che un giocatore entra o esce.

---

## Gestione sessioni

Il sistema usa una doppia strategia per mantenere la sessione durante i refresh — perché la connessione cade sempre nel momento peggiore e lo sappiamo:

1. **express-session** — cookie HTTP standard, funziona se il browser mantiene i cookie
2. **JWT fallback** — token salvato in `localStorage` come `cucuRiduSettings.savingToken`, aggiunto automaticamente come query param `?token=...` nelle redirect

Il token viene invalidato dal server quando il giocatore lascia volontariamente la stanza tramite `/deleteGameReference`. Una blacklist interna con scadenza automatica impedisce il riuso di token già invalidati.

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
| GET | `/offline` | Pagina offline (PWA fallback) |
| GET | `/error` | Pagina di errore |
| HEAD | `/ping` | Health check usato dalla landing page Firebase |
| POST | `/generateInfo` | Genera nome + pfp casuali |
| POST | `/doRoomExists` | Verifica se una stanza esiste ed è ancora attiva |
| POST | `/saveGameReference` | Salva userId + stanzaId in sessione, restituisce JWT fallback |
| POST | `/deleteGameReference` | Invalida la sessione di gioco |
| POST | `/createPack` | Converte array di testo in JSON mazzo validato con hash SHA-256 |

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
| `confermaStanza` | `{ reference, stanzaId, primoRound, interroghi }` | Conferma dell'ingresso in stanza |
| `aggiornamentoAttesa` | `{ numeroGiocatori, minimoGiocatori, giocatori[] }` | Update lista in lobby |
| `listaGiocatoriAggiornamento` | `{ giocatori[] }` | Update lista nel menu di pausa |
| `roundIniziato` | `{ chiStaInterrogando, domanda, reference, stanza }` | Inizio round — distribuisce domanda e carte |
| `rispostaRegistrata` | — | Conferma che la risposta è stata registrata correttamente |
| `aggiornamentoAttesaRisposta` | `{ numeroGiocatori, giocatori[] }` | Progressi risposte nel round corrente |
| `sceltaVincitore` | `{ risposte[], domanda, chiInterroga, reference, stanza }` | Invia le risposte anonime all'interrogante |
| `fineTurno` | `{ vincitore, domanda, risposte, reference }` | Mostra il risultato del round a tutti |
| `partitaTerminata` | `{ classifica[] }` | Classifica finale — momento di gloria o vergogna |
| `stanzaChiusa` | — | La stanza non esiste più |
| `stanzaLasciata` | — | Il giocatore corrente è stato rimosso dalla stanza |
| `mazzoAggiunto` | — | Conferma aggiunta mazzo riuscita |
| `mazzoErrore` | `{ message }` | Errore nella validazione del mazzo |
| `aspettaAltri` | `{ message }` | Non ci sono abbastanza giocatori per avviare |
| `impossibileAggiungersi` | `{ message }` | La stanza è piena o la partita è già iniziata |
| `errore` | `{ message }` | Errore generico server-side |

---

## Rendering lato client (Fragment System)

Il gioco usa un sistema di **rendering dinamico** basato su EJS client-side. Ogni schermata di gioco è un **fragment** — un template `.ejs` in `public/fragments/`. Quando cambia lo stato della partita, viene rimpiazzato solo il fragment dentro `#landpoint`, non tutta la pagina.

La funzione `renderFragment(container, pageName, params)` in `globalConfig.js`:

1. Scarica il template `.ejs` via fetch (con cache in memoria, quindi solo la prima volta costa)
2. Lo processa con `ejs.render()` client-side tramite `ejs.js` bundlato
3. Estrae e valuta gli `<script>` contenuti nel template tramite il wrapper `fragments/header.ejs`
4. Inietta l'HTML risultante nel container target

Ogni fragment ha accesso a `fromFragments` (i params passati) e ai globali `socket`, `referenceGiocatore`, `referenceStanza`. Gli intervalli registrati tramite `fragmentInterval()` vengono automaticamente cancellati alla sostituzione del fragment, evitando memory leak.

Questo permette di aggiornare l'interfaccia senza interrompere la connessione WebSocket — che sarebbe un bel problema.

---

## Cache dei mazzi

La classe `Mazzo` mantiene una cache in memoria (`packsCache`) di tutti i mazzi letti da disco. Al primo utilizzo di un mazzo i file JSON vengono letti dal filesystem e messi in cache. Le partite successive servono il mazzo dalla memoria senza toccare il disco.

I mazzi personalizzati caricati dai giocatori non passano dal disco — vengono validati tramite hash SHA-256 incorporato nel JSON e usati direttamente in memoria.

---

## Pulizia automatica delle stanze

Il server esegue un `setInterval` periodico che chiama `Stanza.pulisciStanza()`. Questa funzione rimuove le stanze in stato `END` o quelle rimaste completamente vuote, libera dalla memoria i dati dei giocatori passati e notifica via Socket.IO i client ancora connessi.

In modalità cluster la pulizia avviene anche lato database tramite `delete_old_stanze()`, che rimuove le stanze non aggiornate da più di un'ora.

Previene memory leak nel caso di disconnessioni anomale, partite abbandonate e tutte le altre cose brutte che succedono in produzione.

---

## Disconnessione e riconnessione

Quando un giocatore si disconnette, il server non lo rimuove immediatamente dalla stanza. Aspetta un timeout configurabile (default: 1 minuto) prima di eliminarlo definitivamente. Durante questo intervallo il giocatore risulta `online: false` ma è ancora presente nella stanza.

La riconnessione sfrutta il middleware Socket.IO: se il client presenta `userId` e `stanzaId` validi negli `auth` della connessione, viene automaticamente reintegrato e riceve un aggiornamento dello stato corrente tramite `emitStatoStanza`.