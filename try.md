## 🪗 **accordion Section**

### Omschrijving:
Deze code creëert een interactieve, accordion-achtige sectie voor "trending workouts" binnen een webpagina. Elke sectie kan worden uitgeklapt om meer details te tonen over specifieke oefeningen voor verschillende lichaamsdelen zoals armen, buikspieren, rug, schouders en benen

https://github.com/Robin075-m/fit-buddy/assets/117133391/69aac9ab-4b18-4576-a0b3-de1decfcdd06

Kenmerken:
Accordion Functionaliteit: Uitklapbare secties met beschrijvingen van oefeningen.
Responsief Ontwerp: Past zich aan verschillende schermgroottes aan.
Visuele Elementen: Achtergrondafbeeldingen en tekstanimaties.
Interactieve Sluitknoppen: Secties kunnen weer worden ingeklapt.


### **HTML Code:**

<img width="1070" alt="Screenshot 2024-06-27 at 04 00 38" src="https://github.com/Robin075-m/fit-buddy/assets/117133391/d3e7b90d-4d4b-42ee-bfcc-bc078e01ea06">

**Code Uitleg:**
De HTML-code structureert de "Trending workouts" sectie met een kop en een lijst van workouts die op de website worden weergegeven als een interactieve accordion. De `<div class="textsliders">` bevat een kop (`<h3>Trending workouts</h3>`) en een paragraaf (`<p>Click on the workouts below to discover the trendiest routines for each type of training.</p>`) om bezoekers te informeren over de beschikbare workout types. De `<div class="accordion">` binnen deze sectie bevat een niet-geordende lijst (`<ul>`) met verschillende workout items (`<li>`). Elk lijstitem (`<li>`) bevat een link (`<a href="#0" class="anchor">`) die, wanneer erop geklikt wordt, een bijbehorende workout sectie opent. Deze workout sectie bevat een afbeelding (`<div class="background-image">`), een korte teaser (`<div class="teaser">`), een volledige inhoud (`<div class="full-content">`) met beschrijvende tekst en een sluitknop (`<div class="close">`). Dit zorgt voor een overzichtelijke weergave van workouts, waarbij elke workout sectie geopend kan worden voor meer details.

### **CSS Code:**

![ff](https://github.com/Robin075-m/fit-buddy/assets/117133391/f207dc96-d7e1-42c4-94bb-d0ded0873f6b)




**Code Uitleg**

- De `.textsliders` stijl zorgt voor ruimte en een bovenrand met de accentkleur rond de sectie die de titel en paragraaf bevat. De titel (`h3`) is groot, in hoofdletters, en in de accentkleur weergegeven, terwijl de paragrafen (`p`) volledige breedte innemen met een aangepaste lettergrootte en marges.
  
- De `.accordion` stijl zorgt voor de basislay-out van de accordion, met een vaste breedte en hoogte, en een halfdoorzichtige zwarte achtergrond. Binnen de `.accordion` container wordt een niet-geordende lijst (`ul`) gestyled zonder opsommingstekens en met een specifieke positionering voor elk lijstitem (`li`). 

- De lijstitems zijn voorzien van animaties en transities (`transition`) die hun grootte en zichtbaarheid wijzigen wanneer ze geopend of gesloten zijn. Voor grotere schermen (`@media (min-width: 768px)`), veranderen sommige stijlen zoals de hoogte en randen van de items om zich aan te passen aan de bredere lay-out.

- Binnen elk lijstitem zijn er aanvullende stijlen voor de achtergrondafbeelding (`.background-image`), teaser (`.teaser`), en volledige inhoud (`.full-content`). Deze stijlen bepalen hoe deze elementen worden gepositioneerd, weergegeven en hoe hun zichtbaarheid verandert bij het openen of sluiten van een sectie.

- De sluitknoppen (`.close`) zijn gepositioneerd en gestyled om gemakkelijk zichtbaar en klikbaar te zijn, met een overgangseffect voor hun zichtbaarheid.

Tot slot definieert de CSS specifieke stijlen voor elke workout sectie door het instellen van achtergrondafbeeldingen voor verschillende lijstitems, zodat elke workout categorie een eigen visuele indicatie heeft.


### **JS code:**

![Group 164](https://github.com/Robin075-m/fit-buddy/assets/117133391/39058ad7-78a2-406e-a8dd-dc55ee9d1949)


**Code Uitleg:**
De JavaScript-code zorgt voor de interactieve functionaliteit van de accordion sectie. Zodra het document volledig is geladen (gebeurtenis `DOMContentLoaded`), voegt de JavaScript functies toe aan de sluitknoppen (`.close`) en ankerlinks (`.anchor`) binnen de accordion. Wanneer een gebruiker op een sluitknop klikt (`closeButton.addEventListener('click', ...)`), sluit deze actie de bijbehorende workout sectie door de CSS-klassen `opened` en `no-delay` van het lijstitem te verwijderen, waarmee de sectie wordt verborgen. Als er op een ankerlink wordt geklikt (`anchorLinks.forEach(function (link) {...})`), opent deze actie de bijbehorende workout sectie. Tegelijkertijd worden andere geopende secties gesloten, door het verwijderen van de `opened` klasse van die secties en het toevoegen ervan aan de aangeklikte sectie. Hierdoor wordt alleen de geselecteerde workout sectie weergegeven, wat een schone en overzichtelijke gebruikerservaring biedt. 



[Bron] https://www.behance.net/gallery/73302277/Antidote-Fitness-Lab?tracking_source=for_you_galleries) 