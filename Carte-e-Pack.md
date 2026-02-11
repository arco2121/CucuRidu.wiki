# Carte e Pack

## Formato frasi.json

Array di tuple `[stringa, numero_di_blank]`:

```json
[
  ["_ è buono, ma _ è molto meglio!", 2],
  ["La felicità è _", 1],
  ["Ogni stagione: primavera: _, estate: _, autunno: _, inverno: _", 4]
]
```

## Formato completamenti.json

Array piatto di stringhe:

```json
["Lo sperma", "Il governo Meloni", "Perry l'ornitorinco"]
```

## Aggiungere un nuovo pack

```bash
# 1. Crea i file raw
mkdir scratch/raw/miopack
# scrivi frasi.txt e completamenti.txt

# 2. Genera i JSON
node scratch/generateCards.js miopack frasi.txt completamenti.txt
# Output: include/cards/miopack/frasi.json e completamenti.json
```

## Usare pack multipli in una partita

```js
new Stanza(["standard", "miopack"], username, memory)
```

I mazzi di tutti i pack vengono uniti prima di essere mescolati.
