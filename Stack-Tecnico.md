# Stack Tecnico

| Tecnologia | Versione | Ruolo |
|---|---|---|
| Node.js | ≥ 18 | Runtime server |
| Express | 5.2.x | HTTP server, routing, static files |
| Socket.IO | 4.8.x | Comunicazione WebSocket in tempo reale |
| EJS | 4.0.x | Template engine |
| CommonJS | — | Sistema di moduli (`require` / `module.exports`) |

## Variabili d'ambiente

| Variabile | Default | Descrizione |
|---|---|---|
| `APP_KEY` | *obbligatoria* | Chiave segreta per autenticazione Socket.IO |
| `PORT` | `3000` | Porta del server |
