# 🦢 Gioco dell'Oca – multigiocatore

Gioco dell'oca leggero (una sola pagina HTML, nessuna installazione) per 2–4 giocatori.

## Come giocare su due tablet
1. Pubblica la cartella su un sito statico (es. **GitHub Pages**: Settings → Pages → scegli il branch e la cartella `/`).
2. Su entrambi i tablet apri l'indirizzo del sito.
3. Tablet 1: scrivi il nome e tocca **Crea partita online** → appare un codice di 4 lettere.
4. Tablet 2: scrivi il nome, inserisci il codice e tocca **Entra** (oppure apri il link `?room=CODICE`).
5. Il primo tablet tocca **Inizia partita**. Ognuno lancia i dadi quando è il suo turno.

I tablet si collegano direttamente (WebRTC tramite [PeerJS](https://peerjs.com), libreria inclusa in `peerjs.min.js`).
Serve una connessione internet solo per farli "trovare". Se un tablet ricarica la pagina, sulla schermata iniziale compare
**Riprendi / Rientra nella partita**.

C'è anche la modalità **Gioca su questo dispositivo** (2–4 giocatori sullo stesso tablet, senza rete).

## Regole
- Si lanciano 2 dadi; si vince arrivando **esattamente** alla 63 (i punti in eccesso si contano all'indietro).
- 🦢 Oca (5, 9, 14, 18, 23, 27, 32, 36, 41, 45, 50, 54, 59): ti muovi di nuovo degli stessi punti.
- 🌉 Ponte (6): vai alla 12.
- 💧 Pozzanghera (11, 25, 38, 47): scivoli indietro di 3.
- 🌳 Cespuglio (16, 29, 34, 56): stai fermo 1 turno.
- 🍺 Locanda (19): stai fermo 3 turni.
- 🕳️ Pozzo (31) e ⛓️ Prigione (52): bloccato finché arriva un altro giocatore o fai un doppio.
- 🌀 Labirinto (42): torni alla 39.  💀 Scheletro (58): torni alla partenza.
- Primo lancio: 6+3 → 26, 5+4 → 53.

## Test in locale
Apri `index.html` nel browser per la modalità su un solo dispositivo. Per provare l'online con un server PeerJS
locale: `index.html?peerhost=127.0.0.1&peerport=9000&peerpath=/&peersecure=0`.
