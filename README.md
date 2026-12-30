# Pi Greco in Base 3 (Ternario)

Generatore a flusso continuo delle cifre di Pi Greco nel sistema di numerazione ternario (base 3), disponibile come script Python e come interfaccia web.

## Algoritmo

Gli algoritmi *spigot* tradizionali sono spesso specializzati per la base 10. Questo progetto usa uno Spigot generalizzato con **controllo dinamico dei limiti** ed estrae un *trit* solo quando i limiti inferiore e superiore coincidono.

## Script Python

- Flusso continuo tramite generatore `yield`.
- Output ANSI colorato nel terminale: `0` rosso, `1` verde, `2` blu.

Avvio:

```bash
python3 pi_ternario.py
```

## Interfaccia web

Apri [`pi_greco_ternario.html`](./pi_greco_ternario.html) in un browser. La pagina usa Tailwind CSS da CDN, quindi per il rendering completo è necessaria una connessione Internet.

- Avvia, metti in pausa o azzera la generazione.
- Controlla il numero di cifre ternarie calcolate nel pannello Visualizzazione.
- Scegli la vista a cifre o a pixel 1:1 (un trit per pixel del display).
- RGB originale è la palette predefinita; puoi anche modificare i colori delle cifre.
- Palette disponibili: Midnight Minimal, Cyberpunk Soft, Nordic Dark, Foresta Profonda, Carta e Inchiostro, Brezza Marina, Sabbia Calda, Studio Moderno, Tramonto Retrò, Botanica Moderna, Pop Tecnologico e Monocromo Caldo.
- L'area di output occupa lo spazio disponibile e supporta lo scorrimento automatico.
- [`pi-greco.svg`](./pi-greco.svg) è usato come logo e favicon.
