# Profondità e dettaglio

In un disegno a colori piatti la profondità si costruisce **solo con i tratti e le ombre nette**. Ogni zona deve avere un segno che cattura l'occhio.

## 1. Gerarchia dei tratti 3:2:1

Contorno esterno 5–6 px (silhouette, oggetti grandi, primo piano) · forme interne 3–4 px (pieghe, tasche, giunture) · dettagli 1.5–2 px (cuciture, lacci, unghie, graffi). La forma davanti ha il contorno più grosso di quella dietro. Dentro ogni fascia lo spessore **varia lungo la linea** (1:3 tra sottile e grosso, `pen-line.md` §1): la gerarchia decide la fascia, la pressione decide la linea.

## 2. Le quattro ombre che danno volume

1. **Ombra portata**: una sola direzione, forma geometrica, stesso tono per tutti.
2. **Ombra di contatto**: ellisse nera piena a 2–3 px sotto scarpe, scatole, lattine.
3. **Ombra di occlusione**: mezzaluna netta dove due forme si toccano (mento/collo, braccio/busto, tasca/fianco, suola/pavimento). È il segno che più dà tridimensionalità a un cartoon piatto.
4. **Ombra nelle pieghe**: solo stoffa, forme a cuneo, mai sfumate.

## 3. Sovrapposizione e prospettiva

Doppia linea all'incrocio tra due forme, ombra di occlusione sull'oggetto dietro, primo piano in controluce con dettagli minimi. Un solo punto di fuga, orizzonte a 1/3, lastre che convergono, oggetti che rimpiccioliscono — **mai** sfocatura o trasparenza.

## 4. Profondità per valore

Personaggio al contrasto massimo, piano medio con un tono d'ombra, fondo più chiaro o più scuro di un tono. Scarto minimo 25% tra soggetto e fondo.

## 5. Regola del gancio

Quattro zone + centro: ognuna ha un dettaglio a linea che cattura l'occhio. Volto → piega della palpebra, sacca sotto l'occhio, sopracciglio a blocco, goccia di sudore. Mani → nocche, unghie, presa, piega del polso. Capi → cucitura doppia, zip, coulisse, piega a cuneo, etichetta. Scarpe → lacci uno per uno, occhielli, battistrada, tallone consumato. Oggetti → etichetta, tappo, grinze, gocce. Ambiente → giunto, crepa, tombino, adesivo strappato, cicca.

## 6. Densità

Almeno **12 dettagli a linea** per illustrazione, distribuiti; massimo **3 dettagli fitti** nella stessa zona. Tratteggio solo per denim, tela, gomma e solo dentro l'ombra.

## 7. Cosa distrugge la profondità

Ombre sfumate. Ombre di contatto assenti o larghe. Contorni uguali. Sovrapposizioni senza doppia linea. Fondo con lo stesso contrasto del soggetto. Dettagli senza funzione. Tratteggio per riempire.

## 8. Dettagli per tipo di oggetto

Ogni oggetto riceve **2–4 segni** che ne mostrano usura o funzione: senza segni sembra un simbolo, ed è questo che rende un disegno "finto".

- **Pelo / penne**: ciuffo sul collo, penne a punta lungo la silhouette, piumino arruffato sul petto, ciuffi fra le dita, pelo più scuro all'attaccatura di zampe e muso. Mai pelo uniforme.
- **Volto**: iride con pupilla e punto luce, piega della palpebra, sacca sotto l'occhio, narice a virgola, bocca che continua oltre l'angolo, lingua con solco, denti singoli, interno dell'orecchio più scuro.
- **Mani / zampe**: 3–4 dita con nocche, unghie con luna chiara, cuscinetti, piega del polso.
- **Jersey / felpa**: cucitura doppia su spalle e giromanica, colletto a costine, numero con bordo, orlo che si arriccia, pieghe a cuneo sotto l'ascella, etichetta interna.
- **Pantaloni**: coulisse con due lacci, cucitura laterale, risvolto, pieghe sui ginocchi, tasche a filo.
- **Sneakers**: lacci a X uno per uno, occhielli metallici, cuciture a doppia riga, battistrada a tasselli, bolla d'aria traslucida, tallone consumato, linguetta con etichetta, riga di sporco sulla suola.
- **Catene / gioielli**: maglie una per una, ciondolo con ombra propria, tre punti luce a stella, chiusura visibile.
- **Metallo**: lamelle a ripetizione, bulloni, ruggine a chiazze, ammaccatura a cuneo, graffi paralleli.
- **Vetro**: due strisce bianche oblique, bordo verde, adesivo con un angolo alzato, riflesso piatto del soggetto.
- **Carta / cartone**: pieghe a spigolo, angoli ammaccati, nastro adesivo, etichetta storta, strappo frastagliato.
- **Lattine**: anello di apertura, giro di etichetta come linea, goccia che cola, ammaccatura, ombra interna del foro.
- **Cibo**: briciole, vapore a forme piene, condimento che cola, involucro spiegazzato.
- **Asfalto / muri**: crepe che si biforcano, toppa più scura a bordo netto, giunti sfalsati, mattone mancante, poster a strati, tag a linea continua.
- **Piante**: foglie singole su tre dimensioni, tralcio che attraversa il bordo.
- **Sacchi / tessuti morbidi**: piega a stella sulla sommità, nodo con due orecchie, grinze a raggiera, ombra interna dell'apertura.

Nel prompt si elencano i segni, non le intenzioni: `laces drawn one by one with metal eyelets, stitched collar band, curled hem, chain links drawn individually, pull tab ring on the can, crumpled paper bag with creased corners, drain grate bars, one missing brick`. Le formule vaghe ("molto dettagliato", "realistico") non producono nulla.

## 9. Massimo dettaglio

Per poster, murale, stampa grande e illustrazioni "al massimo": si attivano **quattro livelli** di segno.

- **L1 silhouette** — 7–10 px: contorno esterno, tagli fra forme lontane.
- **L2 struttura** — 4 px: cuciture, giunture, pieghe, lamelle, corsi di mattoni.
- **L3 superficie** — 2 px: lacci, occhielli, maglie di catena, crepe, etichette, bulloni.
- **L4 micro-segni** — 1–1.5 px: ciglia, unghie, briciole, graffi, punti luce, punti di ruggine.

Un disegno normale si ferma a L3; quello al massimo ha tutti e quattro, sempre nello stesso ordine gerarchico.

**Budget**: poster A2 **40–60 segni** a linea oltre al contorno · illustrazione social 15–25 · icona 2–3. Mai più di 5 segni in un'area di 4×4 cm.

**Micro-segni da cui attingere**: ciglia a tre trattini, sopracciglio a peli singoli, unghia con luna chiara, nocca a cuscinetto, piega del polso, suola con riga di sporco, occhiello con riflesso, etichetta con lettere come linee, cucitura a punto intermittente, bottone a due fori, zip con denti e cursore, nastro adesivo con bolle, piega a spigolo, strappo frastagliato, goccia con coda, impronta di dito sul vetro, graffio parallelo, ruggine a chiazze, ciuffo d'erba tra le crepe, cicca schiacciata, anello di catena con saldatura, dente singolo, lingua con solco, sudore con coda.

**Leggibilità**: i micro-segni stanno **dentro** un'area di colore piatto, mai sul contorno; il dettaglio si infittisce su volto, mani, scarpe e oggetti in primo piano e si dirada verso i bordi. Alterna pieno, linea e bianco: se tutti i segni hanno lo stesso peso si crea rumore.

**Texture senza retino**: tratteggio parallelo solo in ombra e solo su denim, tela, gomma; puntinato a mano libera per ruggine, asfalto, terra; mai su pelle o pelo (lì valgono i ciuffi).

## 10. Profondità nelle UI piatte

Una schermata non è una scena: qui la profondità è **lo stack**, non la prospettiva. Niente fuga, niente scorcio.

1. **Ombra di stack**: a ogni pannello si dà una copia piena del suo rettangolo, offset 6–8 px in basso a destra, stesso raggio, tono d'ombra ricavato dal fondo (mai nero), disegnata *sotto* il pannello. Da sola fa leggere i moduli come fogli appoggiati.
2. **Schermi incassati**: rettangolo nero pieno, bordo esterno di 2 px, linea chiara di 2 px sul lato alto. Lo schermo sta *dentro* la superficie, non sopra.
3. **Manopole**: cerchio pieno, tacca d'inchiostro dal centro al bordo, ombra di contatto ellittica di 3–4 px in basso. La tacca dice "controllo"; il riflesso lucido dice "finto", e va tolto.
4. **Tre livelli, non quattro**: fondo finestra, pannelli, controlli. Un quarto livello (LED, badge) solo se ha una funzione.
5. **Testo**: nero su crema o giallo, bianco su rosso o verde scuro. Mai testo su due toni, mai testo dentro il colore d'ombra.
6. **Dove va la saturazione**: nel dato (meter, traccia, stato attivo), non nel contenitore. Pannelli ocra/grigio spenti, un accento caldo dominante.
7. **Cosa appiattisce**: ombre sfumate sotto i pannelli, riflessi sulle manopole, gradienti nei meter, bordi di spessore uguale fra pannello e controllo.
8. **Verifica**: riduci al 50%. Se i pannelli sembrano incollati manca l'ombra di stack; se i meter non si distinguono, il tono d'ombra è troppo vicino al fondo.
9. **Tratto a penna anche qui**: tacche lunghe 90–100% e inclinate di ±2°, un angolo su quattro che sconfina di 1–2 px, una tacca su sette fuori misura (`pen-line.md` §13).
