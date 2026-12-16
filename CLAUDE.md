# Renhållningen: instruktioner för Claude

Webbverktyg för handläggare på renhållningsenheten, Kungälvs kommun. Publiceras med GitHub Pages direkt från `main`, därför syns allt som slås ihop dit för användarna.

## Struktur

- `index.html`: startsida. Texter ligger i blocket `CONTENT` längst ned.
- `avfallskalkylator-2027/` och `avfallskalkylator-2026/`: avfallstaxan per år.
- `avfallsutrymme/`: dimensionering av avfallsutrymme med planskiss, 3D-vy och spel.

Varje verktyg är en enda fristående `index.html` utan byggsteg. Three.js r128 hämtas från CDN först när 3D-vyn öppnas.

## Arbetssätt

- Arbeta i en egen gren och öppna en pull request. Skriv aldrig direkt till `main`.
- En uppgift per gren och verktyg, eftersom filerna är stora och parallella ändringar i samma fil ger konflikter.
- Text i gränssnittet skrivs på saklig svenska, utan utropstecken och emojis.
- Ändra inte taxor, nyckeltal eller kärlmått utan källa. Ange källan i pull requesten.

## 3D-vyn och spelen (`avfallsutrymme/index.html`)

- `V` är vyns tillstånd, `build3d()` bygger rummet ur `R` (beräkningen) och `loop()` ritar.
- Spelen ligger i avsnittet `SPEL I 3D-VYN`. Ett spel är en post i `SPEL` med `start`, `tick`, `act` och `res`. Föremålen beskrivs i `IT`.
- Det som ett spel ställer ut ska ligga i `G.grp` och återställas i `stopGame()`. Spelen får inte påverka beräkningen.
- `plan` är avfallsplanens mål och `tanke` är en egen kommentar. Blanda inte ihop dem.
- Målen kommer från *Göteborgsregionen minskar avfallet* (avfallsplan till 2030): s. 11 och 13 matsvinn, s. 22 restavfall, s. 26 fysisk planering, s. 30 användarfokus, s. 34 nedskräpning, s. 55 genomsnittet 39 %.
- Kontrollera ändringar i dator- och telefonformat, med smal gång (0,8 m), med kortsidan mot väggen och med ett litet rum.
- Undvik svarta ytor: rita texturer på dukar i tvåpotensmått (`cv` med 128, 256, 512 eller `cvP`), håll metallvärdet under `MET` och låt `tryggaSkuggor()` vara kvar.

## Jultemat

- Ligger i avsnittet `JULTEMA` och styrs av `V.jul`. Det visas av sig självt från första advent till 13 januari, och användarens eget val sparas i `avfrum-jul`.
- Julen är bara utseende och julavfall i spelen. Rummets mått, kärlen och beräkningen ska vara identiska med och utan tema.
- Julavfall i `IT` har en fjärde post (`1`) och används bara när temat är på.
- Kontrollera varje ändring i 3D-vyn både med och utan jultema.
