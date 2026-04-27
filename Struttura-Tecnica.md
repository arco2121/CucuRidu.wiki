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
├── app.js
├── build.js                             # Build script: transpila JS (Babel+esbuild) e compila CSS (PostCSS)
├── postcss.config.js
├── application/
│   ├── single.js
│   ├── cluster.js
│   ├── configurations/
│   │   ├── appConfig.js
│   │   ├── serverConfig.js
│   │   └── clusterExtensions.js
│   ├── database/
│   │   └── dump.sql
│   └── include/
│       ├── cards/
│       │   ├── standard/
│       │   ├── melanie_martinez/
│       │   ├── safe/
│       │   └── cinesi_xxx/
│       ├── names/
│       │   └── names.json
│       └── script/
│           ├── Stanza.js
│           ├── Giocatore.js
│           ├── Mazzo.js
│           ├── Session.js
│           ├── generazione.js
│           ├── ClusterStanze.js
│           ├── ClusterMap.js
│           └── ClusterSet.js
├── public/
│   ├── assets/
│   ├── fragments/
│   │   ├── wait.ejs
│   │   ├── choosingCards.ejs
│   │   ├── waitWinner.ejs
│   │   ├── chooseWinner.ejs
│   │   ├── showWinner.ejs
│   │   ├── endGame.ejs
│   │   ├── header.ejs
│   │   └── components/
│   │       ├── giocatoreRow.ejs
│   │       ├── giocatorePauseRow.ejs
│   │       └── chatMessages.ejs          # Righe del log chat in-game
│   ├── script/
│   │   ├── config/
│   │   │   ├── globalConfig.js           # renderFragment, fillBlanks, utilities
│   │   │   ├── colorConfig.js            # Tema colori randomico a ogni partita
│   │   │   ├── eventsConfig.js           # Custom events (pannelli, loading, ecc.)
│   │   │   ├── midleChecks.js            # Controllo token JWT da localStorage
│   │   │   ├── registerWorker.js         # Registrazione Service Worker PWA
│   │   │   ├── translationConfig.js      # Traduzione automatica DOM via Translation API
│   │   │   └── worker.js                 # Service Worker — cache offline + push notifications
│   │   ├── external/
│   │   │   ├── ejs.js                    # EJS bundlato per uso client-side
│   │   │   └── polyfill.js               # Polyfill per browser legacy
│   │   ├── fragments/
│   │   │   ├── header.js                 # Loader/executor degli script nei fragment
│   │   │   ├── wait.js
│   │   │   ├── choosingCards.js
│   │   │   ├── waitWinner.js
│   │   │   ├── chooseWinner.js
│   │   │   ├── showWinner.js
│   │   │   └── endGame.js
│   │   ├── game/
│   │   │   ├── GiocatoreInterface.js     # Classe client-side del giocatore
│   │   │   ├── socketEvents.js           # Socket.IO client + gestione eventi di gioco
│   │   │   ├── socketController.js       # Socket.IO delegato a Web Worker (fallback inline)
│   │   │   └── socketVoice.js            # Voce in-game via WebRTC + SimplePeer
│   │   └── views/
│   │       ├── components/
│   │       │   ├── audioManager.js       # BGM + suoni + vibrazione
│   │       │   ├── chatMenu.js           # Chat in-game (render + invio messaggi)
│   │       │   ├── connectionManager.js  # Gestione stato connessione (online/offline)
│   │       │   ├── loadScreen.js         # Loading screen animata
│   │       │   ├── notificationsManager.js # Push notifications + permessi
│   │       │   ├── optionsPanel.js       # Pannello opzioni
│   │       │   ├── packsPanel.js         # Selezione e caricamento mazzi
│   │       │   └── pauseMenu.js          # Menu di pausa
│   │       ├── index.js
│   │       ├── join.js
│   │       ├── profile.js
│   │       ├── lobby.js
│   │       ├── createPacks.js
│   │       ├── error.js
│   │       └── offline.js
│   └── style/
├── views/
│   ├── header.ejs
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
│       ├── chatMenu.ejs                  # Menu chat in-game
│       ├── connectionManager.ejs
│       ├── legacyManager.ejs             # Carica polyfill e CoreJS sui browser legacy
│       ├── manageBack.ejs
│       └── clearDom.ejs
└── ignore/
    ├── scratch/
    └── hosting/cucuridu.web.app/
```

---

## Route HTTP

| Metodo | Path | Descrizione |
|--------|------|-------------|
| GET | `/` | Home page |
| GET | `/home`, `/index` | Redirect a `/` |
| GET | `/partecipaStanza` | Join flow — form o redirect con dati già compilati |
| GET | `/partecipaStanza/:codice` | Link diretto con codice stanza pre-compilato |
| GET | `/creaStanza` | Crea stanza flow |
| GET | `/game` | Pagina di gioco (lobby) |
| GET | `/creaMazzo` | Tool per convertire TXT in JSON |
| GET | `/offline` | Pagina offline (PWA fallback) |
| GET | `/worker` | Serve il Service Worker con header corretti (`Service-Worker-Allowed: /`) |
| GET | `/sitemap` | Sitemap XML compressa (gzip) |
| GET | `/qrCode` | Genera QR code SVG parametrizzato (url, size, radius, padding, filler, quality) |
| GET | `/error` | Pagina di errore |
| HEAD | `/ping` | Health check usato dalla landing page Firebase |
| POST | `/generateInfo` | Genera nome + pfp casuali |
| POST | `/doRoomExists` | Verifica se una stanza esiste ed è ancora attiva |
| POST | `/saveGameReference` | Salva userId + stanzaId in sessione, restituisce JWT fallback |
| POST | `/deleteGameReference` | Invalida la sessione di gioco |
| POST | `/createPack` | Converte array di testo in JSON mazzo validato con hash SHA-256 |

Le route seguenti sono disponibili solo in modalità **cluster** (con `clusterExtensions.js`):

| Metodo | Path | Descrizione |
|--------|------|-------------|
| POST | `/registraNotifica` | Salva una sottoscrizione push su Supabase |
| POST | `/eliminaNotifica` | Rimuove una sottoscrizione push |
| POST | `/inviaBroadcast` | Invia una notifica push a tutti gli iscritti |
| POST | `/inviaSingola` | Invia una notifica push a un client specifico |
| POST | `/ottieniClientId` | Genera un ID univoco per il client (usato per le push) |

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
| `aggiornaChat` | `{ stanzaId }` | Richiede lo stato aggiornato della chat (render completo) |
| `messaggioChat` | `{ id, message }` | Invia un messaggio in chat |
| `webrtcOfferta` | `{ targetSocketId, signal }` | Offerta WebRTC verso un peer |
| `webrtcRisposta` | `{ callerSocketId, signal }` | Risposta WebRTC a un peer |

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
| `partitaTerminata` | `{ classifica[] }` | Classifica finale |
| `stanzaChiusa` | — | La stanza non esiste più |
| `stanzaLasciata` | — | Il giocatore corrente è stato rimosso dalla stanza |
| `mazzoAggiunto` | — | Conferma aggiunta mazzo riuscita |
| `mazzoErrore` | `{ message }` | Errore nella validazione del mazzo |
| `aspettaAltri` | `{ message }` | Non ci sono abbastanza giocatori per avviare |
| `impossibileAggiungersi` | `{ message }` | La stanza è piena o la partita è già iniziata |
| `errore` | `{ message }` | Errore generico server-side |
| `segnaleAudio` | `{ socketId, playerId }` | Segnala ai client la presenza di un socket (usato per WebRTC e audio) |
| `aggiornamentoChat` | `{ chat[], renderAll }` | Aggiornamento chat — `renderAll` indica se fare re-render completo o solo append |
| `webrtcRiceviOfferta` | `{ signal, callerId }` | Offerta WebRTC ricevuta da un peer |
| `webrtcRiceviRisposta` | `{ signal, responderSocketId }` | Risposta WebRTC ricevuta da un peer |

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

Gli script dei fragment vengono eseguiti in un contesto isolato tramite `new Function`, con `fromFragments` iniettato come scope locale. Questo previene conflitti tra fragment diversi e permette di accedere ai dati del server senza variabili globali spurie.

---

## Socket e Web Worker

Il client Socket.IO è gestito da `socketEvents.js`, che delega la connessione a `socketController.js` eseguito come **Web Worker** quando disponibile. Se il browser non supporta i Web Worker (o il worker va in errore), si fa fallback alla connessione diretta in-page. Questo schema mantiene il thread principale libero durante la gestione degli eventi WebSocket.

---

## Voce in-game (WebRTC)

`socketVoice.js` implementa comunicazione audio peer-to-peer tramite **SimplePeer** (wrapper su WebRTC). Quando la lista giocatori si aggiorna, il client tenta di stabilire connessioni audio con tutti i peer online. Il segnaling passa per il server Socket.IO tramite gli eventi `webrtcOfferta` / `webrtcRisposta`. Il microfono si può mutare tramite `toggleMute()`.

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

---

## Traduzione automatica

`translationConfig.js` sfrutta la **Translation API** sperimentale (Chrome) per tradurre il DOM in-page nella lingua del browser. La funzione `translateDom()` cammina l'albero dei nodi testuali e traduce in parallelo. È disabilitata di default e attivabile dalle Opzioni; se l'API non è disponibile il pulsante viene disabilitato automaticamente.