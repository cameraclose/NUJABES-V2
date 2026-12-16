# NUJABES V2

**by Alessio Guarino** · groove box nel browser: **un solo file HTML**, nessuna libreria, nessuna installazione, nessuna chiamata di rete.
Si apre con un doppio click e suona.

**Versione v1.0.0** · [Demo online](https://cameraclose.github.io/NUJABES-V2/)

---

## Come si usa

1. Scarica `nujabes-v2.html`.
2. Aprilo con un doppio click (Chrome, Safari, Firefox: funziona anche da `file://`).
3. Clicca una volta sulla pagina: il browser chiede di attivare l'audio.
4. Scegli una base ritmica nella sezione KIT e premi PLAY.

Nessun server, nessun account, nessuna dipendenza: tutto gira dentro il file.

## Cosa c'è dentro

**Trasporto e groove**
- Sequenziatore a 16 step, loop di 4 battute di default (fino a 8), swing fino al 75%, humanize.
- 12 tracce di fabbrica (ALL, KICK, SNARE, CLAP, HAT 1, HAT 2, PERC 1, PERC 2, SYNTH 1, SYNTH 2, DX, SAMPLER) piu 8 tracce nuove creabili a mano nella sezione TRACCE.
- 11 basi ritmiche pronte: BOOM BAP, JAZZ RAP, LO-FI HIP HOP, HOUSE, TECHNO, TRANCE, DUBSTEP, DRUM & BASS, AMBIENT, HARDSTYLE, CHILLOAT. Una base scrive solo il ritmo e si annulla con un solo CTRL+Z.
- Pannello VARIAZIONI: PIU GROOVE, PIU SWING, PIU ENERGIA, PIU ESSENZIALE, SORPRENDIMI, i chip LOCK che proteggono una traccia e la casella PROPONI NELLO SLOT LIBERO. Le ancore del groove (kick sul primo tempo, backbeat, pulsazione dell'hat) non vengono mai toccate.

**Struttura**
- SEQUENZE: tre viste sulla stessa musica. TIMELINE (clip per traccia, non distruttive), GRIGLIA (una riga per traccia) e KIT (i 16 componenti della batteria x 16 step).
- Timeline con zoom, snap, magnetica, split, clip trascinabili; il playback del pattern non viene mai distrutto.
- 8 slot di pattern per traccia, 8 scene, 8 slot SONG.

**Suono**
- Pannello SOUND con 12 parametri per traccia (cutoff, attack, sustain, detune, drive, index, pan, release, voices, tremolo, decay, humanize) e pannello FX con master/singolo, riverbero, chorus, filtro e repeater.
- 6 preset di voce (RHODES, SUB BASS, PLUCK, SAW LEAD, SOFT PAD, PULSE).
- MIC: registrazione dal microfono, CHOP automatico in 16 fette sui transienti, REVERSE, pitch e ritaglio delle fette.

**Tastiera melodica**
- Due ottave piene (C -> C), neri al 60% di un bianco, nome della nota solo sui Do.
- Scala evidenziata in viola, note fuori scala in arancio, tonica marcata.
- Chip SOLO SCALA: le note fuori scala non suonano.
- Tastiera del computer: `ZSXDCVGBHNJM` fa l'ottava bassa, `Q2W3ER5T6Y7U` quella sopra.
- Glissando col dito o col mouse, velocity dal tocco (0,5 -> 1,0), illuminazione morbida col playhead.

**Melodie**
- Editor MELODIE con viste STEP e PIANO ROLL, libreria di pattern, generatore automatico in 6 stili e quantizza.
- Accordi: OFF, MAGGIORE, MINORE, DIM, AUG, SUS2, SUS4, 6, MAJ7, MIN7, DOM7, MIN7b5, ADD9, MAJ9, MIN9 e DIATONICO 7.

**Due livelli di interfaccia**
- MODALITA AVANZATA (predefinita): tutto.
- MODALITA SEMPLICE: solo l'essenziale. Spariscono i comandi avanzati e i tre selettori dei pad diventano un controllo unico (PAD | TASTI).

**Altro**
- Salvataggio e caricamento progetti nel browser, import/export JSON, autosave opzionale.
- Export WAV del loop con coda, identico a quello che si sente.
- Legenda completa con ricerca (tasto `?`).

## Scorciatoie

| Tasto | Azione |
|---|---|
| `Spazio` | PLAY / STOP |
| `1` `2` `3` `4`, `QWER`, `ASDF`, `ZXCV` | i 16 pad |
| `ZSXDCVGBHNJM` / `Q2W3ER5T6Y7U` | la tastiera melodica (in vista TASTI) |
| `CTRL+Z` / `CTRL+SHIFT+Z` | annulla / ripeti |
| `?` | apri e chiudi la legenda |

## Codice sorgente

```
nujabes-v2.html    il programma: HTML, CSS e JavaScript in un file solo
_parts/            i sorgenti da cui il file viene assemblato
  _assemble.js     il builder: node _parts/_assemble.js
  a_head.html      il CSS
  b_body.html      il markup
  c_core.js .. p_variations.js  il motore, la UI, le variazioni
  cdp_*.js         le suite di test automatici (Chrome headless via CDP)
```

### Costruire

```bash
node _parts/_assemble.js     # genera nujabes-v2.html
```

### Test

Le suite girano in Chrome headless e verificano layout, interazioni, audio e suoni:

```bash
node _parts/cdp_test.js nujabes-v2.html
node _parts/cdp_tastiera.js nujabes-v2.html
node _parts/cdp_modo.js nujabes-v2.html
```

## Crediti

**NUJABES V2** è di **Alessio Guarino**, costruito con l'aiuto di **MiniMax Code**.
I crediti compaiono anche dentro l'app: nella barra in alto, nel menu PROGETTO e nella legenda (voce LICENZA MIT).

Copyright (c) 2026 Alessio Guarino.

## Licenza

**MIT License** — Copyright (c) 2026 Alessio Guarino.

> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

NUJABES V2, © 2026 Alessio Guarino.
Codice con licenza MIT; testi, documentazione e grafica originali con licenza [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Vedi [LICENSE](LICENSE).
