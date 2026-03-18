FIX 3

Questa versione toglie del tutto i redirect.
Il motivo dell'errore "Unexpected token '<'" è che Netlify stava restituendo HTML invece di JSON.
Con questa versione:
- niente redirect catch-all
- solo publish = "."
- functions = "netlify/functions"

PASSI:
1. Estrai questo ZIP
2. Sostituisci TUTTO nel repository GitHub
3. Netlify -> Trigger deploy -> Clear cache and deploy site

TEST DIRETTO:
apri
/.netlify/functions/matches?competition=SA&date=2026-03-18
se vedi JSON, il problema è risolto
