Qualcosa non va? Prima di aprire una issue, controlla qui — probabilmente la risposta c'è già.

---

## Problemi durante il gioco

### "La partita non parte — il pulsante Inizia non si vede"

Il pulsante **Inizia** (o **Continua**, dal secondo round in poi) è visibile solo all'interrogante (il Master al primo round). Se non lo vedi, non tocca a te avviare il round — aspetta che lo faccia lui.

Se sei il Master e il pulsante non si vede comunque, o la schermata dice "Wait per altri giocatori", siete in meno di 2 giocatori. Convinci qualcun altro a unirsi.

---

### "Premo Inizia ma esce 'non ci sono abbastanza carte per divertirsi'"

Il server controlla che i mazzi scelti abbiano abbastanza completamenti per riempire la mano di tutti (**13 carte a testa**). Se siete in tanti e state giocando con un mazzo piccolo non ce la fa: apri il pannello **Espansioni** e aggiungi un mazzo grande (per esempio lo standard) o altre espansioni.

---

### "Mi sono disconnessa e ora non riesco a rientrare"

Il gioco salva la sessione nel browser (cookie, token e un codice personale nel `localStorage`). Quando riapri il sito, se hai una partita in corso vieni riportata direttamente dentro.

Se invece vedi la home e non rientri:
- Controlla che il browser non abbia cancellato il `localStorage` e i cookie (alcune modalità privacy lo fanno)
- Riapri il sito dallo stesso indirizzo da cui stavi giocando (se usi il portale `cucuridu-portal.web.app` ti riporta sul server giusto)
- Non provare a usare il link di invito `/partecipaStanza/CODICE`: serve a entrare come giocatore **nuovo**, e a partita iniziata non ti fa entrare

Il server aspetta circa un minuto (tre sui server in modalità cluster) prima di buttare fuori chi è offline. Se la stanza è stata chiusa nel frattempo perché erano rimasti zero giocatori — hai perso. Ricomincia da capo.

---

### "Vedo l'errore SESSION_EXPIRED" / "La tua sessione è scaduta"

La tua sessione è scaduta oppure la stanza è stata chiusa mentre eri offline. Non c'è modo di recuperarla — torna alla home e crea o unisciti a una nuova stanza.

---

### "Vedo l'errore INVALID_KEY" / "Impossibile riconnettersi al server"

Il server ha cambiato la chiave con cui firma le sessioni, di solito perché si è riavviato (o perché hai cambiato server) e **non ha una `JWTKEY` fissa**. Le sessioni vecchie non valgono più: torna alla home e riparti. Se hosti tu il server, imposta `JWTKEY` (vedi [Installazione](Installazione#variabili-dambiente)).

---

### "Il gioco mi manda alla pagina di errore con scritto 'alreadyConnected'"

Hai già una scheda o un dispositivo connesso alla stessa stanza con lo stesso account. Chiudi le altre schede/dispositivi e riprova. Se sei sicura di non averne altre aperte, aspetta qualche secondo — la sessione precedente si chiude da sola dopo un timeout.

---

### "Le risposte degli altri non arrivano e il gioco è bloccato"

Probabilmente uno dei giocatori si è disconnesso proprio mentre stava per inviare la risposta. Il server aspetta le risposte di tutti prima di passare alla fase successiva, ma:

- se tutti quelli che dovevano rispondere hanno risposto, la stanza si sblocca da sola in pochi secondi (il client chiede un riallineamento ogni tanto)
- se qualcuno è sparito, dopo il timeout di disconnessione viene rimosso e il round va avanti da solo
- se non vuoi aspettare, il **Master può cacciarlo subito** con la **X** accanto al suo nome nel menu di pausa

Se proprio non si sblocca, ricarica la pagina (il tasto in alto a sinistra): non perdi la partita.

---

### "Sono rimasta ferma su una schermata vecchia mentre gli altri sono già al turno dopo"

Succede quando un messaggio del server arriva mentre la tua connessione sta saltando. Il gioco se ne accorge e ti riallinea da solo entro qualche secondo. Se non succede, ricarica la pagina.

---

### "Il mio mazzo personalizzato viene rifiutato"

Il server rifiuta i mazzi che non rispettano i requisiti minimi, e ti dice anche perché. Controlla:

1. Il mazzo (o l'insieme dei mazzi che hai selezionato) ha **almeno 1 carta-frase**?
2. In tutto, i mazzi selezionati hanno **almeno 20 carte-completamento**? (Il conteggio è sul totale: un mazzetto piccolo a tema si può usare insieme a uno grande)
3. Il file `.json` è stato generato tramite `/creaMazzo` e **non modificato a mano**? Il file porta con sé una firma (hash SHA-256) e se cambia anche una virgola viene scartato
4. Stai caricando i mazzi **prima** di iniziare il primo round? Dopo non si possono più cambiare

Se tutto sembra a posto ma il mazzo viene ancora rifiutato, prova a rigenerare il `.json` dalla pagina `/creaMazzo` — a volte un file corrotto non dà errori evidenti.

---

### "Una carta è sbagliata / ho un'idea per una carta"

Dal **menu di pausa** (tasto in alto a destra) usa **Segnala** per le carte sbagliate o **Suggerisci** per proporne di nuove. Arrivano a noi e le sistemiamo.

---

## Problemi tecnici / installazione

### "Il server non parte e vedo un errore su port 7860"

La porta 7860 è quella fissa usata quando `ON_PLATFORM=true`. Senza quella variabile il server sceglie una porta casuale e la stampa in console — non devi impostare niente.

Se sei in produzione e la porta è già in uso, fermati il processo che la occupa oppure cambia la mappatura della porta nell'ambiente Docker/Render.

---

### "Il server in produzione parte ma sulla porta sbagliata / il `-p 7860:7860` non funziona"

Ti manca `ON_PLATFORM=true`. Vedi [Installazione](Installazione#deploy-con-docker).

---

### "Vedo 'ATTENZIONE: JWTKEY non impostata' nei log"

Il server funziona lo stesso, ma a ogni riavvio (o passando da un'istanza all'altra) i giocatori in partita vengono disconnessi. Imposta la variabile `JWTKEY`, uguale su tutti i deploy.

---

### "Ho attivato USE_CLUSTER ma il server si comporta come single"

Se il cluster non riesce a partire (chiavi del database mancanti o sbagliate) il server stampa `Cluster failed => ...` e ricade in modalità single. Controlla le variabili `DATABASE_*` e che il database abbia lo schema aggiornato (vedi [Installazione](Installazione#modalità-cluster-database-condiviso)).

---

### "In LAN gli amici non riescono a entrare nella mia stanza"

- Siete sulla **stessa rete**? (stesso Wi-Fi, oppure collegati all'hotspot del telefono che ospita la partita)
- Il link che hai condiviso ha l'indirizzo giusto? Dal menu di pausa premi **Aggiorna IP** e condividilo di nuovo
- Su desktop, il firewall potrebbe bloccare le porte **3000** e **3001**

---

### "Il sito su HuggingFace si addormenta e ci mette tipo 30 secondi ad aprirsi"

HuggingFace Spaces con piano gratuito vanno in sleep dopo un po' di inattività. Non è un bug — è una scelta di hosting. Anche Render ha un free tier con spin-up lento. Il portale `cucuridu-portal.web.app` prova da solo i vari server e ti manda su uno sveglio, ma se sono tutti addormentati un po' di attesa è inevitabile. Per una latenza zero hosta tu il server, oppure usa l'app in modalità LAN.

---

## Non trovi la risposta qui?

Apri una [issue su GitHub](https://github.com/arco2121/CucuRidu/issues) con una descrizione del problema, cosa stavi facendo e — se c'è — l'errore esatto che vedi in console o a schermo. Cerchiamo di rispondere in tempi umani.
