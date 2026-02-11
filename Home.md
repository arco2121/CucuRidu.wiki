# 🃏 CucuRidu — Wiki di Sviluppo

CucuRidu è un gioco di carte multiplayer online ispirato a *Cards Against Humanity*, con contenuti in italiano. I giocatori completano frasi con carte risposta; ogni round un "interrogante" sceglie la risposta più divertente.

## Indice

- [[Stack Tecnico]]
- [[Struttura del Progetto]]
- [[Architettura Server]]
- [[Logica di Gioco]]
- [[Protocollo Socket.IO]]
- [[Carte e Pack]]
- [[Bug Noti]]
- [[TODO]]

## Setup rapido

```bash
git clone https://github.com/arco2121/CucuRidu.git
cd CucuRidu
npm install
APP_KEY=mia_chiave node app.js
```

> **Nota:** la variabile `APP_KEY` è obbligatoria. Ogni connessione Socket.IO viene autenticata con questa chiave.
