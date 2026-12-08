Hai delle idee di carte che meritano di entrare nel mazzo ufficiale? Questa guida ti spiega esattamente come fare, senza improvvisare e senza rompere niente.

> 💡 **Scorciatoia:** se vuoi solo proporre qualche carta, non serve nemmeno forkare niente. Durante una partita apri il **menu di pausa** e usa **Suggerisci**: la tua frase o il tuo completamento arriva a noi (insieme alle segnalazioni delle carte sbagliate, che si mandano con **Segnala**). La Pull Request serve a chi vuole aggiungerle direttamente.

---

## Vuoi aggiungere un mazzo completamente nuovo?

Mi spiace toso, ma dovrai passare per i moderatori, cioè noi.
In sintesi contatta il tuo moderatore di fiducia

---

## Come è strutturato il mazzo standard

Il mazzo standard vive in `application/include/cards/standard/` e contiene due file JSON:

```
application/include/cards/standard/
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

Una riga = una carta. Non serve altro. Niente punto finale. Se vuoi che il completamento venga scritto tutto in maiuscolo, o con un prefisso, usa i marcatori davanti allo spazio (`§_`, `%b%_`, `%p%_`): sono spiegati in [Mazzi Personalizzati](Mazzi-Personalizzati#i-simboli-speciali).

### Aggiungere una carta-completamento (`completamenti.txt`)

Apri `ignore/scratch/raw/cards/standard/completamenti.txt` e aggiungi una riga per ogni nuova carta:

```
un gelato alla cipolla
§Germano Mosconi
la selezione naturale in azione
```

Ricorda il `§` davanti ai nomi propri — [leggi qui perché](Mazzi-Personalizzati#i-simboli-speciali) se non l'hai già fatto. Niente spazi all'inizio e alla fine della riga.

---

## Rigenerare i file JSON

Dopo aver modificato i TXT sorgente, devi rigenerare i JSON. Esegui questo script dalla root del progetto:

```bash
node ignore/scratch/generateAllCards.js
```

Lo script legge tutti i file TXT in `ignore/scratch/raw/cards/` (una cartella per mazzo), li converte nel formato JSON corretto e li salva in `application/include/cards/`. Al termine vedrai in console la conferma per ogni gruppo processato. Nei file delle frasi conta gli `_` e li salva come spazi vuoti; nei file dei completamenti le righe restano semplice testo.

> Lo script sovrascrive i JSON esistenti — è il comportamento corretto. Non preoccuparti.

In alternativa `npm run generateAll` rigenera anche l'elenco dei nomi casuali e gli altri file generati, ed è quello che parte da solo con `npm start`.

---

## Verificare che tutto funzioni

Prima di aprire una Pull Request, avvia il server in locale e prova a fare una partita (servono almeno 2 giocatori: apri due schede del browser):

```bash
npm start
```

Controlla che le nuove carte appaiano correttamente in gioco, che le maiuscole vengano gestite bene e che nessun errore appaia in console. Se una carta è malformata il server la scarta e lo scrive nei log (`[Mazzo] carta scartata perche' malformata`).

---

## Aprire la Pull Request

Quando sei soddisfatto:

1. Fai un fork del repository
2. Crea un branch descrittivo — es. `feat/nuove-carte-standard`
3. Committa sia i file `.txt` modificati che i `.json` rigenerati
4. Apri una **Pull Request** su `main` con una descrizione di cosa hai aggiunto e perché pensi meriti di entrare nel mazzo

Cerchiamo carte che siano in linea con il tono del gioco — irriverenti, assurde, che facciano ridere o che creino combinazioni esilaranti con le frasi esistenti. La qualità conta più della quantità.
