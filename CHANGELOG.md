# Sette Mari — Registro delle modifiche

## v161 — 0.11.16 «Capitano 3D (prova)»
- Il Capitano si disegna con un modello 3D (Hunyuan3D, scheletro Mixamo, render Blender): camminata a 8 fotogrammi di fronte, di lato e di spalle. Durante azioni, attrezzi, zattera e scene il gioco usa ancora il vecchio disegno. Per tornare al vecchio: localStorage sm_cap3 = 0.

## v160 — 0.11.15 «Capanna sbloccata»
- Capanna (isola 2): l'area di scavo dell'editor ricalcolava la griglia di passaggio anche sul pavimento dell'interno (righe 6-8 non calpestabili, muri invisibili e uscita bloccata). Ora l'interno viene escluso e la griglia viene riapplicata a ogni entrata/uscita.


## v159 — 0.11.14 «Oggetti del campo completi»
- Montate le correzioni di Muse (muse/2026-11-25-correzioni-scenografia): tele allargate con margine, stendino con pali e corda, coperchio cassa completo, pali amaca, ecc. Nuove misure/ancore aggiornate nel gioco. Falò nuovo non montato.


## v158 — 0.11.13 «Meno pesci grandi»
- Tolta la grande ombra di pesce nel mare.


## v157 — 0.11.12 «Correzioni al campo»
- Un errore nel disegno di un oggetto o di un pesce non fa più sparire tutta la scena (il ripristino dello stato del canvas mancava: probabile causa dello schermo con solo il terreno).
- Il baule resta chiuso (il coperchio aperto era tagliato).
- Prompt per Muse: muse/2026-11-25-correzioni-scenografia/PROMPT.md (disegni scenografia tagliati sul bordo, stendino).


## v156 — 0.11.11 «Camminate nuove»
- Camminate ridisegnate da Muse (muse/2026-11-24-camminate) montate per Ferro, Gnocco, Nives e Giacomo: 6 passi × 4 direzioni + fermo, figure intere. Tito resta con le vecchie in attesa della sua versione corretta.


## v155 — 0.11.10 «Niente più sfarfallii»
- I fotogrammi dei personaggi del campo vengono precaricati e decodificati subito: niente scomparse di un istante al cambio passo.
- Prompt per Muse con le camminate da rifare (muse/2026-11-24-camminate/PROMPT.md).


## v154 — 0.11.9 «Camminata corretta»
- Gnocco, Ferro, Tito e gli altri guardano nella direzione in cui camminano anche verso sinistra (alcuni fotogrammi «sinistro» avevano la testa girata a destra: ora si usano quelli «destro» specchiati).


## v153 — 0.11.8 «Campo più vivo e pesci nel mare»
- Calderone spostato lontano dal falò, a ovest.
- Montata tutta la scenografia di Muse nel campo: tavolo da cucina, rastrelliera, amaca, rete, pila, fusto, ceppo, cassa, mappa, trespolo, barca in costruzione, nuovo stendino, calderone, lanterne, tavolino di J, barchetta, cannone e corda.
- Collisioni per ogni oggetto; percorsi liberi.
- Pesci nel mare (ombre, banchi, salti) e nuove icone pesci nel Registro.
- Novità in-game 0.11.8.


## v152 — In gioco 0.11.7: campo rifinito
- Tavolata ridotta (×0.72) con collisione in proporzione.
- Calderone: ripristinato il disegno di prima (un solo fuoco nel campo); la collisione resta.
- Palo della bandiera del campo: ora l'asta lunga di Muse con pomolo in cima e sassi alla base.
- Tolto per ora il tavolino rotondo di J (disegno vecchio).

> Numerazione: dal gioco si vede «Bozza v0.11.x» (menu iniziale e «Novità»). I numeri v139–v148 di questo registro sono interni: tutto il lavoro del 23 nov è in gioco **0.11.3**. D'ora in poi ogni pubblicazione aggiorna anche la voce «Novità» (0.11.4, 0.11.5…).

## v151 — In gioco 0.11.6: oggetti del campo di Muse con collisione
- Montati (grafica di prova): incudine con ceppo e martello (resta sopra quando Nives non batte), calderone su tripode (sassi con braci, fiamma e vapore animati dal codice), tavolata con panche/piatti/tazze/pane/ciotola/candela (fiamma dal codice), festone con corda e bandierine, asta come palo delle lanterne.
- Collisione con rettangoli a terra: incudine, calderone, tavolata e pali lanterna non si attraversano; anche i personaggi del campo non vi entrano e non scelgono mete dentro.
- Non montate: asta lunga e braci spente del calderone (il fuoco del calderone è sempre acceso).

## v150 — In gioco 0.11.5: pappagallo sulla mappa e abito nuovo nel menu
- Biscotto in ricognizione: resta 20 s sul punto (prima 7) e poi torna da solo; il segno luminoso nel mondo dura 20 s. Sulla minimappa compare la sua testa (col cappellino) con una freccia per 20 s, sul bordo se il punto è lontano; sulla mappa grande resta segnato come prima con la testa al posto del cerchio rosso.
- Menu › Guardaroba: l'icona dell'Abito per «Giacca rossa del Capitano» e «Maglia da marinaio» usa i ritratti nuovi del Capitano (gli altri abiti, senza disegno nuovo, restano com'erano).
- Oggetti del campo (Muse, 23 nov): ricevuti in muse/2026-11-23-oggetti-campo, in attesa dell'ok di Davide prima del montaggio.

## v149 — In gioco 0.11.4: muri, tartarughe, ritratto pappagallo
- Muri invisibili ridotti: scatola di collisione degli oggetti più stretta e sagome più piccole; baked le 374 celle liberate con l'editor (zona Sirena/cala est).
- Tartarughe ancora meno (da 1 su 6 a 1 su 14 dei punti d'acqua con riflessi).
- Ritratto di Biscotto nel dialogo: per occhiali, elica, cuffia, bandana, babbo, fiore e festa il disegno non coincideva con il cappellino in gioco (es. occhiali da sole) → ora usa lo stesso disegno del gioco.

## v148 — Versione in gioco 0.11.3
- La voce «Novità» del gioco era ferma a 0.11.2 (8 nov): aggiunta la 0.11.3 (23 nov) con le novità di Sirena, personaggi, mercante, Nives all'incudine, isoletta.

## v147 — Fabbro Nives, proporzioni e isoletta
- Ferro, Nives, Tito e Gnocco un po' più piccoli (-10%), più proporzionati al Capitano.
- Nives di giorno resta all'incudine, a sinistra e rivolta verso di essa: ora si vedono martello alzato, colpo e scintille a tempo con il suono.
- Isoletta a nord del campo (la lingua di sabbia con la schiuma): un po' più grande, con due palme e un cespuglio di bacche (si raggiunge in zattera).
- Nuovo prompt per Muse: muse/2026-11-23-oggetti-campo (incudine, calderone, asta con bandierine, tavolata e panca da ridisegnare).

## v146 — Camminate del campo e viso più roseo
- Nives: quando cammina a sinistra ora guarda a sinistra (prima usava i fotogrammi che guardavano a destra). È anche un po' più piccola (-12%).
- Gnocco: tolta la fetta del fotogramma vicino che gli compariva davanti alla faccia (il «fiocco» spostato).
- Capitano e marinaio: viso più roseo, come se fosse il sole, su tutti i fotogrammi (passi, attrezzi, presa).
- Tito: le braccia restano quasi ferme nel ciclo: serve un nuovo ciclo di Muse (prompt in muse/2026-11-23-tito-camminata).

## v145 — Ritratti Capitano tutti con viso roseo
- Tutte le espressioni del Capitano (giacca e marinaio) usano i ritratti di Muse con il viso roseo.
- Attrezzi, presa e passi roseo consegnati da Muse in muse/2026-11-23-capitano-roseo: in attesa del tuo ok e del montaggio.

- Nuovo prompt per Muse: muse/2026-11-23-capitano-roseo (ritratti e attrezzi del Capitano con viso roseo).

## v144 — Meno tartarughe
- Le tartarughe nel mare sono molte meno (circa una ogni sei di prima).

## v143 — Ritratto Capitano roseo
- Ritratto «neutro» del Capitano (giacca rossa) con il viso roseo di Muse. Le altre espressioni e le camminate del Capitano restano da cambiare.
- Pupazzi a pezzi (12 personaggi) e camminate: consegnati da Muse in muse/2026-11-23-arretrati, non ancora usati nel gioco.

## v142 — Tartarughe nuove (Muse)
- Tornano le tartarughe nel mare: verde e cucciola dall'alto, nuoto a 8 fotogrammi (pinne anteriori che remano, posteriori che timonano). Solo con Grafica di prova + Mappa di prova.

## v141 — Sirena: via il bianco a prua, onde lontane dallo scafo
- Tolti i pixel chiari rimasti sul bordo basso dello scafo (pezzo bianco a prua).
- La riva vicino alla prua è stata spostata: le onde non vanno più sotto il disegno.

## v140 — Mercante e barchetta ridisegnati (Muse, arretrati 23 nov)
- Montati il mercante nuovo (fermo, offre monete, offre forziere) e la barchetta attraccata ridisegnata in stile Sirena v2; ritratto nuovo negli scambi.
- Ombra della barchetta data dal gioco.

## v139 — Mercante e barchetta nuovi (Muse)
- Il mercante di passaggio usa il personaggio nuovo di Muse (fermo / offre merce quando ti avvicini) e la barchetta attraccata con bancarella, casse, barile, sacco e cartello moneta.
- Ritratto del mercante nella finestra degli scambi.
- Visibili solo con Grafica di prova + Mappa di prova; altrimenti resta la versione vecchia.
- Il mercante non si ferma più vicino alla Sirena.

## v138b — Punta della Sirena
- Il taglio e il cumulo di sabbia si fermano molto prima della punta di prua: lo scafo davanti resta tutto visibile.
- Nuovo prompt per Muse: muse/2026-11-23-arretrati (tartarughe, mercante+barca stile nuovo, proporzioni pupazzi, Capitano roseo, camminate).


## v138 — Sirena: via la sabbia davanti alla prua, via il verde dal legno
- La sabbia del terreno resta solo sotto lo scafo; davanti alla prua il terreno torna com'era.
- Muschio verde dipinto sul legno (poppa) riportato a legno negli stadi 2 e 3.


## v137b — Punta della Sirena
- Ombra e cumulo di sabbia si assottigliano verso poppa e prua: la punta (bompresso) torna visibile, senza rettangolo.


## v137 — Sirena infossata nella sabbia, senza onde
- Posizione e rotazione (-9°) scelte nell'editor.
- Terreno: la riva davanti alla nave diventa sabbia asciutta, quindi niente onde/schiuma sotto lo scafo.
- Nave infossata: ombra di contatto, cumulo di sabbia con il colore preso dal terreno vero, sassolini lungo la chiglia (tutti e 3 gli stadi).


## v136 — Sirena ruotabile dall'editor e più infossata
- Editor: selezionando la nave compaiono «⟲ Ruota» e «Ruota ⟳» (passi da 3°). La rotazione entra nel codice come «rt»; collisione, anello e disegno ruotano insieme.
- Scafi tagliati più in profondità: la nave sta più dentro il terreno.


## v135 — Sirena: i 3 stadi di Muse (relitto, riparazione, riparata)
- Montate le tre versioni di Muse (21 nov, sirena-cala) al posto della nave a due alberi: 1 da riparare, 2 in riparazione, 3 riparata. Sabbia disegnata tolta e scafo infossato nel terreno vero lungo la chiglia.
- Per ogni stadio: collisione sullo scafo, alberi/vele attraversabili con personaggio dietro, anello giallo attorno allo scafo.


## v134 — Sirena: collisione, vele, anello, stadi; via le tartarughe
- Poppa pulita: tagliato il pezzo di timone/sabbia sotto lo scafo.
- Collisione su tutto lo scafo (calcolata dalla sagoma, segue la diagonale); alberi, vele e sartie si attraversano e il personaggio passa dietro (disegno a strisce ordinate per profondità).
- Anello giallo tratteggiato ora attorno allo scafo, inclinato come la nave.
- Menu (Cap. 2): «Anteprima nave» con 3 stadi (1 da riparare, 2 in riparazione provvisorio senza vele, 3 riparata) per controllare. Prompt per Muse in muse/2026-11-23-sirena-stadi.
- Tartarughe in mare tolte (da rifare).


## v133 — Spostamenti mappa e punta della Sirena
- Alberi, forziere e oggetti spostati dall'editor (lt_pg3, p41, p39, p8, m10, lt_cr7, d1) ora nel gioco.
- Il taglio della Sirena si riduce verso la prua: la punta non perde più il pezzo.


## v132 — Sirena infossata nel terreno
- Niente sabbia sovrapposta: la nave (v2 senza sabbia) viene tagliata lungo la chiglia con bordo morbido, quindi sembra entrare nel terreno vero, con il suo colore.


## v131 — Sirena incagliata (Muse)
- Nave e sabbia in un'unica immagine: fascia stretta lungo la chiglia, prua interrata, scaletta e timone coperti. Sostituisce la sabbia fatta nel codice.


## v130 — Sirena: sabbia che copre tutto lo scafo
- Sabbia generata nel gioco (stessa grafica del terreno), segue la chiglia fino alla prua rialzata, bordi sfumati, niente lastra.


## v128 — Sabbia della Sirena v3 (Muse)
- La sabbia ora corre sotto tutto lo scafo fino alla punta della prua. Colore accordato alla spiaggia vicina.


## v127 — Sabbia della Sirena v2 (Muse)
- La sabbia sotto la nave ora usa la texture vera del terreno (sassetti, conchiglie, granelli), con i toni accordati a quelli del gioco.


## v126 — Sirena infossata nella sabbia (Muse)
- Montato il letto di sabbia di Muse sopra la parte bassa dello scafo, tagliato ai lati: niente più striscia di sabbia verso l'acqua. Tolta l'ombra provvisoria.


## v125 — Sirena nella posizione scelta, collisione solo sullo scafo
- La nave dei Fuggiaschi sta dove l'hai messa tu nell'editor; tolto il cumulo di sabbia provvisorio (resta solo un'ombra a terra).
- Collisione solo sullo scafo: si cammina liberamente tutto intorno, davanti e vicino alla nave.
- Le tue modifiche dell'editor (capitolo 2: spostamento p22 e celle) sono ora nella mappa definitiva.


## v123 — Sirena di Muse (profilo 3/4) nella cala
- La nave dei Fuggiaschi ricostruita usa il nuovo disegno di Muse in vista 3/4 con lo scafo in vista. È spostata verso l'acqua e infossata nella sabbia. Solo con Grafica di prova + Mappa di prova. Da rifinire.


## v124 — Casa: tavolo solido e bauli piccoli
- Il tavolo rotondo e i due sgabelli ora sono ostacoli: non ci si può più salire sopra.
- I bauli dentro la casa sono più piccoli e proporzionati.


## v122 — Interni delle capanne di Muse
- Pavimento e pareti in legno, finestre con luce, letto, scaffale, tavolo rotondo con sgabelli, bauli e tappeti intrecciati: tutti pezzi di Muse (blocco E). Solo con Grafica di prova + Mappa di prova.


## v121 — Pino Alto: bordo sistemato
- Tolto il contorno salmone/arancione attorno alla chioma del Pino Alto: ora il bordo è verde scuro, come il contorno interno.


## v120 — Messaggio iniziale più tardi
- A inizio partita il messaggio sul Cormorano («la gola brucia…») non compare più dopo pochi passi: esce dopo circa un minuto di gioco o dopo aver camminato un bel tratto dalla spiaggia.


## v119 — Pino Alto nuovo di Muse
- Il Pino Alto della vedetta è stato rifatto da Muse (tronco largo, chioma piena, stesso stile dei pini del gioco). Visibile con Grafica di prova + Mappa di prova.
- Ombra radicata a terra: ombra di contatto sotto le radici più ombra proiettata, così l'albero non sembra volare.
- Scala e piattaforma allineate al tronco; la salita funziona come prima.


## v118 — Granchio e rana di Muse (22 nov)
Con «Grafica di prova» + «Mappa di prova»:
- Granchio nuovo: cammina, scappa, si spaventa e ogni tanto scava; rana nuova: salta, respira e gracida.
- Alberi, pini, ceppi e Pino Alto nuovi di Muse: montati e poi tolti, restano quelli di prima. Il Pino Alto è stato richiesto di nuovo a Muse (tronco largo, chioma piena).
- Camminate dei pupazzi: NON montate (non approvate).

## Livello nel riquadro, scala del Pino Alto e rane che saltano
- Il livello («Lv 15») non esce più dal riquadro dell'orologio, anche con «Giorno», luna e tempesta insieme.
- Salendo sul Pino Alto il personaggio ora sta sulla scala di corda e non più un po' a sinistra.
- Le rane non saltano più sul posto: si spostano a balzi attorno allo stagno, rivolte nel verso del salto, con le zampe che si allungano.

## Pappagallo più zitto e freccia verso l'isola
- Biscotto parla molto meno: le battute spontanee sono tre volte più rare e le altre (dopo costruzioni, scoperte ecc.) non possono più susseguirsi a meno di 50 secondi; restano sempre gli avvisi utili (torcia, tempesta).
- Mare tra le due isole: dopo il cambio di zona compare una freccia dorata sul bordo dello schermo con la scritta «Isola» (o «Baia dei Fuggiaschi»), anche sulla minimappa, e un messaggio che dice in che direzione andare. Sparisce quando sei vicino. Il testo «Direzione: ovest, circa N passi» nel riquadro obiettivo la accompagna.
- Camminate corrette di Muse: controllate, in attesa del tuo ok prima di pubblicarle.

## Ferro nuovo, Pip e Dodo, cappellini di Biscotto
- Ferro cammina col viso nuovo e la barba corta grigia (camminata v2 di Muse).
- Pip e Dodo hanno corpo e camminata a 6 pose di Muse nei sotterranei del galeone (Pip piu' basso come Tito). Il ciclo di passi di guardie e alleati e' piu' veloce, e l'attacco dei soldati alterna ora tre pose invece di due.
- Il ritratto di Biscotto nei dialoghi mostra il cappellino che indossa (18 cappellini). Col cappellino l'espressione resta neutra: Muse non ha ancora fatto le altre.
- Non montate per ora: pose para2/colpito2 (nessun personaggio le usa ancora).
- Solo con «Grafica di prova» + «Mappa di prova».

## Ritratti nei dialoghi e presa di spalle/capitano
- Nei dialoghi ora c'e' il ritratto di Muse per Capitano (marinaio e giacca rossa), Biscotto, Ferro, Nives, Tito, Gnocco, Giacomo, Pip e Dodo. L'espressione (neutro, felice, preoccupato, serio, sorpreso, triste) la sceglie il gioco dalle parole della battuta; una riga puo' forzarla.
- Il cappello del Capitano resta quello scelto dal giocatore, sovrapposto al ritratto. Il cappellino di Biscotto per ora non si vede nel ritratto.
- Piccone e accetta: il nuovo metodo vale anche di spalle e col completo da capitano (prese di Muse), quindi niente piu' corpi sostituiti in nessuna vista.
- Solo con «Grafica di prova» + «Mappa di prova».

## Piccone e accetta: metodo nuovo (marinaio)
- Col marinaio il corpo non cambia piu' durante il colpo: resta sempre la posa ferma col pugno chiuso di Muse, stessa testa, stessi colori, stessa statura della camminata. Il cappello resta al suo posto.
- Ascia e piccone sono pezzi separati di Muse, ruotati dal codice attorno alla mano: carica indietro, colpo in avanti, ritorno. Il corpo si inclina e si abbassa leggermente nel colpo.
- Di spalle e col completo da capitano restano i vecchi fotogrammi (Muse non ha ancora consegnato la presa di spalle e del capitano).
- Solo con «Grafica di prova» + «Mappa di prova».

## Visi nuovi e camminata vera al campo
- Gnocco, Nives e Tito hanno il viso nuovo di Muse (Gnocco non somiglia piu' al marinaio). Ferro resta col viso di prima: Muse deve ancora rifare la barba grigia.
- Ferro, Nives, Tito, Gnocco e Giacomo camminano con 6 pose per direzione (fronte, spalle, profilo destro e sinistro), con le gambe che si muovono davvero. Il passo e' agganciato alla camminata (circa un passo ogni 0,15 s) e di fronte/spalle quando salgono o scendono.
- I personaggi del campo restano fermi meno a lungo, cosi' si vedono camminare di piu'.
- Solo con «Grafica di prova» + «Mappa di prova».

## Giacomo di Muse (senza cappello)
- Giacomo al faro e nel ritratto dei dialoghi e' il disegno di Muse: capelli legati, fazzoletto con la J rossa, orecchino d'oro. Solo con «Grafica di prova» + «Mappa di prova».
- Il set di 28 pose e' gia' nel gioco, pronto per quando Giacomo camminera' o combattera'.

## Ferro, Nives, Tito e Gnocco di Muse
- I quattro Fuggiaschi del campo ora sono i disegni di Muse (fermo, passi di fronte e di profilo, ognuno con la sua statura). Solo con «Grafica di prova» + «Mappa di prova».
- Giacomo e il Cormorano restano in attesa della scelta della bozza.

## Grotta di Muse
- Pavimento e pareti dipinti da Muse (fondi a roccia con crepe, vene e sassolini, parete con bordo irregolare), pozze d'acqua, stalagmiti e cristalli viola/teal al posto dei disegni a codice.
- Sei torce a parete con alone che tremola e luce calda (solo grotta grande). Resta il buio: la luce la fanno le torce e il giocatore.
- Solo con «Grafica di prova» + «Mappa di prova». Non ancora usati: stalattiti, massi, mappa piu' ricca.

## Nave fantasma e boa con la J di Muse
- «Il Gabbiano» ora e' il galeone spettrale disegnato da Muse (vele strappate, alghe, lanterne verdi), con il suo alone e la dissolvenza.
- Boe del grande viaggio: boa rossa con la J sul fianco da spenta, boa gialla con alone dorato da accesa. Solo «Mappa di prova».

## Attrezzi v5 di Muse (corpo e attrezzo separati)
- Ascia e piccone del marinaio e del capitano usano i nuovi livelli: il corpo e l'attrezzo sono disegni separati (carica, apice, colpo, ritorno) di fronte, di spalle e di profilo, cosi' i colori non cambiano piu' durante il taglio.
- I corpi di Muse hanno la testa piu' grande rispetto alla camminata: li ho ridimensionati a meta' strada tra testa e altezza. Da far uniformare a Muse.

## Interno del galeone di Muse (mondo B, prima parte)
- Guardie spagnole, comandante e alleati nell'interno del galeone e nell'assalto usano i personaggi di Muse: fermi, camminata di fronte/spalle/profilo, attacco e a terra.
- Botti e rotoli di corda nuovi di Muse. Solo con «Mappa di prova».
- Da montare: pavimenti e pareti a pannelli, cannoni, scale, botole, porte, cella, lanterne, tavoli (i disegni sono vista di lato/3/4, la mappa è a caselle).

## Cannonate, minimappa e Sirena guidata di Muse (A4 + C)
- Cannonate: palla con scia, fumo alla bocca del cannone, esplosione sul colpo, getto d'acqua a mare (4 fotogrammi ciascuno). Minimappa con cornice a pergamena, rosa dei venti e nave di Muse.
- Sirena guidata nuova (mondo C): vele gonfie in movimento, ammainate da ferma, danneggiata sotto metà scafo, riparata dopo la riparazione. Le altre navi restano quelle di A3.
- Solo con «Mappa di prova».

## Boe, pontile e uscita di Muse (A2/A3)
- Boe del grande viaggio: rossa da spenta, gialla con alone quando accesa (senza la J, finché Muse non la disegna). Solo «Mappa di prova».
- Pontile del convoglio e molo di Giacomo: nuovo disegno di Muse. Marcatore «USCITA»: segno a X di Muse.
- Non ancora montati: isole, scogli, faro, bandierine (servono pezzi senza alone d'acqua e la mappa rifatta).

## Navi di Muse nel mare (A3)
- Tutte le navi del mare (Sirena, mercantili, pattuglia, brigantino, galeone, scorta/prigionieri) usano i disegni dall'alto di Muse, solo con «Mappa di prova».
- Tre stati: integra, danneggiata (sotto metà scafo o in avaria) e affondata (dissolvenza sul relitto con detriti).
- Le vele sono nel disegno; il pappagallo si posa sul ponte. Isole A2 e boe A3 non ancora montate (isole legate alla mappa a caselle, boe con la J della storia).

## Mare dei convogli: scia, spruzzi e nebbia nuovi (Muse A1) – «Grafica di prova»
- Le navi lasciano una scia di schiuma dipinta (scia a V di Muse) che si allarga e si vede di più quando vanno veloci; al posto dei vecchi cerchi bianchi.
- I colpi di cannone in acqua fanno un vero spruzzo dipinto.
- I banchi di nebbia sono dipinti (tre forme diverse) e si diradano attorno alla tua nave.

## Corretto: galeone, assalto, interno nave e grande viaggio non si caricavano
- Il codice dei capitoli 3, 4 e 5 finiva nel punto sbagliato del file dopo gli ultimi aggiornamenti dell'interfaccia: il caricamento restava fermo (anche dagli editor «Editor galeone», «Editor interno nave», «Editor viaggio finale» e dalle prove «Capitolo 3», «Assalto al galeone», «Il grande viaggio»). Ora è tornato al suo posto.

## Briciola vive nel campo
- Dopo che l'hai trovata e le hai preparato cuccia o cesto, Briciola va in giro da sola vicino al campo, annusa qua e là e poi torna a casa. Cammina con saltelli e si gira nella direzione di marcia. Di notte dorme nella cuccia/cesto.
- Cuccia e cesto restano fermi al loro posto mentre lei si muove.

## Animazioni attrezzi uniformate (v4 di Muse)
- Ascia, piccone e mani nude: tutti i 49 fotogrammi (fronte, spalle, lato, riposo) hanno ora la stessa scala, gli stessi piedi e gli stessi colori del personaggio fermo: niente più salti di grandezza o di colore durante l'animazione.
- Il capitano ha la stessa serie con la maglia rossa.

## Attrezzi di lato e pose di riposo (v3 di Muse)
- Ascia, piccone e mani nude di lato: ora i disegni nuovi di Muse (stessa maglia a righe del marinaio); il capitano di lato ha la maglia rossa e non usa più i vecchi frame grigi.
- Prima del colpo, il personaggio sta in posa di riposo (attrezzo basso) di fronte e di spalle, al posto del frame di taglio.
- Piccone di fronte: nuovo fotogramma col viso visibile.

## Animazione piccone: testa e colori
- Capitano: il viso e le braccia non diventano più rossi nei frame col piccone alzato; solo la maglia è rossa.
- Marinaio e capitano: la bandana segue la testa inclinata (misurata su ogni frame), niente più effetto strano.

## Menu: anteprima Briciola
- Nuovo tasto nel Menu (solo nell'isola del Capitolo 2): «Anteprima Briciola» fa comparire la cagnetta accanto a te, da sola, con la cuccia o con il cesto, per controllare i disegni. Tocca ancora per cambiare o spegnere.

## Briciola con i disegni di Muse
- Briciola, cuccia e cesto sono ora i disegni dipinti da Muse (con grafica nuova e «Mappa di prova»): fermo, seduta se c'è il cesto, sdraiata davanti alla cuccia.

## Capitano: toppa sulla schiena
- La toppa dorata sulla schiena ora resta anche nei frame di taglio/scavo di spalle.

## Capitano: maglia rossa pulita negli attrezzi
- Tolte le righe e le macchie chiare dalla maglia rossa del capitano nei frame di taglio/scavo.

## Cintura nei frame d'azione
- Ripristinata la cintura scura che spariva mentre si usa l'accetta (marinaio e capitano).

## Animazioni attrezzi: capitano e colori
- Il capitano rosso ora taglia/scava anche di fronte e di spalle (stessi frame del marinaio con maglia rossa), non solo di lato.
- Marinaio: maglia e pantaloni dei frame d'azione allineati ai colori del frame fermo.

## Marinaio: animazioni fronte/spalle rifatte
- Stessa grandezza e stessi colori del marinaio fermo in tutti i frame; bandana sempre presente.
- Scartata la posa di riposo di stile diverso che faceva "saltare" il personaggio.

## Marinaio: animazioni fronte/spalle
- Montati i 30 frame di Muse (ascia, piccone, mani nude) di fronte e di spalle: il marinaio non si gira più di profilo quando taglia. Dimensione e colori della maglia ora allineati al marinaio fermo.

## 16 novembre sera — Banco al campo dei Fuggiaschi
- Il banco di Nives al campo della seconda isola ora si usa: apre i miglioramenti degli attrezzi (ascia, piccone, canna, ecc.), anche senza aver costruito il proprio banco.

## 16 novembre sera — Piccone rinforzato
- Nuovo miglioramento «Piccone rinforzato» (4 legna, 6 pietra): una roccia si spacca con 3 colpi invece di 4 e si lavora più in fretta, come l'ascia affilata.

## 16 novembre sera — Scelte nei dialoghi
- Quando le risposte sono più di tre vanno su due colonne; se sono comunque troppe l'elenco scorre col dito e non esce più dallo schermo.

## 16 novembre sera — Briciola al campo
- Nuova missione secondaria nel Capitolo 2 (dopo «Chi ha bevuto l'acqua?»): Tito ti porta da Briciola, scegli tra cuccia e cesto da viaggio, la nutri per due giorni; la scelta si vede alla riunione e nei finali. Disegni provvisori.
- La scena di amicizia di Ferro a 4 cuori richiede almeno una pagina del diario di J.

## 16 novembre sera — Capitolo 2, prime sistemazioni della storia
- A fine Capitolo 2 il Diario scrive il «Prossimo scopo» secondo il finale scelto.
- Alla riunione serale e prima di salpare, una riga dice cosa chiude la partenza (pagine di J., Briciola, tesori).
- Biscotto parla sottovoce alla scoperta della Sirena.
- Dopo «Gente del campo» il Capitano si accorge di aver riso.

## 16 novembre sera — Marinaio con l'accetta
- Di fronte o di spalle all'albero il marinaio non si sovrappone più: si gira tutto di profilo verso l'albero (testa e bandana comprese).

## 16 novembre sera — Correzioni
- Pozza di molluschi: non è più tagliata (errore nel montaggio dei disegni; correggeva anche mesa, torre, bandiera e campo vecchio).
- La grotta nel bosco usa il disegno nuovo.
- Marinaio con l'accetta o il piccone di fronte o di spalle: resta marinaio, non cambia più in giacca rossa.

## 16 novembre — Nuovi disegni di Muse
- Pozza di molluschi, grotta, cespuglio con bacche rosse e cespuglio senza bacche ridisegnati.
- Rocce con forma originale e superficie nuova.

## 16 novembre — Riva ripulita
- Tolti per ora conchiglie, stelle marine, ricci, rami, noci di cocco e sassolini dalla riva e dal bosco (si rimettono più avanti).
- Cespuglio senza bacche: niente più puntini scuri.
- Pozza di molluschi: tornato il disegno originale in attesa di quello nuovo.

## 16 nov 2026 (sera, 4) – Riva molto più leggera
- Acqua bassa e sabbia bagnata ora hanno ciascuna una propria immagine pronta, che si rinfresca una volta ogni 3 fotogrammi (sfalsate), con un margine intorno allo schermo. Meno passaggi di disegno per fotogramma, stesso aspetto.
- «Test FPS»: aggiunte le modalità «senza strati riva» e «senza schiuma riva».
## 16 nov 2026 (sera, 3) – Meno lavoro per fotogramma
- Conchiglie, stelle marine e sassolini sulla sabbia non si ridisegnano più a ogni fotogramma: si preparano a blocchi la prima volta che li vedi e poi si copiano (stesso aspetto).
- Le trame di onde e riflessi del mare si creano una volta sola invece che a ogni fotogramma.
## 16 nov 2026 (sera, 2) – Test FPS
- Nel menu, «Test FPS»: ogni tocco cambia modalità (normale, senza riva, senza onde/riflessi, senza riva+onde, risoluzione 1.5) e accende il contatore, per capire cosa causa gli scatti sul telefono.
## 16 nov 2026 (sera) – Riva più leggera
- Gli strati di acqua bassa e sabbia bagnata si aggiornano un fotogramma su due (la differenza non si vede): meno lavoro vicino al mare.
## 16 nov 2026 (pomeriggio, 3) – Meno memoria
- Con «Mappa di prova» non si creano più le quattro immagini giganti di schiuma e riflessi del mare vecchio (non venivano disegnate): circa 100 MB di memoria in meno. Il telefono rallenta quando la memoria grafica è piena.
## 16 nov 2026 (pomeriggio, 2) – Pino Alto com'era; contatore più completo
- Il Pino Alto (la vedetta) torna al disegno di prima: quello di Muse veniva troppo piatto e tagliato.
- Il contatore FPS ora mostra anche il tempo di calcolo (JS) e di disegno per fotogramma, la risoluzione (DPR) e il livello di qualità automatica (QL), per capire cosa rallenta.
## 16 nov 2026 (pomeriggio) – Oggetti di Muse e contatore FPS
- Contatore FPS: nel menu, «Contatore FPS» lo accende e lo spegne (FPS, tempo medio, fotogramma peggiore e 5% più lenti).
- Grafica di prova (con «Mappa di prova»): rocce, rocce spaccate, ceppo, conchiglie, capanna, banco, grotta, forzieri, falò, casse, barili, pini, pozza di marea (piena e vuota), roccione, torre, bandiera, campo vecchio e Pino Alto ora sono i disegni di Muse, più vivi e con le linee scure. Tenda dei Fuggiaschi e cartello restano come prima (misure diverse da verificare).
## 16 nov 2026 (giorno) – Più fluido
- Mare e riva più leggeri: gli strati di acqua bassa e sabbia bagnata si disegnano a metà risoluzione e in un solo passaggio. Nelle mie prove il gioco con la grafica di prova passa da circa 38 a 50 fotogrammi al secondo (uguale alla grafica normale), con lo stesso aspetto.
## 16 nov 2026 – Cespugli a tre stati e alberi che ricrescono lontano
- Cespuglio normale, con liane, con bacche: raccogliendo liane o bacche torna sempre al cespuglio normale (stesso disegno di Muse).
- Gli alberi abbattuti ricrescono solo quando sono fuori dall'inquadratura, e ci mettono di più (circa 7-10 minuti invece di 3-4).
## 15 nov 2026 (notte) – Vegetazione: più verde e liane scure
- Palme, alberi, pini e cespugli di Muse più saturi e più verdi (il legno resta com'è).
- Il cespuglio con le liane riavrà i rami/liane scuri come prima, non più verdi.
## 15 nov 2026 (notte) – Vegetazione pastello di Muse (Mappa di prova)
- Con «Mappa di prova» attiva (e la grafica nuova) palme, alberi, pini e cespugli usano gli sprite ridipinti da Muse nei colori del terreno nuovo. Stessa forma e ingombro: collisioni invariate.
## 15 nov 2026 (notte) – Via i rettangoli scuri sulla riva
- Nella «Mappa di prova» la sabbia bagnata non lascia più chiazze rettangolari scure: la texture di Muse sfuma a zero ai bordi e, ripetuta, creava una griglia di celle. Ora poggia su un colore pieno uguale e la fascia è continua.
## 15 nov 2026 (notte) – Mare senza rettangoli
- Nella «Mappa di prova» l'acqua non mostra più blocchi rettangolari scuri fissi: la texture di Muse è ora mescolata con una copia ruotata e di scala diversa, così la ripetizione non si vede.
## 15 nov 2026 (notte) – Schiuma che va e viene
- Nella «Mappa di prova» la schiuma si dissolve quando l'acqua si ritira verso il mare e ricompare quando torna verso la sabbia.
## 15 nov 2026 (notte) – Schiuma continua
- Nella «Mappa di prova» la schiuma della riva è una fascia continua e non più pezzi separati: bordi che sfumano (via i rettangoli), movimento coerente tra tratti vicini e normali levigate lungo la costa.
## 15 nov 2026 (notte) – Mare solo di Muse (Mappa di prova)
- Nella «Mappa di prova» la riva usa solo texture di Muse: acqua bassa, sabbia bagnata e schiuma a merletto (più marcata). Tolti i miei sprite sfumati.
## 15 nov 2026 (notte) – Mare: via le vecchie texture
- Nella «Mappa di prova» sono spente le vecchie caustiche a ragnatela, i brillantini a crocetta e la vecchia schiuma cotta: resta solo l'acqua nuova di Muse con la riva animata.
## 15 nov 2026 (notte) – Laghetto calmo e sabbia bagnata
- Il laghetto non ha più schiuma né onde sul bordo: è acqua ferma, come un laghetto vero (nella «Mappa di prova»).
- Tolte le chiazze tonde di sabbia bagnata che comparivano e sparivano sulla riva.
## 15 nov 2026 (notte) – Mare v2 (Mappa di prova)
- Nella «Mappa di prova» il mare usa le nuove texture di Muse (giorno): colore dalla riva al largo con una tavolozza di profondità, acquerello azzurro vicino alla costa e blu scuro al largo, increspature e riflessi sottili che scorrono. Solo variante giorno per ora.
## 15 nov 2026 (notte) – Pulizia
- Tolte dal repository le vecchie consegne di Muse per il marinaio (tentativi con la torcia v4–v7, «da zero», «pulito»): il marinaio ora usa le pose del Capitano e quei frame non servono più. Restano nella cronologia di git.
## 15 nov 2026 (sera) – Riva viva (Mappa di prova)
- Tolte le vecchie lineette bianche tratteggiate sulla riva e corretto lo sfarfallio della schiuma quando ci si muove.
- Nella «Mappa di prova» la riva ora ha schiuma a pizzo disegnata da Muse lungo il bordo che avanza e si ritira, con una scia di bollicine quando l'acqua si ritira, sabbia bagnata morbida che si asciuga e una fascia d'acqua bassa senza macchie. Il resto del gioco non cambia.
## 15 nov 2026 (notte) – Marinaio: stesse pose del Capitano
- Cintura sempre visibile durante la camminata (prima compariva e scompariva in alcuni passi).
- Il marinaio ora usa le pose esatte del Capitano (camminata, torcia, ascia, piccone, mani nude) con la maglia a righe al posto della giacca rossa. Niente più pose strane o frame sfasati.
## 15 nov 2026 (sera) – Marinaio ridisegnato: camminata, torcia, attacchi
- Maglia da marinaio rifatta da Muse con il metodo pulito: camminata in tutte le direzioni, torcia (20 frame) e attacchi con ascia, piccone e mani nude. Niente più righe sul viso, bordi grigi o buchi nelle gambe.
- Bandana allineata alle pose con la torcia di fronte e di spalle.
## 15 nov 2026 – Marinaio da zero, menu a scorrimento
- Maglia da marinaio ridisegnata da zero da Muse (camminata e torcia, tutte le viste), con corpo identico a torcia accesa e spenta e allineata al ciclo del Capitano. Pantaloni più chiari. Gli attacchi (ascia, piccone, mani nude) restano da rifare.
- Di spalle la maschera della bandana non cancella più collo e maglia (rettangolo dorato).
- Menu: la lista di «Partita» scorre col dito anche con lo schermo ruotato.

## 13 nov 2026 – Personaggio 3D di prova
- «Grafica personaggio prova»: modello 3D (fronte, spalle, profilo), camminata, colpi di accetta/piccone, nuova testa disegnata (espressioni normale, sorriso, urlo), spalle più basse, personaggio più grande.
- Cappelli ridisegnati (11) e agganciati alla testa nelle tre viste; 8 cappelli nuovi (bandana nera e a righe, tricorni di cuoio/logoro/blu/con piuma bianca, cappello con la piuma, morione scuro) da sbloccare salendo di livello (Lv 4–12); icone del guardaroba dai nuovi disegni.

## 0.8 – 4 nov 2026
- Capitolo 3 «Il Convoglio» e interno della nave spagnola (3 ponti) integrati in `index.html` (si apre da «Capitolo 3 (bozza)»); traduzioni EN/DE/ES/FR.
- Il galeone si abborda; suoni di abbordaggio e riparazione; suggerimento sul tasto «Abborda!»; salvataggio dopo il salvataggio di Pip e Dodo.
- Missione principale sempre fissa nel Diario; secondaria seguita come seconda riga.
- Nuovo verso del pappagallo (tre varianti); banco da lavoro ridisegnato; lanterne più lontane dal cartello; priorità interazione bacche/liane sull'albero.
- Mare: scie di spuma, ombre, riflessi, fumo dalle navi in avaria.

## v0.6.1 · 2 nov 2026 — Storia
- Reliquie del Cormorano: ogni oggetto ha un nome, un ruolo e un destino (vivo, morto, disperso).
- Capitolo 2: è Tito a parlarti della nave; alla cala scopri che è la Sirena di Giacomo Marrone (J.).
- Scena della sagoma sulla duna all'arrivo; fiducia di Tito: 3 invece di 5.
- Biscotto indica le casse dei Fuggiaschi ancora chiuse; finale «Tutti a bordo» più lungo.
- Pad di movimento fisso; muro invisibile della zattera rimosso.

## v0.6 · 30 ott 2026 — Capitolo 2: La Baia dei Fuggiaschi
- Copia di sicurezza: «Salva file» ora apre il menu di condivisione di Android (Drive, File, Telegram, WhatsApp…) e salva davvero il file; su iPhone usa il menu Condividi.
- Minimappa: falò, banco da lavoro e capanna, una volta costruiti, hanno ciascuno il proprio simbolo.
- Joystick (cerchio tratteggiato) spostato più al centro e più in alto.
- Spiaggia del relitto: sistemati i muri invisibili. Il barile vicino al relitto bloccava la zona sotto di sé e lo scafo bloccava mezza tile oltre le estremità.
- Minimappa: i quadratini gialli delle piazzole non si vedono più prima della costruzione.
- Falò: il suggerimento ora dice dove trovare l'acciarino (barile del nostromo, all'estremità est del relitto).
- Joystick di nuovo mobile (compare sotto il dito), con il cerchio sempre visibile un po' più verso il centro.
- Teaser iniziale: testi più piccoli e la nave resta nell'acqua.
- Aggiornamento dell'APK: ora l'app è firmata sempre con la stessa chiave, quindi si installa sopra la versione precedente.
- Audio: quando metti l'app in background il suono si ferma, e riparte quando torni nel gioco.
- Teaser iniziale: la nave resta sempre visibile sopra il riquadro del testo.
- Piazzole di costruzione (falò, capanna, zattera…): si attraversano a piedi; diventano solide solo a costruzione finita. Se premi «Costruisci» stando sopra, il personaggio si sposta davanti e poi costruisce.
- Toccando un materiale mancante (per esempio la corda) nei costi di costruzione e dei miglioramenti, compare dove trovarlo. Lo stesso toccando le risorse in alto.
- Joystick spostato un po' verso il centro.
- Le due battute del capitano all'inizio ora escono dopo il tutorial, senza coprire le istruzioni.
- Joystick fisso: sta sempre nello stesso punto e non si sposta più sotto il dito; si illumina quando lo usi.
- Tutorial: il joystick e il pulsante di interazione si illuminano e hanno una manina che li indica. Se salti il tutorial, la manina indica il joystick finché non ti muovi.
- «Capitolo 1» compare solo dopo il tutorial (finito o saltato).
- Mappa dal Pino Alto: riempie tutto il riquadro, gli angoli dell'isola non sono più tagliati e la didascalia sta nel mare, senza coprire l'isola.
- Codice di salvataggio più corto (circa la metà o meno): il testo da copiare è compresso. I vecchi codici funzionano ancora.
- Zattera incastrata: se resta addosso a uno scoglio o alla riva, viene riportata subito sull'acqua libera più vicina.
- Limiti leggibili: i pulsanti di cibo, acqua e pesce e il riquadro delle risorse mostrano quanto hai e il massimo (per esempio 10/10); diventano rossi quando sei al limite.
- Grotta: senza torcia ora dice «forse è meglio che accenda una torcia».
- La mappa è ingrandita sull'isola, così l'isola occupa quasi tutto lo schermo.
- Sulla mappa si vede anche dove si trova Biscotto quando è lontano dalla tua vista, e il segno dell'ultimo posto che ha guardato dura molto di più.
- Tuono nuovo: crepitio secco, strappo, poi un rombo che rotola e si perde con l'eco, con diverse variazioni a ogni fulmine.
- Il pulsante dei molluschi ora dice «Raccogli molluschi».
- Nuovo Zaino di corda (Banco da lavoro): raddoppia il limite di cibo, acqua e pesce.
- Registro dei pesci con le icone di ogni specie (nel Diario e quando peschi): le specie non ancora scoperte restano con il «?».
- Mappa dalla capanna molto più grande, a tutto schermo, con la ✕ rossa in alto a destra al posto del tasto Chiudi (il testo della mappa sparisce da solo dopo qualche secondo).
- Meno muri invisibili: si può camminare fino al bordo dell'acqua anche dove la sabbia sporge in una casella di mare, e rocce, barili, casse e simili bloccano solo la parte centrale della casella.
- Scorte con un limite: molluschi 12, bacche 12, cocchi 10, pesce crudo 8, pesce arrosto 8. Oltre il limite compare «Scorta piena» (le scorte in eccesso già raccolte vengono ridotte al limite).
- Vicino al mare scuoti, molluschi, taglio e simili compaiono solo se sei quasi addosso all'oggetto: altrimenti puoi pescare.
- Riquadro delle risorse più piccolo: icone e numeri ridotti, mostra solo le risorse che hai.
- Nuovo relitto nel Capitolo 2: la nave dei Fuggiaschi è uno scafo rovesciato con la chiglia in aria e le coste a vista (niente più cannonata).
- Vicino al mare la pesca ha la precedenza su scuoti e molluschi; taglio legna, scuoti, molluschi, rocce, liane e bacche si attivano solo da molto più vicino.
- Menu rifatto: elenco di categorie a sinistra (Audio e schermo, Partita, Pappagallo, Aiuto) e interruttori a destra, con tasto ✕ per chiudere.
- Nella scheda Pappagallo trovi il nome (tocca per rinominare) e il Cappellino; le icone dei cappelli mostrano la vera skin sul pappagallo, non una emoji.
- Dialoghi tra i pirati molto più rari: una sola frase alla volta, distanziate di almeno 40 secondi, e solo se sei abbastanza vicino.
- Menu e mappa non risultano più tagliati in alto sul telefono in verticale: ora scorrono sempre.
- Il tasto «Parla» con i pirati compare solo quando sei davvero vicino.
- Cappellino del pappagallo: ogni cappello ha la sua icona (anche nel Menu).
- Le frasi del pappagallo restano scritte più a lungo (circa il 70% in più).
- Biscotto: quando va a guardare qualcosa, sulla mappa grande (non sulla minimappa) compare un cerchio rosso «è stato qui» sul posto, finché non lo raggiungi.
- Capitolo 2: il «!» (e il «?») sopra i personaggi compare anche sulla minimappa e sulla mappa grande.
- Capitolo 2: il suggerimento sulla fiducia compare dopo la prima chiacchierata, senza anticipare niente.
- Campo più vivo: di sera si siedono attorno al fuoco, di notte tornano alla tenda, commentano la pioggia e le missioni in corso.
- Ogni personaggio: richiesta del giorno (+fiducia, esperienza), regalo preferito (+2 fiducia) e un indovinello al giorno (piccolo premio).
- Nuova missione secondaria «I tesori dei Fuggiaschi»: 5 casse nascoste sulle quattro isolette e sulla collina; premio finale con cappellino per Biscotto.
- Un solo salvataggio per partita: la prima isola e la Baia stanno nello stesso slot e si passa dall'una all'altra senza perdere nulla (anche per le partite già iniziate).
- Menu riorganizzato in gruppi (Audio e schermo, Partita, Pappagallo, Aiuto, Attenzione) con icone; suoni, musica e testo mostrano lo stato sul tasto.
- Passando da un'isola all'altra, risorse, attrezzi, ricette, cappellini, livello, fame e sete ora restano gli stessi (prima ogni isola aveva il suo zaino).
- Zattera: si può scendere anche da punti della costa dove prima non compariva il pulsante (scogli, rocce, tratti rocciosi).
- Vedetta / Pino Alto: ora vedi il personaggio salire la scaletta (e scendere dopo aver guardato la mappa).
- La mappa dall'alto sta tutta in una pagina, senza scorrimento, anche sui telefoni con schermo basso; nel Capitolo 2 mostra i luoghi della Baia.
- Capitolo 2: navigando verso ovest il gioco chiede se vuoi tornare alla prima isola (e dalla prima, verso la Baia, se vuoi sbarcare di nuovo).
- Capitolo 2: Menu > «Il campo dei Fuggiaschi» > «Torna al Capitolo 1» riporta alla prima isola; il progresso del Capitolo 2 resta salvato e si riprende sbarcando di nuovo sulla Baia.
- Cartello dei capitani spostato: non è più davanti alla capanna.
- Diario → Stagione 1: il Capitolo 2 ora risulta «Giocabile» (e «Completato» a fine capitolo); sistemati anche i testi dell'obiettivo.
- La nave dei Fuggiaschi ha un aspetto diverso dal relitto del Cormorano (vele azzurre, scafo verde-grigio).
- Capitolo 2: se scendi dalla zattera sulla terraferma, la zattera torna da sola alla spiaggia di casa (resta dove la lasci solo sulle isolette).
- I fuggiaschi ora si muovono per il campo: vanno vicino ad alberi, fuoco, bancarella e mare e commentano; ogni tanto due di loro si parlano.
- Dopo il Capitolo 1 la domanda di sbarco compare da qualunque punto della costa della Baia, non solo dal punto di arrivo.
- Avvicinandoti alla Baia dopo il Capitolo 1 ora puoi sbarcare e iniziare il Capitolo 2 (prima compariva «non ancora disponibile»).
- Nuovo Capitolo 2 «La Baia dei Fuggiaschi»: a fine Capitolo 1 compare «Continua: Capitolo 2» (il salvataggio del capitolo 1 resta in copia di sicurezza).
- Nuova isola grande, più della prima: campo dei Fuggiaschi, cala con la nave, grotta, collina con il Pino Maestro, isoletta a est (solo in zattera).
- Quattro personaggi con fiducia a cuori: Ferro (sempre serio), Nives, Gnocco e Tito. Chiacchierare ogni giorno e fare le loro richieste aumenta la fiducia.
- 13 missioni principali: costruisci la nave in 3 pezzi (albero, timone, vele), poi scegli come partire.
- 8 missioni secondarie: banchetto, attrezzi, coltello, lite delle razioni, chi ha bevuto l'acqua, turni di guardia notturni contro i ladri, isola orientale, diario di J.
- Bancarella di Nives (scambi, sconto con la fiducia) e cucina di Gnocco (ricette nuove).
- Scelte che contano: 5 finali diversi (L'Ordine di Ferro, Il passeggero clandestino, Tutti a bordo, Il fuoco di Ferro, La fuga); a fine capitolo puoi rigiocare la partenza.
- Menu > «Il campo dei Fuggiaschi»: fiducia, pezzi della nave, pagine del diario e finali.

## v0.5 · 29 ott 2026 — Raccolta, tempeste vere, pappagallo utile e copia di sicurezza
- Zattera: non può più comparire nel laghetto (se era finita lì, torna alla spiaggia di casa).
- Orologio: di sera accanto all'icona del meteo compare la fase della luna (se piove restano entrambe le icone).
- Tempesta: la missione ora dice «resta vicino alla capanna» e un cerchio tratteggiato sul terreno mostra la zona sicura (si illumina quando sei dentro).
- Mappa grande: tocca la minimappa (o premi M) per aprire la mappa dell'isola; puoi piantare una bandierina rossa toccando un punto.
- Isola più viva: di notte lucciole, pipistrelli, gufo e rane vicino al laghetto; di giorno farfalle e gabbiani.
- Cucina: al falò puoi cucinare il pesce e preparare 5 ricette (spiedino, cocco, zuppa, dolce, banchetto) con effetti come energia o sete più lenta; nuovo Ricettario in Raccolta.
- Pesca con abilità: quando abbocca devi toccare «Tira!» quando l'indicatore è nella zona verde; colpo perfetto = un pesce in più.
- Campo personalizzabile: dal banco da lavoro aggiungi lanterne, bandiera, tavolo, amaca (riposa) e cartello. Le lanterne illuminano di notte.
- Zattera migliorabile: vela rinforzata (più veloce) e scafo rinforzato (urti più morbidi), con un aspetto diverso; la tempesta in zattera ora regge 4 cuori.
- Pappagallo: battute e indizi nuovi, commenti quando costruisci falò, capanna, banco o zattera, e ogni tanto ti porta una risorsa utile (cocco se hai sete, cibo se hai fame).
- Cappellini per il pappagallo (bandana, cuoco, monocolo): si trovano nelle casse sparse e si scelgono dal Menu.
- 3 slot di salvataggio: scegli la partita dalla schermata iniziale o dal Menu > Partite salvate.
- Dimensione del testo: Menu > Testo (Normale, Grande, Molto grande).
- Zattera: il pulsante «Salpa» compare solo molto vicino alla zattera, e mai se c'è un granchio da catturare a portata. I granchi non scappano più verso la zattera e fuggono più lentamente.
- Forzieri e casse ridisegnati: il forziere ha fasce di ferro e serratura dorata e, aperto, mostra l'oro; le casse hanno assi con la X e, aperte, un po' di paglia e bottino.
- Casse sparse per l'isola (6): ognuna si può aprire una volta sola e dà materiali. Biscotto le trova quando fai ricognizione.
- Granchi: uno dei due sull'isolotto a volte non si lasciava prendere (niente pulsante «Cattura»). Ora i granchi restano sempre dove puoi raggiungerli e il raggio di cattura è più ampio.
- Rete da pesca: ora si vede sul mare, rotonda con i galleggianti rossi; nuova icona.
- Meno forzieri in giro: nel relitto resta solo la cassa del carpentiere (le altre sono un barile e una cassetta); le reliquie sono oggetti che luccicano sulla sabbia.
- Pesca: 8 specie con rarità (comune, non comune, raro, rarissimo). Alcune escono solo di giorno, di notte, con la pioggia o con la luna piena; la cernia vuole la canna rinforzata.
- Nuovo Diario > Raccolta: registro del pescatore e reliquie, con indizi per quelle che mancano.
- 5 reliquie dell'equipaggio del Cormorano nascoste sull'isola. Trovarle tutte rivela l'intera mappa.
- Tre nuove missioni secondarie: Reliquie del Cormorano, Registro del pescatore, Notte di tempesta.
- Tempeste con conseguenze: allo scoperto aumentano sete e fame e la torcia può spegnersi; la capanna è un riparo vero; sulla zattera cadono lampi (cerchio rosso di avviso) e un colpo costa un tronco.
- Biscotto avvisa prima di una tempesta e fiuta i tesori vicini.
- Dormire nella capanna fa passare la tempesta.
- Musica nuova per alba, tramonto e isolotti; onde sulla riva; suono per le reliquie.
- Copia di sicurezza: dal Menu puoi copiare o scaricare il salvataggio e ripristinarlo su un altro dispositivo.
- La schermata di fine capitolo mostra anche specie pescate e reliquie trovate.

## v0.4 · 28 ott 2026 — Meteo, notte con torcia, granchi, musica e sfida finale
- Salvataggio automatico ogni secondo (prima ogni 10): se chiudi di colpo il browser perdi al massimo un secondo di gioco.
- Cartello dei capitani vicino al relitto: tocca «Leggi» per scrivere idee o problemi. Il messaggio arriva a me con il tuo nome (funziona dal link ufficiale del gioco).
- Joystick multitouch: puoi muoverti e toccare i pulsanti (mangia, bevi, pesce, torcia) nello stesso momento.
- Il cerchio di selezione sulle rocce ora è un ovale più grande ai piedi della roccia, ben visibile.
- Minimappa corretta: il segnale del personaggio ora corrisponde al punto giusto (la mappa era leggermente schiacciata in verticale).
- Spiaggia: puoi camminare sulla sabbia bagnata fino alla schiuma, senza muri invisibili prima della riva.
- Minimappa: compare un piccolo simbolo della zattera; se è lontana resta sul bordo e ti indica la direzione.
- Cappello da capitano: si trova nella cassa dei naufraghi sull'isolotto a sud-est. Fino a quel momento il personaggio porta una bandana rossa da pirata. Chi aveva già aperto la cassa può riaprirla per prenderlo.
- Muri invisibili: alberi e palme bloccano solo il tronco (non più tutta la tile) e il personaggio scivola attorno agli spigoli invece di fermarsi.
- Camminata: braccia alternate, una sale e l'altra scende (davanti e dietro); di profilo il braccio lontano sta dietro il corpo e quello vicino davanti.
- Animazioni più naturali: quando cammini di lato il personaggio si vede di profilo e braccia e gambe oscillano davvero avanti e indietro (di fronte o di spalle resta la vista frontale), accetta, piccone e martello con carica e colpo, torcia tenuta davvero in mano (il braccio resta fermo, l'altro si muove).
- Diario → Stagione 1: capitoli e novità previste durante la stagione (orto, essicatore, app Android), indicate come «In programma»: non sono ancora disponibili e non hanno una data. In una sezione a parte, dopo la Stagione 1: Multigiocatore, coming soon.
- Il relitto del Cormorano ha ora un vero squarcio da cannonata: schegge di legno, costole a vista e un'asse che penzola, al posto della macchia nera.
- Tutorial iniziale in 6 passi (muoversi, azione, bere, mangiare…): si può saltare e si rivede dal menu.
- Meteo: pioggia e tempeste con fulmini e tuoni. La pioggia ti segue sullo schermo, i fulmini illuminano il cielo e il suono arriva con un piccolo ritardo. L'orologio mostra il tempo.
- Pozza: si riempie con la pioggia e sale di livello, con il sole evapora piano e può restare vuota (se bevi troppo). A pozza vuota non si beve: serve aspettare la pioggia.
- Luna: ogni notte ha la sua fase. Più la luna è piena, più c'è luce; con la luna nuova e il maltempo il buio è fitto.
- Torcia (si costruisce al Banco: legna e corda): si accende e si spegne col pulsante dedicato e fa luce di notte.
- Pesca potenziata: canna migliore (più pesci abboccano) e rete da pesca (più sicura e fino a 3 pesci per volta). Entrambe si costruiscono al Banco.
- Granchi: corrono sulla spiaggia e sugli isolotti e scappano se ti avvicini. «Cattura» per prenderli: danno pesce.
- Biscotto parla molto più spesso mentre giri per la mappa (pioggia, luna, sete, fame, granchi, zattera…). Ogni tanto può anche andare in ricognizione e ti indica un oggetto nascosto con un segno sulla mappa.
- Due nuove missioni sugli isolotti: «Il fuoco dei naufraghi» (accendi il falò dell'isolotto sud) e «Granchi dell'isolotto» (prendi due granchi sull'isolotto nord).
- Musica di sottofondo (giorno, notte, tempesta, mare) e nuovi suoni: passi su sabbia ed erba, uccelli, grilli, gabbiani, tuoni, torcia, rete, granchi. Dal menu c'è il pulsante «Musica» per spegnerla.
- Sfida di fine capitolo: la traversata verso l'Isola dei Fuggiaschi ora è una tempesta. La corrente ti spinge indietro, i fulmini cadono dove vedi il cerchio rosso: schivali (hai 3 cuori). Se li perdi torni al punto di partenza e riprovi.
- Messaggi in basso (tutorial, avvisi come «Nuova missione», suggerimenti): ora stanno in un'unica colonna e si impilano senza coprirsi mai; quando c'è un dialogo salgono sopra di esso. I fumetti del pappagallo li evitano.
- Torcia solo di notte: il pulsante compare solo di notte (dalle 19:30 alle 6:18) e al mattino la torcia si spegne da sola.
- Tuono più realistico: uno schiocco secco seguito da un brontolio profondo che rotola e si spegne; i tuoni lontani sono più bassi e più morbidi.
- Relitto del Cormorano: i rottami si recuperano una volta sola, non tornano più col passare del tempo.
- Tastiera del gioco: con il telefono in verticale la tastiera di sistema restava dritta mentre il gioco è girato. Ora per scrivere i nomi compare una tastiera nostra, girata come il gioco (con «Fatto» per chiuderla).
- Se scrivi il nome del Capitano (o cambi Capitano/Capitana) e premi «Continua», il nome viene aggiornato e salvato. Prima valeva solo con «Nuova partita».
- Livello del Capitano: tagliare, raccogliere, pescare, costruire e completare missioni dà esperienza. Il livello (Lv) e la barra stanno sotto l'orologio; salendo le azioni diventano un po' più rapide (fino a -28% al livello 15). I salvataggi vecchi ricevono già l'esperienza dei progressi fatti.
- Nuovo pulsante «Rinomina…» nel menu per cambiare il nome del pappagallo quando vuoi (anche se l'avevi già trovato).
- Il nome e l'aspetto del Capitano si ricordano tra una partita e l'altra: se non c'è un salvataggio, il campo nome si riempie da solo con l'ultimo usato.
- Il riquadro della missione ora è compatto: mostra solo il titolo. Toccalo per leggere tutto; si riapre da solo quando cambia l'obiettivo e si richiude appena ti muovi.
- Il pappagallo parla meno spesso (come prima della v0.4).
- Il pappagallo non ha più un nome fisso: quando lo conquisti ti chiede «Ti potrei chiamare…» e scegli tu come chiamarlo. Il nome resta per sempre (nei salvataggi vecchi resta Biscotto).
- Anche la schermata di caricamento e la prima schermata sono in orizzontale, senza girarsi all'avvio.
- Zoom bloccato: niente più pizzico con le dita, doppio tocco o ctrl+rotella.
- Torcia migliorata: dove arriva la sua luce la notte torna chiara come di giorno, con un colore caldo e giallastro, e sfuma ai bordi. Anche falò e fuochi illuminano così.
- Quando trovi la canna da pesca (o costruisci torcia, rete e canna rinforzata) compare il messaggio «Hai ottenuto…».
- Il gioco ora si chiama «Sette Mari» (Stagione 1).
- L'avviso di nuova missione resta a schermo 8 secondi.
- Schermo intero in verticale: riquadri e bussola ora stanno negli angoli, senza il margine di troppo.
- I fumetti del pappagallo non finiscono più sotto il riquadro della missione: se coprirebbe l'interfaccia, si spostano sotto di lui.
- Tolta la scelta dei comandi dal menu: resta solo il joystick a destra.
- Vecchi salvataggi: restano compatibili, ma qualche albero già tagliato può ricomparire.

## v0.3 · 27 ott 2026 — Comandi invertiti e pappagallo che parla
- Comandi invertiti: il joystick si usa con il pollice destro (metà destra dello schermo), il pulsante azione, Mangia e Bevi stanno in basso a sinistra. Con i pulsanti: sterzo e azione a sinistra, avanti/indietro a destra. Dal menu puoi scambiare i lati (anche per mancini).
- La pagina Novità è ora riservata all'admin e protetta da password.
- Se la zattera ormeggiata si trova dove da terra non si arriva (scogliera, alberi), al caricamento viene spostata nel punto raggiungibile più vicino.
- Vicino alla zattera ormeggiata compare sempre «Salpa» (mai Pesca o Bevi), in qualsiasi direzione guardi. La zattera resta sempre dove l'hai lasciata, non torna più alla spiaggia di casa.
- Scendere dalla zattera: «Scendi» compare solo con la riva a portata di mano e ti mette sulla tile di terra vicina, non più lontano.
- Gli isolotti raggiungibili hanno ora un piccolo accampamento di naufraghi con una cassa da aprire (corda, rottami, pietra, noci di cocco).
- L'Isola dei Fuggiaschi è più lontana: la traversata è più lunga (e la mappa un po' più larga). Resta irraggiungibile fino al prossimo capitolo.
- Le palme ora hanno radici, un rialzo di terra, ciuffi d'erba e un'ombra di contatto: non sembrano più sospese.
- La zattera resta dove scendi: se sbarchi su un'altra isola la trovi ormeggiata e puoi ripartire da lì con «Salpa». Chi era già rimasto bloccato su un'isola la ritrova vicino alla riva.
- Meno avvisi quando urti gli scogli (uno ogni tanto) e le notifiche sono più piccole e più in basso, fuori dal centro dello schermo.
- Mela e pesce separati: la mela mangia noci, bacche e molluschi; se hai del pesce compare un pulsante apposta (crudo +14 fame, cotto sul falò +38).
- Se sete o fame restano a zero troppo a lungo il Capitano sviene: perde il 40% di legna, pietra, corda e rottami (mai la tela) e si risveglia dopo un paio d'ore. Prima c'è un avviso.
- Rottami, molluschi, liane e bacche non finiscono più nascosti dietro agli alberi: se una chioma li copriva quasi del tutto, ora stanno in un punto vicino ben visibile. Se un albero li copre solo in parte, restano com'erano.
- Il pappagallo selvatico sta sempre in cima all'albero e si vede sopra tutte le chiome, anche quando altri alberi gli stanno davanti.
- Il pappagallo selvatico si posa su un albero diverso a ogni nuova partita. Finché non lo conquisti, quell'albero non si può tagliare: al suo posto compare «Avvicinati».
- Il richiamo del pappagallo è più difficile da seguire: il marcatore indica una zona del bosco, non più un punto preciso.
- Nuovo schermo di gioco: in alto a sinistra sete, fame, giorno e materiali, con diario e menu subito a fianco; la bussola sta in alto a destra e la missione in corso nel mezzo.
- Se tieni il telefono in verticale, il gioco si ruota da solo in orizzontale e occupa tutto lo schermo: basta girare il telefono di lato.
- Salvataggio automatico più frequente (ogni 10 secondi e quando esci): compare una piccola spunta verde accanto all'orologio. Se il browser non permette di salvare, il gioco te lo dice.
- Nuovo pulsante «Schermo intero» nel menu, per nascondere le barre del browser (dove il browser lo permette).
- Più robusto contro i blocchi dei comandi: un tocco rimasto «appeso» non ferma più il joystick, un errore isolato non congela il gioco e il Capitano incastrato viene rimesso su una casella libera. Nel menu c'è anche «Sblocca comandi».
- L'orologio (giorno e ora) ora sta sotto le barre di sete e fame.
- Corretto: vicino al relitto il pulsante poteva scegliere «Esamina» invece di raccogliere la vela (o altri oggetti). Ora gli oggetti da raccogliere hanno la precedenza.
- Tolta la scritta fissa «Gira il telefono in orizzontale».
- Toccando Biscotto (o premendo P da computer) parla: brevi frasi su ciò che è successo sull'isola, con una risposta del Capitano. Le frasi cambiano con l'avanzare della storia e, se hai molta sete o fame, te lo ricorda.

## v0.2 · 27 ott 2026 — Naufrago: sopravvivenza, joystick, schermo orizzontale
- Schermo in orizzontale. Si cammina con il joystick (trascina il pollice nella metà sinistra dello schermo). Niente più tocco per camminare.
- Pulsante azione a destra: compare vicino a ciò che puoi usare e cambia nome (Taglia, Scuoti, Raccogli, Bevi, Pesca, Cucina, Costruisci, Salpa…). Un secondo schema, con due frecce avanti/indietro e due per sterzare, si sceglie dal menu.
- Nuova storia, ispirata alle avventure di Francis Drake: parti naufrago e da solo su un'isola più grande. Prima acqua e cibo, poi attrezzi, fuoco e riparo. Niente ciurma, niente battute a ogni frase.
- Sete e fame: bevi al laghetto, cogli noci di cocco e bacche, cerca molluschi, pesca e cuoci sul fuoco. Se arrivi a zero il Capitano rallenta, ma non muore.
- Capitolo 1 «Naufrago»: 10 missioni principali, una bussola da ritrovare, un pappagallo da incontrare nel bosco, un panorama dal Pino Alto e una zattera per raggiungere la seconda isola.
- Minimappa con bussola e nebbia dell'esplorazione: la mappa si scopre camminando. Senza bussola le indicazioni sono a parole (nord-est, circa 40 passi).
- Grafica più realistica: mare turchese con onde, riflessi e schiuma, spiagge ampie, colline in rilievo, ombre e vegetazione nuove. Si riduce da sola sui telefoni più lenti.
- Seconda isola: all'arrivo vedi l'accampamento dei fuggiaschi (tende, fuoco, barche). Per ora non si sbarca: se ne parla nel prossimo capitolo.
- Scogli in mare: urtarli rallenta la zattera, ma c'è sempre un passaggio libero.
- Il vecchio salvataggio della v0.1 non è compatibile: la storia riparte da capo.

## v0.1 · 26 ott 2026 — Prima bozza della Stagione 1
- Prima isola da esplorare, vista dall'alto con effetto 3D, con relitto, laghetto, scogliera e rovine.
- Covo da ricostruire (falò, capanna, banco, torre, molo), missioni, giorno e notte, minimappa e salvataggio nel browser.

- Cappelli ridisegnati: i capelli non spuntano più attorno ai cappelli. Rimossi i cappelli non ridisegnati (paglia, pescatore, turbante, navigatore, boscaiolo, guardia, berretto di Tito, tela cerata); la bandana iniziale usa quella a righe.

- Giacca rossa del Capitano ridisegnata da Muse (55 frame): camminata in 4 direzioni, torcia accesa, ascia, piccone e colpi. Solo in «Grafica personaggio prova»; gli altri abiti restano col modello 3D.

- Capitano di Muse: torcia di fronte tenuta con il braccio teso di lato e gambe corrette nella camminata.

## Mappa di prova
- Menu → Partita → «Mappa di prova» (spenta di default): terra, sabbia, erba e acqua con le texture ad acquerello di Muse; forma e collisioni invariate. Cambio con ricarica.
- Mappa di prova v2: texture dettagliate (erba, terra) stese a piena risoluzione, ripetute ogni ~8 celle; riva animata (avanza e si ritira lungo tutta la costa, fascia d'acqua bassa, schiuma sul bordo mobile).
- Maglia da marinaio ridisegnata da Muse (55 frame, testa del personaggio ricomposta sopra il corpo) nella grafica di prova. Nel Guardaroba restano solo Giacca rossa e Maglia da marinaio; gli altri abiti restano salvati ma nascosti.

- 0.11.16 (fix): il Capitano 3D vale con qualunque abito; aggiunta la voce in «Novità» e il numero di versione.
