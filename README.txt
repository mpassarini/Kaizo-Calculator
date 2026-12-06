TOVISIX KAIZO DAMAGE CALCULATOR

Contenuto:
- index.html: calcolatore
- manifest.webmanifest e icone: installazione come web app
- sw.js: cache offline dopo la prima apertura

IMPORTANTE:
Per installarlo sulla schermata Home dell'iPhone come web app, i file devono essere pubblicati su un indirizzo HTTPS.
Aprire un file HTML locale da File/Safari non offre la stessa installazione PWA.

Procedura semplice con GitHub Pages:
1. Crea/accedi a un account GitHub.
2. Crea un nuovo repository pubblico, ad esempio "kaizo-calculator".
3. Carica TUTTI i file di questa cartella nella radice del repository.
4. In Settings > Pages, scegli "Deploy from a branch", branch "main", folder "/ (root)", poi Save.
5. Attendi la pubblicazione e apri l'indirizzo HTTPS mostrato da GitHub Pages in Safari su iPhone.
6. Tocca Condividi > Aggiungi alla schermata Home > Aggiungi.

Dopo la prima apertura online, la web app conserva le risorse e può funzionare offline.
