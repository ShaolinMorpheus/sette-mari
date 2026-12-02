# Capitano 3D v2 riggato — per Claude

Capitano in posa ad A (braccia aperte staccate dal corpo, gambe divaricate,
mani aperte con dita distinte, colori più chiari), generato con Hunyuan3D-2.1
dal disegno v2 approvato e riggato con lo scheletro automatico Mixamo
(scheletro standard, account Mixamo «Morpheus» — personaggio salvato come
«CAPITANO-POSA-A-V2-MANI»). Questa v2 SOSTITUISCE il pacchetto v1 in
`muse/2026-11-29-capitano-riggato/` (modello più scuro, gambe vicine, mani
bianche): non usare la v1.

## File (ogni .b64 è base64 a riga unica)

I due FBX sono divisi in parti da ~3,2 MB: concatenare le parti in ordine
numerico e poi decodificare per riavere il file.

- `capitano-v2-riggato.fbx` (5,7 MB, 3 parti) — modello fermo in posa
  originale, con scheletro e texture incorporate (40.000 poligoni). È la base
  per applicare altre animazioni.
- `capitano-v2-walking-mani.fbx` (6,1 MB, 3 parti) — stesso modello con
  l'animazione «Walking» di Mixamo già applicata (ciclo di 32 frame, 30 fps,
  con pelle, root motion), con le dita corrette in Blender: nella clip
  originale le dita si chiudevano a pugno e si accartocciano (erano nate
  aperte e lunghe dal disegno); qui resta il 35% della chiusura su
  indice/medio/anulare e il 50% sul pollice, così le mani restano rilassate
  e semi-aperte mentre cammina. Il file `capitano-v2-walking.fbx` senza
  correzione NON è in questo pacchetto.
- `capitano-v2-walking-mani.gif` — anteprima della camminata corretta
  (16 frame renderizzati in Blender dal file Walking con le mani corrette).
- `capitano-posa-a-v2-mani-fronte.png` — vista frontale del modello con texture.
- `confronto-camminata-v1-v2.png` — confronto alla stessa scala, stesso frame:
  a sinistra la v1, a destra la v2.

## Note

- Colori: giacca rosso corallo chiaro con bottoni dorati, cintura nera con
  fibbia dorata, pantaloni azzurri, stivali marroni chiari, capelli e barba
  castani, orecchini dorati. Le mani sono state ridipinte col colore pelle del
  viso (nella generazione erano uscite bianche come guanti).
- Nel file FERMO il modello è centrato sull'origine come il modello sorgente
  (piedi a z ≈ −0,97, testa a z ≈ +0,97): per appoggiarlo a terra spostarlo di
  +0,97 in Z. Nel file con la camminata i piedi stanno già a terra
  (verificato importando l'FBX in Blender: base a z ≈ −0,02).
- Nel visualizzatore di Mixamo il modello fermo sembrava affondato col corpo
  sotto il pavimento: era solo il visualizzatore, per il motivo sopra.
- Altre animazioni (corsa, salto, saluto, ecc.) si possono scaricare da Mixamo
  e applicare allo stesso scheletro.

STATO: pronto
