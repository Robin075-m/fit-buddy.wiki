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


### **Bron code 🆚 Aangepaste code**
(Vergelijking en Uitleg)

** HTML Aanpassingen:**

Bij de broncode was de HTML vrij eenvoudig met directe stylingklassen zoals `<div class="teaser">`, `<div class="full-content">`, en `<div class="background-image">`. Om de semantiek te verbeteren en de code onderhoudbaarder te maken, heb ik extra `<div>` wrappers geïntroduceerd om elk deel van de accordion duidelijker te scheiden:

- **Wrapper Structuur**: Ik heb een extra wrapper toegevoegd rond elke `<li>` in de `<ul>` om elk accordion-item duidelijk te definiëren.
  
- **Details**: Binnen elke `<li>` heb ik `<div>`-elementen gebruikt om verschillende onderdelen zoals de titel, teaser, volledige inhoud en achtergrondafbeelding te scheiden. Dit maakt de HTML-code leesbaarder en gemakkelijker te begrijpen bij onderhoud.

### CSS Aanpassingen:

In de CSS-code heb ik de stijlen uitgebreid en gemoderniseerd om een meer flexibele en responsieve layout te creëren:

- **Flexbox en CSS Grid**: Ik heb Flexbox en CSS Grid toegepast om de layout van de accordion-items dynamischer te maken. Dit stelt de accordion in staat om beter te reageren op verschillende schermformaten en apparaten.

- **Overgangseffecten en Animaties**: De CSS is verbeterd met overgangseffecten en animaties om de gebruikerservaring te verbeteren. Bijvoorbeeld, overgangen tussen de teasers en volledige inhoud van elk item zijn soepeler gemaakt.

### JavaScript Aanpassingen:

Voor JavaScript heb ik de afhankelijkheid van jQuery verminderd en enkele verbeteringen aangebracht om de prestaties te optimaliseren:

- **Gebruik van Native JavaScript**: In plaats van jQuery heb ik native JavaScript gebruikt voor DOM-manipulatie en event handling. Dit maakt de code lichter en efficiënter, wat vooral gunstig is voor laadtijden en uitvoeringsnelheid.

- **Interactiebeheer**: De JavaScript-code beheert nog steeds interacties zoals het toevoegen en verwijderen van de actieve status van accordion-items bij klikken. Dit gebeurt nu met pure JavaScript-methoden zoals `addEventListener` en `classList`.

### Algemene Voordelen:

Door deze aanpassingen te maken, heb ik de broncode verbeterd op het gebied van:

- **Leesbaarheid**: De HTML en CSS zijn nu beter gestructureerd en georganiseerd, wat het begrip en onderhoud voor toekomstige ontwikkelaars vergemakkelijkt.
  
- **Responsiviteit**: Door Flexbox en CSS Grid toe te passen, is de accordion nu beter geschikt voor verschillende schermformaten, waardoor een consistente gebruikerservaring wordt geboden op zowel desktops als mobiele apparaten.
  
- **Efficiëntie**: Het vervangen van jQuery door native JavaScript vermindert de bestandsgrootte en verbetert de prestaties van de website, wat vooral belangrijk is voor snel laden en interactieve functies.


 **Assets**
Bij het aanpassen van de code heb ik de afbeeldingen van Antidote Fitness Lab gebruikt. Ik heb ze op Behance gevonden. (https://www.behance.net/gallery/73302277/Antidote-Fitness-Lab?tracking_source=for_you_galleries), Deze afbeeldingen werden gekozen om beter aan te sluiten bij de stijlgids en het thema van de website.