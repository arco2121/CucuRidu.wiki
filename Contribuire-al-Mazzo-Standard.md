Hai delle idee di carte che meritano di entrare nel mazzo ufficiale? Questa guida ti spiega esattamente come fare, senza improvvisare e senza rompere niente.

---

## Vuoi aggiungere un mazzo completamente nuovo?

Mi spiace toso, ma dovrai passare per i moderatori, cioè noi.
In sintesi contatta il tuo moderatore di fiducia

---

## Come è strutturato il mazzo standard

Il mazzo standard vive in `include/cards/standard/` e contiene due file JSON:

```
include/cards/standard/
├── frasi.json
└── completamenti.json
```

Questi file sono **generati** a partire dai file sorgente TXT che si trovano in:

```
ignore/scratch/raw/cards/standard/
├── frasi.txt
└── completamenti.txt
```

> **Regola importante:** non modificare mai i `.json` direttamente a mano. Modifica sempre i `.txt` sorgente e poi rigenera i JSON con lo script. Altrimenti la prossima rigenerazione sovrascrive tutto e le tue carte spariscono.

---

## Aggiungere carte al file TXT sorgente

### Aggiungere una carta-frase (`frasi.txt`)

Apri `ignore/scratch/raw/cards/standard/frasi.txt` e aggiungi una riga per ogni nuova carta. Usa `_` per ogni spazio vuoto:

```
_ è la soluzione a tutti i problemi del mondo
Hai mai provato a combinare _ con _? Ti cambia la vita
```

Una riga = una carta. Non serve altro.

### Aggiungere una carta-completamento (`completamenti.txt`)

Apri `ignore/scratch/raw/cards/standard/completamenti.txt` e aggiungi una riga per ogni nuova carta:

```
un gelato alla cipolla
§Germano Mosconi
la selezione naturale in azione
```

Ricorda il `§` davanti ai nomi propri — [leggi qui perché](Mazzi-Personalizzati#il-simbolo--come-funziona-la-capitalizzazione) se non l'hai già fatto.

---

## Rigenerare i file JSON

Dopo aver modificato i TXT sorgente, devi rigenerare i JSON. Esegui questo script dalla root del progetto:

```bash
node ignore/scratch/generateAllCards.js
```

Lo script legge tutti i file TXT in `ignore/scratch/raw/cards/`, li converte nel formato JSON corretto e li salva in `include/cards/`. Al termine vedrai in console la conferma per ogni gruppo processato.

> Lo script sovrascrive i JSON esistenti — è il comportamento corretto. Non preoccuparti.

---

## Verificare che tutto funzioni

Prima di aprire una Pull Request, avvia il server in locale e prova a fare una partita:

```bash
node app.js
```

Controlla che le nuove carte appaiano correttamente in gioco, che le maiuscole vengano gestite bene e che nessun errore appaia in console.

---

## Aprire la Pull Request

Quando sei soddisfatto:

1. Fai un fork del repository
2. Crea un branch descrittivo — es. `feat/nuove-carte-standard`
3. Committa sia i file `.txt` modificati che i `.json` rigenerati
4. Apri una **Pull Request** su `main` con una descrizione di cosa hai aggiunto e perché pensi meriti di entrare nel mazzo

Cerchiamo carte che siano in linea con il tono del gioco — irriverenti, assurde, che facciano ridere o che creino combinazioni esilaranti con le frasi esistenti. La qualità conta più della quantità.