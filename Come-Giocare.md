## Preparazione

### 1. Creare una stanza

Dalla schermata principale, clicca **"Crea Stanza"**. Ti verrà chiesto di scegliere un nome e una foto profilo — o di generarne uno casuale, perché la vita è già abbastanza complicata. Dopo la conferma entrerai nella lobby e diventerai il **Master** della stanza. Potere assoluto. Relativa responsabilità.

### 2. Condividere il codice

In lobby troverai il **codice stanza** — 6 caratteri, tutto maiuscolo, impossibile da sbagliare. Condividilo agli amici tramite il tasto *Condividi* oppure copiandolo e mandandolo nel gruppo. Sì, anche quello gruppo silenzioso da tre anni.

### 3. Unirsi a una stanza

Chi vuole entrare clicca **"Unisciti"** dalla schermata principale, inserisce il codice e sceglie nome e foto profilo. Semplice, immediato, senza registrazione — proprio come dovrebbe essere ogni cosa nella vita.

> ⚠️ Servono **almeno 3 giocatori** per avviare la partita. Meno di tre non è un gruppo, è una conversazione imbarazzante.

---

## Il turno di gioco

Ogni partita è composta da una serie di **round**. Il numero di round dipende da quante carte-frase ci sono nel mazzo diviso per il numero di giocatori — quindi più siete, prima finisce, e prima potete iniziare la rivincita.

### I ruoli nel round

| Ruolo | Chi è | Cosa fa |
|-------|-------|---------|
| **Interrogante** | Chi ha vinto il round precedente (o il Master al primo round) | Legge la frase e sceglie la risposta migliore |
| **Giocatore** | Tutti gli altri | Scelgono le carte dalla propria mano per completare la frase |

### Come va un round, passo per passo

```
1. L'interrogante clicca "Inizia" (o "Continua" dai round successivi)
2. Tutti i giocatori ricevono la carta-frase del round
3. I giocatori (escluso l'interrogante) scelgono le carte dalla mano
4. Quando tutti hanno risposto, l'interrogante vede le risposte — in forma anonima
5. L'interrogante sfoglia le risposte con le frecce e sceglie la sua preferita
6. Viene rivelato chi ha vinto il round
7. Il vincitore diventa il prossimo interrogante
8. Si ricomincia — finché non finiscono le carte o la dignità
```

---

## Le carte

### Carte Frase 🟡

Contengono una frase con uno o più spazi vuoti `_`. Il numero di `_` indica quante carte-completamento bisogna giocare per quel round.

**Esempi:**
> *"_ è un ottimo rimedio per il cancro"* → 1 carta da giocare
> *"_ è buono, ma _ è molto meglio!"* → 2 carte da giocare
> *"Questo weekend il solito: venerdì sera _, sabato _ e domenica mattina _"* → 3 carte da giocare

### Carte Completamento 🟢

Sono le carte che i giocatori tengono in mano. Contengono parole, frasi o nomi da inserire nella carta-frase. Ogni giocatore ha sempre **12 carte** in mano — dopo aver giocato le sue carte nel round, ne riceve di nuove per rimpiazzarle.

### La capitalizzazione automatica ✨

Il gioco è abbastanza sveglio da mettere le maiuscole al posto giusto da solo. Funziona così:

- Se la carta viene inserita **a inizio frase** o **dopo un punto**, la prima lettera viene resa maiuscola
- Se la carta compare **in mezzo alla frase**, la prima lettera viene resa minuscola
- Le carte che iniziano con **`§`** sono nomi propri (persone, personaggi, ecc.) — il simbolo non viene visualizzato, ma dice al gioco di trattarle sempre come nomi propri e di formattarle di conseguenza

In pratica non devi preoccuparti di niente — le carte vengono bene qualunque sia la posizione in cui finiscono.

---

## Punteggio e fine partita

- Chi viene scelto dall'interrogante come risposta migliore guadagna **1 punto** e diventa il prossimo interrogante
- La partita finisce automaticamente quando le carte-frase sono esaurite
- Viene mostrata la **classifica finale** con i punti di tutti — il momento di gloria o di vergogna, dipende da come è andata

Il **Master** può anche terminare la partita in anticipo dal menu di pausa, se ad esempio qualcuno deve andare a dormire o semplicemente ha già vinto troppo.

---

## Le espansioni

Prima di avviare il primo round, il Master può aprire il pannello **Espansioni** e scegliere quali mazzi usare nella partita. Si possono combinare più mazzi ufficiali oppure caricare un mazzo personalizzato in formato `.json`.

Una volta che la partita è partita, il mazzo non si cambia più — quindi scegli bene.

📖 [Come creare un mazzo personalizzato →](Mazzi-Personalizzati)

---

## Disconnessioni e riconnessioni

Se un giocatore si disconnette, il server aspetta qualche secondo prima di rimuoverlo. Se si riconnette in tempo, riprende la partita esattamente da dove l'aveva lasciata — sessione inclusa, grazie al token salvato automaticamente.

Se la stanza scende sotto i 3 giocatori, la partita si mette in pausa nella schermata di attesa finché non ritorna il numero minimo. Se i giocatori rimangono zero e nessuno si riconnette, la stanza viene eliminata automaticamente.