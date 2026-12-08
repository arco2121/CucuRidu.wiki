## Preparazione

### 1. Creare una stanza

Dalla schermata principale, clicca **"Crea Stanza"**. Ti verrà chiesto di scegliere un nome e una foto profilo — o di generarne uno casuale, perché la vita è già abbastanza complicata. Dopo la conferma entrerai nella lobby e diventerai il **Master** della stanza. Potere assoluto. Relativa responsabilità.

### 2. Condividere il codice

In lobby troverai il **codice stanza** — 6 lettere, tutto maiuscolo, impossibile da sbagliare. Condividilo agli amici tramite il tasto **Condividi**, mostrando il **QR Code**, oppure copiandolo e mandandolo nel gruppo. Sì, anche quello gruppo silenzioso da tre anni.

### 3. Unirsi a una stanza

Chi vuole entrare clicca **"Unisciti"** dalla schermata principale, inserisce il codice e sceglie nome e foto profilo. Semplice, immediato, senza registrazione — proprio come dovrebbe essere ogni cosa nella vita.

> ⚠️ Servono **almeno 2 giocatori** per avviare la partita, ma il gioco rende molto di più in 4 o più. Da soli non è un gioco, è un monologo.

Ci si può unire a una stanza solo quando è **in attesa** (lobby o pausa tra un round e l'altro), non nel bel mezzo di un round.

---

## Il turno di gioco

Ogni partita è composta da una serie di **round**. Il numero di round dipende da quanti **spazi vuoti** ci sono in totale nelle carte-frase del mazzo, diviso il numero di giocatori (arrotondato per difetto) — quindi più siete, prima finisce, e prima potete iniziare la rivincita.

### I ruoli nel round

| Ruolo | Chi è | Cosa fa |
|-------|-------|---------|
| **Interrogante** | Chi ha vinto il round precedente (o il Master al primo round) | Legge la frase e sceglie la risposta migliore |
| **Giocatore** | Tutti gli altri | Scelgono le carte dalla propria mano per completare la frase |

### Come va un round, passo per passo

```
1. L'interrogante clicca "Inizia" (primo round) o "Continua" (round successivi)
2. Tutti i giocatori ricevono la carta-frase del round
3. I giocatori (escluso l'interrogante) scelgono le carte dalla mano
4. Tutta la stanza vede chi ha già risposto e chi manca
5. Quando tutti hanno risposto, l'interrogante vede le risposte — in forma anonima
6. L'interrogante sfoglia le risposte con le frecce e sceglie la sua preferita
7. Viene rivelato chi ha vinto il round
8. Il vincitore diventa il prossimo interrogante
9. Si ricomincia — finché non finiscono i round o la dignità
```

Dalla schermata del vincitore si può **scaricare un'immagine riepilogativa** del round, con la frase e tutte le risposte. Perfetta per ricattare gli amici in un secondo momento.

---

## Le carte

### Carte Frase 🟡

Contengono una frase con uno o più spazi vuoti `_`. Il numero di `_` indica quante carte-completamento bisogna giocare per quel round.

**Esempi:**
> *"_ è un ottimo rimedio per il cancro"* → 1 carta da giocare
> *"_ è buono, ma _ è molto meglio!"* → 2 carte da giocare
> *"Questo weekend il solito: venerdì sera _, sabato _ e domenica mattina _"* → 3 carte da giocare

Quando una frase ha più spazi, le carte vanno scelte **nell'ordine** in cui vuoi che riempiano gli spazi: la prima carta scelta va nel primo spazio, la seconda nel secondo e così via. Ogni carta mostra il suo numerino.

### Carte Completamento 🟢

Sono le carte che i giocatori tengono in mano. Contengono parole, frasi o nomi da inserire nella carta-frase. Ogni giocatore ha sempre **13 carte** in mano — dopo ogni round le mani vengono riportate a 13 pescando dal mazzo. Quando il mazzo finisce, gli scarti vengono rimescolati e rientrano in gioco.

### La capitalizzazione automatica ✨

Il gioco è abbastanza sveglio da mettere le maiuscole al posto giusto da solo. Funziona così:

- Se la carta viene inserita **a inizio frase** o **dopo un punto** (o `!` / `?`), la prima lettera viene resa maiuscola
- Se la carta compare **in mezzo alla frase**, la prima lettera viene resa minuscola
- Le carte che iniziano con **`§`** sono nomi propri (persone, personaggi, ecc.) — il simbolo non viene visualizzato, ma dice al gioco di tenere sempre la maiuscola
- Alcune frasi usano marcatori speciali negli spazi vuoti (per esempio per scrivere il completamento **TUTTO IN MAIUSCOLO**): non li vedrai mai, ma li troverai spiegati in [Mazzi Personalizzati](Mazzi-Personalizzati#i-simboli-speciali)

In pratica non devi preoccuparti di niente — le carte vengono bene qualunque sia la posizione in cui finiscono.

---

## Punteggio e fine partita

- Chi viene scelto dall'interrogante come risposta migliore guadagna **1 punto** e diventa il prossimo interrogante
- La partita finisce automaticamente quando si raggiunge il numero di round previsto
- Viene mostrata la **classifica finale** con i punti di tutti — il momento di gloria o di vergogna, dipende da come è andata

Il **Master** può anche terminare la partita in anticipo con il tasto **Termina** nella schermata di attesa tra un round e l'altro (il tasto compare solo a lui e solo dopo il primo round), se ad esempio qualcuno deve andare a dormire o semplicemente ha già vinto troppo. A partita finita la stanza viene chiusa.

---

## Le espansioni

Prima di avviare il primo round, il Master può aprire il pannello **Espansioni** e scegliere quali mazzi usare nella partita. Il mazzo **standard** è già selezionato di default. Si possono combinare più mazzi ufficiali oppure caricare uno o più mazzi personalizzati in formato `.json`.

Una volta che la partita è partita, il mazzo non si cambia più — quindi scegli bene.

📖 [Come creare un mazzo personalizzato →](Mazzi-Personalizzati)

---

## Menu, chat e opzioni

Nella barra in alto durante la partita trovi tre tasti:

| Tasto | Cosa fa |
|-------|---------|
| **Ricarica** | Ricarica la pagina (la partita non si perde, vedi sotto) |
| **Chat** | Chat testuale della stanza, con un contatore dei messaggi non letti |
| **Menu** (pausa) | Codice stanza, lista dei giocatori, **Esci**, **Opzioni**, **Segnala** e **Suggerisci** |

- **Opzioni:** musica, suoni e vibrazione, ognuno attivabile o disattivabile.
- **Esci:** lasci la stanza. Le tue carte tornano nel mazzo; se eri l'interrogante il ruolo passa a un altro giocatore, se eri il Master passa il comando a un altro.
- **Cacciare qualcuno:** nella lista giocatori del menu il Master vede una **X** accanto agli altri giocatori per cacciarli dalla stanza (fantasmi rimasti dentro, gente che non risponde più...). Chi viene cacciato torna alla home.
- **Segnala:** hai trovato una frase o un completamento sbagliato? Toccalo, aggiungi una nota se vuoi e invia: ce lo ritroviamo scritto e lo sistemiamo.
- **Suggerisci:** ti è venuta in mente una frase o una carta da mettere nel gioco? Scrivila e inviala (fino a 15 per volta).

---

## Disconnessioni e riconnessioni

Se un giocatore si disconnette, il server non lo butta fuori subito: lo segna come **offline** e aspetta circa **1 minuto** (3 sui server in modalità cluster) prima di rimuoverlo. Se si riconnette in tempo — anche da un altro dispositivo o dopo aver chiuso il browser, grazie al token e al codice salvati automaticamente — riprende la partita esattamente da dove l'aveva lasciata. Basta riaprire il sito: se hai una partita in corso vieni riportato dentro da solo.

Se ti perdi un messaggio dal server e ti ritrovi con la schermata rimasta indietro rispetto agli altri, il gioco se ne accorge e ti rimette in pari da solo dopo qualche secondo.

Se la stanza scende sotto il numero minimo di giocatori (2), la partita si mette in pausa nella schermata di attesa finché non ritorna. Se i giocatori rimangono zero e nessuno si riconnette, la stanza viene eliminata automaticamente.
