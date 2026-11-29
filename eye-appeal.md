# Occhio, non dettaglio

Un disegno non è accattivante perché ha più segni: è accattivante perché **l'occhio sa dove andare e trova una ricompensa quando arriva**. Il dettaglio distribuito toglie invece di aggiungere. Questa scheda viene dopo `pen-line.md`: prima la linea è a penna, poi la composizione regge.

## 1. Tre valori, non dieci

- Ogni immagine si legge in **tre valori**: scuro, medio, chiaro. Il 90% delle forme sta nel medio; solo il fuoco prende il più scuro e il più chiaro.
- Rapporto d'area **60/30/10** di valore: 60% dominante (fondo o superficie), 30% secondario, 10% d'accento.
- **Test dello schiocco**: riduci al 5% o socchiudi gli occhi. Se resta una macchia informe i valori sono sbagliati; se leggi la scena e il fuoco, l'immagine funziona anche senza dettagli.
- Un solo nero pieno dominante per immagine (di solito l'ombra del primo piano): il nero sparso appiattisce.

## 2. Gerarchia: uno solo è l'eroe

- 1 eroe (dove va l'occhio), 2–3 secondari, il resto silenzioso. Se due cose hanno lo stesso contrasto, l'occhio non sceglie.
- **Budget di contrasto**: dettaglio, valore, colore e spessore di linea si concentrano sull'eroe — e almeno due di questi quattro restano bassi altrove. Se sono alti ovunque, l'immagine è rumorosa e piatta insieme.
- Percorso dell'occhio: dal nero più grande al fuoco, poi ai secondari. Se non esiste, aggiungi l'elemento che lo guida (una crepa, un cavo a terra, una fila di oggetti, lo sguardo del personaggio).

## 3. Silhouette

- **Test del pieno**: riempi tutto di nero. Se non riconosci soggetto e azione, la posa è sbagliata — non il dettaglio.
- La silhouette ha **una sporgenza irripetibile** (un gomito, un'ala, un cavo, un cartello): è quella che resta in memoria.
- Le forme interne non toccano mai la silhouette perpendicolarmente: **niente tangenti**. Se un oggetto sfiora un bordo o un'altra forma, sovrapponilo o allontanalo di 8–15 px.

## 4. Colore

- Un **caldo dominante**, un freddo di tensione, neutri. La saturazione va sul fuoco e sul dato, non sul fondo.
- Rapporto d'area **70/20/10**: 70% neutro, 20% dominante, 10% accento.
- Complementari mai a metà: 90/10 dà tensione, 50/50 dà rumore.
- Un solo oggetto può avere il colore più saturo dell'immagine: quello è l'eroe cromatico.
- Il bianco è un colore: 3–5 zone bianche piene, mai una sola.

## 5. Ritmo e varietà di forma

- Tre scale di forma in ogni immagine: **grandi, medi, piccoli**. Solo medi = noia; solo piccoli = rumore.
- Ripetizione con variazione (`pen-line.md` §7): una fila di oggetti identici è un muro.
- Alterna **pieno e vuoto**: una zona grande e calma accanto a una fitta. Il vuoto è ciò che rende leggibile il dettaglio.
- Asimmetria: lo schema di base non è simmetrico; il bilanciamento si ottiene con i pesi, non con lo specchio.

## 6. Racconto

- Un **istante**, non una posa: qualcosa sta per cadere, sta per finire, è appena andato storto.
- Un **oggetto che contraddice** la scena: scarpa lucidata e mani sporche, lattina aperta e nessuno che beve, cartello aperto con la serranda abbassata.
- Un **testimone** — un piccione, un gatto, un bambino — che guarda l'azione: dà scala e umorismo, e tiene l'occhio dentro l'immagine.
- 3–6 oggetti a terra **conseguenti** all'azione: se un oggetto non racconta, toglilo.
- Lo sguardo del personaggio è una freccia: puntalo sul fuoco.

## 7. Finitura: le sei correzioni che alzano il livello

1. **Il nero più scuro** una volta sola, nel punto giusto.
2. **Il bianco più chiaro** una volta sola, sul lato luce dell'eroe.
3. **Una zona pulita** grande, senza segni: dà respiro.
4. **Un errore voluto** vicino al fuoco (`pen-line.md` §6).
5. **Densità ai bordi dimezzata**: i bordi non competono col centro.
6. **Controllo a 25% e a 5%**: a 25% le forme si distinguono, a 5% si legge l'azione.

## 8. I tell della composizione generata

- Tutto centrato, schema simmetrico.
- Dettaglio uniforme dal bordo al centro.
- Oggetti che fluttuano, nessuna sovrapposizione reale.
- Tangenti: forme che si sfiorano di taglio.
- Colore distribuito in parti uguali, nessun eroe cromatico.
- Pavimento vuoto, fondo pulito.
- Props casuali senza relazione con l'azione.
- Luce da tutte le parti: nessuna direzione, nessuna ombra portante dominante.
- Un solo livello di forme: tutte medie.

## 9. Come si chiede nel prompt

```
composition: one clear focal point, everything else quieter; three values only (one dark, one mid, one light) with the darkest and lightest reserved for the subject; 60/30/10 value areas; one warm dominant plus one cool tension, saturation only on the focal object; three shape scales (large, medium, small); one large calm empty area next to the dense detail; asymmetric balance, no centered symmetry; objects overlap with clear separation, no tangent edges; eye path from the darkest shape to the focal point; one prop that contradicts the scene and one witness animal watching; detail thins by half toward the edges.
```

## 10. Mini-diagnostica (30 secondi)

| Prova | Come | Se fallisce |
|---|---|---|
| Schiocco | 5% di scala, occhi socchiusi | valori non separati: ricomponi i tre valori |
| Pieno | silhouette tutta nera | posa illeggibile: cambia gesto, non dettaglio |
| Grigio | desatura | se l'eroe non si trova, il contrasto è sparso |
| Tangenti | cerca forme che si sfiorano | sovrapponi o allontana di 8–15 px |
| Densità | guarda i bordi | dimezza i segni ai bordi |
| Memoria | chiudi gli occhi e ridisegna a mente | se non ricordi un dettaglio, manca l'eroe |
