# Struttura del Progetto

```
CucuRidu/
├── app.js                        # Entry point: Express + Socket.IO
├── package.json
│
├── include/
│   ├── cards/
│   │   └── standard/
│   │       ├── frasi.json        # Frasi-prompt con numero di blank
│   │       └── completamenti.json
│   └── script/
│       ├── Stanza.js             # Logica della stanza di gioco
│       ├── Giocatore.js          # Entità giocatore
│       └── Mazzo.js              # Gestione mazzi di carte
│
├── public/
│   ├── script/
│   │   ├── generazione.js        # Generatore di ID univoci
│   │   └── index.js              # Client-side (da implementare)
│   └── style/
│       └── index.css             # (da implementare)
│
├── views/
│   └── index.html                # View principale (EJS)
│
└── scratch/
    ├── generateCards.js          # Script conversione .txt → .json
    └── raw/standard/
        ├── frasi.txt
        └── completamenti.txt
```
