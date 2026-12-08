Hai delle carte in testa che vuoi vedere nel gioco? Bene. Questa guida ti spiega come trasformare le tue idee in un mazzo funzionante, caricarlo in partita e — se vuoi — farlo diventare parte ufficiale di Cucu Ridu.

---

# Struttura di un mazzo

Un mazzo è composto da due tipi di carte:

| Tipo | Descrizione |
|------|-------------|
| **Frasi** | Frasi con uno o più spazi vuoti `_` — le domande del round |
| **Completamenti** | Parole o frasi da inserire negli spazi — le risposte dei giocatori |

---

# Criteri di compatibilità
### Completamenti
Ogni completamento dovrebbe andare bene in tutte queste frasi:
- _ è un ottimo rimedio per il cancro
- Hai mai provato a _ ?
- Pensare a _ ti farà solo soffrire

### Frasi
Ogni frase deve essere adatta a questi completamenti:
- Gerry Scotti
- I froci
- Manomettere i freni di una sedia a rotelle
- Brumotti picchiato nelle periferie
- La mentalità ISIS

## Regole per scrivere
- Gli spazi nelle frasi vanno indicati con `_`
- Lascia uno spazio prima e dopo lo spazio vuoto ( `_` ), ma se è seguito da un segno di punteggiatura mettilo attaccato ( `_.` `_,` )
- **NON** mettere i punti alla fine delle frasi
- **NON** mettere spazi all'inizio e alla fine dei completamenti
- Un nome proprio (persona, personaggio, brand) deve avere `§` davanti, vedi sotto
- Una riga = una carta. Le righe vuote vengono ignorate
- La prima lettera di ogni riga viene messa in maiuscolo da sola: non serve pensarci

---

# Creare i file sorgente (TXT)

Parti da due file di testo semplice. Come li chiami è importante: devono chiamarsi `NOMEDELMAZZO_frasi.txt` e `NOMEDELMAZZO_completamenti.txt`. Il nome prima del **primo** `_` diventa il nome del mazzo (quindi evita gli underscore dentro al nome: `cinesi_xxx` diventerebbe solo `cinesi`).

### File Frasi

Ogni riga è una carta. Gli spazi vuoti sono indicati con `_` — uno per ogni carta che il giocatore dovrà giocare.

```
_ è il segreto della felicità
Preferiresti _ o _ per tutta la vita
Non riesco a dormire senza pensare a _
Questo fine settimana: venerdì _, sabato _ e domenica _
```

Una riga con un solo `_` richiede una carta. Con due `_` ne richiede due. E così via — il gioco conta gli underscore da solo.

### File Completamenti

Ogni riga è una carta completamento. Scrivi quello che ti pare — parole, frasi, nomi, insulti creativi.

```
il caffè freddo
un piccione molto arrabbiato
la tua ex
§Mario Rossi
§Il Gabibbo
tua madre (classico, intramontabile)
```

---

## I simboli speciali

Cucu Ridu gestisce automaticamente le maiuscole quando una carta viene inserita nella frase. La logica è questa:

- Se la carta finisce **a inizio frase** o **dopo un punto** (o `!` / `?`), la prima lettera viene resa **maiuscola**
- Se la carta finisce **in mezzo alla frase**, la prima lettera viene resa **minuscola**

Questo funziona bene per le frasi comuni. Per tutto il resto ci sono dei **marcatori** che non vengono mai mostrati in gioco: servono solo a dire al motore di rendering cosa fare.

### `§` davanti a un completamento — nome proprio

La prima lettera deve essere maiuscola *sempre*, in qualsiasi posizione della frase. Metti `§` davanti a qualsiasi carta che è un nome proprio:

```
§Mario Rossi
§Il Gabibbo
§Shrek
§Lady Gaga
```

**Regola pratica:** se stai scrivendo il nome di una persona, un personaggio, un brand o qualsiasi cosa che si scrive sempre con la maiuscola — metti `§`. Costerà mezzo secondo e risparmierai risultati brutti. (Funziona allo stesso modo anche `$`, ma lo standard è `§`.)

### `§` davanti a uno spazio vuoto — TUTTO MAIUSCOLO

Nelle **frasi**, un `§` attaccato davanti a un `_` fa scrivere il completamento tutto in maiuscolo. Per le frasi urlate:

```
NON PUOI METTERTI A §_
```

Con la carta "giocare a Fortnite" diventa *NON PUOI METTERTI A GIOCARE A FORTNITE*.

### `%b%` e `%p%` davanti a uno spazio vuoto — prefissi

Sempre nelle **frasi**, questi marcatori attaccano una parola davanti al completamento (a meno che non inizi già con quella parola, nel qual caso il marcatore sparisce e basta):

| Marcatore | Prefisso | Esempio |
|-----------|----------|---------|
| `%b%` | `barba` | `andiamo a %b%_` + *Essere rapiti* → *andiamo a barbaessere rapiti* |
| `%p%` | `puff` | `%p%_` + *Correre* → *Puffcorrere* |

I marcatori si possono combinare in qualsiasi ordine: `%b%§_` dà *BARBA...* tutto maiuscolo, `%b%%p%_` dà *barbapuff...*. Le maiuscole restano gestite come sempre (a inizio frase *Barba...*, in mezzo *barba...*).

---

# Convertire i TXT in JSON

Vai alla pagina **`/creaMazzo`** del sito (per esempio [cucuridu-portal.web.app/creaMazzo](https://cucuridu-portal.web.app/creaMazzo)):

1. Clicca la tile **Frasi** e carica uno o più file `nomemazzo_frasi.txt`
2. Clicca la tile **Completamenti** e carica i file `nomemazzo_completamenti.txt` corrispondenti
3. Clicca **Carica**
4. Il browser ti scarica un file `.json` — questo è il tuo mazzo, pronto all'uso

> Il numero di file frasi e completamenti deve essere lo stesso, e i nomi devono corrispondere. Se carichi più coppie in una volta sola, il tool crea un `.json` per ciascuna.

Il `.json` contiene anche una **firma (hash SHA-256)** del contenuto: serve al server per essere sicuro che il mazzo l'abbia generato il tool e non sia stato cucito a mano. Per questo **non devi modificare i `.json` a mano**: se cambi qualcosa, rigenera il file dai TXT.

---

# Requisiti minimi di un mazzo valido

Il server non accetta selezioni di mazzi troppo piccole — altrimenti la partita dura tre round e tutti si annoiano. Il controllo si fa sul **totale dei mazzi selezionati**, non su uno alla volta. Per essere accettata, una selezione deve avere:

- **Almeno 1 carta-frase**
- **Almeno 20 carte-completamento** in tutto

```
completamenti (di tutti i mazzi scelti) >= 20
```

Questo significa che un mazzetto piccolo a tema (anche solo 6 carte) si può usare **insieme a un mazzo grande** come lo standard, ma non da solo. Per un mazzo che funzioni bene anche da solo punta a **molte più carte**: ogni giocatore tiene in mano 13 completamenti, quindi con 6 giocatori te ne servono già 78 solo per iniziare. Magari fanne almeno qualche centinaio, insomma TANTE!!

Se non rispetti i minimi, il server rifiuta il mazzo con un messaggio che spiega cosa manca e non ci sarà verso di caricarlo. Aggiusta i numeri e riprova.

---

# Caricare il mazzo in una partita

1. Nella **lobby**, prima di avviare il primo round, il Master apre il pannello **Espansioni**
2. Scorre fino alla tile **"Personalizzati"** e ci clicca
3. Seleziona uno o più file `.json` dei mazzi
4. Clicca **Conferma**

Si possono combinare mazzi ufficiali e mazzi custom — seleziona più tile contemporaneamente e il gioco li unisce tutti in un unico mazzo gigante. Perfetto per le serate lunghe. Il mazzo **standard** è selezionato di default: toglilo se non lo vuoi.

Una volta iniziato il primo round i mazzi non si cambiano più.

---

# I mazzi ufficiali

| Mazzo | Frasi | Completamenti | Note |
|-------|------:|--------------:|------|
| `standard` | 535 | 1111 | Il mazzo base, selezionato di default |
| `safe` | 310 | 474 | La versione meno frizzante, per chi preferisce andarci piano |
| `barbainventori` | 6 | 20 | Mazzetto a tema, usa i prefissi `%b%` e `%p%` |
| `cinesi_xxx` | 5 | 35 | Mazzetto a tema |
| `famiglia_disfunzionale` | 3 | 23 | Mazzetto a tema |
| `lana` | 2 | 12 | Mazzetto a tema |
| `melanie_martinez` | 2 | 6 | Mazzetto a tema |
| `speciale_dnd` | 1 | 5 | Mazzetto a tema |

*(Numeri aggiornati alla v1.8.2: i mazzi crescono di continuo.)* I mazzetti a tema sono nati per essere scelti **insieme** a uno grande.

---

## Vuoi che il tuo mazzo diventi ufficiale?

Se hai creato qualcosa di valido e vuoi che entri nel gioco per tutti, leggi la guida [Contribuire al Mazzo Standard →](Contribuire-al-Mazzo-Standard).
