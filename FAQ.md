Qualcosa non va? Prima di aprire una issue, controlla qui — probabilmente la risposta c'è già.

---

## Problemi durante il gioco

### "La partita non parte — il pulsante Inizia non si vede"

Il pulsante **Inizia** è visibile solo all'interrogante (il Master al primo round). Se non lo vedi, non tocca a te avviare il round — aspetta che lo faccia il Master.

Se sei il Master e il pulsante non si vede comunque, probabilmente siete in meno di 3 giocatori. Il messaggio in lobby te lo dice chiaramente. Convince altri a unirsi.

---

### "Mi sono disconnessa e ora non riesco a rientrare"

Il gioco salva automaticamente la sessione nel browser tramite un token. Quando riapri la pagina o clicchi sul link della stanza, dovresti essere riportata direttamente in partita.

Se invece vedi la home e non rientri:
- Controlla che il browser non abbia cancellato il `localStorage` (alcune modalità privacy lo fanno)
- Prova ad aprire il link diretto della stanza: `https://cucuridu.onrender.com/partecipaStanza/CODICE`

Se la stanza è stata chiusa nel frattempo perché erano rimasti zero giocatori — hai perso. Ricomincia da capo.

---

### "Vedo l'errore SESSION_EXPIRED"

La tua sessione è scaduta oppure la stanza è stata chiusa mentre eri offline. Non c'è modo di recuperarla — torna alla home e crea o unisciti a una nuova stanza.

---

### "Vedo l'errore ALREADY_CONNECTED"

Hai già una scheda o un dispositivo connesso alla stessa stanza con lo stesso account. Il gioco non permette di essere connessa da due posti contemporaneamente.

Chiudi le altre schede/dispositivi e riprova. Se sei sicura di non averne altre aperte, aspetta qualche secondo — la sessione precedente si chiude da sola dopo un timeout.

---

### "Il gioco mi manda alla pagina di errore con scritto 'alreadyConnected'"

Stessa cosa del punto sopra, solo che il redirect è già avvenuto. Torna indietro, chiudi le altre schede e riprova.

---

### "Le risposte degli altri non arrivano e il gioco è bloccato"

Probabilmente uno dei giocatori si è disconnesso proprio mentre stava per inviare la risposta. Il server aspetta le risposte di tutti prima di passare alla fase successiva.

Soluzione: aspetta qualche secondo. Se il giocatore non si riconnette, il server lo rimuove automaticamente e il round va avanti da solo. Se anche dopo la rimozione il gioco non si sblocca, il Master può forzare la fine dal menu di pausa.

---

### "Il mio mazzo personalizzato viene rifiutato"

Il server rifiuta i mazzi che non rispettano i requisiti minimi. Controlla:

1. Hai **più di 5 carte-frase**?
2. Hai abbastanza **carte-completamento**? La formula è: `completamenti >= 36 + (numero_frasi × 3)`
3. Il file `.json` è stato generato tramite `/creaMazzo` e non modificato a mano?

Se tutto sembra a posto ma il mazzo viene ancora rifiutato, prova a rigenerare il `.json` dalla pagina `/creaMazzo` — a volte un file corrotto non dà errori evidenti.

---

## Problemi tecnici / installazione

### "Il server non parte e vedo un errore su port 7860"

La porta 7860 è quella fissa di produzione. In sviluppo il server sceglie una porta casuale e la stampa in console — non devi impostare niente.

Se sei in produzione (`NODE_ENV=production`) e la porta è già in uso, fermati il processo che la occupa oppure cambia la porta nell'ambiente Docker/Render.

---

### "Le immagini sono tutte rotte"

Il repository usa Git LFS per i file binari. Esegui:

```bash
git lfs install
git lfs pull
```

Se non vuoi installare Git LFS puoi andare avanti lo stesso — le immagini mancanti non bloccano il server, solo l'interfaccia sarà bruttina.

---

### "Il sito su HuggingFace si addormenta e ci mette tipo 30 secondi ad aprirsi"

HuggingFace Spaces con piano gratuito vanno in sleep dopo un po' di inattività. Non è un bug — è una scelta di hosting. Per una latenza zero usa Render (che ha comunque un free tier con spin-up lento) oppure hosta tu stessa il server.

---

## Non trovi la risposta qui?

Apri una [issue su GitHub](https://github.com/arco2121/CucuRidu/issues) con una descrizione del problema, cosa stavi facendo e — se c'è — l'errore esatto che vedi in console o a schermo. Cerchiamo di rispondere in tempi umani.