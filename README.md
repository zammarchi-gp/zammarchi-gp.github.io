# Sito personale — Gianpaolo Zammarchi

Sito statico (un solo file `index.html`, nessuna dipendenza) pensato per GitHub Pages.

## Pubblicazione su GitHub Pages

1. Su GitHub crea un nuovo repository **pubblico** chiamato `TUOUSERNAME.github.io`
   (sostituisci con il tuo username: così il sito sarà su `https://TUOUSERNAME.github.io`).
2. Nel repository: **Add file → Upload files**, trascina `index.html`, `.nojekyll` e questo `README.md`, poi **Commit changes**.
3. Vai in **Settings → Pages**: in *Build and deployment* scegli *Deploy from a branch*, branch `main`, cartella `/ (root)`, **Save**.
4. Dopo 1–2 minuti il sito è online all'indirizzo indicato nella stessa pagina.

## Modifiche frequenti

- **Contatti** (email, Google Scholar, ORCID): in `index.html` cerca il commento `Contatti`, togli `<!--` e `-->` e inserisci i tuoi link.
- **Pubblicazioni in evidenza**: sono nell'elenco `<ol class="pubs featured">`. Per spostare un lavoro tra "in evidenza" e "Altre", taglia e incolla il blocco `<li>…</li>` corrispondente. Ricorda di aggiornare il numero nel badge `<span class="count">` della sezione apribile.
- Le sezioni apribili usano il tag HTML standard `<details>`, quindi funzionano su GitHub Pages senza JavaScript.
