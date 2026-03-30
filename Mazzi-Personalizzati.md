Hai delle carte in testa che vuoi vedere nel gioco? Bene. Questa guida ti spiega come trasformare le tue idee in un mazzo funzionante, caricarlo in partita e — se vuoi — farlo diventare parte ufficiale di Cucu Ridu.

---

# Struttura di un mazzo

Un mazzo è composto da due tipi di carte:

| Tipo | Descrizione |
|------|-------------|
| **Frasi** | Frasi con uno o più spazi vuoti `_` — le domande del round |
| **Completamenti** | Parole o frasi da inserire negli spazi — le risposte dei giocatori |

---

# Criteri di compatibilità:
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
- Gli spazi nelle frasi vanno indicati con < _ >
- Lasciare uno spazio prima e dopo lo spazio vuoto < _ > ma se è seguito da un segno di punteggiatura metterlo attaccato < _.> < _,>
- NON mettere i punti alla fine delle frasi
- NON mettere spazi all'inizio e alla fine dei completamenti
- Se una parola all'inizio della frase deve essere maisucola, mettere <§>x davanti (tipo <§IL SEDICI MARZOO>)

---

# Creare i file sorgente (TXT)

Parti da due file di testo semplice. Come li chiami è importante: devono chiamarsi `NOMEDELMAZZO_frasi.txt` e `NOMEDELMAZZO_completamenti.txt`. Il nome prima del primo `_` diventa il nome del mazzo.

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

## Il simbolo `§` — come funziona la capitalizzazione

Cucu Ridu gestisce automaticamente le maiuscole quando una carta viene inserita nella frase. La logica è questa:

- Se la carta finisce **a inizio frase** o **dopo un punto**, la prima lettera viene resa **maiuscola**
- Se la carta finisce **in mezzo alla frase**, la prima lettera viene resa **minuscola**

Questo funziona bene per le frasi comuni. Ma per i **nomi propri** — persone, personaggi, brand — la prima lettera deve essere maiuscola *sempre*, indipendentemente dalla posizione. Ed è qui che entra in gioco `§`.

Metti `§` davanti a qualsiasi carta che è un nome proprio:

```
§Mario Rossi
§Il Gabibbo
§Shrek
§Lady Gaga
```

Il simbolo `§` non viene mai visualizzato in gioco — è solo un marcatore interno che dice al motore di rendering "questa è un'entità propria, trattala di conseguenza". La maiuscola verrà sempre preservata, in qualsiasi posizione della frase.

**Regola pratica:** se stai scrivendo il nome di una persona, un personaggio, un brand o qualsiasi cosa che si scrive sempre con la maiuscola — metti `§`. Costerà mezzo secondo e risparmierai risultati brutti.

---

# Convertire i TXT in JSON

Vai alla pagina **[/creaMazzo](https://cucuridu.web.app/creaMazzo)** sul sito:

1. Carica il file `nomemazzo_frasi.txt`
2. Carica il file `nomemazzo_completamenti.txt`
3. Clicca **Carica**
4. Il browser ti scarica un file `.json` — questo è il tuo mazzo, pronto all'uso

> Se caricati più file in una volta sola, il tool crea un `.json` per ciascuna coppia frasi/completamenti che trova.

---

# Requisiti minimi di un mazzo valido

Il server non accetta mazzi troppo piccoli — altrimenti la partita dura tre round e tutti si annoiano. Per essere accettato, un mazzo deve avere:

- **Più di 5 carte-frase**
- **Abbastanza carte-completamento** per tutta la partita. La formula è:

```
completamenti >= 33 + (numero_frasi × 3)
```

Magari fanne qualcosa tipo 51, insomma TANTE!!

Se non la rispetti, il server rifiuterà il mazzo con un messaggio di errore e non ci sarà verso di caricarlo. Aggiusta i numeri e riprova.

---

# Caricare il mazzo in una partita

1. Nella **lobby**, prima di avviare la partita, il Master apre il pannello **Espansioni**
2. Scorre fino al tile **"Personalizzati"** e ci clicca
3. Seleziona il file `.json` del mazzo
4. Clicca **Conferma**

Si possono combinare mazzi ufficiali e mazzi custom — seleziona più tile contemporaneamente e il gioco li unisce tutti in un unico mazzo gigante. Perfetto per le serate lunghe.

---

## Vuoi che il tuo mazzo diventi ufficiale?

Se hai creato qualcosa di valido e vuoi che entri nel gioco per tutti, leggi la guida [Contribuire al Mazzo Standard →](Contribuire-al-Mazzo-Standard).
