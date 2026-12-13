# admin.keipaddock.com

KeiPaddock Admin · gestione delle piste della Direzione KeiPRO (ADMIN-PISTE-01, 13/12/2026; non pubblico, `noindex`).

- Contenuto: stesso codice della Dashboard, solo le sezioni delle piste (Piste, Servizi ed eventi KeiPRO, Resoconti economici).
  Pacchetto da `keipro-srls/keipro-piattaforma` (main) con `bash strumenti/pacchetto-admin.sh`; il commit di origine è in testa a `sito/index.html`.
  Non si modifica qui: si cambia il sorgente e si rifà il pacchetto.
- Pubblicazione: GitHub Pages via GitHub Actions (`.github/workflows/pubblica.yml`) a ogni push su `main`, cartella `sito/`.
- Dominio: DNS su OVH `admin` CNAME `keipro-srls.github.io.`; Settings → Pages: Source «GitHub Actions», Custom domain admin.keipaddock.com, Enforce HTTPS.
- Database e autenticazione: progetto Supabase `kueahvxirppyjhfpmxii`.
