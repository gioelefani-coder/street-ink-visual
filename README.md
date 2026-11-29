# street-ink-visual

Skill estetica per agenti AI: **cartone animato a inchiostro con cel shading**, cultura sneaker/street anni '90. Un sistema, non un elenco di ricette — vale per illustrazioni, card, poster, loghi, icone, etichette, social, merch e UI.

Non è una skill di processo: fornisce lo strato visivo (identità, palette, valori e gerarchia dell'occhio, qualità della linea, ambiente, catalogo dei dettagli, specifiche per supporto) da innestare in un brief prodotto altrove.

## File

| File | Contenuto |
|---|---|
| `SKILL.md` | nucleo: identità, palette, dettaglio per scala, composizione, ambiente, profondità, soggetti, prompt, anti-pattern, workflow |
| `eye-appeal.md` | **perché l'immagine tiene l'occhio**: tre valori e 60/30/10, eroe e budget di contrasto, silhouette e tangenti, colore 70/20/10, tre scale di forma, pieno/vuoto, racconto (oggetto che contraddice, testimone), sei correzioni di finitura, tell della composizione generata, mini-diagnostica |
| `pen-line.md` | **qualità del tratto**: spessore modulato e affusolato, angoli che sconfinano, oscillazione lenta, due inchiostri + matita, tratteggio che segue la forma, firme di mano, ripetizioni variate, dieci tell dell'automatismo, blocco prompt per il modello, resa in UI |
| `depth-details.md` | gerarchia 3:2:1, le quattro ombre, regola del gancio, catalogo dei dettagli per oggetto, quattro livelli (L1–L4) e budget dei segni, profondità nelle UI piatte |
| `prompting.md` | grammatica del prompt, esempio di riferimento completo, blocco "dettagli al massimo", tabella correzioni |
| `street-environment.md` | i tre strati, vocabolario dei segni per ambiente, sei ricette di scena, palette ambiente, densità 60/30/10 |
| `supporti.md` | tabella palette con hex, adattamenti per supporto (logo, icone, poster, social, merch, sticker, UI…), pipeline della character card |

## Ordine di applicazione

1. **Occhio** (`eye-appeal.md`): tre valori, eroe, silhouette, ritmo. Se salta questo, il dettaglio non salva nulla.
2. **Tratto** (`pen-line.md`): la linea è tracciata a penna, non vettoriale.
3. **Dettaglio** (`depth-details.md` + `street-environment.md`): segni per oggetto, budget, ambiente.
4. **Prompt** (`prompting.md`): quello che si scrive al modello, senza numeri in pixel.

## Regole non negoziabili

- Contorno nero pieno, **spessore modulato lungo la linea** (affusolato alle estremità, pieno sul lato in ombra), gerarchia 3:2:1 e poi L1–L4 per il massimo dettaglio.
- Angoli che sconfinano di 2–5 px, un angolo su quattro aperto, nessun cerchio perfetto: la linea è tracciata, non vettoriale.
- **Un eroe per immagine**, tre valori soli, contrasto e dettaglio dimezzati verso i bordi.
- Colori piatti e saturi, max 5 oltre a nero e bianco; un solo accento caldo dominante, saturazione solo sul fuoco.
- Ombre geometriche piene a bordo netto, una sola direzione; ombre di contatto e occlusioni.
- Nessuna texture sovrapposta: niente gradienti, blur, retino, grana, 3D.
- L'ambiente non è mai vuoto: densità 60/30/10.
- Il testo non si genera mai nell'immagine: si compone a parte in HTML/CSS/SVG.

## Installazione

Come skill di progetto, copia la cartella in `.agents/skills/street-ink-visual/` (oppure carica `SKILL.md` come skill dell'account). I sei file di riferimento restano accanto a `SKILL.md`.

## Licenza

MIT.
