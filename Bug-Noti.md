# Bug Noti

## `prendiCarteByIndex` usa `slice` invece di `splice`

**File:** `include/script/Mazzo.js`

`Array.slice` non muta l'array originale, quindi le carte non vengono mai rimosse e il metodo restituisce sempre un array vuoto.

```js
// ❌ Attuale (sbagliato)
this.carte.push(this.carte.slice(carta, 1)[0]);

// ✅ Fix
temp.push(this.carte.splice(carta, 1)[0]);
```

---

## `aggiungiRisposta` accede al giocatore per indice anziché per ID

**File:** `include/script/Stanza.js`

```js
// ❌ Attuale (sbagliato)
this.giocatori[giocatoreId].prendiMano(...)

// ✅ Fix
this.giocatori.find(g => g.id === giocatoreId).prendiMano(...)
```

---

## Typo `Stanza` invece di `Stanze` in `scegliVincitore`

**File:** `app.js`

Accede alla classe `Stanza` invece del registro `Stanze`, causando un `TypeError` a runtime.

```js
// ❌ Attuale
socket.data.referenceUtente = Stanza[stanzaId].giocatori.find(...)

// ✅ Fix
socket.data.referenceUtente = Stanze[stanzaId].giocatori.find(...)
```

---

## Doppio binding porta HTTP

**File:** `app.js`

`app.listen(port)` e `serverConfig.listen()` vengono entrambi chiamati. Solo `serverConfig` (usato da Socket.IO) deve fare il `.listen()`.

```js
// ❌ Attuale
app.listen(port, ...)

// ✅ Fix
serverConfig.listen(port, ...)
```

---

## Path errato nel costruttore di `Mazzo`

**File:** `include/script/Mazzo.js`

La precedenza degli operatori fa sì che la ternaria venga valutata prima di `path.join`, producendo un path malformato.

```js
// ❌ Attuale
path.join(__dirname, "../include/cards/" + pack + "/" + data["tipoMazzo"] === TipoMazzo.COMPLETAMENTI ? "completamenti.json" : "frasi.json")

// ✅ Fix
path.join(__dirname, "../include/cards/" + pack + "/", data["tipoMazzo"] === TipoMazzo.COMPLETAMENTI ? "completamenti.json" : "frasi.json")
```

---

## `scegliVincitore` distribuisce carte frasi invece di completamenti

**File:** `include/script/Stanza.js`

```js
// ❌ Attuale
this.mazzoFrasi.prendiCarte(1)

// ✅ Fix
this.mazzoCompletamenti.mazzo.prendiCarte(1)
```
