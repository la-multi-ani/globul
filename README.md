# Globul cu mesaje

Un glob de cristal 3D așezat într-un laborator medical futurist. Îl freci cu mouse-ul sau cu degetul, iar când se „încarcă” eliberează un **mesaj video** de la unul dintre oamenii dragi ai lui Ciocan, pentru ziua lui.

- **Link public (fără cont):** https://la-multi-ani.github.io/globul/

- **Link public (artifact):** https://claude.ai/artifact/VxUvBKeYBmaHuqmsZ49VMx
- **Fișierul sursă:** `lab.html`, un singur fișier de aproximativ 60 KB
- **Versiunea veche:** `index.html` („Profeții 2027 · Prof. Tomi”), păstrată neatinsă

---

## 1. Cum îl folosești

1. Deschide `lab.html` în Chrome, Firefox sau Safari. Ai nevoie de internet, pentru biblioteca 3D și fonturi.
2. Ține apăsat pe glob și freacă-l: trage de mai multe ori peste el. Pe desktop merge și doar plimbând mouse-ul peste el, dar mai încet.
3. Bara **Rezonanță** se umple. La 100% globul explodează în lumină și mesajul zboară din el.
4. Atingi mesajul ca să-l închizi. Se întoarce în glob și poți freca pentru următorul.
5. După ultimul mesaj apare **mesajul final**, auriu, apoi globul o ia de la capăt.

---

## 2. Cum schimbi mesajele (videourile)

Fiecare mesaj este un video. Videourile stau în folderul `videos/`, lângă `lab.html`. La începutul scriptului din `lab.html` este lista:

```js
const DESTINATAR = "Ciocan";

// ies primele, în ordine aleatorie (alta la fiecare deschidere a paginii)
const AMESTECATE = [
  { de:"", rol:"", video:"videos/01.mp4", poster:"videos/01.jpg", text:"" },
  // ...
];
// ies la sfârșit, exact în ordinea scrisă; ultimul e mesajul final (cardul auriu)
const LA_FINAL = [
  { de:"", rol:"", video:"videos/04.mp4", ... },   // fata cu bluza neagră
  { de:"", rol:"", video:"videos/03.mp4", ... },   // domnul cu clop
  { de:"", rol:"", video:"videos/10.mp4", ... },   // profa cu ochelari
  { de:"", rol:"", video:"videos/15.mp4", ... },   // ultimul: LTC — Digital Twin (final)
];
```

- `de` este cine trimite și apare mare pe card. Dacă e gol (`""`), cardul scrie „Mesajul N”, după poziția în care a ieșit.
- `rol` este rândul mic de lângă nume (relația).
- `video` este fișierul video din `videos/`.
- `poster` (opțional) este imaginea afișată până pornește videoul.
- `text` (opțional) este un rând scurt sub video. Lasă `""` dacă nu vrei.

> În `videos/` sunt **15 videouri reale**: `01`–`13` primite pe WhatsApp pe 5 decembrie 2026, `14` pe 7 decembrie și `15` pe 8 decembrie (3 minute, comprimat de la 187 MB la 15 MB). Ordinea: **`15` mereu primul**, apoi restul amestecat, apoi la final, fix, `14` → `04` → `03` → `10` (`10` e mesajul final auriu). Lista `LA_INCEPUT` ține videourile care ies primele.

**Despre videourile reale:**
- Merg atât verticale (filmate cu telefonul), cât și orizontale. Cardul se adaptează singur.
- Cel mai sigur format este **MP4 (H.264 + AAC)**, care merge și pe iPhone. Videourile de pe telefon sunt de obicei mari, așa că trebuie micșorate înainte (de exemplu la 720p, cam 1–3 MB pe minut). Cu ffmpeg:
  ```
  ffmpeg -i original.mov -vf "scale='min(1280,iw)':-2" -c:v libx264 -crf 26 -preset slow -c:a aac -b:a 96k -movflags +faststart videos/nume.mp4
  ```
- Posterul se scoate din video, de exemplu cadrul de la secunda 1:
  ```
  ffmpeg -ss 1 -i videos/nume.mp4 -frames:v 1 -vf "scale=iw/2:-2" videos/nume.jpg
  ```
- GitHub acceptă fișiere de maximum 100 MB, dar pentru încărcare rapidă pe telefon e bine ca fiecare video să aibă sub ~15 MB.

Numărătoarea („Mesaje eliberate: 3 / 9”) se calculează singură din câte mesaje sunt în listă.

---

## 3. Cum se actualizează link-ul

Pagina publică stă pe **GitHub Pages**, în repository-ul `la-multi-ani/globul` (folderul local `../la-multi-ani/globul/`). Acolo `index.html` este o copie a lui `lab.html`, iar folderul `videos/` e copiat alături. Ca să actualizezi: copiezi fișierele, faci `git commit` și `git push`. Site-ul se actualizează în aproximativ un minut, la același link.

Mai există și o copie ca artifact Claude (vizibilă doar în organizație), tot la un link fix. Când `lab.html` se modifică, se publică din nou la aceeași adresă, iar toți cei care au link-ul văd ultima versiune.

- **Ca să-l dai altora:** deschide link-ul → butonul **Share** → alegi cine are acces. Până nu-l partajezi, doar tu îl poți deschide.
- **Copia publicată** este `lab.html` fără tag-urile `<!DOCTYPE>`, `<html>`, `<head>` și `<body>`, pe care platforma le adaugă singură. Conținutul e identic.

---

## 4. Cum e făcut

### Ce imagini folosește
Laboratorul în sine nu are modele 3D sau fișiere audio: **e generat din cod**. Singurele imagini sunt în `img/`:

| Fișier | Ce e | Unde apare |
|---|---|---|
| `inovai.jpg` | afișul INOVAI Lab (LTDS, UMF „Carol Davila”) | ecranul LED mare de pe peretele din spate (stânga pe desktop, deasupra globului pe telefon) |
| `foto1.jpg` | poza de grup de la Ro-DSID 2026 | slideshow + hologramă pe orbită |
| `foto2.jpg` | poza din barcă, Veneția | slideshow + hologramă pe orbită |
| `foto3.jpg` | echipa LTDS în halate | slideshow + hologramă pe orbită |
| `foto4.jpg` | poza cu selfie din barcă | slideshow + hologramă pe orbită |

Pentru a schimba sau adăuga poze, modifici listele `POSTER` și `FOTO` din cod (caută `INOVAI Lab wall`). Pozele sunt micșorate la 1024 px lățime, ca să se încarce repede:
```bash
ffmpeg -i poza.jpg -vf scale=1024:-2 -q:v 4 img/foto5.jpg
```

Din afară se mai încarcă doar:

| Ce | De unde | Licență |
|---|---|---|
| Three.js 0.160.0 (motorul 3D) | cdn.jsdelivr.net | MIT, gratuit |
| Fonturile Space Grotesk, JetBrains Mono, Cormorant Garamond | Google Fonts | OFL, gratuite |

### Laboratorul
- **Obiectele** (CT-ul, brațul robotic, soclul, banca de laborator, pereții de sticlă, lampa suspendată) sunt construite din forme simple: cilindri, cutii cu colțuri rotunjite, tori și sfere. Exemple:
  - CT-ul este un dreptunghi rotunjit cu o gaură circulară, extrudat în adâncime.
  - Brațul robotic e un lanț de articulații care se mișcă lent, după funcții sinus.
- **Pereții** sunt panouri multiplicate eficient (`InstancedMesh`), cu benzi LED între ele.
- **Podeaua** e o singură dală desenată cu cod, cu puțin zgomot ca să pară material real, repetată pe toată suprafața.
- **Reflexiile realiste** vin de la o cameră virtuală generată automat (`RoomEnvironment`), pe care o reflectă metalul, plasticul lucios și sticla.
- **Lumina:** un spot de sus cu umbre moi, un spot de contur albastru, o lumină ambientală slabă și ceață, pentru adâncime.
- **Ecranele** (EKG cu „Nivel de drag: ∞”, scanarea 3D a arcadei dentare cu „Status: zâmbet detectat”, monitorul de rezonanță) sunt desenate live pe un canvas, de 12 ori pe secundă, apoi „lipite” pe ecranele 3D. Monitorul de rezonanță arată în timp real cât ai frecat.
- **Holograma ADN** este o spirală de sfere colorate care se rotește deasupra unui proiector.
- **Afișul INOVAI Lab** e un „perete LED”: un shader care adaugă grila de pixeli, linii de scanare fine și o strălucire care trece peste el. Nu e afectat de ceață, ca să se vadă clar.
- **Slideshow-ul** (dreapta, doar pe ecrane late) schimbă pozele la ~11 secunde cu o tranziție de tip „scanare cu glitch”: o linie cyan coboară și desenează poza nouă, cu rânduri ușor decalate, plus un zoom lent (efect Ken Burns).
- **Hologramele cu poze** stau pe margini (două stânga, două dreapta) și plutesc lent și ușor, mereu întoarse spre cameră, cu margine cyan și linii de scanare fine. Nu se mai rotesc în jurul globului (era prea agitat). Cât freci, se luminează și apar raze de lumină de la glob spre ele; la eliberarea mesajului pulsează ușor. Pozițiile sunt în `SLOTS` (separat pentru ecran lat și telefon).

### Globul (mai multe straturi suprapuse)
1. **Nebuloasa:** un shader, adică un mic program care rulează pe placa video, calculează pentru fiecare pixel un „nor” de lumină în interiorul sferei. Norul e făcut din zgomot fractal (fbm), care se rotește în timp.
2. **Particulele:** sute de puncte luminoase care se rotesc înăuntru, mai repede pe măsură ce crește energia.
3. **Sticla:** o sferă neagră desenată „aditiv”. Corpul ei nu se vede, se văd doar reflexiile, ca la sticla reală.
4. **Conturul luminos:** un efect Fresnel, adică marginile strălucesc mai tare decât centrul.
5. **Aura și lumina:** un halou în jurul globului și o lumină reală în centrul lui, care luminează camera tot mai tare pe măsură ce îl freci.

### Frecatul
- Pagina calculează unde se află globul pe ecran și cât de mare apare.
- Fiecare mișcare peste glob adaugă energie proporțional cu distanța parcursă. Cam 10 „raze” de glob de frecat umplu bara (~4 mișcări dus-întors; la început erau 26).
- Direcția în care freci rotește interiorul globului. Unde atingi apare o pată de lumină și ies scântei.
- Din glob scapă cuvinte (numele celui care trimite, „mesaj”, „drag” etc.), ca un teaser.
- Videoul următor începe să se încarce în fundal încă de când începi să freci, ca să pornească imediat la eliberare.
- Dacă te oprești din frecat, energia scade încet.
- La 100% urmează explozia: undă de șoc, inel pe podea, 160 de scântei, sunet, vibrație pe telefon. Apoi cardul video zboară din poziția globului spre centrul ecranului și videoul pornește singur.

### Playerul video
- Videoul pornește automat cu sunet. Dacă browserul blochează sunetul (se întâmplă mai ales pe iPhone), pornește fără sunet și apare butonul **„🔇 Atinge pentru sunet”**.
- Atingerea videoului îl pune pe pauză sau îl pornește. Bara de jos arată progresul și se poate atinge ca să sari la alt moment.
- Butoane: **ecran complet** (⛶), **Revezi** și **Închide**. Tasta Escape închide cardul, iar Space pune pe pauză.
- Cât rulează videoul, efectele sonore ale laboratorului tac, titlul și bara de jos se estompează, iar scena 3D se randează mai rar, ca videoul să meargă fluid.

### Sunetul
Generat direct în browser cu Web Audio, fără fișiere:
- **zumzetul** este un oscilator trecut printr-un filtru. Se aude mai tare și mai sus cu cât freci mai repede și cu cât e mai multă energie;
- **la eliberare** se aude un acord de clopoței plus un „whoosh” din zgomot filtrat;
- **la închiderea mesajului** se aude un „whoosh” invers.

Sunetul pornește la primul click (browserele nu permit sunet fără interacțiune) și se poate opri din butonul din dreapta sus.

### Strălucirea
Peste imaginea finală se aplică efectul de **bloom**: lucrurile foarte luminoase (LED-urile, globul, hologramele) „curg” în jur.

---

## 5. Optimizări de performanță

Măsurat în randare software, aceeași rezoluție: **~50% mai rapid** decât prima versiune.

- **Calitatea se reglează singură.** Pagina măsoară timpul real dintre cadre:
  - dacă un cadru durează peste 24 ms, scade rezoluția;
  - dacă durează sub 14 ms timp de 3 măsurători la rând, o crește la loc;
  - pe aparatele foarte slabe oprește strălucirea și umbrele.
- **Nebuloasa** folosește 12 pași de calcul (8 pe telefon) în loc de 18, și 3 niveluri de zgomot în loc de 4.
- **Fără antialiasing** pe ecranul final, pentru că oricum nu se vedea prin efectele de post-procesare.
- **Umbrele** se recalculează la fiecare al patrulea cadru, cu hartă de umbre mai mică.
- **O singură lumină** pe peretele din spate, în loc de trei.
- **Sfere mai simple** (mai puține poligoane), cu aspectul neschimbat.
- **Ecranele** se redesenează de 12 ori pe secundă în loc de 20, fără efectul de umbră pe text.
- **Strălucirea** se calculează la rezoluție redusă.
- **Neclaritatea din spatele cardului** e redusă, pentru că se recalcula continuu peste scena 3D.
- **Interfața** se actualizează doar când se schimbă ceva, nu la fiecare cadru.
- **Shaderele se compilează dinainte**, ca să nu sacadeze la pornire.

---

## 6. Cum a fost verificat

Pagina a fost deschisă automat într-un Chrome fără ecran (Playwright), la mărime de desktop (1400×850) și de telefon (390×844). S-au făcut capturi de ecran în repaus, în timpul frecatului și cu mesajul deschis. Frecatul a fost simulat cu mouse-ul și a eliberat corect primul mesaj. Prima versiune ieșise supraexpusă, aproape complet albă, și luminile au fost reglate pe baza capturilor.

---

## 7. Idei pentru mai departe

- Subtitrări pentru videouri, pentru cine le vede fără sunet.
- O fotografie reală de laborator ca fundal, cu globul 3D peste ea.
- Un montaj final cu toate videourile, după ultimul mesaj.
