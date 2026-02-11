# Architettura Server

## Stato globale

```js
const Stanze = {};                   // Map[id] → Stanza (partite attive)
const generationMemory = new Set();  // ID già utilizzati
```

`Stanze` è un oggetto in-memory che tiene tutte le partite attive. Quando una partita termina la voce viene eliminata. `generationMemory` garantisce l'unicità degli ID di stanze e giocatori.

## Middleware di autenticazione Socket.IO

Prima di gestire qualsiasi evento, ogni connessione viene validata:

1. Verifica che il `token` corrisponda a `APP_KEY`
2. Se la stanza non esiste o è terminata, prosegue senza stato
3. Se il client si riconnette durante una partita attiva, riceve l'evento di stato corrente (`confermaPartecipazione`, `roundIniziato` o `sceltaVincitore`)

## Endpoint REST

| Metodo | Path | Descrizione |
|---|---|---|
| GET | `/` | View principale (inietta `APP_KEY` come token) |
| GET | `/home`, `/index` | Redirect a `/` |
| ANY | `*` | 404 — view `error` |
