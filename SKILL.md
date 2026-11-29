---
name: street-ink-visual
description: Cartone animato a inchiostro con cel shading, cultura sneaker/street anni '90: quattro livelli di tratto a penna (spessore modulato, angoli che sconfinano), gerarchia dei valori e dell'occhio, colori piatti, ambiente street a tre strati, ombre geometriche nette, catalogo e budget dei dettagli. Per illustrazioni, card, poster, loghi, icone, etichette, social, merch, UI.
---

# Street Ink Visual

Cartone animato a inchiostro con cel shading, cultura sneaker/street anni '90. Un sistema, non un elenco di ricette: vale per illustrazioni, card, poster, loghi, icone, etichette, social, merch, UI. Dichiara sempre: **supporto**, **soggetto**, **tipo** (*scena* = azione in un ambiente, *tavola* = figura in posa) e **livello di dettaglio** (normale / massimo, §6).

## 1. Identità

- **Contorno nero pieno**, 3–5 px su 1000 px, con lo spessore che varia lungo la linea (entrata e uscita a punta, pieno sul lato in ombra); gli angoli sconfinano di 2–5 px e uno su quattro resta aperto (`pen-line.md` §1–2).
- **Cel shading a tre toni**: base, ombra piena a bordo netto, luce bianca. Niente gradienti o blur.
- **Colore piatto e saturo**, max 5 colori + nero e bianco.
- **Nessuna texture sovrapposta**: niente kraft, retino, crepe, timbri, fotocopia. La texture si disegna a linea, non si incolla.
- **Proporzioni tozze**: testa 1/3–1/4, arti corti, mani a guanto, muso corto.
- **Scena, non posa**: un istante, inquadratura alta.
- **Ambiente street**: il fondo non è mai vuoto (§5).
- **Profondità a tratti**: spessori gerarchici, ombre di contatto e occlusione, primo piano tagliato (§6).
- **Ombre geometriche**: forma piena a bordo netto, una sola direzione.
- **Ogni cosa ha i suoi segni**: pelo, cuciture, lacci, maglie, lamelle, pieghe (catalogo `depth-details.md` §8).
- **Umorismo**: espressioni esagerate, sudore, sporco, cose che cadono.

## 2. Palette

Inchiostro `#121014`, bianco `#F8F7F2`. Neutri (uno): cemento `#6F7175`, asfalto `#4A4C4B`, giunto `#2E3030`, crema `#F0E3C4`, cielo `#86C8E4`. Accenti (2–3): rosso `#CB2027`, giallo `#F6D22C`, blu `#23509E`, verde `#2F6B3D`, oro `#E1A72B`, arancio `#E0662A`. Street: mattone `#8E4A3A`, saracinesca `#9AA0A0`, muschio `#3E5233`. Pelo `#C07C3C` / `#8A5326` / `#A9ABA8`. Grafite del sotto-disegno `#8A8578`.
Max 5 colori oltre a nero e bianco, un solo accento caldo dominante, fondo più chiaro o più scuro del soggetto. Tabelle e combinazioni in `supporti.md`.

## 3. Dettaglio per scala

Icona 2–3 px / 2 colori · Logo 3–4 px / 2–3 · UI 2–3 px / 3–4 · Illustrazione 4–6 px su 1000 / 4–5 · Poster 7–10 px con neri pieni nelle ombre / 5–6. Sotto i 128 px resta la silhouette; sopra i 2000 px si ingrossa il contorno e si aggiungono i livelli di dettaglio (§6), non si moltiplicano gli oggetti. In ogni fascia lo spessore resta **modulato**, mai costante (`pen-line.md` §12).

## 4. Composizione

1. **Un istante chiaro**: se non si legge in 2 secondi, è sbagliata.
2. **Tre strati**: primo piano tagliato dal bordo, piano medio, fondo street.
3. **Inquadratura alta** (45–90°) per le scene; frontale per le tavole.
4. **3–6 oggetti a terra** che raccontano la storia.
5. **Un'ombra sola**: direzione unica, forma geometrica, stesso tono.
6. **Un eroe solo**: un fuoco, 2–3 secondi piani, dettaglio e contrasto concentrati lì e dimezzati ai bordi (`eye-appeal.md` §2).
7. **Cornice**: nessuna o bordo nero netto.

## 5. Ambiente street

**Nessuna zona vuota**: un'area grande e liscia vuole un segno d'usura.

- **Marciapiede**: giunti, tombino, caditoia, toppe, crepe a ramificazioni, gomme, cicche, scontrini, pozzanghera con riflesso piatto.
- **Parete**: mattoni, intonaco scrostato, poster strappati, tag a linea continua, fili, grondaia, condizionatore, saracinesca.
- **Negozio**: telaio colorato, adesivi, neon, scaffali, specchio.
- **Cortile**: cestino, sacchi, stendibiancheria, scala antincendio, citofono.
- **Notte**: lampione con alone piatto, insegne, finestre gialle a griglia.
- **Densità 60/30/10**: 60% calmo, 30% medio, 10% fitto al punto focale.

Vocabolario e ricette in `street-environment.md`.

## 6. Profondità e dettaglio

1. **Gerarchia 3:2:1**: contorno 5–6 px, forme interne 3–4 px, dettagli 1.5–2 px — e dentro ogni fascia lo spessore varia lungo la linea, con rapporto 1:3 tra minimo e massimo (`pen-line.md` §1).
2. **Ombra di contatto**: ellisse nera piena sotto ogni oggetto.
3. **Occlusione**: mezzaluna netta dove due forme si toccano (collo, ascelle, orlo, dita, suola).
4. **Sovrapposizione**: forma davanti più grossa, doppia linea all'incrocio, mai tangenti (`eye-appeal.md` §3).
5. **Luce di bordo**: bianco 2–3 px sul lato luce.
6. **Primo piano tagliato** in controluce.
7. **Prospettiva a un punto**: orizzonte a 1/3, mai sfocatura.
8. **Regola del gancio**: ognuna delle 4 zone ha un dettaglio a linea.
9. **Catalogo per oggetto**: 2–4 segni per cosa (`depth-details.md` §8).
10. **Massimo dettaglio**: quattro livelli (L1 silhouette, L2 struttura, L3 superficie, L4 micro-segni), budget di 40–60 segni su poster, micro-segni dentro le aree piatte, dettaglio che si infittisce sul punto focale e si dirada ai bordi (`depth-details.md` §9).
11. **UI piatte**: la profondità è lo stack, non la prospettiva — ombra di stack sotto ogni pannello, schermi incassati, tacche sulle manopole (`depth-details.md` §10).
12. **Imperfezione a penna**: 2–4 firme di mano per disegno (sconfinamento, correzione visibile, punto d'inchiostro, elemento fuori asse), tutte sul fuoco (`pen-line.md` §6).

## 7. Adattamenti

`supporti.md` per i supporti (logo, icone, poster, social, merch, card, UI).

## 8. Soggetti

Sneakerhead → lucida una scarpa davanti alla vetrina, scatole aperte, tombino, cicche. Panificio → fornaio contro l'impasto, farina, matterello caduto. Finanza → salvadanaio che scoppia, monete sull'asfalto, tizio in tuta. Concerto → dj accasciato sulla console, cavi, bicchieri, poster strappati. Birra → bottiglia che spruzza, luppolo e tappi per terra, cortile.
Metodo: soggetto → cosa fa → cosa è andato storto → oggetti a terra → tre strati → segni per oggetto.

## 9. Testo

Sempre composto a parte: genera `no text, no lettering` e aggiungi titoli ed etichette in HTML/CSS/SVG.

## 10. Prompt

Grammatica ed esempi in `prompting.md`. Struttura: chi fa cosa + inquadratura + primo piano tagliato + livelli di tratto + colore piatto + un tono d'ombra a bordo netto + ombre portate geometriche con stessa direzione + luci bianche e ombre di contatto + occlusione a collo e ascelle + proporzioni tozze + 3–6 oggetti + ambiente a tre strati + lista dei segni per oggetto + palette + formato + nessun testo.
**Negativi fissi**: `no gradients, no soft shadows, no blurred edges, no texture overlay, no halftone dots, no 3D, no text, no empty floor`.
**Negativi di tratto**: `no uniform stroke weight, no vector-clean curves, no perfect symmetry, no evenly spaced repetition, no automatic 45-degree hatching` (`pen-line.md` §10).
**Blocchi pronti**: tratto in `pen-line.md` §10, composizione in `eye-appeal.md` §9. I numeri in pixel non vanno nel prompt: sono criteri di verifica.

## 11. Anti-pattern

Gradienti, blur, glow, ombre morbide, 3D. Kraft, retino, crepe, timbri. Colori spenti. Proporzioni realistiche. **Ambiente vuoto** o tratti uguali. **Ombre sfumate**. **Oggetti lisci senza segni**. **Micro-segni sul contorno** o dettaglio uniforme ai bordi. Dettagli casuali. Testo generato, watermark, contorno assente.
**Tell dell'automatismo**: spessore costante, angoli chiusi a filo, cerchi geometrici, spaziatura identica nelle ripetizioni, tratteggio a 45° che riempie tutto, simmetria speculare, tutto centrato (`pen-line.md` §9); valori appiattiti, dettaglio uniforme ai bordi, oggetti che fluttuano, tangenti, colore sparso in parti uguali (`eye-appeal.md` §8).

## 12. Workflow

1. Supporto, soggetto, tipo, livello di dettaglio, palette. 2. Scena in una frase. 3. Tre strati. 4. 3–6 oggetti, segni per oggetto dal catalogo, micro-segni dal budget. 5. Genera, correggi, verifica: quattro livelli di tratto, colori piatti, ombre nette, nessuna texture incollata, ambiente non vuoto, densità che sale verso il fuoco. 6. **Passata di mano**: apri un angolo su quattro, sconfinamento di 2–5 px, riempimento sfalsato di 1–2 px, ripetizioni variate, 2–4 firme di mano sul punto focale. 7. **Passata dell'occhio**: schiocco al 5%, silhouette nera, tre valori, densità ai bordi dimezzata, un nero e un bianco soli (`eye-appeal.md` §7). 8. Consegna con una riga di specifica.

## 13. Character card

Anagrafica, statistiche e griglia non si generano in un colpo solo (test reale: testo storpiato, 18 scarpe identiche, capi duplicati, corpo umano con testa animale). Illustrazione e pannello separati, un oggetto per volta, testi in HTML/CSS. Prompt e misure in `supporti.md`.

## 14. Tratto a penna

`pen-line.md` è il livello che decide se il disegno sembra fatto a mano o generato: spessore modulato e affusolato, angoli che sconfinano, un angolo su quattro aperto, oscillazione lenta, due inchiostri e una matita, tratteggio che segue la forma, ripetizioni mai clonate, 2–4 firme di mano. Vale per illustrazioni, poster e UI.

## 15. Occhio

`eye-appeal.md` è il livello che decide se l'immagine è accattivante: tre valori soli, un eroe con tutto il contrasto concentrato, silhouette leggibile piena, tre scale di forma, pieno e vuoto alternati, asimmetria, un oggetto che contraddice e un testimone. Prima si guarda al 5%, poi si legge il dettaglio.
