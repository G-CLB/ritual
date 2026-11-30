# Ritual — Habit Tracker

PWA personale in HTML, CSS e JavaScript vanilla. I dati sono salvati localmente nel browser.

## Avvio locale
Il Service Worker richiede HTTPS o localhost. Non aprire `index.html` con doppio clic.

Con Python installato:
1. Apri il terminale nella cartella del progetto.
2. Esegui `python3 -m http.server 8000` (su Windows può essere `py -m http.server 8000`).
3. Apri `http://localhost:8000`.

## Pubblicazione
Carica l'intera cartella su un hosting statico HTTPS (ad esempio GitHub Pages o Netlify). Mantieni la struttura dei file.

## Installazione iPhone
1. Apri l'URL pubblicato con Safari.
2. Tocca Condividi.
3. Scegli Aggiungi alla schermata Home.
4. Conferma con Aggiungi.
5. Avvia Ritual dalla nuova icona.

## Backup
Impostazioni → Esporta backup JSON. Conserva il file in un luogo sicuro. Per ripristinarlo usa Importa backup JSON.

## Limiti importanti
- Non c'è sincronizzazione tra dispositivi: localStorage è specifico del browser/dispositivo.
- La cancellazione dei dati del sito può eliminare anche le abitudini. Esporta regolarmente un backup.
- I dati non vengono inviati a server.
- Le statistiche iniziano dalla data di creazione delle abitudini.
