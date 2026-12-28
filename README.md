# Niky's Book Tracker 📚

Versione "libri" di Niky's Game Tracker: stessa app, stessa struttura, adattata alla lettura.
Webapp statica (un solo `index.html`, installabile come PWA) con salvataggio nel browser e sync opzionale su GitHub.

## Schede
- ⭐ **Wishlist** – libri che aspetti / vuoi (annunciato · uscito · ottenuto), priorità, data di uscita con countdown, link pubblico a sola lettura
- 📅 **Calendario** – prossime uscite
- 📚 **I miei libri** – la libreria: formato (cartaceo/eBook/audiolibro), copertina, edizione, prezzo, ore lette
- 📖 **Gestione Letture** – stati (da iniziare, in lettura, in pausa, da recensire, rilettura, finito, abbandonato), TBR Roulette, resoconto con filtri e viste salvate
- 🔥 **Binge Reading** – maratone di lettura (ferie, weekend…) con estrazione a sorte e rotazione
- 📈 **Statistiche** – KPI, heatmap, streak, costo per ora, spesa, autori più letti, badge, Wrapped
- 🏆 **BOTY** – Book of the Year, cerimonia a tappe
- 📝 **Note**
- ⏱ **Time to Read** – cronometro di lettura, sessioni manuali, statistiche

## Pubblicazione
Basta servire la cartella in modo statico (es. GitHub Pages). Il Sync GitHub usa di default `olivieridomenicopodcast/Book-Tracker`, file `niky-book-tracker-data.json`: si può cambiare dal pulsante ☁️ Sync.
I dati nel browser usano chiavi `nikyBook*`, quindi non si mescolano con quelli del Game Tracker.
