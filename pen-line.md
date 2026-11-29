# Tratto a penna

Un disegno sembra fatto da una macchina non per il dettaglio in meno, ma per **come è tracciata la linea**. Spessore costante, angoli chiusi a filo, ripetizioni a spaziatura identica: è questo, non il soggetto, che fa gridare "generato". Questa scheda si applica a ogni livello dell'immagine — contorno, forme interne, dettagli — e alle UI piatte (§13).

## 1. Il tratto ha un dentro e un fuori

- **Entrata e uscita a punta**: ogni tratto si assottiglia nel 15–25% iniziale e finale; il pieno sta nella parte centrale.
- Il pieno cade sul **lato in ombra** o sul lato esterno della curva, mai sul lato luce.
- Rapporto massimo **1:3** tra il punto più sottile e il più grosso dello stesso tratto (3 px → 9 px), mai 1:1.
- Sulle curve lo spessore cresce lungo l'arco e cala ai due estremi dell'arco, non del contorno chiuso.
- Un contorno si traccia in **1–3 passate**, non in venti micro-segmenti: il micro-segmento si legge come tremolio digitale.

## 2. Gli angoli non si chiudono

- Ogni angolo vivo **supera** l'incrocio di 2–5 px su 1000 px di lato: la penna non frena.
- Due linee che si incontrano si **incrociano**, non si fermano a filo: 1–3 px di sconfinamento.
- **Un angolo su quattro resta aperto**, con un gap di 2–4 px.
- Una forma secondaria può avere il contorno aperto in 1–2 punti dove batte la luce: mai la silhouette principale.

## 3. La mano trema poco e lentamente

- Deviazione **0,5–1,5%** del lato, lunghezza d'onda **40–80 px**, una sola oscillazione per lato lungo. Frequenza alta = linea nervosa o robotica, non mano.
- Ogni linea ha la sua deviazione: due lati paralleli non tremano in fase.
- Cerchi con scarto 1–2% sul raggio, rettangoli fuori squadra di 0,5–1°.
- Tratti lunghi: una o due interruzioni "a secco" di 1–2 px dove la penna scarica, mai sulla silhouette.

## 4. Due inchiostri e una matita

- Inchiostro pieno `#121014` per silhouette, primo piano, ombre di contatto.
- Inchiostro alleggerito (2 px, o tratti più radi) per fondo e forme lontane.
- **Sotto-disegno a matita** — il dettaglio che dice "artista": linee grafite `#8A8578` da 1 px, disallineate di 1–3 px dall'inchiostro, presenti solo sul **30–50%** dei contorni. Sta sotto, mai sopra; è un accenno, non un secondo disegno.
- Con il colore piatto: riempimento **disallineato di 1–2 px** dall'inchiostro, sempre nella stessa direzione in tutta l'immagine (finta registrazione a stampa). Mai a 0 px.

## 5. Tratteggio e segni di superficie

- Direzione **seguente la forma**: sui cilindri lungo l'asse, sulle superfici piane lungo il bordo. Il 45° automatico è il tell numero uno.
- Spaziatura irregolare **4–9 px**, con un trattino su cinque più corto o inclinato di 2–4°.
- Il tratteggio si ferma **2–3 px prima** del contorno, oppure lo supera di 1–2 px: mai a filo esatto.
- Due passate incrociate solo nell'ombra più densa, mai tre.
- Copre il **60–80%** della zona d'ombra e si dirada verso il bordo: non riempie tutto.

## 6. Firme di mano

Scegline **2–4 per disegno**, mai tutte, e mettile dove guarda l'occhio:

- una linea che esce dalla forma e si ferma nel vuoto per 1–3 px;
- una correzione visibile: doppia linea ravvicinata su un lato;
- un trattino di troppo dentro un tratteggio;
- un'ombra di contatto con un lato più lungo dell'altro del 10–20%;
- un punto d'inchiostro di 2–4 px dove due linee si incrociano;
- un elemento fuori asse di 1–2°, quando tutto il resto è allineato.

## 7. Ripetizione senza monotonia

Per lacci, occhielli, lamelle, mattoni, tacche, maglie di catena:

- scarto del **5–15%** su spaziatura, spessore e lunghezza tra un elemento e il vicino;
- **un elemento su 6–8** diverso per davvero: mancante, piegato, più scuro, fuori fila;
- il conteggio non è tondo e non combacia tra due zone.

L'occhio nota la ripetizione esatta prima del dettaglio: è il primo segnale di "generato".

## 8. Peso e ritmo

- Al massimo **due pesi dominanti** per immagine; il terzo esiste ma occupa meno del 15% dei tratti.
- Alterna: dopo 3–4 tratti grossi, uno sottile, e viceversa. Un'area tutta dello stesso peso è piatta anche se dettagliata.
- **Ritmo**: gruppi di segni ravvicinati separati da 8–20 px di superficie pulita.
- Il difetto va sul fuoco (volto, mani, scarpe); ai bordi tutto più pulito.

## 9. I dieci tell dell'automatismo

1. Spessore costante su tutta la linea.
2. Angoli chiusi a filo, perfetti.
3. Cerchi e rettangoli geometrici.
4. Spaziatura identica negli elementi ripetuti.
5. Tratteggio a 45° uniforme, a filo del contorno, che riempie tutto.
6. Un solo peso di linea in tutta l'immagine.
7. Simmetria speculare: due lati identici.
8. Tutto centrato e allineato alle guide.
9. Dettaglio uniforme ai bordi e al centro.
10. Ombre di contatto identiche, ellissi tutte uguali.

Se ne riconosci tre, non è finito.

## 10. Come si scrive nel prompt

```
hand-inked line art: strokes taper to a point at both ends and thicken on the shadow side of each curve, corners overshoot the intersection by 3px with one corner left open by a 3px gap, slight low-frequency wobble on long lines, hatching that follows the form with uneven 4-9px spacing and stops 2px short of the outline, one visible correction stroke and one stray tick, repeated elements varied by 10%, flat fill offset 1-2px from the ink line, faint pencil underdrawing under 40% of the contour. No uniform stroke weight, no perfect symmetry, no evenly spaced repetition, no automatic 45-degree hatching, no vector-clean curves.
```

## 11. Correzioni

| Problema | Aggiungi |
|---|---|
| Linea da vettoriale | `tapered brush strokes, thick on the shadow side, thin at the ends, no vector-clean curves` |
| Disegno rigido | `corners overshooting, one corner left open, slight low-frequency wobble` |
| Troppo pulito, "generato" | `one visible correction stroke, one stray tick, fill offset 1-2px, faint pencil underdrawing` |
| Ripetizioni clonate | `repeated elements varied by 10%, one element out of line` |
| Ombreggiature piatte | `hatching follows the form, uneven 4-9px spacing, stops 2px short of the outline` |
| Tremolio sbagliato (nervoso) | `low-frequency wobble only, long strokes, no jitter` |
| Troppa imperfezione | tienine 2–4 per disegno, solo sul punto focale |

## 12. Applicazione per livello

| Livello | Cosa varia | Cosa resta fermo |
|---|---|---|
| Silhouette 5–6 px | spessore 1:2, un angolo aperto | direzione unica dell'ombra |
| Forme interne 3–4 px | entrata/uscita a punta, sconfinamento 1–3 px | gerarchia (sempre più sottili del contorno) |
| Dettagli 1.5–2 px | spaziatura irregolare, un trattino fuori | posizione dentro l'area piatta |
| Micro-segni 1–1.5 px | lunghezza e inclinazione | mai sul contorno |

## 13. UI a penna

Una schermata resta piatta per scelta (`depth-details.md` §10), ma il **tratto** è a penna:

- tacche delle manopole lunghe 90–100% e inclinate di ±2° rispetto al raggio: mai tutte identiche;
- archi di valore che partono 1–2° dopo il 135° e finiscono 1–2° prima;
- bordi degli schermi incassati con la linea alta leggermente più spessa e non continua;
- ombra di stack con un lato più lungo dell'altro del 10–15%;
- pannelli: 1–2 px di sconfinamento degli angoli, mai perfetti;
- una sola riga di testo può essere inclinata di 2° (logo o firma), tutto il resto resta dritto e leggibile.
