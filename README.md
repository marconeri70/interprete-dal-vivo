# Interprete dal vivo

Web app installabile per conversazioni faccia a faccia in due lingue:

- **Ascolta l'altro**: sottotitoli tradotti in diretta nella tua lingua.
- **Tieni premuto e parla**: la tua frase viene tradotta e letta a voce nella lingua dell'altro.
- **Trascrizione bilingue** della conversazione, con scheda Note (riepilogo, punti chiave, cose da fare), copia e download.

12 lingue disponibili. Funziona in Chrome (telefono e computer): il riconoscimento vocale è quello del browser e serve il permesso per il microfono.

Nota onesta: dal browser non è possibile catturare l'audio di Zoom/Teams né fare da microfono virtuale in una videochiamata; per quello serve un'app nativa come Cicada. Questa versione è pensata per la conversazione dal vivo, con la persona davanti o con l'audio che esce dal dispositivo.

## Sviluppo

Singolo `index.html` senza build, più `manifest.webmanifest`, `sw.js` e `icon.svg` per l'installazione come PWA. Pubblicata con GitHub Pages.
