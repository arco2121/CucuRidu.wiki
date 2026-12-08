Roba per chi vuole capire come funziona il gioco sotto il cofano — contribuire, fare un fork, o semplicemente soddisfare la propria curiosità morbosa.
Nota che cambierà sicuramente con il tempo. Aggiornata alla versione **1.8.2**.

---

## Stack

| Layer | Tecnologia |
|-------|-----------|
| Runtime | Node.js ≥18 (Docker e CI usano la 22) |
| HTTP Server | Express 5 |
| WebSocket | Socket.IO 4 |
| Template Engine | EJS (server-side + client-side) |
| Sessioni | express-session + JWT (jsonwebtoken) — store in RAM (single) o Postgres (cluster) |
| Database (solo cluster) | Supabase / Postgres, adapter `@socket.io/postgres-adapter` |
| Build | Babel + esbuild (script legacy) e PostCSS (CSS) |
| CSS | Custom, CSS variables — zero framework, zero dipietà |
| App mobile | Capacitor 8 (Android + iOS) |
| App desktop | Electron + `ws` |
| Deploy | Docker → Render / HuggingFace Spaces, portale su Firebase Hosting |

---

## Tre modi di far girare il gioco

| Modalità | Come si attiva | Dove vivono stanze e sessioni |
|----------|----------------|-------------------------------|
| **Single** | Default | In RAM del processo (`SingleStanze`, `MemoryStore`). Si perdono al riavvio |
| **Cluster** | `USE_CLUSTER=true` + variabili `DATABASE_*` | Su Supabase/Postgres (`ClusterStanze`, `ClusterMap`, `ClusterSet`): più istanze possono servire la stessa partita. Se all'avvio il cluster fallisce si ricade in single |
| **LAN** | App Android / iOS / desktop | Il server gira **dentro l'app**: gli stessi `appConfig.js` e `serverConfig.js` sono impacchettati in un bundle (`mobile/lan_engine_entry.js` → `public/script/lan/lanEngine.bundle.js`) e collegati a un server HTTP (porta 3000) e WebSocket (porta 3001) nativo — `LanServerPlugin` su Android/iOS, `desktop/main.js` su Electron. `lanBridge.js` fa da ponte tra la UI e il motore |

`app.js` sceglie la modalità, imposta la porta (casuale in locale, **7860** con `ON_PLATFORM=true`) e installa un paracadute su `unhandledRejection` / `uncaughtException`, così un errore dentro un handler non fa cadere tutta la partita. Esiste anche una costante `manutenzione` che, se messa a `true`, risponde 503 a tutte le pagine.

---

## Struttura delle directory

```
CucuRidu/
├── app.js                               # Entry point: carica .env, sceglie single/cluster
├── build_web.js                         # Transpila JS (Babel+esbuild) e CSS (PostCSS) in public/dist per i browser legacy
├── build_local.js                       # Genera il bundle offline (mobile/www) per app mobile e desktop
├── postcss.config.js
├── Dockerfile
├── .envXample                           # Variabili d'ambiente di default
├── README_HF.md                         # README usato sullo Space di HuggingFace
├── .github/workflows/                   # Render, HuggingFace, Firebase, Release
├── application/
│   ├── single.js                        # Server in modalità single
│   ├── cluster.js                       # Server in modalità cluster
│   ├── configurations/
│   │   ├── appConfig.js                 # Route HTTP (Express)
│   │   ├── serverConfig.js              # Eventi Socket.IO
│   │   └── clusterExtensions.js         # Pulizie periodiche (stanze e memory) del cluster
│   ├── database/
│   │   ├── dump.sql                     # Schema Supabase
│   │   └── migrazione_*.sql             # Migrazioni (custom_ids, disconnessioni, segnalazioni, suggerimenti, cleanup_memory)
│   └── include/
│       ├── cards/                       # JSON dei mazzi, una cartella per mazzo
│       │   ├── standard/  safe/  barbainventori/  cinesi_xxx/
│       │   └── famiglia_disfunzionale/  lana/  melanie_martinez/  speciale_dnd/
│       ├── names/
│       │   └── names.json               # Nomi e aggettivi per i nomi casuali
│       └── script/
│           ├── Stanza.js                # Logica di una partita
│           ├── Giocatore.js
│           ├── Mazzo.js                 # Mazzi, validazione e firma
│           ├── Session.js               # Sessioni, JWT, customId
│           ├── Segnalazioni.js          # Archivio segnalazioni e suggerimenti
│           ├── SingleStanze.js          # Stanze in RAM
│           ├── ClusterStanze.js         # Stanze su Supabase
│           ├── ClusterMap.js
│           ├── ClusterSet.js
│           ├── concorrenza.js           # Lock e NESSUNA_MODIFICA
│           └── generazione.js           # ID, nomi, pfp, icone, conversione TXT → mazzo
├── public/
│   ├── assets/                          # Immagini, audio, colors.json, pfps, icone, copertine mazzi
│   ├── manifest.json                    # PWA
│   ├── fragments/                       # Schermate di gioco (EJS client-side)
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
│   │       └── chatMessages.ejs         # Righe del log chat in-game
│   ├── script/
│   │   ├── config/
│   │   │   ├── globalConfig.js          # renderFragment, fillBlanks, marcatori, utilities
│   │   │   ├── colorConfig.js           # Tema colori randomico a ogni partita
│   │   │   ├── eventsConfig.js          # Custom events (pannelli, loading, ecc.)
│   │   │   ├── midleChecks.js           # Token JWT e codice personale da localStorage, impostazioni
│   │   │   ├── registerWorker.js        # Registrazione Service Worker PWA
│   │   │   └── worker.js                # Service Worker — cache offline
│   │   ├── external/
│   │   │   ├── ejs.js                   # EJS bundlato per uso client-side
│   │   │   └── polyfill.js              # Polyfill per browser legacy
│   │   ├── fragments/                   # Script dei fragment (header.js li carica ed esegue)
│   │   ├── game/
│   │   │   ├── GiocatoreInterface.js    # Classe client-side del giocatore
│   │   │   ├── socketEvents.js          # Socket.IO client + gestione eventi di gioco
│   │   │   ├── socketController.js      # Socket.IO delegato a Web Worker (fallback inline)
│   │   │   └── socketVoice.js           # Voce WebRTC — DISATTIVATA, vedi sotto
│   │   ├── lan/
│   │   │   ├── lanBridge.js             # Ponte UI ↔ server nativo/embedded in modalità LAN
│   │   │   └── lanEngine.bundle.js      # Motore di gioco impacchettato (generato)
│   │   └── views/
│   │       ├── components/
│   │       │   ├── audioManager.js      # BGM + suoni + vibrazione
│   │       │   ├── chatMenu.js          # Chat in-game
│   │       │   ├── clearDom.js
│   │       │   ├── connectionManager.js # Stato connessione (online/offline)
│   │       │   ├── loadScreen.js        # Loading screen animata
│   │       │   ├── manageBack.js        # Gestione del tasto indietro
│   │       │   ├── optionsPanel.js      # Opzioni (musica, suoni, vibrazione)
│   │       │   ├── packsPanel.js        # Selezione e caricamento mazzi
│   │       │   ├── pauseMenu.js         # Menu di pausa (lista giocatori, caccia)
│   │       │   ├── pfpLightbox.js
│   │       │   ├── segnalaPanel.js      # Pannello "Segnala"
│   │       │   └── suggerisciPanel.js   # Pannello "Suggerisci"
│   │       ├── index.js  join.js  profile.js  lobby.js
│   │       ├── createPacks.js  error.js  offline.js
│   │       └── syncIDToken.js           # Sincronizza il codice personale tra i domini dei vari server (postMessage)
│   └── style/
├── views/                               # Pagine EJS server-side
│   ├── header.ejs  simpleHeader.ejs
│   ├── index.ejs  join.ejs  profile.ejs  lobby.ejs
│   ├── createPacks.ejs  error.ejs  offline.ejs
│   └── components/                      # audioManager, chatMenu, connectionManager, legacyManager,
│                                        # loadScreen, optionsPanel, packsPanel, pauseMenu,
│                                        # pfpLightbox, segnalaPanel, suggerisciPanel
├── mobile/                              # Capacitor: android/, ios/, build_apk.js, build_ios.js, build_lan_engine.js
├── desktop/                             # Electron: main.js, preload.js
└── ignore/
    ├── scratch/                         # Script e sorgenti dei dati (carte, nomi)
    │   ├── generateAllCards.js          # TXT → JSON dei mazzi
    │   ├── generateNames.js             # CSV → names.json
    │   └── raw/{cards,names}/
    └── hosting/cucuridu/                # Portale Firebase (smista sul server sveglio)
```

---

## Costanti di gioco

| Cosa | Valore | Dove |
|------|--------|------|
| Giocatori minimi | 2 | `Stanza` (`minimoGiocatori`) |
| Carte in mano | 13 | `Stanza.CARTE_IN_MANO` |
| Completamenti minimi (totale dei mazzi scelti) | 20 | `Mazzo.MINIMO_COMPLETAMENTI` |
| Codice stanza | 6 lettere maiuscole | `generateId(6)` |
| ID giocatore | 32 caratteri | `generateId(32)` |
| Round totali | `floor(somma degli spazi vuoti di tutte le frasi / giocatori)` | `Stanza.numeroRound` |
| Stati della stanza | `WAIT`=1, `CHOOSING_CARDS`=2, `CHOOSING_WINNER`=3, `END`=4 | `StatoStanza` |

Ciclo di una stanza: `WAIT` → (l'interrogante preme Inizia/Continua) → `CHOOSING_CARDS` → (hanno risposto tutti) → `CHOOSING_WINNER` → (l'interrogante sceglie) → di nuovo `WAIT`. Si finisce in `END` quando il Master preme Termina o quando il contatore dei round raggiunge il totale.

Nota: in `WAIT` il server non distingue tra "lobby", "sto guardando chi ha vinto" e "schermata finale": sono la stessa cosa per lui. Per questo la risincronizzazione (sotto) considera valide tutte e tre.

---

## Route HTTP

| Metodo | Path | Descrizione |
|--------|------|-------------|
| GET | `/` | Home page. Se il giocatore ha già una stanza aperta lo rimanda in partita |
| GET | `/home`, `/index` | Redirect a `/` |
| GET | `/partecipaStanza` | Join flow — form o redirect con dati già compilati |
| GET | `/partecipaStanza/:codice` | Link diretto con codice stanza pre-compilato |
| GET | `/creaStanza` | Crea stanza flow |
| GET | `/game` | Pagina di gioco (lobby). Senza sessione valida rimanda a `/` |
| GET | `/creaMazzo` | Tool per convertire TXT in JSON |
| GET | `/offline` | Pagina offline (PWA fallback) |
| GET | `/worker` | Serve il Service Worker con header corretti (`Service-Worker-Allowed: /`) |
| GET | `/sitemap` | Sitemap XML compressa (gzip) |
| GET | `/qrCode` | Genera QR code SVG parametrizzato (`url`, `size`, `radius`, `padding`, `background`, `filler`, `quality`) |
| GET | `/error` | Pagina di errore (`?alreadyConnected=...` → 420) |
| GET | `/ping`, `/health` | Health check: risponde `{ ok, hasRoom }`. Con `?room=CODICE` dice se quella stanza esiste su questo server. Sta **prima** del middleware di sessione, quindi non crea sessioni vuote. Lo usa il portale Firebase per scegliere il server |
| GET | `/segnalazioni?chiave=...` | Elenco di segnalazioni e suggerimenti dei giocatori. Esiste solo se `SEGNALAZIONI_KEY` è impostata, altrimenti redirect a `/error` |
| POST | `/segnalazioni/segna` | Segna (o smarca) una segnalazione come risolta. Corpo: `{ chiave, id, risolta }` |
| POST | `/generateInfo` | Genera nome + pfp casuali |
| POST | `/doRoomExists` | Verifica se una stanza esiste ed è ancora attiva (non `END`) |
| POST | `/checkActiveGame` | Dice se il giocatore ha una partita in corso e, in caso, l'URL a cui rimandarlo |
| POST | `/saveGameReference` | Salva `userId` + `stanzaId` in sessione, restituisce il JWT di fallback |
| POST | `/deleteGameReference` | Invalida la sessione di gioco |
| POST | `/createPack` | Converte i blocchi di testo in JSON mazzo validato, con hash SHA-256 |

Qualsiasi altro path finisce in redirect a `/error`; un errore non gestito dentro Express finisce nei log con lo stack e il giocatore riceve una pagina che lo riporta alla home.

L'identità del giocatore può arrivare in tre modi, in quest'ordine: cookie di sessione, **JWT** (`?token=...`) e **codice personale** (`customId`, detto anche `idToken`), passato come header `x-id-token` / `x-cucuridu-code`, come query `idToken` / `cucuriduCode` o nel body. Le notifiche push delle vecchie versioni (route `/registraNotifica`, `/inviaBroadcast`...) non esistono più.

---

## Eventi Socket.IO

### Handshake

Il client si connette passando in `auth` il token di validazione del server, `userId`, `stanzaId` e, se ce l'ha, il codice personale (`customId` / `idToken`). Il middleware del server risponde con un errore di connessione:

| Errore | Significato |
|--------|-------------|
| `INVALID_KEY` | Il token di validazione non coincide con quello del server (chiave cambiata o riavvio senza `JWTKEY`) |
| `SESSION_EXPIRED` | La stanza non esiste più o il giocatore ne è stato rimosso |

Sono gli unici due errori "definitivi": tutti gli altri sono problemi di rete e Socket.IO riprova da solo. Dopo qualche errore di trasporto consecutivo il client prova il failover su un altro nodo sano.

### Client → Server

| Evento | Payload | Descrizione |
|--------|---------|-------------|
| `creaStanza` | `{ username, pfp }` | Crea una nuova stanza |
| `partecipaStanza` | `{ id, username, pfp }` | Entra in una stanza in attesa |
| `iniziaTurno` | `{ id }` | Avvia il round — solo l'interrogante |
| `inviaRisposta` | `{ id, indexCarte[] }` | Invia gli indici delle carte scelte dalla mano (validati: tanti quanti gli spazi, interi, distinti, dentro la mano) |
| `scegliVincitore` | `{ id, vincitore }` | L'interrogante sceglie chi ha vinto |
| `terminaPartita` | `{ id }` | Forza la fine della partita — solo il Master |
| `lasciaStanza` | `{ id }` | Il giocatore esce **dalla stanza** (si può far uscire solo se stessi) |
| `cacciaGiocatore` | `{ id, giocatore }` | Il Master caccia un altro giocatore |
| `aggiungiMazzo` | `{ id, packs[] }` | Imposta i mazzi della partita prima del primo round (nomi di mazzi ufficiali e/o oggetti JSON firmati) |
| `aggiornaAttesa` | `{ stanzaId }` | Richiede aggiornamento lista giocatori in lobby |
| `listaGiocatori` | `{ stanzaId }` | Richiede lista per il menu di pausa |
| `aggiornaAttesaRisposta` | `{ stanzaId }` | Richiede i progressi delle risposte nel round corrente (risponde solo a chi chiede) |
| `aggiornaChat` | `{ stanzaId }` | Richiede lo stato aggiornato della chat (render completo) |
| `messaggioChat` | `{ id, message }` | Invia un messaggio in chat |
| `__sincronizza__` | `{ id, vista }` | Il client dice quale schermata sta mostrando; se non è coerente con lo stato della stanza il server gli rimanda lo stato vero |
| `segnala` | `{ id, elementi[], nota }` | Segnala carte sbagliate |
| `suggerisci` | `{ id, elementi[], nota }` | Propone frasi o completamenti nuovi |

### Server → Client

| Evento | Payload | Descrizione |
|--------|---------|-------------|
| `confermaStanza` | `{ reference, stanzaId, primoRound, interroghi }` | Conferma dell'ingresso in stanza |
| `aggiornamentoAttesa` | `{ numeroGiocatori, minimoGiocatori, giocatori[] }` | Update lista in lobby |
| `listaGiocatoriAggiornamento` | `{ giocatori[] }` | Update lista nel menu di pausa |
| `roundIniziato` | `{ chiStaInterrogando, domanda, reference, stanza }` | Inizio round — distribuisce domanda e carte |
| `rispostaRegistrata` | `{ stanzaId }` | Conferma che la risposta è stata registrata correttamente |
| `aggiornamentoAttesaRisposta` | `{ numeroGiocatori, totaleAttesi, giocatori[] }` | Chi ha già risposto nel round corrente |
| `sceltaVincitore` | `{ risposte[], domanda, chiInterroga, reference?, stanza }` | Invia le risposte (mescolate) all'interrogante |
| `fineTurno` | `{ vincitore, domanda, risposte, tutteLeRisposte, giocatori, reference }` | Risultato del round a tutti; `tutteLeRisposte` e `giocatori` servono per l'immagine riepilogativa |
| `partitaTerminata` | `{ classifica[] }` | Classifica finale |
| `stanzaChiusa` | — | La stanza non esiste più |
| `stanzaLasciata` | — | Il giocatore ha lasciato la stanza |
| `cacciato` | — | Il Master ti ha cacciato |
| `mazzoAggiunto` | — | Conferma cambio mazzo riuscito |
| `mazzoErrore` | `{ message }` | Mazzo non valido (con il motivo) o partita già iniziata |
| `aspettaAltri` | `{ message }` | Non ci sono abbastanza giocatori per avviare |
| `impossibileAggiungersi` | `{ message }` | Stanza inesistente o non in attesa |
| `errore` | `{ message }` | Errore generico server-side (anche "non ci sono abbastanza carte") |
| `segnaleAudio` | `{ socketId, playerId }` | Segnala la presenza di un socket nella stanza |
| `aggiornamentoChat` | `{ chat[], renderAll }` | Aggiornamento chat — `renderAll` indica se fare re-render completo o solo append |
| `segnalazioneEsito` | `{ ok, quante?, messaggio? }` | Esito di `segnala` |
| `suggerimentoEsito` | `{ ok, quante?, messaggio? }` | Esito di `suggerisci` |

Ogni handler è avvolto in un `try/catch` (`sicuro()`): un'eccezione in un handler finisce nei log invece di far cadere il processo.

---

## Concorrenza sulle stanze

Ogni modifica a una stanza passa da `Stanze.mutate(id, mutatore)`. Il mutatore è una funzione **sincrona** che riceve la stanza, la modifica e restituisce un risultato (oppure `NESSUNA_MODIFICA` per dire "non ho toccato niente, non riscrivere").

- In **single** (`SingleStanze`) c'è un lock asincrono per stanza (`conLock`), così due giocatori che rispondono nello stesso istante non si pestano i piedi.
- In **cluster** (`ClusterStanze`) la stanza è una riga su Supabase con una colonna `version`: la scrittura è un compare-and-swap, e se un'altra istanza ha scritto nel frattempo il mutatore viene **rieseguito** sullo stato aggiornato. Per questo non può contenere `await`.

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

### Riempimento delle frasi

`fillBlanks(testo, completamenti)` in `globalConfig.js` riempie gli spazi `_` **per posizione** (il primo completamento va nel primo spazio, ecc.; un buco lascia lo spazio vuoto invece di far scalare gli altri) e applica le regole di maiuscole/minuscole e i marcatori `§`, `$`, `%b%`, `%p%`. `pulisciFrase()` toglie i marcatori dal testo da mostrare. I prefissi dei marcatori `%x%` stanno in `PREFISSI_SPAZIO`: per aggiungerne uno nuovo basta una riga.

---

## Socket e Web Worker

Il client Socket.IO è gestito da `socketEvents.js`, che delega la connessione a `socketController.js` eseguito come **Web Worker** quando disponibile. Se il browser non supporta i Web Worker (o il worker va in errore), o se si è in modalità LAN, si fa fallback alla connessione diretta in-page. Questo schema mantiene il thread principale libero durante la gestione degli eventi WebSocket.

---

## Risincronizzazione

Un evento del server (`roundIniziato`, `fineTurno`...) viene mandato una volta sola: chi ha il socket morto in quel momento lo perde e resta con la schermata vecchia. Per questo il client manda ogni ~7 secondi `__sincronizza__` con la vista che sta mostrando. Il server (al massimo una volta ogni 2,5 secondi per socket):

1. Se la stanza è rimasta in `CHOOSING_CARDS` ma hanno già risposto tutti, la fa avanzare e avvisa tutti
2. Se la vista del client non è tra quelle valide per lo stato attuale, gli rimanda lo stato vero (`emitStatoStanza`)
3. Altrimenti non risponde nemmeno

---

## Voce in-game (WebRTC) — disattivata

`socketVoice.js` implementa comunicazione audio peer-to-peer tramite **SimplePeer**, ma non viene più caricato dalla pagina di gioco e gli handler `webrtcOfferta` / `webrtcRisposta` sul server sono commentati come *Deprecated*. Il server emette ancora `segnaleAudio` per compatibilità.

---

## Mazzi: cache, normalizzazione e firma

La classe `Mazzo` mantiene una cache in memoria (`packsCache`) di tutti i mazzi letti da disco. Al primo utilizzo di un mazzo i file JSON vengono letti dal filesystem e messi in cache. Le partite successive servono il mazzo dalla memoria senza toccare il disco.

Ogni carta, quando entra in un mazzo, passa da `normalizzaCarta`: le frasi sono `[testo, numeroDiSpazi]`, i completamenti sono sempre solo stringhe; quello che non torna viene scartato e finisce nei log, invece di arrivare ai giocatori.

I mazzi personalizzati caricati dai giocatori non passano dal disco — arrivano come JSON firmato con un hash **SHA-256** incorporato (`Mazzo.firmeValide`) e vengono usati direttamente in memoria. La validazione del contenuto (`Mazzo.problemaMazzo`) guarda il **totale** dei mazzi scelti: almeno 1 frase e `Mazzo.MINIMO_COMPLETAMENTI` (20) completamenti. `Stanza.modificaMazzo` accetta il cambio solo in `WAIT` e prima del primo round.

All'avvio di un round `Stanza.iniziaTurno` controlla inoltre che mazzo + scarti bastino a riportare **tutte** le mani a 13 carte, altrimenti risponde con l'errore "non ci sono abbastanza carte".

---

## Sessioni e identità

- **Cookie di sessione** (`express-session`): in produzione `secure` e `SameSite=None`. In single lo store è in RAM; in cluster è Postgres (`connect-pg-simple`) dietro a `StoreTollerante`, che con un timeout per operazione e un `MemoryStore` di riserva evita che un guasto del pooler trasformi ogni pagina in un 500.
- **JWT** (`?token=`): firmato con `JWTKEY`, è il fallback portatile quando il cookie non c'è (domini diversi, nuovo nodo del cluster...). I token revocati finiscono in una blacklist condivisa.
- **Codice personale** (`customId` / `idToken`, salvato dal client nel `localStorage` come `cucuRiduToken`): in cluster è salvato nella tabella `session_identificativi` e permette di ritrovare la partita anche da un altro dominio o dopo aver perso cookie e token. `syncIDToken.js` (via `postMessage`) e il portale lo fanno viaggiare da un dominio all'altro, così il giocatore ritrova la partita anche cambiando server.
- `JWTKEY` fissa e uguale su tutti i deploy è obbligatoria in produzione: è anche il token di validazione dell'handshake Socket.IO.

---

## Pulizia automatica delle stanze

Il server richiama periodicamente (ogni minuto in single) `Stanza.pulisciStanza()`. Questa funzione rimuove le stanze in stato `END` o quelle rimaste completamente vuote, libera dalla memoria gli ID dei giocatori passati e notifica via Socket.IO i client ancora connessi.

In modalità cluster la pulizia avviene anche lato database tramite le funzioni SQL `delete_old_stanze()` (stanze non aggiornate da più di **1 ora**), `delete_old_presenza()` (presenze più vecchie di 2 ore) e `delete_old_memory()` (ID temporanei più vecchi di 24 ore e non più referenziati da stanze attive).

Previene memory leak nel caso di disconnessioni anomale, partite abbandonate e tutte le altre cose brutte che succedono in produzione.

---

## Disconnessione e riconnessione

Quando un giocatore si disconnette, il server non lo rimuove immediatamente dalla stanza. Lo segna `online: false` e aspetta un periodo di grazia prima di eliminarlo definitivamente: **1 minuto in single, 3 minuti in cluster** (`GRAZIA_DISCONNESSIONE` in `serverConfig.js`, compreso tra 1 e 5 minuti).

La riconnessione sfrutta il middleware Socket.IO: se il client presenta credenziali valide nell'`auth` della connessione, viene automaticamente reintegrato (`assegnaSocket` + `setPresenza`) e, se la stanza non è in `WAIT`, riceve subito lo stato corrente tramite `emitStatoStanza`. Il `disconnect` di un **vecchio** socket (che il server nota solo dopo `pingInterval + pingTimeout`, cioè 20 + 30 secondi) viene ignorato se il giocatore ha già un socket nuovo, così non viene segnato offline mentre sta giocando.

Quando un giocatore esce (o viene cacciato o rimosso per inattività), `Stanza.eliminaGiocatore` rimette le sue carte nel mazzo, passa i ruoli di Master e interrogante a un altro giocatore se serve e, se si scende sotto i giocatori minimi, riporta la stanza in `WAIT` restituendo le risposte già date ai rispettivi giocatori.

---

## Segnalazioni e suggerimenti

Gli eventi `segnala` e `suggerisci` finiscono nella stessa tabella `segnalazioni` (in cluster su Supabase, in single in RAM e quindi persa al riavvio), distinte dalla colonna `tipo`: `frase` / `completamento` per le correzioni, `suggerimento_frase` / `suggerimento_completamento` per le proposte. Ogni invio accetta al massimo 15 elementi da 400 caratteri e una nota da 500, e un giocatore può inviare al massimo una volta ogni 4 secondi. La pagina `/segnalazioni?chiave=...` li mostra con filtri e spunta "fatto".

---

## Build e distribuzione

- **`build_web.js`** transpila gli script con Babel + esbuild e processa i CSS con PostCSS in `public/dist/`. I browser vecchi (riconosciuti dallo user-agent in `appConfig.js`) ricevono gli script da `/dist/script`, gli altri da `/script`.
- **`build_local.js`** impacchetta il client in `mobile/www` per le app (e sincronizza la versione di `package.json` nei progetti desktop e iOS). `mobile/build_lan_engine.js` genera il bundle del motore di gioco da usare in LAN.
- **GitHub Actions**: a ogni push su `main` partono i deploy su Render e HuggingFace; il workflow `CucuRidu_Release.yml` (manuale) compila APK, IPA e gli installer desktop e pubblica la release `v<versione>`.
