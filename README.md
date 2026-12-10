# misterprolab.it — sito MisterProLab

Sito statico (HTML/CSS, nessun build step) che sostituisce il precedente sito Runable.

## Contenuti

- `index.html` — homepage: hero, CoachBoard (funzioni, prezzo, percorso codice invito), libri, community
- `libro.html` — pagina dedicata ai libri (raggiungibile anche come `/libro`, è la pagina a cui punta il QR in fondo ai libri)
- `styles.css` — stile condiviso (brand: verde #0E5A3C, oro #D4AF37; Montserrat + Inter)
- `assets/` — logo e copertine dei libri

## Deploy su Render (2 clic)

1. Su [render.com](https://render.com) → **New** → **Static Site**
2. Collega il repository GitHub `Misterprolab/Misterprolab-site`
3. Render legge `render.yaml`: build command vuoto, publish path `.` — lascia tutto com'è e premi **Create Static Site**
4. A deploy finito il sito è visibile all'indirizzo `*.onrender.com` assegnato da Render: controllalo prima di collegare il dominio

Ogni modifica successiva pubblicata su GitHub (branch `main`) viene ridistribuita automaticamente da Render.

## Collegare il dominio misterprolab.it

1. In Render, apri il servizio → **Settings** → **Custom Domains** → aggiungi `misterprolab.it` e `www.misterprolab.it`
2. Render mostra i record DNS da impostare (un record A/ALIAS per il dominio principale e un CNAME per `www`)
3. Nel pannello DNS del dominio (dove è registrato misterprolab.it, oggi Cloudflare) sostituisci i record che puntano al vecchio sito Runable con quelli indicati da Render
4. Attendi la propagazione DNS (da pochi minuti a qualche ora): Render attiva automaticamente il certificato HTTPS

**Importante:** tieni attivo il vecchio sito Runable finché il nuovo non è online sul dominio; solo dopo lo switch DNS puoi dismetterlo senza rischi di downtime.

## Note

- Il link Amazon del primo libro punta alla ricerca per ISBN (9798150909175): quando la pagina prodotto sarà attiva, sostituirlo con il link diretto in `index.html` e `libro.html`.
- CoachBoard è raggiungibile da `https://app.misterprolab.it`.
