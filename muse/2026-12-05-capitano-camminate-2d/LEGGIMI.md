# Capitano — set 2D di camminata (da foglio sprite su fondo verde)

Set di camminata 2D del Capitano ricavato da un foglio sprite fornito
dall'utente (1536×1024, fondo verde): 24 frame ritagliati e scontornati
con sfondo trasparente, più gli 8 frame del profilo sinistro ottenuti
specchiando il destro. È un set 2D autonomo, separato dal pacchetto 3D v2
in `muse/2026-12-02-capitano-v2-riggato/`.

## File (ogni .b64 è base64 a riga unica del PNG/GIF omonimo)

- `capitano_profilo-dx_1..8.png` — camminata verso destra, ciclo di 8 frame.
- `capitano_profilo-sx_1..8.png` — camminata verso sinistra (specchio del
  destro, stesso ordine di ciclo).
- `capitano_fronte_1..8.png` — camminata verso chi guarda (giù).
- `capitano_dietro_1..8.png` — camminata di spalle (su).
- `camminata_profilo-dx.gif`, `camminata_fronte.gif`,
  `camminata_dietro.gif` — anteprime animate dei cicli (8 fps).
- `controllo/foglio-controllo.png` — i 24 frame originali scontornati su
  fondo chiaro, per controllo visivo.

## Misure e ancoraggio

- Tela di ogni frame: 280×380 px, personaggio alto ~300 px.
- Ancoraggio: piedi appoggiati sul fondo della tela, personaggio centrato
  in orizzontale. Velocità suggerita: 8 fps (125 ms a frame), come le GIF.
- Il frame `capitano_fronte_1.png` (in piedi, piedi uniti) si può usare
  anche come posa da fermo.

## Note

- Coerenza misurata sui frame scontornati: altezze del personaggio entro
  l'1,7% in ogni direzione, profili tutti rivolti a destra (verifica
  visiva sul foglio di controllo), nessun alone verde residuo.
- Il disegno differisce leggermente dal Capitano 2D già in gioco: doppia
  fila di bottoni dorati e camicia chiara sotto la giacca. Se adottarlo
  come nuovo disegno del Capitano lo decide l'utente.

STATO: pronto
