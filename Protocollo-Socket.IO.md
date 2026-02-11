# Protocollo Socket.IO

I client si connettono passando il token nel campo `auth`:

```js
const socket = io({ auth: { token: { token: APP_KEY, stanza: stanzaId, userId } } });
```

## Client → Server

| Evento | Payload | Descrizione |
|---|---|---|
| `creaStanza` | `{ username, packs? }` | Crea una nuova stanza |
| `partecipaStanza` | `{ id, username }` | Si unisce a una stanza in attesa |
| `iniziaTurno` | `{ id }` | Avvia il round (solo l'interrogante) |
| `inviaRisposta` | `{ id, indexCarta: number[] }` | Invia gli indici delle carte scelte |
| `scegliVincitore` | `{ id, rispostaIndex: number }` | Sceglie la risposta vincente |
| `terminaPartita` | `{ id }` | Forza la fine anticipata |

## Server → Client

| Evento | Payload | Destinatari |
|---|---|---|
| `stanzaCreata` | `{ reference: Giocatore }` | Solo al creatore |
| `confermaPartecipazione` | `{ reference: Giocatore }` | Solo al nuovo partecipante |
| `roundIniziato` | `{ round }` | Tutti nella stanza |
| `rispostaRegistrata` | `{ message }` | Solo al mittente |
| `giaRegistrata` | `{ message }` | Solo al mittente (risposta duplicata) |
| `sceltaVincitore` | `{ domanda, risposte, chiInterroga }` | Tutti nella stanza |
| `fineTurno` | `{ vincitore, usernameVincitore, domanda, risposte, reference }` | Tutti nella stanza |
| `partitaTerminata` | `{ classifica: Giocatore[] }` | Tutti nella stanza |
| `impossibileAggiungersi` | `{ message }` | Solo al richiedente |
| `errore` | `{ message }` | Solo al mittente dell'azione fallita |
