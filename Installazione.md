Vuoi farti il tuo server? Buona scelta. Questa guida ti porta dalla clonazione al primo round senza troppi danni collaterali.

Anche se sarebbe direttamente meglio scaricare una delle release già fatte **MAGARI**, magari

---

## Requisiti

- [Node.js](https://nodejs.org) **v18 o superiore** — se hai ancora Node 14 ti giudichiamo
- npm — viene con Node, non devi fare nulla
- Git — se non sai cos'è, forse questo progetto non fa per te

---

## Installazione locale (sviluppo)

```bash
# Clona il repository
git clone https://github.com/arco2121/CucuRidu.git
cd CucuRidu

# Installa le dipendenze
npm install

# Avvia il server
node app.js
```

In modalità sviluppo, il server sceglie una **porta casuale** e te la comunica in console:

```
Cucu Ridu lanciato => http://localhost:PORT
```

Apri quella URL nel browser, invita qualcuno e inizia a rovinare amicizie.

---

## Variabili d'ambiente

Puoi configurare il server con queste variabili — tramite file `.env` o direttamente nel sistema:

| Variabile | Descrizione | Default |
|-----------|-------------|---------|
| `NODE_ENV` | Imposta `production` per HTTPS, cookie sicuri e porta fissa 7860 | `development` |
| `HOSTING` | URL base del sito (es. `https://miosito.com`) — usato per i link di condivisione | `null` |
| `USE_CLUSTER` | Modalità cluster — riservata, non ancora implementata, lasciala stare | `false` |

---

## Deploy con Docker

Hai Docker? Ottimo. Tre righe e sei a posto:

```bash
docker build -t cucuridu .
docker run -p 7860:7860 -e NODE_ENV=production cucuridu
```

### Con Docker Compose

```yaml
services:
  cucuridu:
    build: .
    ports:
      - "3000:7860"
    environment:
      - NODE_ENV=production
      - HOSTING=https://tuodominio.com
    restart: unless-stopped
```

---

## Deploy su Render

Il repository include un workflow GitHub Actions (`.github/workflows/Render.yaml`) che triggera automaticamente il deploy su Render ad ogni push su `main`. Praticamente si deploya da sola — come dovrebbe essere ogni cosa nella vita.

Per configurarlo:

1. Crea un **Web Service** su [render.com](https://render.com) collegato al repository
2. Copia il **Deploy Hook URL** dalle impostazioni del servizio
3. Aggiungilo come secret GitHub chiamato `RENDER_KEY`
4. Da quel momento ogni push su `main` fa il deploy automaticamente — tu non devi fare niente

---

## Deploy su HuggingFace Spaces

Il workflow `.github/workflows/HuggingFace.yml` sincronizza automaticamente il repository con lo Space `arco2120/cucuridu`.

Per forkarlo sul tuo Space:

1. Crea uno Space su [huggingface.co](https://huggingface.co) di tipo **Docker**, porta `7860`
2. Genera un token HuggingFace con permessi di scrittura
3. Aggiungilo come secret GitHub chiamato `HF_KEY`
4. Modifica il `repo_id` nel workflow con il tuo `username/space-name`

---

## Nota su Git LFS

Il repository usa **Git LFS** per immagini, audio e altri file binari pesanti. Se cloni il repo e le immagini risultano vuote o rotte, probabilmente ti manca Git LFS:

```bash
# Installa Git LFS (una volta sola)
git lfs install

# Scarica tutti i file LFS
git lfs pull
```

Se non vuoi installare Git LFS e ti servono solo i file di codice per sviluppare, puoi andare avanti lo stesso — le immagini mancanti non bloccano il server.