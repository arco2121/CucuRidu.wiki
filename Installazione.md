Vuoi farti il tuo server? Buona scelta. Questa guida ti porta dalla clonazione al primo round senza troppi danni collaterali.

Anche se sarebbe direttamente meglio scaricare una delle **release già fatte** (vedi sotto) **MAGARI**, magari.

---

## Scaricare le app (modalità LAN)

Nella pagina [Releases](https://github.com/arco2121/CucuRidu/releases) trovi le app già compilate:

| Piattaforma | File |
|-------------|------|
| Android | `.apk` |
| iOS | `.ipa` (non firmata: va installata in sideload) |
| Windows | `CucuRidu-Windows-Setup.exe` |
| macOS | `CucuRidu-macOS.dmg` |
| Linux | `CucuRidu-Linux.AppImage` |

Le app contengono un **server di gioco integrato**: crei la stanza sul tuo dispositivo e gli amici entrano **dal browser**, restando sulla stessa rete (stesso Wi-Fi oppure hotspot del telefono). Niente internet, niente account, niente server da hostare.

Come si usa:

1. Collega il dispositivo a un Wi-Fi o attiva l'hotspot, poi apri l'app e crea una stanza
2. Dalla lobby usa **Condividi** o **QR Code**: il link contiene l'indirizzo IP locale del tuo dispositivo
3. Gli altri aprono il link (o inquadrano il QR) e giocano dal browser
4. Se l'IP cambia (nuova rete, hotspot riacceso...) trovi **Aggiorna IP** nel menu di pausa

Il server integrato usa le porte **3000** (HTTP) e **3001** (WebSocket): se il firewall del computer le blocca, gli altri non riusciranno a entrare.

---

## Requisiti (per il server)

- [Node.js](https://nodejs.org) **v18 o superiore** — il Dockerfile e la CI usano la 22, se hai ancora Node 14 ti giudichiamo
- npm — viene con Node, non devi fare nulla
- Git — se non sai cos'è, forse questo progetto non fa per te

---

## Installazione locale (sviluppo)

```bash
# Clona il repository
git clone https://github.com/arco2121/CucuRidu.git
cd CucuRidu

# Installa le dipendenze
npm run build        # è semplicemente "npm install"

# Genera mazzi/nomi, compila gli script per i browser vecchi e avvia il server
npm start
```

`npm start` fa tre cose in fila: rigenera i JSON dei mazzi e dei nomi (`npm run generateAll`), compila script e CSS per i browser legacy in `public/dist` (`build_web.js`) e infine avvia `app.js`. Se hai già fatto il giro una volta e vuoi solo accendere il server, basta `npm run app` (cioè `node app.js`).

Di default il server parte in modalità **single** (stanze in memoria) su una **porta casuale** e te la comunica in console:

```
Cucu Ridu (SINGLE) lanciato => http://localhost:PORT
```

Apri quella URL nel browser, invita qualcuno e inizia a rovinare amicizie.

---

## Variabili d'ambiente

Il server legge le variabili da `.envXample` (i valori di default), poi da `.ENV` e `.env` (che li sovrascrivono) e infine dall'ambiente di sistema, che vince su tutto. Copia `.envXample` in `.env` e modificalo.

| Variabile | Descrizione | Default |
|-----------|-------------|---------|
| `ON_PLATFORM` | `true` per un deploy vero (Docker, Render, HuggingFace...): porta fissa **7860**, cookie sicuri e `localhost` escluso dalle origini permesse. Con `false` il server gira in locale su una porta casuale | `false` |
| `JWTKEY` | Chiave che firma le sessioni e il token di handshake dei socket. **Obbligatoria in produzione e uguale su tutti i deploy**: se manca, ne viene generata una casuale a ogni avvio e al primo riavvio i giocatori in partita vengono buttati fuori (`INVALID_KEY`) | *(vuota)* |
| `USE_CLUSTER` | `true` per la modalità **cluster** (stanze e sessioni su un database condiviso, vedi sotto). Se il cluster non riesce a partire il server ricade in modalità single | `false` |
| `SEGNALAZIONI_KEY` | Chiave per aprire `/segnalazioni?chiave=...`, la pagina con le carte segnalate e i suggerimenti dei giocatori. Se è vuota la pagina non esiste proprio | *(vuota)* |
| `SHOW_ENV` | `true` per stampare le variabili in console all'avvio | `false` |
| `DATABASE_URL`, `DATABASE_KEY`, `DATABASE_PASSWORD`, `DATABASE_POOL_ADAPTER`, `DATABASE_POOL_SESSION` | Solo cluster: URL e chiave del progetto Supabase, password del database e stringhe di connessione Postgres (con `[PASSWORD]` come segnaposto) per l'adapter Socket.IO e per le sessioni | *(vuote)* |
| `KEYSTORE_PASSWORD` | Serve a noi per firmare l'APK della versione LAN (in CI anche `KEY_ALIAS` e `KEY_PASSWORD`) | *(vuota)* |

> Le vecchie variabili `NODE_ENV` e `HOSTING` **non vengono più lette**: se le trovi in qualche guida in giro, ignorale.

> Se hosti il gioco su un tuo dominio e lo raggiungi da un'altra origine (per esempio un portale), aggiungilo all'array `allowedOrigins` in `app.js`: l'elenco dei domini permessi per CORS e Socket.IO è scritto lì dentro.

---

## Modalità cluster (database condiviso)

Con `USE_CLUSTER=true` stanze, sessioni e segnalazioni vivono su **Supabase/Postgres** invece che in RAM, e più istanze del server possono servire la stessa partita (adapter Socket.IO su Postgres). Serve un progetto Supabase con lo schema giusto:

1. Esegui `application/database/dump.sql`
2. Esegui le migrazioni della stessa cartella se il tuo database è più vecchio del dump: `migrazione_custom_ids.sql`, `migrazione_disconnessioni.sql`, `migrazione_segnalazioni.sql`, poi `migrazione_suggerimenti.sql` (**dopo** quella delle segnalazioni) e `migrazione_cleanup_memory.sql`
3. Imposta le variabili `DATABASE_*` e una `JWTKEY` uguale su tutte le istanze

---

## Deploy con Docker

Hai Docker? Ottimo. Tre righe e sei a posto:

```bash
docker build -t cucuridu .
docker run -p 7860:7860 -e ON_PLATFORM=true -e JWTKEY=una-chiave-lunga-e-segreta cucuridu
```

Senza `ON_PLATFORM=true` il server parte su una porta casuale e il `-p 7860:7860` non servirà a niente.

### Con Docker Compose

```yaml
services:
  cucuridu:
    build: .
    ports:
      - "3000:7860"
    environment:
      - ON_PLATFORM=true
      - JWTKEY=una-chiave-lunga-e-segreta
    restart: unless-stopped
```

---

## Deploy automatico (GitHub Actions)

Se forki il progetto trovi in `.github/workflows/` i workflow che usiamo noi:

| Workflow | Cosa fa |
|----------|---------|
| `Render.yml`, `Render_BackUp1.yml`, `Render_BackUp2.yml` | A ogni push su `main` fanno partire il deploy sui servizi Render (tramite un hook salvato nei secrets) |
| `HuggingFace.yml` | A ogni push su `main` pubblica il codice sullo Space di HuggingFace, sostituendo il `README.md` con `README_HF.md` |
| `Firebase_cucuridu.yml` | Pubblica il portale in `ignore/hosting/cucuridu/` su Firebase Hosting |
| `CucuRidu_Release.yml` | Si lancia a mano: compila APK, IPA e gli eseguibili desktop e, in modalità `release`, li pubblica su GitHub Releases con il tag `v<versione>` |

Il portale su Firebase non ospita il gioco: controlla quale dei server è sveglio (`/health`) e ti manda su quello — e se stai entrando in una stanza ti manda sul server che ce l'ha.

---

## Compilare le app da solo

```bash
npm run mobile:web      # genera il bundle web offline in mobile/www
npm run apk:debug       # APK Android di debug  (apk:release per quello di release)
npm run ios:sync        # sincronizza il progetto iOS di Capacitor
npm run desktop:start   # avvia l'app desktop (Electron) in locale
npm run desktop:win     # oppure desktop:mac / desktop:linux per gli installer
```

Gli installer finiscono in `mobile/out/`. Per l'APK servono Java 21 e l'Android SDK, per l'IPA un Mac con Xcode.
